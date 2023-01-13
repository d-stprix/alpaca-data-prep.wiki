# Motivation

Many successful trading YouTubers demonstrate their strategies to the average retail trader. They use rules-based approaches including technical indicators and other information such as overnight price changes. While their lessons are geared towards helping traders who manually perform trades, my plan is to completely automate their strategies. This eliminates human error and allows perfect execution of each strategy given that the program manages to correctly identify patterns with a high degree of accuracy. 

Alpaca Securities LLC provides retail traders the opportunity to algorithmically trade stocks and ETFs with zero commission. They offer both real-time and historical market data for thousands of symbols. With this project, my goal is to develop a flexible program that rapidly backtests strategies over the past 4 years. While successfully simulated strategies are not guaranteed to be profitable in the future, this will provide valuable data such as maximum drawdown and win ratio. My first step is to rapidly download data and calculate indicators - using my poor **semi-obsolete laptop with 8 GB of RAM.**

# dataprocessor.py

This module performs two tasks: 1) imports bar data from Alpaca and 2) calculates various technical indicators before saving to a file. A separate file is created for each month (the simulation runs by opening one month at a time to save RAM). The user can specify the symbols, date range and timeframe of each bar. My list of symbols contains more than 6000 symbols; thus it is necessary to minimize the time of execution and RAM usage. Performance is optimized by utilizing the following:

- NumPy: NumPy arrays vastly outperform Python lists in both memory and execution time when dealing with large datasets.
