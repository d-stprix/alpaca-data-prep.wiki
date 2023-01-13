## Motivation

Many successful trading YouTubers demonstrate their strategies to the average retail trader. They use rules-based approaches including technical indicators and other information such as overnight price changes. While their lessons are geared towards helping traders who manually perform trades, my plan is to completely automate their strategies. This eliminates human error and allows perfect execution of each strategy given that the program manages to correctly identify patterns with a high degree of accuracy. 

Alpaca Securities LLC provides retail traders the opportunity to algorithmically trade stocks and ETFs with zero commission. They offer both real-time and historical market data for thousands of symbols. With this project, my goal is to develop a flexible program that rapidly backtests strategies over the past 4 years. While successfully simulated strategies are not guaranteed to be profitable in the future, this will provide valuable data such as maximum drawdown and win ratio. My first step is to rapidly download data and calculate indicators - using my poor **semi-obsolete laptop with 8 GB of RAM.**

This wiki outlines my thought process and would be of use if you are attempting to understand how this algorithm works, or would like to learn about how to rapidly operate on large datasets in Python. Credit goes to the generous stackoverflow.com users who have been instrumental in developing my understanding of this language.

## Overview of dataprocessor.py 

This module performs two tasks: 1) imports bar data from Alpaca and 2) calculates various technical indicators before saving to a file. A separate file is created for each month (the simulation runs by opening one month at a time to save RAM). The user can specify the symbols, date range and timeframe of each bar. My list of symbols contains more than 6000 symbols; thus it is necessary to minimize the time of execution and RAM usage. Performance is optimized by utilizing the following:

- **NumPy**: NumPy arrays vastly outperform Python lists in both memory and execution time when dealing with large datasets. 
  * Space: A list of 8-byte floats actually contains references to (not the number itself) the float, which costs an additional 8 bytes. Furthermore, each float has an 8-byte reference counter and another 8-byte type description – amounting to 32 bytes required to store an 8 byte item in a list (based on an answer from ead on stackoverflow.com). In contrast, a NumPy array stores floats of one type in contiguous memory, allowing a constant overhead regardless of size. Therefore, the memory footprint of large arrays of 64-bit floats approximate to 8 bytes * number of elements.
  * Execution time: When performing operations on arrays, NumPy uses vectorization. This involves running loops in C and eliminates the need for Python loops and their associated overhead. A time improvement of 2 orders of magnitude can be expected. 
- **Numba**: Numba is a JIT (just-in-time) compiler that converts methods to machine code and works by simply placing the **@njit** decorator above a function. Additionally, @njit functions are compatible with NumPy functions. This allows increased flexibility as more complicated processes requiring for-loops and conditional statements are can be performed efficiently. 
- **Feather** files: Used as an alternative to the more commonly used .csv format for saving bar and corresponding indicator data. Pandas dataframes are saved directly as Feather files with pandas.DataFrame.to_feather(path). Feather files consume approximately 50% less space, can be written to 50x faster and read from well-over 100x faster compared to csv files. 

## Importing Historical Data

Since this process involves requesting data from an API server, its performance is I/O-bound and thus **multithreading** is the best approach to take. Performance is improved by:

- Recycling threads: The threads share access to a set containing symbols that are yet to be imported. After acquiring the lock, the thread pops one symbol from the set before releasing it and proceeds to request the symbol’s data from Alpaca. Once done, it loops back and only exits once the set is empty.
- requests.Session(): Using a session and calling its .get() function is much faster than using requests.get(). This is due to a session using the same TCP connection across multiple requests. This method was found to double my import speed.
- Converting timezones: Since the data arrives in UTC time, it is necessary to convert to EST. This cannot be accomplished simply by subtracting 5 hours since daylight savings shifts this difference by an hour. The datetime.datetime.astimezone() method works but is very CPU intensive. Thus, this calculation is limited by saving the result in a hash table and accessing it using the UTC time as the key. This means that across all symbols, each timestamp only needs to be converted once. No locks are necessary since items are only added to the dictionary.
- Conversion to int: Parts of the timestamp are converted to int values (e.g. ‘9:30’ is represented as 930). This eliminates the need for string operations when calculating indicators. 

## Calculating Indicators

Several of the most common technical indicators are calculated. Since this is process is CPU-bound, **multiprocessing** is used. Currently, the program is configured to calculate the 9, 20, 50 and 200 EMAs (exponential moving average), the RSI (relative strength index), the MACD (moving average convergence/divergence) and signal, the Bollinger Bands, the VWAP (volume-weighted average price), ATR (average true range), the number of consecutive candles of the same color (green or red) and various candlestick patterns. The processes are given tasks which comprise of calculating all of these indicators for a given symbol sequentially using functions found in the IndicatorCalculator class such as calc_ema(), and calc_rsi(). The __init__ function of the class both sets all required instance variables as well as calculates the indices that follow missing bars (to be considered missing, a bar at a certain time must both exist for at least one other symbol and correspond to a time during which the market is open). In general, indicators are set to NaN if they follow 5 or more consecutive missing bars; after which requiring a certain number of consecutive present bars to before being calculated again. To optimize performance, every indicator calculation involves NumPy vectorization with most being compiled using Numba. Other considerations include:

