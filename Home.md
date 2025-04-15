I'll move the **Stop_on_next_full_sell** and **Buy_on_Entry** sections into the **How to Trade** section as subsections, placing them after the **Fully Send Mode** subsection. This will integrate them seamlessly with the other trading-related content. The **Navigation** section will also be updated to reflect the new structure by removing the standalone links for these sections.

Here’s the updated wiki with these changes:

---

# Candle Analysis Wiki

## Home Page

Welcome to the official wiki for **Candle Analysis**, a powerful and user-friendly trading strategy for Gunbot, developed by Ahpigsy, the creator of Expected Move and Expected Move Plus. This wiki provides everything you need to get started, understand the strategy, and optimize your trading experience.

Candle Analysis (CA) leverages visual candle pattern analysis to identify prime buying opportunities and execute profit-driven sell decisions—no complex math or indicators required. It’s like having an expert trader’s eye on the market, working for you 24/7.

### Navigation
- [Introductions](#introductions)
- [Getting Started](#getting-started)
- [How to Trade](#how-to-trade)
- [Understanding the Side Panel](#understanding-the-side-panel)
- [Best Practices and Notes](#best-practices-and-notes)
- [Screenies](#screenies)

---

## Introductions

**Candle Analysis** is a streamlined trading strategy designed for Gunbot users who want to hit the ground running with minimal setup. CA really is the simplest of all strategies to setup. With just a few configuration options, CA gets you trading right from the start.

CA uses visual candle pattern analysis to identify prime buying opportunities and make smart, profit-driven sell decisions—no complex math or indicators required. It’s like having an expert trader’s eye on the market, working for you 24/7. In Limit Sell mode, CA strategically buys and sells to lock in incremental profits, preserving your capital while waiting for a larger payoff. In "Fully Send" mode, CA utilizes your capital to DCA (dollar cost average), building your position over time. When the right conditions are detected, CA holds your quote asset, selling only at the most opportune moment to capture the highest profit. In theory, this approach can lead to substantial, even infinite, profits over time.

### Key Features
- **Minimal Setup**: Get started quickly with just a few configuration options.
- **Visual Candle Analysis**: Identifies buying opportunities using candle patterns.
- **Flexible Modes**: Supports Limit Sell mode for incremental profits and Fully Send mode for DCA with maximum profit sells.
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

Candle Analysis offers two primary trading modes: **Limit Sell Mode** and **Fully Send Mode**. Here’s how to trade with each:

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
  - After a buy, CA places limit sell orders at profit levels, when Limit Sell Enabled (both at the fixed profit target and the expected move percentage). Candle Analysis will calculate the profit target for you, however you can override this by putting a larger value in, rather than the default 0.5%.

   ![image](https://github.com/user-attachments/assets/68ac400b-f3bd-4eee-8e97-67d062e115dd)

  - If Limit Sell at Expected Move % is enabled only 1 limit sell order is placed and that is at the Expected Move % price.
  - Limit Sell Mode locks in incremental profits, preserving capital while waiting for a larger payoff.

### Fully Send Mode

![image](https://github.com/user-attachments/assets/5b714cfe-7d85-4b2a-9d15-7929fa0eaf1c)

- **Disable Limit Sell Mode**: Configure your settings to disable limit sell orders.
- **Behavior**:
  - CA identifies buying opportunities using a unique algorithm that detects candle patterns.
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

---

## Understanding the Side Panel

The Candle Analysis side panel provides real-time insights into your trading activity and strategy performance. It’s divided into two sections: **FINANCIAL** and **TRADING INFO**.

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
- **`Expected Move % Range`**: The expected price movement range as a percentage, based on historical candle data.
- **`Limit Sell Enabled`**: Displays `O` (enabled, green) or `X` (disabled, red) based on your configuration.
- **`Limit Sell at EM%`**: Displays `O` (enabled, green) or `X` (disabled, red) based on your configuration.
- **`Safe Mode`**: Displays `O` (enabled, green) or `X` (disabled, red) based on your configuration.

---

## Best Practices and Notes

### Best Practices
- **Start with Safe Mode Enabled**:
  - Enable safe mode to avoid trading in sideways markets or during low volatility, reducing the risk of unprofitable trades.
- **Use a Reasonable Trading Limit**:
  - Set a trading limit that you’re comfortable risking per buy (e.g., 100 USDT). Ensure you have sufficient base currency in your wallet.
- **Monitor Side Panel Messages**:
  - Regularly check the `Current Message` to understand what CA is doing (e.g., buying, selling, waiting).
- **Adjust Profit Target**:
  - Set a realistic profit target (e.g., 2% to 5%) based on market conditions. Higher targets may delay sells but aim for larger profits.
- **Test with a Small Position**:
  - Start with a small trading limit to test CA’s behavior on your chosen pair before scaling up.
- **Enable Logging**:
  - Ensure Gunbot logging is enabled to debug issues like skipped buys or sells (e.g., messages indicating low volatility).

### Notes
- **Heikin Ashi Candles**:
  - CA uses Heikin Ashi candles for its buy/sell signals, which are smoothed versions of regular candles. This reduces noise but may lag behind rapid price movements.
- **Timing Delays**:
  - The strategy includes a delay to ensure config values are loaded correctly. If you see an error message about failed config loading, check your configuration for missing or invalid settings.
- **Fully Send Mode**:
  - In Fully Send mode, CA will hold your position until a significant profit is achievable, which may take longer but aims for maximum gains.
- **Market Volatility**:
  - CA performs best in trending markets. In choppy or sideways markets, safe mode can help avoid unprofitable trades.

---

## Screenies

Here are some screenshots to help you visualize Candle Analysis in action. (Note: Since I cannot generate or upload images, these are placeholders for you to add actual screenshots.)

### Screenshot 1: Side Panel Overview
- **Description**: The side panel showing the FINANCIAL and TRADING INFO sections during a trade.
- **Image**: [Insert screenshot of the Gunbot UI with the side panel visible, highlighting ROI, Total Profit, Trading Limit, and Current Message.]

### Screenshot 2: Buy Execution
- **Description**: A log and side panel update showing a successful buy execution with limit sells placed.
- **Image**: [Insert screenshot of the Gunbot logs and side panel showing a buy execution message.]

### Screenshot 3: Moon Mode
- **Description**: The side panel displaying a profit-related message when the position is in profit.
- **Image**: [Insert screenshot of the side panel with the profit message in lime color.]

### Screenshot 4: Config Setup
- **Description**: An example configuration setup for a trading pair using Candle Analysis.
- **Image**: [Insert screenshot of a text editor showing the configuration file with the `pairs` and `strategies` sections configured for Candle Analysis.]

---

### Adding Screenshots
To add actual screenshots to this wiki:
1. Take screenshots of the relevant Gunbot UI elements (e.g., side panel, logs, configuration file).
2. Upload the images to a hosting service or your wiki platform (e.g., GitHub, a Gunbot community forum).
3. Replace the `[Insert screenshot...]` placeholders with the appropriate Markdown image syntax, e.g.:
   ```markdown
   ![Side Panel Overview](https://example.com/side-panel-screenshot.png)
   ```

---

## Conclusion
This wiki provides a comprehensive guide to using Candle Analysis with Gunbot. By following the steps in **Getting Started**, learning **How to Trade**, understanding the **Side Panel**, and applying **Best Practices**, you can effectively trade with CA and maximize your profits. For further assistance, join the Expected Move Telegram community at [https://t.me/+lyDYxBTV0atkMTc1](https://t.me/+lyDYxBTV0atkMTc1) and reach out to Ahpigsy.

Happy trading! 🚀

---

### Changes Made
1. **Moved Sections into How to Trade**:
   - Moved the **Stop_on_next_full_sell** and **Buy_on_Entry** sections from their standalone positions into the **How to Trade** section as subsections.
   - Placed them after the **Fully Send Mode** subsection, maintaining a logical flow within the **How to Trade** section. The new order under **How to Trade** is now:
     - **General Trading Steps**
     - **Limit Sell Mode**
     - **Fully Send Mode**
     - **Stop_on_next_full_sell**
     - **Buy_on_Entry**

2. **Updated Navigation Section**:
   - Modified the **Navigation** section in the **Home Page** to remove the standalone links for **Stop_on_next_full_sell** and **Buy_on_Entry**, since they are now subsections under **How to Trade**:
     ```
     - [Introductions](#introductions)
     - [Getting Started](#getting-started)
     - [How to Trade](#how-to-trade)
     - [Understanding the Side Panel](#understanding-the-side-panel)
     - [Best Practices and Notes](#best-practices-and-notes)
     - [Screenies](#screenies)
     ```

3. **Maintained Content**:
   - Kept the content of the **Stop_on_next_full_sell** and **Buy_on_Entry** sections unchanged, ensuring their descriptions, bullet points, and structure remain as they were.

This updated wiki now integrates the **Stop_on_next_full_sell** and **Buy_on_Entry** sections into the **How to Trade** section, providing a more cohesive guide for trading-related configurations. Let me know what changes you’d like to implement next!