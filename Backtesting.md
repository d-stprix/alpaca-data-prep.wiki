## Overview

The backtesting of day trading strategies is performed by **backtester.py**, a high-performance module that is implemented almost entirely using Numba, a package that compiles Python code to machine code. Daily and intraday candlestick data that were imported using **dailyprocessor.py** and **dataprocessor.py**, respectively are used. For each strategy, one trading account with a starting balance of $100,000 is created. Each trader trades independently based on entry signals evaluated by analyzing data from January 2018 - December 2022 for **5000 symbols**. The buying power is set to 4x the account balance at the start of each day. The appropriate number of shares is calculated to risk (amount lost if price drops to the stoploss) 1% of the account each trade. Orders are not placed if there is insufficient buying power or if the account balance drops below $25,000.

While the program is running, a dynamic chart showing the balances of each trading account plotted against time is displayed as shown below (top). The bottom image shows one of the plots that are saved when the simulation completes; each long strategy and its short counterpart are saved as separate, neater images. To the right of each plot, a textbox shows relevant performance metrics such as the number of trades executed, the percentage of winning trades, and the maximum drawdown percentage. R refers to a risk unit; or in other words, 1R is lost when the price hits the stoploss. R in the textbox refers to the number of R's won over the course of the backtest. R/trade is this value divided by the number of trades. When many strategies are plotted together, a random selection is displayed. These results are considered as the strategies' unattainable upper limit in terms of performance. Many real-world factors such as the bid/ask spread, limited liquidity, a poor internet connection, and short selling bans will inevitably lead to much lower profitability.

<p float="left">
  <img src="https://github.com/d-stprix/alpaca-data-prep/blob/908cb6209627561dce2edc70883c535669248906/img/all_strategies_5.jpg" width="800" />
  <img src="https://github.com/d-stprix/alpaca-data-prep/blob/908cb6209627561dce2edc70883c535669248906/img/RSI_5min.jpg" width="800" /> 
</p>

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

1. Name the strategy. This name will show up in the _account history_ plot and the intraday candlestick plots of the trades. Set the strategies variable in **backtester.py** to include it. Include the strategy and it's short counterpart for the history_plot to properly save.
```
strategies = ['MACD-Long', 'MACD-Short']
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

6. Specify entry conditions to be applied to all strategies (except ones that use state machines and strategies that explicitly disable them) by toggling the booleans in the `strat_options` dict in **backtester.py**.

```
    strat_options = {
        'Trending': True,  # Only enter if price is trending.
        'Above 200 EMA': True, # Below for short trades.
        'Flat 200 EMA': True,  # Don't enter if 200 EMA isn't flat.
        'Before 3:30pm': True,  # Only place trades before 3:30pm.
        'SR': True  # No support/resistance values between stoploss and limit.
    }
```

7. Implement the `macd_long_entry()` function. First, each element is presented sequentially followed by the entire function.
    - `side = 'long'`: is for specifying the direction of the trade.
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
    - Add entry signals specified in step 6 by including `self.extrinsic_conditions(side, id, index, timestamp)` in the if-statement. If any of these conditions should be ignored, set their associated keyword arguments to False.
    - Specify the stop, limit, and stoploss prices.
      -  `self.get_pullback(id, index, side)` provides the lowest low of the past five candles (highest high for short trades) and is useful for defining the stoploss price.
    - Add additional functions (required):
      - `self.calc_targets(trader, limit, stoploss, side)` calculates the targets based on `target_risk` and `trailing_scheme`.
      - `self.get_target_ratio(trader)` evaluates the ratio of shares to be liquidated at each target price.
      - `self.filter_orders(id, index, limit, stop, stoploss, targets[0], side)` removes orders based on both required and optional conditions that depend on the previously assigned order parameters (i.e. stop, stoploss, limit, targets):
        - `self.check_values(limit, stop, stoploss, side)` (required) returns True if the stoploss is greater than either the stop or the limit. Trade should not be placed in that case.
      - `self.large_stoploss(id, index, limit, stoploss)` (required) returns True if the stoploss is to far from the limit price (the distance between the two being greater than 2 &times; ATR).
      -  If `SR` is set to True in `strat_options`, removes orders where there is a support/resistance line between the limit and the target prices.
    - `self.finalize(trader, id, stop, limit, stoploss, targets, target_ratio, timestamp)` creates the Order object and adds it to the trader's list of orders.

```
    def macd_long_entry(self, trader, current_symbols, timestamp):
        """Algorithm for the long MACD strategy."""
        side = 'long'
        for id in current_symbols:
            if not id in trader.active:  # No order currently exists for this symbol.
                index = self.index_dict[id]['intraday']
                symbol_data = self.month_data[id]
                macd, signal = symbol_data.macd, symbol_data.signal
                if 0 > macd[index] \
                    and self.crossover(macd, signal, index) \
                    and self.extrinsic_conditions(side, id, index, timestamp):

                    c = symbol_data.c
                    limit = c[index] + 0.02
                    stop = limit - 0.02
                    stoploss = self.get_pullback(id, index, side)
                    targets = self.calc_targets(trader, limit, stoploss, side)
                    target_ratio = self.get_target_ratio(trader)

                    if self.filter_orders(id, index, limit, stop, stoploss, targets[0], side):
                        self.finalize(trader, id, stop, limit, stoploss, targets, target_ratio,
                                      timestamp)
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

