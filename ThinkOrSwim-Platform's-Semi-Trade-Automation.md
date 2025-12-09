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


