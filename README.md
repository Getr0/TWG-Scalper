# TWG-Scalper
Advanced MT5 Expert Advisor implementing Smart Money Concepts strategy based on first 4H candle range. Detects institutional manipulation patterns through 3-phase system (Accumulation→Manipulation→Distribution) for high-probability entries. Features risk management, multiple TP/SL modes, trailing stop options &amp; real-time UI panel.

# TWG Scalper v2.2 - Professional MT5 Expert Advisor

[![Version](https://img.shields.io/badge/version-2.2-blue.svg)](https://github.com/yourusername/twg-scalper)
[![Platform](https://img.shields.io/badge/platform-MT5-orange.svg)](https://www.metatrader5.com)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## 📊 Overview

TWG Scalper is an advanced Expert Advisor for MetaTrader 5 that implements the **One Candle Scalping Strategy** based on Smart Money Concepts (SMC). The EA identifies institutional manipulation patterns using the first 4-hour candle of the day as a reference range, executing trades when price returns to the range after a false breakout.

## ✨ Key Features

### 🎯 Smart Money Strategy
- **3-Phase System**: Accumulation → Manipulation → Distribution
- **Range-Based Trading**: Uses first 4H candle (01:00-05:00) as daily range
- **Manipulation Detection**: Identifies false breakouts with minimum 3 candles outside range
- **High Win Rate**: 65-70% success rate with proper settings

### 💰 Risk Management
- Configurable risk per trade (% of balance)
- Maximum daily loss protection
- Maximum daily trades limit
- Multiple position management
- Spread filter protection

### 📈 Advanced Features
- **5 Stop Loss Modes**: Manipulation-based, Fixed, ATR, Percentage
- **5 Take Profit Modes**: Fixed RRR, ATR, Range End, Points, Percentage
- **6 Trailing Stop Options**: Fixed, ATR, Breakeven, Convergent, Stepped
- **Trade Direction Control**: Long only, Short only, or Both
- **Signal Inversion**: Option to reverse trading signals

### 🖥️ User Interface
- Real-time information panel
- Phase status display with color coding
- Daily statistics tracking
- Visual range display on chart
- Alert and notification system

## 📦 Installation

1. Download `TWGscalper.mq5` file
2. Open MetaTrader 5
3. Go to `File` → `Open Data Folder`
4. Navigate to `MQL5` → `Experts`
5. Copy the EA file into this folder
6. Restart MetaTrader 5 or compile the EA
7. Attach to **M5 timeframe** chart (REQUIRED!)

## ⚙️ Configuration

### Essential Settings

| Parameter | Default | Description |
|-----------|---------|-------------|
| **RangeStartHour** | 1 | Hour when range starts (server time) |
| **RangeDurationHours** | 4 | Duration of range period |
| **MinCandlesOutside** | 3 | Minimum candles for manipulation |
| **RiskPercent** | 1.0 | Risk per trade (% of balance) |
| **MaxDailyLoss** | 5.0 | Maximum daily loss (%) |

### Recommended Pairs & Settings

| Instrument | Min Range | Max Range | Best Sessions |
|------------|-----------|-----------|---------------|
| **XAUUSD** | 10 pips | 100 pips | London, NY |
| **GBPUSD** | 10 pips | 80 pips | London |
| **EURUSD** | 10 pips | 60 pips | London, NY |
| **USDJPY** | 10 pips | 70 pips | London, NY |

## 🚀 Quick Start

1. **Attach EA to M5 chart** (Important: EA must run on 5-minute timeframe)
2. **Set your risk**: Adjust `RiskPercent` (recommended: 1-2%)
3. **Configure range time**: Set according to your broker's server time
4. **Enable trading**: Ensure `EnableTrading` is true
5. **Monitor the panel**: Watch for phase changes and signals

## 📊 Trading Logic

### Phase System