## Backtest Parameters

Here are brief one-liners describing the 9 strategies (long entry) tested between January 2018 and December 2022:
- **MACD Crossover**: Enter when the MACD crosses above the signal.
- **Ichimoku Cloud**: Enter when the tenkan-sen crosses above the kijun-sen when the price is above the cloud.
- **MACD-Cloud**: Enter when the MACD crosses above the signal when the cloud is green.
- **EMA Crossover**: Enter when the 9-EMA crosses above the 20-EMA.
- **Bollinger Bands**: Enter when a reversal candle is found when the price drops below the lower Bollinger Band.
- **RSI**: Enter when the RSI crosses above 30.
- **Cloud-RSI**: Enter when the RSI cross above 70 and the cloud is green.
- **EMA Fan**: Enter when the 9-EMA > 20-EMA > 50-EMA.

Each strategy includes a long and short version. More information can be found in the Strategies page. A variation of the strategies is tested during each trial. In a single variation, the strategies have various properties in common. The table below outlines each variation:

| Variation | Trending | Above/Below 200-EMA | 200-EMA not Flat | Before 3:30pm | SR | Trailing Scheme |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Default 1| <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[ ] </li> | Two-Target |
| Default 2| <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[ ] </li> | Level-Trailing |
|Flat 200 EMA 1* | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[ ] </li> | <ul><li>[x] </li> | <ul><li>[ ] </li> | Two-Target |
|Flat 200 EMA 2* | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[ ] </li> | <ul><li>[x] </li> | <ul><li>[ ] </li> | Level-Trailing |
| SR Criteria 1 | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[x] </li> | Two-Target |
| SR Criteria 2 | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[x] </li> | <ul><li>[x] </li> | Level-Trailing |

\* Enters trade **only** when 200 EMA is flat. To demonstrate that this is a bad idea. Not possible to easily enable in code. 

where which header refers to a requirement:
- **Trending**: The price must not be in a range.
- **Above/Below 200-EMA**: The price must be above/below the 200-EMA for long/short entry orders.
- **200-EMA not Flat**: The 200-EMA must have a sufficient positive/negative slope for long/short entry orders.
- **Before 3:30pm**: No orders are placed past 3:30pm EST.
- **SR**: An abbreviation of support/resistance. There must be no support/resistance line from the daily chart between the limit and the target prices.
- **Trailing Scheme**: This determines the method in which the stoploss is trailed, and the price and weighing of additional targets are defined. Currently, two schemes are implemented:
    - 'Two-Target': Adds another target yielding double the profit of the original one if achieved. 25% and 75% of the shares are liquidated when the first and second targets are hit, respectively. Once the first target is achieved, the stoploss is moved to the entry price.
    - 'Level-Trailing': In this scheme, only one target, which is 10 times the risk unit away from the limit, is used. Every time the price (candle high) reaches two risk units above the current stoploss, the stoploss is moved up by one risk unit. 

When a result is presented with no variation specified, it is safe to assume that the default variation is used. With each strategy being tested with 5 min, 3 min, 2 min, and 1 min intraday candles, a total of 24 trials are conducted.

## Results

Here are the _account history_ plots where each account starts with $100000 and is no longer allowed to trade if its balance drops below $25000. The objective is to find a strategy that has a high R/trade value and has a minimal max drawdown percentage. 

### Account History Plots

#### Two-Target vs Level-Trailing

The following two plots show **default strategy 1** and **default strategy 2** for the 3 min timeframe to illustrate the effect that the two trailing schemes have on the profitability.

  <img src="https://github.com/d-stprix/alpaca-data-prep/blob/5b668b3d9f9d9e0d7902940a8c3d1125b0bcf273/img/two_target_all_strategies_3.jpg" width="800">
  <img src="https://github.com/d-stprix/alpaca-data-prep/blob/5b668b3d9f9d9e0d7902940a8c3d1125b0bcf273/img/level_trailing_all_strategies_3min.jpg" width="800" /> 

