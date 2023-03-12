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

<img align="right" src="https://github.com/d-stprix/alpaca-data-prep/blob/7b3981765b0bbee1be027acb6eec8563a1e54df0/img/OrderFlowchart2.png" width="525">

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

## Implementing Strategies

In this section, the process of implementing a strategy is illustrated though an example, namely the ‘MACD-Long’ strategy. In short, this strategy involves buying the security when the MACD line crosses above the signal line where both values are below zero and when the price is trending up. This can be done by following the steps below:

1. Name the strategy. This name will show up in the _account history_ plot and the intraday candlestick plots of the trades. Set the strategies variable in **backtester.py** to include it.
```
strategies = ['MACD-Long']
```

2. In the `set_plot_info()` method of **strategymanager.py**, specify the indicators to include in the intraday candlestick plots. In this case, all strategy names that include 'MACD' are set to use the same indicators:
```
if 'MACD' in trader.strategy:
    trader.to_plot.append('200 EMA')
    trader.to_plot.append('MACD')
```

3. In the `check_entry()` method of **strategymanager.py**, add the function that runs when looking for entry signals. The parameters: trader, current_symbols, and timestamp should always be passed.
```
if trader.strategy == 'MACD-Long':
    self.macd_long_entry(trader, current_symbols, timestamp)
```

4. Specify the `target_risk` variable in the `main()` function of **strategymanager.py**. This represents the default multiple of the risk earned when the price reaches the target. Should be assigned a value of 1 in most cases.

5. Set the `trailing_scheme` variable in the `main()` function of **strategymanager.py**. Based on this variable, the method in which the stoploss is trailed and the price and weighing of additional targets are defined.
Currently, two schemes are implemented:
    - `'two-target'`: Adds another target yielding double the profit of the original one if achieved. 25% and 75% of the shares are liquidated when the first and second targets are hit, respectively. Once the first target is achieved, the stoploss is moved to the entry price.
    - `'level-trailing'`: In this scheme, only one target, which is 10 times the risk unit away from the limit, is used. Every time the price (candle high) reaches two risk units above the current stoploss, the stoploss is moved up by one risk unit. 

6. Implement the `macd_long_entry()` function. First, each element is presented sequentially followed by the entire function.

    - `for id in current_symbols:` is for looping through all tradable symbols and `if not id in trader.active:` is for skipping symbols that already 
      have an associated order.
    - Define variables to be used.
      - `index` = the index of the current candle in the arrays containing data for this symbol.
    - Specify the entry signal. Several helper methods are can be used for determining if:
      - the close price is above the 200 EMA: `self.above_200_ema(id, index)`
      - the price is trending up: `self.is_trending_up(id, index)`
      - the 200 EMA is flat: `self.ema_is_flat(id, index)`
      - it is before 3:30pm: `self.before_330(timestamp)`
      - two indicators have crossed over during this bar: `self.crossover(a, b, index)`, where `a` crossed above `b`.
      - an indicator crossed above/below a numerical value: `self.indicator_cross_value(a, val, index, 'above')`, where indicator `a` crossed above `val`. 
      - this is a bullish reversal candle (hammer) or represents the last bar of a reversal pattern (bullish engulfing, morning star, tweezer bottom): `self.bullish_reversal(id, index)`
      - this is a bearish reversal candle (shooting star) or represents the last bar of a reversal pattern (bearish engulfing, evening star, tweezer top): `self.bearish_reversal(id, index)`
    - Specify the direction of the trade: `'long'` or `'short'`.
    - Specify the stop, limit, and stoploss prices.
      -  `self.get_pullback(id, index, side)` provides the lowest low of the past five candles (highest high for short trades) and is useful for defining the stoploss price.
    - Copy/paste the rest:
      - `self.calc_targets(trader, limit, stoploss, side)` calculates the targets based on `target_risk` and `trailing_scheme`.
      - `self.check_values(limit, stop, stoploss, side)` returns True if the stoploss is greater than either the stop or the limit. Trade should not be placed in that case.
      - `self.large_stoploss(id, index, limit, stoploss)` returns True if the stoploss is to far from the limit price (the distance between the two being greater than 2 &times; ATR).
      - `self.finalize(trader, id, stop, limit, stoploss, targets, target_ratio, timestamp)` creates the Order object and adds it to the trader's list of orders.

```
    def macd_long_entry(self, trader, current_symbols, timestamp):
        """Algorithm for the long MACD strategy."""
        for id in current_symbols:
            if not id in trader.active:  # No order currently exists for this symbol.
                index = self.index_dict[id]['intraday']
                symbol_data = self.month_data[id]
                macd, signal = symbol_data.macd, symbol_data.signal
                if 0 > macd[index] \
                    and self.crossover(macd, signal, index) \
                    and self.above_200_ema(id, index) \
                    and self.is_trending_up(id, index) \
                    and not self.ema_is_flat(id, index) \
                    and self.before_330(timestamp):

                    side = 'long'
                    c = symbol_data.c
                    limit = c[index] + 0.02
                    stop = limit - 0.02
                    stoploss = self.get_pullback(id, index, side)
                    targets = self.calc_targets(trader, limit, stoploss, side)
                    target_ratio = self.get_target_ratio(trader)
                    if self.check_values(limit, stop, stoploss, side):
                        continue
                    if self.large_stoploss(id, index, limit, stoploss):  # Don't place order.
                        continue
                    self.finalize(trader, id, stop, limit, stoploss, targets, target_ratio, timestamp)
```

