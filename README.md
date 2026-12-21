# NinajTrader-Sequential-SMT-SSMT
# SSMT – Multi-Cycle SMT Divergence

## Overview

**SSMT+** is a NinjaTrader 8 indicator that detects and visualizes SMT divergence between correlated instruments across multiple time cycles.

It supports up to two correlated instruments and identifies bullish and bearish divergences across Micro, 90-Minute, Daily, Weekly, and Monthly cycles.

<img width="1360" height="683" alt="sst" src="https://github.com/user-attachments/assets/26e770cb-9188-4f76-ad43-0a0057b79fb9" />


## Key Features

### 1. Multiple Correlated Instruments

- Compare the chart instrument against up to two correlated instruments.
- Automatic instrument pairing for supported futures markets.
- Manual mode for custom instrument selection.
- Separate colors for each comparison pair.

### 2. Multi-Cycle SSMT Detection

- Micro cycles (22.5 minutes).
- 90-Minute cycles.
- Daily cycles divided into four 6-hour quarters.
- Weekly cycles.
- Monthly cycles.
- Identifies bullish and bearish SMT divergence at cycle highs and lows.

### 3. Automatic Instrument Pairing

Supported automatic pairings include:

- NQ → ES / YM
- ES → NQ / YM
- YM → ES / NQ
- MNQ → MES / MYM
- MES → MNQ / MYM
- MYM → MES / MNQ

Manual pairing is also available using the full instrument name.

### 4. Daily & 90-Minute Session Boxes

- Optional 90-minute cycle boxes.
- Optional daily quarter boxes.
- Visual representation of cycle development.

### 5. Customization

- Enable or disable individual cycles.
- Enable or disable each comparison pair.
- Custom colors and line styles.
- Adjustable label font size.
- Configurable historical lookback.
- Control the maximum number of visible signals.

### 6. Alerts

- Optional bullish and bearish SSMT alerts.
- Alerts are triggered in real-time only.

## Installation

1. Download the ZIP file.
2. Open NinjaTrader 8.
3. Go to **Tools → Import → NinjaScript Add-On**.
4. Select the ZIP file and complete the import.
5. Add **SSMTPlus** from the chart's Indicators menu.

## Usage Guide

1. Add SSMT+ to a supported chart.
2. Choose Auto or Manual mode for each correlated instrument.
3. Enable the cycles you want to monitor.
4. Customize colors, labels, and historical lookback.
5. Enable alerts if desired.

**Note:** Available cycles depend on the chart timeframe. The indicator requires synchronized timestamps between the chart instrument and its correlated instruments.

## Platform & Requirements

- Platform: NinjaTrader 8
- Indicator: SSMTPlus
- Calculation mode: On bar close

**Technical Note:** The code uses `Calculate.OnBarClose`, so divergence detection and signal updates operate on completed bars, not intrabar tick-by-tick signals. Alerts are restricted to real-time operation.

## Author

**Nabil Khattabi**

## Disclaimer

This indicator is intended for technical analysis and educational purposes only. It does not provide financial advice or guarantee trading results.

## Copyright

© Nabil Khattabi. All rights reserved.