My apologies for the messy plots; when designing them, I completely underestimated their profitabilities assumed that a normal log-axis would suffice. _This is also why you see 6878M instead of 6.9B._ From a visual inspection of these plots, it appears that the level_trailing method is superior to the two_target method for most daytrading strategies. This makes sense as there is virtually no limit to the amount that can be made if the price continues in the direction of the trade compared to there being a hard cap at 2R.

#### Considering Support/Resistance Lines

The following two plots show **default strategy 2** and **SR Criteria 2** for the 2 min timeframe to get a glimpse of how using daily SR lines can improve outcomes.

get plot for default strategy 2

<img src="https://github.com/d-stprix/alpaca-data-prep/blob/0ed73919d93d7543d47cf95a827c6a7143499767/img/sr_level_trailing_all_strategies_2min.jpg" width="800" /> 

While more strategies were tested, this page is already getting long so I have left them out. All of the results are summarized below.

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
            <td rowspan=8>MACD-Short</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
            <td>5009</td>
            <td>44</td>
            <td>87</td>
            <td>0.02</td>
            <td>24k</td>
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
            <td>16583</td>
            <td>47</td>
            <td>65</td>
            <td>0.03</td>
            <td>3.0M</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>14703</td>
            <td>34</td>
            <td>63</td>
            <td>0.04</td>
            <td>5.6M</td>
        </tr>
        <tr>
            <td rowspan=2>3 min</td>
            <td>Two-Target</td>
            <td>14318</td>
            <td>48</td>
            <td>67</td>
            <td>0.05</td>
            <td>20.2M</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>12479</td>
            <td>36</td>
            <td>48</td>
            <td>0.07</td>
            <td>47.2M</td>
        </tr>
        <tr>
            <td rowspan=2>5 min</td>
            <td>Two-Target</td>
            <td>11538</td>
            <td>48</td>
            <td>70</td>
            <td>0.03</td>
            <td>556k</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>10094</td>
            <td>37</td>
            <td>62</td>
            <td>0.04</td>
            <td>996k</td>
        </tr>
        <tr>
            <td rowspan=8>Ichimoku-Long</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
            <td>7759</td>
            <td>46</td>
            <td>56</td>
            <td>0.05</td>
            <td>872k</td>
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
            <td>8540</td>
            <td>46</td>
            <td>67</td>
            <td>0.03</td>
            <td>438k</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>7719</td>
            <td>34</td>
            <td>46</td>
            <td>0.06</td>
            <td>3.2M</td>
        </tr>
        <tr>
            <td rowspan=2>3 min</td>
            <td>Two-Target</td>
            <td>8237</td>
            <td>47</td>
            <td>53</td>
            <td>0.02</td>
            <td>264k</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>7421</td>
            <td>34</td>
            <td>58</td>
            <td>0.04</td>
            <td>462k</td>
        </tr>
        <tr>
            <td rowspan=2>5 min</td>
            <td>Two-Target</td>
            <td>7171</td>
            <td>49</td>
            <td>59</td>
            <td>0.02</td>
            <td>215k</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>6483</td>
            <td>36</td>
            <td>56</td>
            <td>0.02</td>
            <td>169k</td>
        </tr>
        <tr>
            <td rowspan=8>Ichimoku-Short</td>
            <td rowspan=2>1 min</td>
            <td>Two-Target</td>
            <td>7876</td>
            <td>46</td>
            <td>60</td>
            <td>0.03</td>
            <td>362k</td>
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
            <td>8723</td>
            <td>47</td>
            <td>60</td>
            <td>0.03</td>
            <td>470k</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>8024</td>
            <td>35</td>
            <td>56</td>
            <td>0.07</td>
            <td>5.2M</td>
        </tr>
        <tr>
            <td rowspan=2>3 min</td>
            <td>Two-Target</td>
            <td>8365</td>
            <td>48</td>
            <td>45</td>
            <td>0.05</td>
            <td>2.8M</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>7591</td>
            <td>35</td>
            <td>54</td>
            <td>0.05</td>
            <td>1.8M</td>
        </tr>
        <tr>
            <td rowspan=2>5 min</td>
            <td>Two-Target</td>
            <td>7441</td>
            <td>49</td>
            <td>59</td>
            <td>0.07</td>
            <td>4.9M</td>
        </tr>
        <tr>
            <td>Level-Trailing</td>
            <td>6733</td>
            <td>38</td>
            <td>59</td>
            <td>0.07</td>
            <td>2.1M</td>
        </tr>
    </tbody>
</table>

