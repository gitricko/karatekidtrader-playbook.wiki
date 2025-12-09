# Objective
The primary goal of this guide is to explain how to set up **semi-automated trade entries and dynamic exits** within the ThinkOrSwim (ToS) platform. This strategy combines a **buy-stop-limit order** entry pattern (inspired by [Jack Corelli's concepts](https://www.youtube.com/watch?v=bxSHCJW06RA&t=4s)) with dynamic exit conditions, including:

* **Initial Stop-Loss and Profit Target:** Set for immediate protection and partial profit-taking.

* **Dynamic Exit Conditions:** Based on technical criteria, such as a cross below a daily Exponential Moving Average (EMA) (e.g., 10, 21, or 50-day) or a breach of a recent low.

# Case-Study

In this case study, we will use the ticker **TK** as an example, hypothesizing that it is **consolidating ("basing")** and is positioned for a potential upswing tomorrow based on the following pre-trade analysis:
* **Low Volatility**: The current day's **ADR (Average Daily Range)** is less than $2/3$ of its 20-day average ADR, suggesting tight consolidation.
* **Low Activity**: The stock has low relative volume today.
* **Underlying Strength**: It has previously shown relative strength (indicated by blue dots on the [RS-Line in the lower study](http://tos.mx/!ZtxApVVe)).

**The desired initial entry and exit parameters are:**
* **Entry**: A **Buy Stop Limit** order to execute on a breakout at **$9.41** on the next trading day.
* **Initial Stop-Loss**: Set at the low of the current day, **$9.25**.
* **Partial Profit Target**: A limit sell order at **$9.73** to take a partial profit potentially on the same day.


## Step 1: Setting up the Initial OCO Bracket Order
<img width="1499" height="1186" alt="Screenshot 2025-12-09 at 14 36 57" src="https://github.com/user-attachments/assets/69957774-20b6-4205-8b85-a14e118871f0" />

<img width="1215" height="203" alt="Screenshot 2025-12-09 at 14 43 24" src="https://github.com/user-attachments/assets/0972a96a-77c0-40d7-b52b-b0b49fb441a4" />

1. Right-click on the chart near the desired price level and select **Buy Custom > with OCO Bracket. > 2. Order Configuration (First Row - Entry):**
  * Change the first order type to **STOP LIMIT**.
  * Set the **TIF (Time-in-Force)** to **DAY**.
  * Enter the **Limit Price** (max price willing to pay), e.g., **.42** (1 cent above the target).
  * Enter the **Trigger (Stop) Price** where ToS starts looking for a fill, e.g., **$9.39**. (The actual fill will be between $9.39 and $9.42).

2. **Order Configuration (Second Row - Take Partial Profit):**
 * Enter your take partial profit price, e.g., **$9.73**. This limit sell order is used to sell a portion (e.g., $1/3$ of the position) to "**free-roll**" the trade (move the stop-loss on the remainder to break-even or higher).

3. **Order Configuration (Third Row - Hard Stop-Loss):**
* Enter the stop-loss **Trigger** **(Stop)** price, e.g., **$9.25.**

4. **Shares and TIF:**
* Ensure the entry share amount is a multiple of your planned partial exit (e.g., **30 shares** for entry, **10 shares **for partial profit).
* Set the **TIF** for both the **Take Profit** and **Stop-Loss** orders to **GTC** (Good-'Til-Cancel). This is a crucial safety measure in case you forget to proceed to `Step 2 - Creating Dynamic Exit orders`.

5. Click **Confirm and Send**.


## Step 2: Create Sell Orders for Automatic Sell Management

By the end of the next trading day, one of four scenarios will occur with your initial **OCO (One-Cancels-the-Other)** order:

1. **Entry Failed (Order Expires)**: Your trade was **not executed** because the price of **TK** did not reach the trigger price ($9.39). In this event, the Buy Stop Limit order and its associated Take Profit and Stop-Loss orders will automatically expire at the end of the day.

2. **Entry and Immediate Stop-Out**: Your trade **enters**, but the price quickly reverses to your hard stop-loss. In this case, your buy order is filled, and the position is protected by the initial Stop-Loss order at $9.25 (note that slippage may occur, resulting in a slightly lower exit price).

3. **Entry and Consolidation**: Your trade **enters**, and the price hovers between your Take Profit and Stop-Loss levels. The position remains protected by both the Take Profit and Stop-Loss orders, provided their **TIF (Time-in-Force)** is set to **GTC (Good-'Til-Cancel)**.

4. **Entry and Partial Profit Taken (CRITICAL)**: Your trade **enters** and hits the Take Partial Profit Limit order (which is a successful outcome). Additionally, because the Take Profit and Stop-Loss were part of the initial OCO bracket, the remaining Stop-Loss order will also **automatically expire/cancel**. This leaves the remaining position **unprotected** without a hard stop, even if the trade is now "free-rolled" (risk-free).

***
**Action Required**: Regardless of scenarios 2, 3, or 4, you must immediately **cancel the initial Take Profit (if it is still active) and Stop-Loss orders** and replace them with **2 or 3 conditional SELL orders** using the ThinkScript code with different parameters to manage the dynamic exit.
***


### Replacing the Initial OCO Exit Orders

**Before or after the entry is filled, you must cancel the remainder OCO exit orders (if they are still active) and replace them with the new conditional SELL orders.**

1. Create a **SELL** order by right-clicking on the chart and clicking **Edit**.

<img width="727" height="425" alt="Screenshot 2025-12-09 at 15 26 16" src="https://github.com/user-attachments/assets/6cd24f93-c8e9-4966-8052-1528ac14ec9b" />

2. Click the **cog icon** to open the **Order Rules Dialog. > Configure the Conditional Sell Order**:
* Enter the share quantity as a negative number for a sell order (e.g., -10 for $1/3$ of the position).
* Set the Order type to **MARKET**. (Note: We use a market order here because the ThinkScript code determines the trigger time).
* Set the **Time in Force (TIF)** to **GTC**.
* Select the **Method as STUDY** and then select **Trigger** as **true** (this option becomes available once the study is selected).

<img width="1016" height="602" alt="Screenshot 2025-12-09 at 15 31 51" src="https://github.com/user-attachments/assets/f454408b-c5a1-404d-8cc6-e209afd91abf" />

3. Click the **Edit...** button to open the **Study Order Condition dialog**:

* Choose a **1-minute (1m)** aggregation period instead of the default **D** to ensure the script evaluates every minute.
* Uncheck **Include Extended-Hours Trading session** since pre/post-market sessions typically do not accept market orders.
* Copy the ThinkScript code provided in the next section.

<img width="1187" height="791" alt="Screenshot 2025-12-09 at 15 44 51" src="https://github.com/user-attachments/assets/fb6df471-6bf9-4cf8-8610-1dd80f35f232" />

4. Click **OK**, **Save**, and finally **Confirm and Send** to submit the conditional order.

## How to Configure the Conditional Order via Study/ThinkScript

After canceling the initial OCO exit orders, you need to set up 2 to 3 conditional SELL orders using the ThinkScript study to manage the remainder of your position dynamically.

A highly effective practice is to create the first conditional order, then use the duplicate function to quickly generate the others, making adjustments only to the necessary input parameters.

For the trade example in Scenario 3 (where the initial partial profit target of $9.73 **was not met**), you would create three separate 10-share sell orders to manage the remaining 30 shares, each representing a different exit strategy:
* **Order 1**: Takes profit on a **predetermined price** or a **breach of the previous day's low** near the market close.
* **Order 2**: Exits the trade upon a daily price cross below the **10-day EMA**.
* **Order 3**: Exits the trade upon a daily price cross below the **21-day EMA**.

**Order 1a**: Take profit on predetermine price
```
input hardstop_price = 9.25; 
input emaLengthDaily = 10;
input takeprofit_price = 9.73; # Using 99999 to ignore take profit
input isDaysLookbackActive = No;
input prev_days = 1;
input min_b4_close = 10; 
```

** OR **

**Order 1b**: Take profit on prev-day low to capture explosive growth in price
```
input hardstop_price = 9.25; 
input emaLengthDaily = 10;
input takeprofit_price = 99999;   # Using 99999 to ignore take profit
input isDaysLookbackActive = Yes; # Enable look back
input prev_days = 1;              # Use previous low to take profit at the end of the day
input min_b4_close = 10; 
```

**Order 2**: Sell when price cross daily EMA(10)
```
input hardstop_price = 9.25; 
input emaLengthDaily = 10;        # 10 Daily EMA
input takeprofit_price = 99999;   # Using 99999 to ignore take profit
input isDaysLookbackActive = No; 
input prev_days = 1;              
input min_b4_close = 10; 
```

**Order 3**: Sell when price cross daily EMA(21)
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


  

