## Overview

Each daytrading strategy consists of instructions on when to place an order to enter a position. Further customizations can be made such as adding unique trailing schemes and ratios of shares to liquidate at each target price. Most strategies are modifications of ideas presented by tradingrush.net. In this wiki, an overview of each strategy is presented alongside a plot of a sample trade; followed by its simulated performance. First, variables that are applied to all strategies are presented. When the description for long and short trades are different, a / is used; where the versions for long and short trades go before/after the slash. One risk unit, R, is defined as the distance between the limit and stoploss prices. Losing 1R means losing 1% of the account.  

### Order parameters
- Always use a stop-limit order for entering positions.
- Stop: Set at the close price.
- Limit: Set 2 cents above/below the stop price.
- Target: Based on the trailing scheme set in backtester.py
    - Two-target: The targets are placed 1R and 2R above/below the limit price. When the first target is attained, 25% of the shares are liquidated and the stoploss is moved to the limit. The remaining shares are liquidated at the second target.
    - Level-trailing: One target is placed at 10R (virtually unattainable). When the high/low reaches 2R above/below the current stoploss, the stoploss is moved up by 1R. 
- Stoploss: Generally set at the pullback, which is defined as the minimum/maximum of the low/high of the previous five bars. 

### Constraints
- Only trade if the stock is worth more than $12 and at least $5 million worth of shares were traded in the previous trading day.
- Only place an order when there is sufficient buying power to risk 1% for each trade.
- Ignore trades that require the distance from the limit and the stoploss to be greater than 2 &times; ATR.

### Optional Constraints
- Ignore entry signals at or after 3:30pm.
- The current close price must be above or below the 200 EMA for long and short trades, respectively. 
- Avoid entering when the 200 EMA is flat (with an exception being the Bollinger-RSI strategy). The 200 EMA is defined as being flat when the difference between the value 10 periods in the past and the current value is less than half of the current ATR.
- Avoid entering when the price is in a range. The security is considered to be in a range if the 200 EMA is below/above the close price 5, 10, 15, 20, 30, 40 or 50 periods ago (it is allowed to drop below in between these bars).
- Cancel orders that do not execute within 10 minutes.

Each variation applies a unique combination of each optional constraint. Refer to the Backtesting page to see which one does what.

## MACD Crossover

**Indicators**
- MACD: The 26-EMA subtracted from the 12-EMA.
- Signal line: 9-EMA of the MACD.

**Entry Signal**
-  Long: The MACD crosses above the signal line. Both values are below zero.
-  Short: The signal line crosses above the MACD. Both values are above zero.

Source: tradingrush.net

## Ichimoku Cloud

**Indicators**
-  Tenkan-sen (Conversion line): The average of the 9-period high and low.
-  Kijun-sen (Base line): The average of the 26-period high and low.
-  Cloud: The area between Senkou (Leading) Span A and Senkou (Leading) Span B. Green when Senkou Span A > Senkou Span B, red otherwise.
  - Senkou Span A: The average of the Tenkan-sen and the Kijun-sen.
  - Senkou Span B: The average of the 52-period high and low.
-  The Chikou (Lagging) Span is not used.

**Entry Signal** 
-  Long: The Tenkan-sen crosses above the Kijun-sen and the candle body is above the cloud.
-  Short: The Kijun-sen crosses above the Tenkan-sen and the candle body is below the cloud.

Source: tradingrush.net

## MACD-Cloud

**Entry Signal**
-  Long: The MACD crosses above the signal line when the Kijun-sen and the candle body are above the cloud. The cloud is green.
-  Short: The signal line crosses above the MACD when the Kijun-sen and the candle body are below the cloud. The cloud is red.

Source: tradingrush.net

## EMA Crossover

**Indicators**
-  n-period EMA (exponential moving average): Calculated based on the previous EMA and the current close price multiplied by a weighing factor based on n.

**Entry Signal**
-  Long: The 9-EMA crosses above the 20-EMA.
-  Short: The 20-EMA crosses above the 9-EMA.

Source: tradingrush.et

## Bollinger Bands

**Indicators**
-  Bollinger Bands: 2 lines that are two standard deviations above and below the close price. The standard deviation is based on the past 20 close prices.

**Entry Signal**
-  Long: The bar is a hammer candle or is the last candle of a bullish reversal pattern (bullish engulfing, morning star reversal, tweezer bottom). The candle low is below the lower Bollinger Band.
-  Short: The bar is a shooting star candle or is the last candle of a bearish reversal pattern (bearish engulfing, evening star reversal, tweezer top). The candle high is above the upper Bollinger Band.

Source: tradingrush.net

## RSI

**Indicators**
-  RSI (relative strength index): A momentum indicator that is based on the price's strength over the past 14 periods.

**Entry Signal**
-  Long: The RSI crosses above 30 (i.e. moving out of the oversold range).
-  Short: The RSI crosses below 70 (i.e. moving out of the overbought range).

Source: tradingrush.net

## Cloud RSI

**Entry Signal**
-  Long: The RSI crosses above 70. The candle low > cloud > 200 EMA. The cloud is green.
-  Short: The RSI crosses below 30. The candle high < cloud < 200 EMA. The cloud is red.

Source: tradingrush.net

## Bollinger RSI

**Entry Signal**
- Long: After the RSI crosses above 30, the first candle to close above the centerline of the upper and lower Bollinger Bands.
-  Short: After the RSI crosses below 70, the first candle to close below the centerline of the upper and lower Bollinger Bands.

Source: tradingrush.net

## EMA Fan

**Entry Signal**
-  Long: The first candle where the corresponding 9 EMA > 20 EMA > 50 EMA.
-  Short: The first candle where the corresponding 9 EMA < 20 EMA < 50 EMA.

Source: Unknown


