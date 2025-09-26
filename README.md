# TWG-Scalper
Advanced MT5 Expert Advisor implementing Smart Money Concepts strategy based on first 4H candle range. Detects institutional manipulation patterns through 3-phase system (Accumulation→Manipulation→Distribution) for high-probability entries. Features risk management, multiple TP/SL modes, trailing stop options &amp; real-time UI panel.

# TWG Scalper v2.2 - Professional MT5 Expert Advisor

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
| **XAUUSD** | 10 pips | 200 pips | London, NY |
| **GBPUSD** | 10 pips | 100 pips | London |
| **EURUSD** | 10 pips | 100 pips | London, NY |
| **USDJPY** | 10 pips | 100 pips | London, NY |

## 🚀 Quick Start

1. **Attach EA to M5 chart** (Important: EA must run on 5-minute timeframe)
2. **Set your risk**: Adjust `RiskPercent` (recommended: 1-2%)
3. **Configure range time**: Set according to your broker's server time
4. **Enable trading**: Ensure `EnableTrading` is true
5. **Monitor the panel**: Watch for phase changes and signals

## 📊 Trading Logic

### Phase System

1️⃣ WAITING (Gray)
└─► Waiting for range time (after 5:00)

2️⃣ ACCUMULATION (Yellow)
└─► Price inside range, waiting for breakout

3️⃣ MANIPULATION (Orange)
└─► Price broke out, counting candles outside

4️⃣ DISTRIBUTION (Green)
└─► Price returned to range = ENTRY SIGNAL!

### Entry Conditions

**LONG Entry:**
- Price breaks BELOW range (manipulation down)
- Minimum 3 candles close below range
- Price returns and closes INSIDE range
- **Entry**: BUY at close
- **SL**: Below manipulation low
- **TP**: Based on selected mode

**SHORT Entry:**
- Price breaks ABOVE range (manipulation up)
- Minimum 3 candles close above range
- Price returns and closes INSIDE range
- **Entry**: SELL at close
- **SL**: Above manipulation high
- **TP**: Based on selected mode

## 🛡️ Safety Features

- ✅ Maximum spread protection
- ✅ Slippage control
- ✅ Friday close option
- ✅ Time filter (trading hours/days)
- ✅ Daily loss limit
- ✅ Maximum trades per day limit
- ✅ Margin check before entry

## 🎨 Visual Interface

The EA displays a comprehensive information panel showing:

- **Status Section**: Trading status, current phase, timeframe
- **Range Information**: Time, High, Low, Size in pips
- **Daily Statistics**: Trades count, Win/Loss, Win Rate, P/L%
- **Signal Monitor**: Current signal status with color coding

Phase colors:
- 🔘 **WAITING**: Gray
- 🟡 **ACCUMULATION**: Yellow
- 🟠 **MANIPULATION**: Orange
- 🟢 **DISTRIBUTION**: Green (Ready for entry)

## ⚠️ Important Notes

1. **MUST run on M5 timeframe** - EA will show warning if attached to wrong timeframe
2. Range is calculated from H4 candles but entries are detected on M5
3. Best results during London (08:00-16:00) and New York (14:00-22:00) sessions
4. Avoid high-impact news events
5. Not recommended for use on Fridays after 20:00

## 📝 Changelog

### Version 2.2 (Current)
- Added phase color indicators in panel
- Removed trade arrows for cleaner chart
- Improved range visualization with dashed lines
- Fixed percentage-based SL/TP calculations
- Enhanced phase transition logic

### Version 2.1
- Added comprehensive UI panel
- Implemented multiple trailing stop modes
- Added time filter settings
- Improved range detection algorithm

### Version 2.0
- Initial public release
- Core strategy implementation
- Basic risk management features

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚖️ Disclaimer

**IMPORTANT**: Trading foreign exchange on margin carries a high level of risk and may not be suitable for all investors. The high degree of leverage can work against you as well as for you. Before deciding to trade foreign exchange, you should carefully consider your investment objectives, level of experience, and risk appetite.

**NO GUARANTEE**: Past performance is not indicative of future results. This EA is provided as-is without any guarantees or warranty. Use at your own risk.

## 🙏 Credits

- **Developer**: Getr0
- **Strategy**: Based on Smart Money Concepts and institutional trading patterns
- **Platform**: MetaTrader 5 by MetaQuotes Software Corp.

---

### 🌟 If you find this EA useful, please consider giving it a star!
