
# Ichimoku BUY SELL SIDEWAYS PRO PREMIUM

**Author:** Ravi Raj  
**Brand:** © @ImLVNews  
**Platform:** TradingView  
**Language:** Pine Script v6

## Overview

Ichimoku BUY SELL SIDEWAYS PRO PREMIUM is a custom TradingView indicator built using the Ichimoku Cloud system. It combines multi-timeframe trend confirmation, BUY/SELL signals, sideways market detection, 52-week high/low levels, signal strength and a dashboard.

## Features

- Ichimoku Cloud with default settings
- Conversion Line and Base Line
- Leading Span A and Leading Span B
- Optional Chikou Span
- BUY and SELL signals
- Early, Balanced and Strict signal modes
- 1H and 15M trend confirmation
- SIDEWAYS market detection
- 52-week High and Low levels
- Signal Strength dashboard
- Customizable dashboard position
- Candle-close confirmation option
- Trading alerts for BUY, SELL and SIDEWAYS
- Copyright branding: © @ImLVNews

## Default Ichimoku Settings

| Parameter | Default |
|---|---:|
| Conversion Line | 9 |
| Base Line | 26 |
| Leading Span B | 52 |
| Cloud Displacement | 26 |

## Multi-Timeframe Confirmation

| Timeframe | Default |
|---|---|
| Higher Timeframe | 1H |
| Middle Timeframe | 15M |

The indicator uses the previous completed candle for its higher-timeframe confirmation logic.

## Signal Modes

- **Early:** Uses Conversion/Base Line crossover with price confirmation.
- **Balanced:** Requires crossover and Ichimoku trend confirmation.
- **Strict:** Adds Base Line slope confirmation.

## SIDEWAYS Detection

SIDEWAYS conditions are evaluated using:
- Cloud width relative to ATR
- Conversion/Base Line gap relative to ATR
- Base Line slope relative to ATR

The thresholds can be customized in the indicator settings.

## 52-Week High / Low

The indicator plots daily 52-week High and Low levels using a default lookback of 252 daily bars.

## Installation

1. Open TradingView.
2. Open a chart and launch Pine Editor.
3. Copy the complete `.pine` source code.
4. Paste it into Pine Editor.
5. Click **Save**.
6. Click **Add to chart**.

## Alerts

Available alert conditions:
- Premium BUY
- Premium SELL
- SIDEWAYS Started
- Strong BUY
- Strong SELL

Create alerts from TradingView's Alert menu after adding the indicator to your chart.

## Important Notes

- This indicator is a technical analysis tool, not a guaranteed trading system.
- BUY/SELL signals may be delayed or may not occur in every market condition.
- Always verify signals and apply independent risk management.
- Test the indicator on your preferred symbols and timeframes before live use.
- The source code has not been independently audited or backtested.

## Author & Copyright

**Author:** Ravi Raj  
**Brand:** © @ImLVNews

All rights reserved. No open-source license is granted by this repository description.

---
**© @ImLVNews | Ravi Raj**
