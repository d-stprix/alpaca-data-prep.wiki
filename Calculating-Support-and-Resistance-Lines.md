## Motivation

Support and resistance lines (SRs) are at levels where a stock has previously failed to break through. Since many skilled traders take these levels into consideration, the price action will oftentimes reflect this. Unlike other technical indicators, there is no exact value nor a formula for locating these points.  Normally, a human can glance at the daily graph and draw ~4-6 lines. This is much more difficult for a computer to do. Nonetheless, I have developed an automated method to draw these lines with reasonable accuracy. The implementation can be found in the calc_sr() method in the IndicatorCalculator class of dailyprocessor.py.

## Algorithm

Note: Calculating SRs is quite slow due to having to recalculate a new set of SRs for every daily candle; with each calculation looking back 90 trading days. A faster, but less accurate, solution can likely be developed by using a heuristic.

In the below code, self.c and self.o refer to the close and open prices.

1) Determine the high and low of each candle body using vectorization:

```
body_high = np.maximum(self.c, self.o)
body_low = np.minimum(self.c, self.o)
```

2) Begin iterating through every candle starting at the 90th (can be any time period between 3-6 months) one.

3) Use SciPy's Savitzky–Golay filter to produce smoothed functions of the body highs and lows. 15 and 7 are the window_length and polyorder values that were found experimentally.
```
fitted_high = savgol_filter(body_high[start:end], 15, 7) 
fitted_low = savgol_filter(body_low[start:end], 15, 7)
```
4) Use SciPy's peak-finder on the fitted lines to find peaks and troughs. The prominence value was found experimentally.
```
peaks_index, _ = find_peaks(fitted_high, prominence=((max_high - min_low) * 0.07))
troughs_index, _ = find_peaks(-fitted_low, prominence=((max_high - min_low) * 0.07))
```
5) For each peak/trough index, check the next and previous daily bars to see if any are particularly strong (long shaved top/bottom candles). If so base the SR value on that candle. Otherwise choose the one with the most extreme high/low values.

6) The SR is chosen as the body_high for peaks and body_low for troughs (not the fitted values).

7) Remove SRs that are too close to each other (minimum distance defined as 10% of range of values during that 90-day period) favoring older values.

Below is a plot showing the Savitzky-Golay curves, the peak/trough positions and the SR lines. All SR lines start at a peak/trough but take the value of the open/close price of the strongest nearby candle. One trough is missing an SR line since that line was too close to another line that started earlier. The price seems to have a respect for the SR lines - is this just my imagination?

![SRexample.JPG](https://github.com/d-stprix/alpaca-data-prep/blob/main/img/SRexample.JPG)
