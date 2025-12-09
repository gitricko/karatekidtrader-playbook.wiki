# Objective
The primary goal of this guide is to explain how to set up **semi-automated trade entries and dynamic exits** within the ThinkOrSwim (ToS) platform. This strategy combines a **buy-stop-limit order** entry pattern (inspired by Jack Corelli's concepts) with dynamic exit conditions, including:

* **Initial Stop-Loss and Profit Target:** Set for immediate protection and partial profit-taking.

* **Dynamic Exit Conditions:** Based on technical criteria, such as a cross below a daily Exponential Moving Average (EMA) (e.g., 10, 21, or 50-day) or a breach of a recent low.

# Case-Study

In this case study, we will use the ticker **TK** as an example, hypothesizing that it is **consolidating ("basing")** and is positioned for a potential upswing tomorrow based on the following pre-trade analysis:
* **Low Volatility**: The current day's **ADR (Average Daily Range)** is less than $2/3$ of its 20-day average ADR, suggesting tight consolidation.
* **Low Activity**: The stock has low relative volume today.
* **Underlying Strength**: It has previously shown relative strength (indicated by blue dots on the [RS-Line in the lower study](http://tos.mx/!ZtxApVVe)).

**The desired initial entry and exit parameters are:**
* **Entry**: A **Buy Stop Limit** order to execute on a breakout at **.41** on the next trading day.
* **Initial Stop-Loss**: Set at the low of the current day, **.25**.
* **Partial Profit Target**: A limit sell order at **.73** to take a partial profit potentially on the same day.


## Step 1: Create Buy Limit Order with initial stop-lost and take profit target
<img width="1499" height="1186" alt="Screenshot 2025-12-09 at 14 36 57" src="https://github.com/user-attachments/assets/69957774-20b6-4205-8b85-a14e118871f0" />

- Right click on the chart on the closest to the price and click on `Buy custom` > `with OCO Braket`

### Filling the orders accordingly:
<img width="1215" height="203" alt="Screenshot 2025-12-09 at 14 43 24" src="https://github.com/user-attachments/assets/0972a96a-77c0-40d7-b52b-b0b49fb441a4" />

1. Change the first order from to `STOPLIMIT` and ensure the `TIF` column for this line is `DAY`
2. Enter the max price you are willing to buy for `TK`, in this case, $9.42 which is 1 cent above my target
3. Enter the trigger (aka `STP`) price where ToS start to look for the price to buy, in this case $9.39. This means your fill would some where between $9.39 to $9.42
4. Next enter your take partial profit which is a limit sell order. In this case, it will be $9.73 for me to free roll by selling 1/3
5. Finally, your stop-lost price `STP` where you would like to sell the full position if the trade does not goes your way after entering. In this case it is $9.25
6. Lastly, ensure you put the amount on the left accordingly which is multiple of 3. 30 shares for entry, 10 share for take partial profit for free-roll and 30 shares for stop lost. Also, it is best to have TIF for the take profit and stop-lost to be `TIF` to be`GTC`. Just in case, you did not do Step 2 later when market closes.
7. Click on `Confirm and Send`

## Step 2: Create sell orders for automatic sell management

By the end of next trading days. Only 4 scenario can happen:
1. Your trade did not get executed because `TK` did not hit the high of $9.39. The buy stop limit order and the associated take profit and stop lost order will expire at the end of the day.
2. Your trade enters and but quickly reverse to your stop-limit. In this case, you get a buy order and get protect by the stop-lost at $9.25 (may have some slippage in price)
3. Your trade enters and the price hovers between your take profit and stop-lost. In this case, you are still protect by take profit and stop-lost order as long as it's `TIF` is set to `GTC`
4. Your trade enters and hit the take partial profit limit order (which is good) and your stop-limit will also expired/cancel which left you unprotected without a stop-lost even though your trade is in a free-rolled.

Regardless of scenario 2 to 4, i will still cancel the take profit (if it is still there) and stop-lost with 2 or 3 conditional sell orders with the same ThinkScript code but with different parameters.

### Cancel the remainder OCO order and replace it with this SELL order
- Create Sell order via right-click on the chart, and click on `Edit` button

<img width="727" height="425" alt="Screenshot 2025-12-09 at 15 26 16" src="https://github.com/user-attachments/assets/6cd24f93-c8e9-4966-8052-1528ac14ec9b" />

- Click on the `cog` icon to bring up the `Order Rules` Dialog
<img width="1016" height="602" alt="Screenshot 2025-12-09 at 15 31 51" src="https://github.com/user-attachments/assets/f454408b-c5a1-404d-8cc6-e209afd91abf" />

Fill in the form accordingly. In this case:
- I will enter `-10` for one 3rd position
- `MARKET` order since i am using ThinkScript order to activate when to trigger the sell (true/false return by code)
- Time in force (TIF) to be `GTC` of course
- Choose `Method` as `STUDY` where i can enter my code and you can choose Trigger as `true` which will be available after the study been selected
- Click on the `Edit...` button to bring up the `Study Order Condition` dialog
<img width="1187" height="791" alt="Screenshot 2025-12-09 at 15 44 51" src="https://github.com/user-attachments/assets/fb6df471-6bf9-4cf8-8610-1dd80f35f232" />

- In `Conditional Setup`, choose `1m` instead of default `D` so that the script will be evaluated every minute! and uncheck `Include Extended-Hours Trading session. This is because it will be a market sell order and pre/post market does not accept market orders
- Copy the script/study from below
- Click `OK`, Click `Save` and finally click `Confirm an Send` to submit the order

## How to configure the conditional order via Study/ThinkScript 

I would create 2-3 of the same order depending on the scenario. Use duplicate order from previous order so that you dont have to repeat the step after the first order has been create.

For scenario 3 where take profit target has not met and i would want to ride 10 and 21 ema for take profit target the remain 2 position. I would create 3 sell orders of 10 shares each.

Order 1a: Take profit on predetermine price
```
input hardstop_price = 9.25; 
input emaLengthDaily = 10;
input takeprofit_price = 9.73; # Using 99999 to ignore take profit
input isDaysLookbackActive = No;
input prev_days = 1;
input min_b4_close = 10; 
```

** OR **

Order 1b: Take profit on prev-day low to capture explousive growth in price
```
input hardstop_price = 9.25; 
input emaLengthDaily = 10;
input takeprofit_price = 99999;   # Using 99999 to ignore take profit
input isDaysLookbackActive = Yes; # Enable look back
input prev_days = 1;              # Use previous low to take profit at the end of the day
input min_b4_close = 10; 
```

Order 2: Sell when price cross daily EMA(10)
```
input hardstop_price = 9.25; 
input emaLengthDaily = 10;        # 10 Daily EMA
input takeprofit_price = 99999;   # Using 99999 to ignore take profit
input isDaysLookbackActive = No; 
input prev_days = 1;              
input min_b4_close = 10; 
```

Order 3: Sell when price cross daily EMA(21)
```
input hardstop_price = 9.25; 
input emaLengthDaily = 21;        # 10 Daily EMA
input takeprofit_price = 99999;   # Using 99999 to ignore take profit
input isDaysLookbackActive = No; 
input prev_days = 1;              
input min_b4_close = 10; 
```

## Source Code for ThinkScript Study:
```
# Use 1-min period, no premarket!

input hardstop_price = XX.XX; # Set a number
input emaLengthDaily = 10;
input takeprofit_price = 999999;
input isDaysLookbackActive = No;
input prev_days = 1;
input min_b4_close = 10; 

# hardstop_price      : your stop-loss trigger anytime
# emaLengthDaily      : Your ema length eg: 10 or 21; or set to 999 if you dont need an EMA cross take profit.
# takeprofit_price    : 999999 mean no fixed profit target, just SL and EMA close
# isDaysLookbackActive: Yes, then prev_day will be effective
# prev_days           : Lookback period for lowest low (only active near close).
# min_b4_close        : minutes to exec trade before market close

input closeTime = 1600; # 4:00 PM ET market close

# 1. Condition if close above profit price, take profit immediately
def take_profit = close > takeprofit_price;

# 2. Condition if reach stop lost, sell immediately
def stop_loss = close < hardstop_price;

# --- Shared Logic for Time-Constrained Exits (Conditions 3 & 4) ---
# Condition is true only if min_b4_close (10 * 60 seconds) or less remain until close
def min_b4_close_inseconds = min_b4_close * 60;
def secondsToClose = SecondsTillTime(closeTime);
def isNearClose = if secondsToClose > 0 and secondsToClose <= min_b4_close_inseconds then 1 else 0;

# 3. Daily EMA Cross Down Logic (Time-Constrained)
def EMADaily = ExpAverage(close(period = AggregationPeriod.DAY), emaLengthDaily);
def dailyCrossDown = close crosses below EMADaily;
def emaCloseSell = if isNearClose and dailyCrossDown then 1 else 0;

# 4. Lowest Low of Past N Days Breach (Time-Constrained)
# Calculate the lowest low over the past 'prev_days'. 
# [1] starts the lookback from the previous day's bar.
# If disabled, set to NEGATIVE_INFINITY so 'close < lowestLowN' is always FALSE.
def lowestLowN = if isDaysLookbackActive then Lowest(low(period = AggregationPeriod.DAY)[1], prev_days) else Double.NEGATIVE_INFINITY;

# Trigger if current price drops below the calculated lowest low. 
# The 'isDaysLookbackActive' check is no longer strictly needed here, 
# but we keep it for redundancy and clarity in showing when the trigger is possible.
def brokenPrevLowN = close < lowestLowN;

# This sell condition is only active in the last 5 minutes of the trading day
# Remove 'isNearClose and' if you need to be executed anytime
def prevLowCloseSell = if isNearClose and brokenPrevLowN then 1 else 0;

# Combine all triggers: Sell if ANY of these are true
plot trigger = take_profit or stop_loss or emaCloseSell or prevLowCloseSell;

```


  