- numpy.empty_like(): Used when creating a new array with same shape and type of existing one. For example, to calculate the RSI, the close prices are shifted to the right by one element. Using this method to preallocate an array before assigning its indices, i.e. shifted[1:] = close[:-1] vs numpy.append(close[0], close[:-1] saved 0.26s (a 6.4% improvement) when calculating the RSI as shown in the table below. 
-  VWAP: It is necessary to determine which bars arrive at 9:30 EST. Using string comparison, the result below exceeded 5.6s. This is avoided by representing HH:MM as 4 digit integers, e.g. 930 for ‘9:30’. 
-  Bollinger Bands: Calculating this indicator involves determining the standard deviation of the last 14 close prices at every bar. There is no elegant method of accomplishing this so numpy.lib.stride_tricks.as_strided(np.ndarray) is used to create a 2D array with each index containing the previous 14 close prices. Using a for loop (fast with Numba) the standard deviation was first calculated with numpy.std() for every index. This resulted in execution times exceeding 15s. This was reduced by two-thirds by using a nested for loop and directly applying the standard deviation formula. This demonstrates how Numpy functions perform poorly when applied to short arrays.
- Candlestick Patterns: The non-Numba implementation was faster. This is likely due the fact that every operation is vectorized; and that Numba and NumPy implementing NumPy functions differently in C. For cases like this, it is necessary to determine which is faster experimentally without in-depth knowledge of both packages. 

| Indicator | Performance* (s) | Numba | 
| --- | --- | --- | 
| __init for Indicator Calculator | 15.16 &#177; 0.17 | Partially |
|9 EMA | 1.11 &#177; 0.03 | Yes|
|20 EMA | 1.09 &#177; 0.005 | Yes |
|50 EMA | 1.11 &#177; 0.06 | Yes|
|200 EMA | 1.09 &#177; 0.007 | Yes|
|RSI | 3.78 &#177; 0.12 | Yes|
|MACD/Signal| 3.27 &#177; 0.07 | Yes |
|Bollinger Bands | 5.83 &#177; 0.04 | Yes|
|VWAP | 1.40 &#177; 0.07 | Yes|
|ATR | 2.22 &#177; 0.04 | Yes |
|Consecutives*| 1.27 &#177; 0.008 | Yes|
|Candlestick Patterns**| 7.98 &#177; 0.40 | No |

\* Average time spent running 10000 iterations (10 trials) for January, 2020, 1 minute AAPL bars. \
\** Determines whether a given candle is a hammer, shooting star, or green/red marubozu. In terms multi-candle patterns; determines whether bullish/bearish engulfing, morning/evening star reversal, or tweezer top/bottom patterns end at this candle. The data for each pattern is saved in Boolean arrays.

Taking the sum of these execution times and multiplying by 6/10 for 6000 symbols, it should take less than 26.5s to calculate each month’s indicators since most symbols have less bars than AAPL. Ideally, this should be reduced to 6.6s considering that my computer has 4 cores.

## Saving to Disk

This section includes combining all of the data into a single Pandas dataframe and saving to a **Feather** file. An additional file containing the start and end indices of each symbol is created to as this information is not saved in the main one. Below are some considerations:

- Before saving, all floats are converting from 64 to 32 bits. This is to reduce size on disk.
- Combining datasets: Initially, a separate Pandas dataframe was created for each symbol and appended to a list. Then pd.concat() was used to merge the dataframes to create the final dataframe to be saved. This was a very time-intensive process. A much faster solution involves preallocating Numpy arrays corresponding to each header (i.e. open, close, RSI, hammer) with a length of the sum of the symbol lengths before looping through each symbol and appending its data to the appropriate indices, then finally placing them in a Pandas dataframe. This method is faster since only one dataframe is created (compared to over 6000).

## Results

The graph below shows a selection of 5-minute January, 2020 AAPL indicators. The VWAP line is discontinuous since it is only calculated when the market is open. For a description of the candlestick plotting module, refer to its page. 

The following table shows the execution time and file size when working with January, 2020 data for 6102 symbols.

| Timeframe | Import (min) | Indicator Calculation (min) | Bars (M) | File Size (MB) |
|---|---|---|---|---|
|1 min | 3.38 | 5.80 | 19.4 | 1051.5 |
|2 min | 2.41 | 1.65 | 11.8 | 699.8 |
|3 min | 1.68 | 0.90 | 8.7 | 533.4 |
|5 min | 1.28 | 0.58 | 5.7 | 367.5 |

Calculating the 1 min indicators is 13x slower than the expected 26.5s. The previously measured execution time for calculating indicators does not time into account the overhead in Python multiprocessing, which is a major factor as every datapoint needs to be pickled and unpickled (a very time-consuming operation) to be shared between the parent and child processes. Additionally, for 1 min bars, my 8 GB of RAM can’t handle all of the data. 

## Future/Possible Improvements

- Using Linux: The copy-on-write technique used in UNIX operating systems allow child processes to have access to variables in the parent process. Assigning the bar data as a global variable should eliminate the need to pickle data. 
- Concurrently import data and calculate indicators: Allows CPU to be dedicated to pickle and unpickle data while importing. Major changes to the code structure will be required.
- Add functionality to import and process daily candles (including a support/resistance line generator).




