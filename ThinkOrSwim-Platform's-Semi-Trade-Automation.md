# Objective
How to create order entries and sell order exist for take partials profit and stop lost that is based on dynamic conditions. This is base on Jack Corellis concept of buy stop limit order pattern as well as exit based on end of the previous day bar and profit exit on EMA eg: 10, 21 or 50 day

## Scenario

In this example, say i would like how `TK` is basing and might potential make an upswing tomorrow based on:
- the current day ADR vs its average ADR(20) is less than 2/3
- It has low relative volume today
- It has previous shown relative strength (blue dots on RS-Line in the lower study)

I would like to create a buy-limit order of the current parameters:
- Buy on the break at $9.41 on the next day 
- With stop-lost at low of current day at $9.25
- Take partial profit on at $9.73 in case it hit my target on the same day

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
3. Your trade enters and hit the take partial profit limit order (which is good) and your stop-limit will also expired/cancel which left you unprotected without a stop-lost even though your trade is in a free-rolled.
4. Your trade enters and the price hovers between your take profit and stop-lost. In this case, you are still protect by take profit and stop-lost order as long as it's `TIF` is set to `GTC`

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


  