### State Machines

Some strategies involving checking if a sequence of events has occurred before placing an order. For example, the buy signal of the Bollinger-RSI strategy is the first candle to close above the center point of the Bollinger Bands after the RSI increases above 30. The finite state machine (FSM) representation is shown in the diagram. In this case, the cue to place an order is when the state = 3. 

<img align="right" src="https://github.com/d-stprix/alpaca-data-prep/blob/d72ae338fc48f9100b0f8a0498201c4b1d37cce0/img/BollingerStateMachine2.png" width="250">

> **_Finite-State Machine:_**  "An abstract machine that can be in exactly one of a finite number of states at any given time. The FSM can change from one state to another in response to some inputs" - Wikipedia

The state machine is updated at each timestamp for tradable symbols when the market is open. For this to happen, the user should define an FSM function for the strategy (i.e. `bollinger_rsi_long_sm()`) and place it before the entry condition is checked:

```
    def bollinger_rsi_long_entry(self, trader, current_symbols, timestamp):
        """Algorithm for the long Bollinger-RSI strategy."""
        for id in current_symbols:
            index = self.index_dict[id]['intraday']
            self.bollinger_rsi_long_sm(trader, id, index)
            if not id in trader.active:  # No order currently exists for this symbol.
                state = trader.states[id]
                if state == 3 and self.before_330(timestamp):
                    # Configure order.
                    ...
```


The states are stored in `Trader.states`, a dictionary that maps each symbol to a number representing its state. This variable is defined in the `set_state_machine_info()` function of **strategymanager.py**. When implementing a strategy using an FSM, it is necessary to add it to  this function. 

```
    if 'Bollinger-RSI' in trader.strategy:
        trader.state_machine = True
        trader.states = state_dict

    else:
        trader.state_machine = False
```

At the end of each day, if `Trader.state_machine` is True, each state is reset to zero; the default value.

## Results

The table below shows the results of each strategy simulated from January 2018 - December 2022. If the account balance drops to $25000, the trader is no longer allowed to make day trades - a strong indication that this strategy should not be used in its current form. More details regarding each strategy can be found in the Strategies page including plots showing showing the account balance as a function of time.

<table>
    <thead>
        <tr>
            <th>Strategy</th>
            <th>Timeframe</th>
            <th>Trailing Scheme</th>
            <th>Trade Count</th>
            <th>Win %</th>
            <th>Max Drawdown %</th>
            <th>R/Trade</th>
            <th>Final Balance</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=8>MACD-Long</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
            <td>2041</td>
            <td>42</td>
            <td>80</td>
            <td>-0.07</td>
            <td>$24k</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
            <td>16886</td>
            <td>46</td>
            <td>71</td>
            <td>0.03</td>
            <td>$198k</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>2300</td>
            <td>31</td>
            <td>76</td>
            <td>-0.06</td>
            <td>$24k</td>
        </tr>
        <tr>
            <td rowspan=2>3 min</td>
            <td>Two-Target</td>
            <td>14344</td>
            <td>47</td>
            <td>86</td>
            <td>0</td>
            <td>$48k</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>4478</td>
            <td>34</td>
            <td>78</td>
            <td>-0.02</td>
            <td>$24k</td>
        </tr>
        <tr>
            <td rowspan=2>5 min</td>
            <td>Two-Target</td>
            <td>11462</td>
            <td>48</td>
            <td>73</td>
            <td>0.02</td>
            <td>$298k</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>3164</td>
            <td>36</td>
            <td>81</td>
            <td>-0.04</td>
            <td>$24k</td>
        </tr>
        <tr>
            <td rowspan=4>MACD-Short</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
            <td>2041</td>
            <td>42</td>
            <td>80</td>
            <td>-0.07</td>
            <td>$24k</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>Ichimoku-Long</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>Ichimoku-Short</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>MACD-Cloud-Long</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>MACD-Cloud-Short</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailincloudg</td>
        </tr>
        <tr>
            <td rowspan=4>EMA-Long</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>EMA-Short</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>Bollinger-Long</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>Bollinger-Short</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>RSI-Long</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>RSI-Short</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>Cloud-RSI-Long</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>Cloud-RSI-Short</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>Bollinger-RSI-Long</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>Bollinger-RSI-Short</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>Fan-Long</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=4>Fan-Short</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
        <tr>
            <td rowspan=2>2 min</td>
            <td>Two-Target</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
        </tr>
    </tbody>
</table>