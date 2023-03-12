## Overview

Each daytrading strategy consists of instructions on when to place an order to enter a position. Later, further customizations can be made such as adding unique trailing schemes and ratios of shares to liquidate at each target price. Most strategies are variations of ideas presented by tradingrush.net and Ross Cameron from Warrior Trading. In this wiki, an overview of each strategy is presented alongside a plot of a sample trade; followed by its simulated performance. First, variables that are applied to all strategies are presented. When the description for long and short trades are different, a / is used; where the versions for long and short trades go before/after the slash. One risk unit, R, is defined as the distance between the limit and stoploss prices. Losing 1R means losing 1% of the account.  

### Order parameters
- Always use a stop-limit order for entering positions.
- Stop: Set at the close price.
- Limit: Set 2 cents above/below the stop price.
- Target: Based on the trailing scheme set in backtester.py
    - Two-target: The targets are placed 1R and 2R above/below the limit price. When the first target is attained, 25% of the shares are liquidated and the stoploss is moved to the limit. The remaining shares are liquidated at the second target.
    - Level-trailing: One target is placed at 10R (virtually unattainable). When the high/low reaches 2R above/below the current stoploss, the stoploss is moved up by 1R. 
- Stoploss: Generally set at the pullback, which is defined as the minimum/maximum of the low/high of the previous five bars. 

### Constraints
- Ignore entry signals at or after 3:30pm.
- The current close price must be above or below the 200 EMA for long and short trades, respectively. 
- Avoid entering when the 200 EMA is flat (with an exception being the Bollinger-RSI strategy). The 200 EMA is defined as being flat when the difference between the value 10 periods in the past and the current value is less than half of the current ATR.
- Avoid entering when the price is in a range. The security is considered to be in a range if the 200 EMA is below/above the close price 5, 10, 15, 20, 30, 40 or 50 periods ago (it is allowed to drop below in between these bars).
- Only place an order when there is sufficient buying power to risk 1% for each trade.
- Ignore trades that require the distance from the limit and the stoploss to be greater than 2 &times; ATR.

## MACD Crossover
