## Overview

The backtesting of day trading strategies is performed by **backtester.py**, which uses daily and intraday candlestick data that were imported using **dailyprocessor.py** and **dataprocessor.py**, respectively. The example strategies that I provide are simulated between January 2018 and December 2022. For each strategy, one trading account with a starting balance of $100,000 is created. The buying power is set to 4x the account balance at the start of each day. The appropriate number of shares is calculated to risk (amount lost if price drops to the stoploss) 1% of the account each trade. Orders are not placed if there is insufficient buying power or if the account balance drops below $25,000.

While the program is running, a dynamic chart showing the balances of each trading account plotted against time is displayed. This plot also shows relevant performance metrics such as the number of trades executed, the percentage of winning trades, and the maximum drawdown percentage. 

<img align="right" src="https://github.com/d-stprix/alpaca-data-prep/blob/4196fd249f292e8616f174ebd23666c806c8f2c0/img/BacktesterFlowchart.png" width="525">

To the right is a flowchart of the main operations. After the user sets the parameters, daily data for the duration of the simulation is loaded. The program then begins to iterate through each month; loading that month’s intraday data before iterating through each timestamp. The entirety of this loop, which is contained in the dashed box in the flowchart, is translated to machine code using Numba for better performance. At 9:30 am, symbols with missing data are filtered out and the trading day begins. During each period, orders placed previously are executed before new orders are placed. At the end of the trading day, all open orders and positions are canceled and liquidated. Once the end of the dataset is reached (at the end of the month), the intraday candlestick charts corresponding to each trade are saved if plotting is enabled. This process is repeated until all months are completed.

A jitclass is a C-compatible object that Numba can compile to machine code:
- **IntradayData**: Contains intraday market and technical indicator data.
- **DailyData**: Contains daily market and technical indicator data.
- **Broker**: Executes orders when their buy/sell conditions are met.
- **Trader**: Represents one trading account which contains lists of:
  - **Order**: Contains all information related to a single open order. Deleted when the position is liquidated.
  - **Trade**: A record of each trade.
- **Strategy**: Handles the implementation of each specified strategy. This includes checking for entry signals, placing new orders, and modifying existing orders.


The backtester comprises of five Python modules:
- **backtester.py**: The main module as described above. Includes the Broker class.
- **marketinfo.py**: Used for storing market data. Includes IntradayData and DailyData.
- **accountinfo.py**: Contains the classes that define the characteristics of a trading account. These include Trader, Order and Trade.  
- **strategymanager.py**: Implements each trading strategy. Includes Strategy.
- **tradeplotter.py**: Contains objects used to plot the dynamic chart showing account balances and the candlestick plots of trades. Since saving image in Matplotlib is very slow, multiprocessing is used to distribute the task across every core.

## Order Mechanics

<img align="right" src="https://github.com/d-stprix/alpaca-data-prep/blob/a2069ea6c41895d7ceaa1797688e338fd7e09c8f/img/OrderFlowchart.png" width="525">

Several types of entry orders are supported. The descriptions below are for long trades; the conditions are reversed for entering short positions.

- **Market**: Enter position at open price of next bar.
- **Limit**: Enter position if price is below limit price.
- **Stop-Limit**: Place limit order if price exceeds stop price.

The target and stoploss prices are the points at which the positions are liquidated when the trader makes a specified profit or loss respectively. Each trade must include both target and stoploss prices. When defining multiple target prices for one trade, the ratio of shares liquidated at each point must be specified (adding up to 1). For the case of stoploss values, when the order is placed, one stoploss is set but this price can be modified while in the trade.  All target and stoploss prices are shown in the candlestick plots of the trades.

To the right is a flowchart showing the lifecycle of an order. An order is created when an entry signal is found. At this point, the buying power is reduced by the future position size. If the conditions are met, the trade will execute, and the order is converted to a One-Cancels-the-Other (OCO) order; a compound order type that includes a limit order at the target prices and a stop order at the stoploss price. If either of these orders executes, the position is liquidated, and the order is deleted. An exception is when there are multiple targets. In this case, the order is deleted when the stoploss or the highest target price is attained. When an order is deleted (due to the entry order being canceled or the position being liquidated), the appropriate amount is added back to the buying power.

## Broker Mechanics

<img align="right" src="https://github.com/d-stprix/alpaca-data-prep/blob/a2069ea6c41895d7ceaa1797688e338fd7e09c8f/img/Candlestick_Direction.JPG" width="250">

When each new bar arrives, the broker checks for entry and exit conditions being met and executes trades. Each bar of data provides four data points regarding price for every timestep, namely the open, close, low, and high prices. A candle is considered to be bullish when the close is higher than the open price, and bearish when the opposite is true. Bullish and bearish candles are colored green and red respectively (other sources may alternatively use white and black). Since the price is not known between the open and close times, it is assumed that the price moves as shown below and in the figure:

- Bullish candle: open -> low -> high -> close
- Bearish candle: open -> high -> low -> close

The broker always checks the prices in this order. When a new position is established, the broker checks during the same candle whether the exit conditions have been met. This is done by guessing when the position was entered (i.e. open, low, or high) and seeing if any of the subsequent prices warrant closing out the position. 

Due to the bid-ask spread, the prices at which the trade is executed are generally not in favor of the trader, where the difference in the expected and actual prices is known as slippage. The Broker class is designed to take slippage into account. However, I don’t currently have a good model for estimating slippage so set it to zero. This means that strategies will perform considerably better in this simulated environment than in reality. Additionally, constraints due to the liquidity of the security is not considered. Thus, it is possible to instantly enter a $5 million position on low-float stock in this backtest at any point in time; something that is unrealistic when trading real shares. This can be solved by lowering the risk (for example to 0.5% of the account size). This will lead to more trades being executed as the buying power remains unchanged. 



