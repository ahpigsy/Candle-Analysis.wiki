# Candle Analysis Wiki
![image](https://github.com/user-attachments/assets/360c3757-2097-49f6-8db1-166aeb2289f5)


Welcome to the official wiki for **Candle Analysis**, a powerful and user-friendly trading strategy for Gunbot, developed by Ahpigsy, the creator of Expected Move and Expected Move Plus. This wiki provides everything you need to get started, understand the strategy, and optimize your trading experience.

Candle Analysis (CA) leverages visual candle pattern analysis to identify prime buying opportunities and execute profit-driven sell decisions—no complex math or indicators required. It’s like having an expert trader’s eye on the market, working for you 24/7.

### Navigation
- [Introduction](#introductions)
- [Getting Started](#getting-started)
- [How to Trade](#how-to-trade)
- [Understanding the Side Panel](#understanding-the-side-panel)
- [Best Practices and Notes](#best-practices-and-notes)
- [Volatility Breakout System](Candle-Analysis-for-Gunbot#volatility-breakout-system-new-in-v186)
- [Screenies](#screenies)

---

## Introduction

**Candle Analysis** is a streamlined trading strategy designed for Gunbot users who want to hit the ground running with minimal setup. CA really is the simplest of all strategies to setup. With just a few configuration options, CA gets you trading right from the start.

CA uses visual candle pattern analysis to identify prime buying opportunities and make smart, profit-driven sell decisions—no complex math or indicators required. It’s like having an expert trader’s eye on the market, working for you 24/7. In Limit Sell mode, CA strategically buys and sells to lock in incremental profits, preserving your capital while waiting for a larger payoff. In DCA High-Profit mode, CA utilizes your capital to DCA (dollar cost average), building your position over time. When the right conditions are detected, CA holds your quote asset, selling only at the most opportune moment to capture the highest profit. In theory, this approach can lead to substantial, even infinite, profits over time.

### Key Features
- **Minimal Setup**: Get started quickly with just a few configuration options.
- **Visual Candle Analysis**: Identifies buying opportunities using candle patterns.
- **Flexible Modes**: Supports Limit Sell mode for incremental profits and DCA High-Profit mode for DCA with maximum profit sells.
- **Profit-Driven Sells**: Sells only at the most opportune moment to maximize gains.
- **Side Panel Insights**: Provides real-time financial and trading information for better decision-making.

CA is available for purchase through the Gunbot Community Developer website at [https://www.gunbot.com/devcommunity/expectedmove/](https://www.gunbot.com/devcommunity/expectedmove/), where you can also grab Expected Move and Expected Move Plus. For a limited time, CA is available directly through the Expected Move Telegram community for an introductory price of $115 USD. Join the community at [https://t.me/+lyDYxBTV0atkMTc1](https://t.me/+lyDYxBTV0atkMTc1) and contact Ahpigsy to take advantage of this offer.

---

## Getting Started

### Prerequisites
- **Gunbot License**: Ensure you have an active Gunbot license.
- **Exchange API Keys**: Configure your exchange API keys in Gunbot (e.g., Binance, KuCoin).
- **Candle Analysis Strategy**: Purchase the strategy from the Gunbot Community Developer website or through the Expected Move Telegram community.

---

## How to Trade

Candle Analysis offers two primary trading modes: **Limit Sell Mode** and **DCA High-Profit Mode**. Here’s how to trade with each:

### General Trading Steps
1. **Add your pair**:
   - Add the trading pair you wish to trade with (e.g., USDT-BTC) in your Gunbot configuration or interface.

2. **Choose Candle Analysis as your Strategy**:
   - Select Candle Analysis as the trading strategy for your chosen pair, as shown in the image below.

   ![image](https://github.com/user-attachments/assets/2dc1f9e4-8740-4588-87b5-793d891374f9)

   ![image](https://github.com/user-attachments/assets/0dc0ccf4-5116-462a-9017-5e9013f1d2e0)

3. **Set Up Your Pair**:

   ![image](https://github.com/user-attachments/assets/648ba5c6-e90b-4149-a741-92626bf3dba7)

   - Configure your trading pair with the desired settings (e.g., trading limit, profit target).
   - Ensure buying and selling are enabled in your configuration.

4. **Enable Safe Mode (Optional)**:

   ![image](https://github.com/user-attachments/assets/3f4d1ba9-b95f-4566-acbf-e7e75584863a)

   - Enable safe mode in your configuration to avoid trading in sideways markets or during low volatility periods.

### Limit Sell Mode

![image](https://github.com/user-attachments/assets/c81bd013-89f0-40c1-8203-e1d6c2b5d473)

- **Enable Limit Sell Mode**: Configure your settings to enable limit sell orders.
- **Behavior**:
  - CA identifies buying opportunities using a unique algorithm that detects candle patterns.
  - CA uses dollar-cost averaging (DCA) to build your position by placing market buy orders at regular intervals, based on your configured trading limit, whenever buy conditions are met.
  - After a buy, CA places limit sell orders at profit levels, when Limit Sell Enabled (both at the fixed profit target and the expected move percentage). Candle Analysis will calculate the profit target for you, however you can override this by putting a larger profit value in, rather than the default 0.5%.

   ![image](https://github.com/user-attachments/assets/68ac400b-f3bd-4eee-8e97-67d062e115dd)
- **Behavior**:
  - If Limit Sell at Expected Move % is enabled only 1 limit sell order is placed and that is at the Expected Move % price.
  - Limit Sell Mode locks in incremental profits, preserving capital while waiting for a larger payoff.

### DCA High-Profit Mode

![image](https://github.com/user-attachments/assets/5b714cfe-7d85-4b2a-9d15-7929fa0eaf1c)

- **Disable Limit Sell Mode**: Configure your settings to disable limit sell orders.
- **Behavior**:
  - CA identifies buying opportunities using a unique algorithm that detects candle patterns.
  - CA uses dollar-cost averaging (DCA) to build your position by placing market buy orders at regular intervals, based on your configured trading limit, whenever buy conditions are met.
  - CA holds your quote asset, selling only at the most opportune moment to capture the highest profit (when the price exceeds the `Minimum Sell Level` and a market reversal is detected).

### Stop_on_next_full_sell

This section explains the **Stop_on_next_full_sell** configuration option, which allows you to control whether trading should pause after a full sell.

- **Enable Stop_on_next_full_sell**:
  - Configure your settings to enable this option if you want trading to stop after a full sell occurs.
- **Behavior**:
  - When enabled, CA will halt all trading activities for the pair after a full sell (selling your entire position) is executed.
  - This is useful if you want to pause trading to reassess your strategy or market conditions.
- **Resuming Trading**:
  - To resume trading, disable this setting in your configuration and restart Gunbot.

### Buy_on_Entry

This section explains the **Buy_on_Entry** configuration option, which allows you to execute an initial buy when the strategy starts.

- **Enable Buy_on_Entry**:
  - Configure your settings to enable this option if you want CA to execute an initial buy upon starting the strategy.
- **Behavior**:
  - When enabled, CA will automatically place a buy order as soon as the strategy starts, provided there are sufficient funds and market conditions allow.
  - This is useful for quickly entering a position without waiting for the strategy’s standard buy conditions to be met.


### Sell at Minimum Sell Level

This section explains the Sell at Minimum Sell Level configuration option, introduced in CA V1.50, which allows you to sell immediately once the price reaches the Minimum Sell Level, bypassing the pullback detection used in DCA High-Profit mode.

- **Enable Sell at Minimum Sell Level**:
  - Configure your settings to enable this option if you want CA to sell immediately when the price reaches the Minimum Sell Level.
- **Behavior**:
  - When enabled, CA will monitor the price and execute a market sell order for the entire quote balance as soon as the price reaches or exceeds the Minimum Sell Level, without waiting for a pullback.
  - This is useful for locking in profits quickly once your profit target is met, rather than waiting for a potential market reversal.
---

## Understanding the Side Panel

The Candle Analysis side panel provides real-time insights into your trading activity and strategy performance. It’s divided into two sections: **FINANCIAL** and **TRADING INFO**.

![image](https://github.com/user-attachments/assets/23acccc0-02ba-4f36-b80e-c46ddbaeaea5)


### FINANCIAL Section
- **`% Profit Vol (ROI)`**: The Return on Investment (ROI) as a percentage, calculated as `(totalPnl / totalCost) * 100`.
- **`Average Buy Price`**: The average buy price (ABP) of your current position. Displays `0.000000` if no significant position exists.
- **`Total Profit`**: The total realized profit/loss (PnL) for the pair, in the base currency.
- **`Buy Orders`**: The total number of buy orders executed.
- **`Sell Orders`**: The total number of sell orders executed.
- **`Total Orders`**: The total number of orders (buy + sell).
- **`Buy/Sell Ratio`**: The ratio of sell orders to buy orders.
- **`Trading Days`**: The number of days since the first order.
- **`Avg. Daily Profit`**: The average daily profit, calculated as `totalPnl / tradingDays`.

### TRADING INFO Section
- **`Profit Target`**: The effective profit target percentage, adjusted dynamically based on expected range.
- **`Minimum Sell Level`**: The minimum price at which a sell can occur, calculated as `ABP * (1 + effectiveProfitTarget / 100)`.
- **`Trading Limit`**: The amount of base currency to spend per buy, as set in your configuration.
- **`Trading Period`**: The candle period used for trading, as set in your configuration.
- **`Current Message`**: The current status message (e.g., messages indicating buy/sell actions or waiting states).
- **`Expected Move % Range`**: The expected price movement range for the candle period as a percentage, based on historical candle data.
- **`Limit Sell Enabled`**: Displays `O` (enabled, green) or `X` (disabled, red) based on your configuration.
- **`Limit Sell at EM%`**: Displays `O` (enabled, green) or `X` (disabled, red) based on your configuration.
- **`Safe Mode`**: Displays `O` (enabled, green) or `X` (disabled, red) based on your configuration.

---

## Best Practices and Notes

### Best Practices
- **Start with Safe Mode Enabled**:
  - Enable safe mode to avoid trading in sideways markets or during low volatility, reducing the risk of unprofitable trades.
- **Use a Reasonable Trading Limit**:
  - Set a trading limit that you’re comfortable risking per buy. Ensure you have sufficient base currency in your wallet. For effective DCA, ensure you have enough capital to support multiple DCA buys, allowing CA to average your position over several market cycles.
- **Monitor Side Panel Messages**:
  - Regularly check the `Current Message` to understand what CA is doing (e.g., buying, selling, waiting).
- **Adjust Profit Target**:
  - Set a realistic profit target (e.g., 2% to 5%) based on market conditions. Use period to alter Expected Move %. CA will calculate a Profit Target. Alternatively, you can enter your own profit target in settings. Higher targets may delay sells but aim for larger profits.
- **Test with a Small Position**:
  - Start with a small trading limit to test CA’s behavior on your chosen pair before scaling up.

### Notes
- **DCA High-Profit Mode**:
  - In DCA High-Profit mode, CA will hold your position until Minimum Sell Level is reached, only then after a pullback is detected a market sell is placed selling the entire quote balance, aiming to maximize gains by selling at an optimal point.
- **Market Volatility**:
  - CA performs best in trending markets. In choppy or sideways markets, safe mode can help avoid unprofitable trades.


---

### Volatility Breakout System (New in v1.86+)

The **Volatility Breakout System** detects strong impulsive moves by monitoring the strategy’s **Volatility Score**.

A breakout buy is triggered when:
- `VOLATILITY_BREAKOUT` = **true**
- Current **Volatility Score** > `VOLATILITY_BREAKOUT_VALUE`
- Price is above the **Expected High**
- Heikin Ashi candle is **green**

---

### Settings

<img width="677" height="101" alt="image" src="https://github.com/user-attachments/assets/089653b1-5954-46d5-9862-85fee533bf66" />


- **VOLATILITY_BREAKOUT** — Enable/disable the system
- **VOLATILITY_BREAKOUT_VALUE** — Volatility threshold required to trigger a breakout buy


**✅ Updated Section** (with your clarification added)

---

### Volatility Indicator Display

The **Volatility Indicator** is **always displayed** in the side panel:



- **Left number** = Current **Volatility Score** (e.g. `20.83`)
- **Right number** = Your configured `VOLATILITY_BREAKOUT_VALUE` (e.g. `15`)

**Example:** `20.83 / 15` means the current volatility is **20.83** and your breakout threshold is set to **15**.

---

### When Are Volatility Breakout Buys Active?

Volatility Breakout buys are **active** when **both** of these conditions are met:

- `VOLATILITY_BREAKOUT` is set to **true**
- Current **Volatility Score** > `VOLATILITY_BREAKOUT_VALUE`

When these two conditions are true (and price is above the Expected High with a green HA candle), the strategy will execute volatility breakout buys.

---


### How the Threshold Works

The `VOLATILITY_BREAKOUT_VALUE` controls **how easily** the strategy enters breakout trades:

| Setting              | VOLATILITY_BREAKOUT_VALUE | Behavior                                      | Trade Frequency |
|----------------------|---------------------------|-----------------------------------------------|-----------------|
| **Mad Aggressive**   | **1 – 10**                | Triggers on very low volatility               | Extremely high  |
| **Aggressive**       | **11 – 15**               | Triggers easily on moderate volatility        | High            |
| **Balanced**         | **15 – 20**               | Good balance between frequency and quality    | Medium          |
| **Conservative**     | **20+**                   | Only triggers on very strong moves            | Low             |

**Key Rule:**
- **Lower value** = Easier to trigger → **More aggressive** (more breakout buys)
- **Higher value** = Harder to trigger → **More conservative** (fewer but stronger trades)

> **Note:** Breakout buys are **less frequent** on higher timeframes (e.g. 240min or 720min) because the **Expected High** is significantly higher, requiring a much larger price move to trigger.

---

### Buy & Sell Behavior

When a **Volatility Breakout Buy** is triggered, the bot places a **market buy**.  

The accompanying **sell** is placed according to your normal sell settings (`Sell at MSL` and `Limit Sell at EM%`).

---

### Multiple Volatility Breakout Buys (Same Candle Rules)

The Volatility Breakout system has specific rules to control how many breakout buys can occur on the **same candle**.

#### Core Rules:

| Situation                                      | Allowed? | Explanation |
|------------------------------------------------|----------|-----------|
| First Volatility Breakout Buy on a candle      | ✅ Yes   | Normal trigger |
| Second Volatility Breakout Buy on the **same candle** | ✅ Yes   | **Only allowed if a sell occurred** after the first buy |
| Third (or more) Volatility Breakout Buy        | ❌ No    | Blocked until the next candle |

#### How It Works in Practice:

1. **First Breakout Buy**  
   The bot buys and sets `buyLock = true`. No further breakout buys are allowed on this candle **unless** a sell happens.

2. **Re-entry After Sell (Same Candle)**  
   If a sell occurs on the same candle, the strategy allows **one more breakout buy**.  
   You will see this message in the log:  
   > `Allowing re-entry breakout buy after sell on same candle`

3. **After the Second Buy**  
   Once the second breakout buy has occurred, the candle is now **fully blocked** until a new candle starts.

#### Important Notes:
- This re-entry rule only applies to **Volatility Breakout Buys**.
- The system still respects your normal `timeSinceLastBuy` cooldown.

---

### Recommended Starting Values

- **Best starting point**: `15` (Balanced)
- Want **more trades**? → Use **11 – 14**
- Want **fewer but higher quality** trades? → Use **18 – 22**

---

### How to Use

1. Set `VOLATILITY_BREAKOUT` to **true**
2. Choose your `VOLATILITY_BREAKOUT_VALUE`
3. Monitor the log for messages like:
   > `🚀 VOL BREAKOUT BUY | Vol=19.42 > 15 | Green HA`

You can run this system together with normal buys — the strategy will automatically use the correct logic for each.


---

## Screenies

Here are some screenshots to help you visualize Candle Analysis in action.

### Screenshot 1: What a CA trade looks like
- **Description**: CA 'eye balls' candle action to buy low and sell high. Using DCA to maximise capital usage. Then holding your position increasing profit until the right pullback is detected and your position is sold.  Incremental buy/sells occur in a sideways market. CA will then hold off buying when a downturn is detected. Waiting for the next uptrend to buy.
![image](https://github.com/user-attachments/assets/54b712e0-8817-4a11-af82-ec96eae537b1)

### Screenshot 2: Wild Limit Sell Action 
- **Description**: This shows some bull run action when using limit sells. If LIMIT_SELL_ENABLED is on, limit sells are placed above market buys at profit target levels (Profit Target and/or Expected Move %)
![image](https://github.com/user-attachments/assets/3eb7f0f2-e170-4d0a-b18f-051de853ae3b)

### Screenshot 3: Descriptive Panel Messages
- **Description**: The side panel displays appropriate messages in accordance with what's happening with it's current decision making. In this case a profit-related message when the position is in Moon Mode.  CA will not sell until the most opportune time is found. Extending profits to their maximum.
![image](https://github.com/user-attachments/assets/ae8d7193-034e-474c-9884-df2b275e573e)

### Screenshot 4: Maximising Profit
- **Description**: This is a small but significant feature of Candle Analysis. Here we have a pair in profit over the Mimimum Sell Level. Normally when a pull back is detected the strategy would sell all it's quote. However in this case the pull back hasn't been confirmed but instead a new green candle formed. The strategy instead decides to buy more quote and search for even more profit. 
Imagine this happening regularly if we ever get the bull run. The potential of significant profits.
![image](https://github.com/user-attachments/assets/985c1062-1738-43c7-bfe1-dc53a3645ef9)

### Screenshot 5: Buys when Limit Sell Enabled On
- **Description**: CA detects a move to the upside and places a market buy. Because Limit Sell Enabled is on, 2 Limit Sell orders are placed. One at the Target Profit and the other at the Expected Move % Range.
![image](https://github.com/user-attachments/assets/bb28affa-98e6-4606-b919-6e8780ac2b57)



## Conclusion
This wiki provides a comprehensive guide to using Candle Analysis with Gunbot. By following the steps in **Getting Started**, learning **How to Trade**, understanding the **Side Panel**, and applying **Best Practices**, you can effectively trade with CA and maximize your profits. For further assistance, join the Expected Move Telegram community at [https://t.me/+lyDYxBTV0atkMTc1](https://t.me/+lyDYxBTV0atkMTc1) and reach out to Ahpigsy.

Happy trading! 🚀

---
