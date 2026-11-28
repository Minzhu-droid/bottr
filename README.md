# ICT/SMC Multi-Symbol MT5 Expert Advisor

A risk-first MetaTrader 5 Expert Advisor for closed-bar M5 signal evaluation with H1/H4 bias, sweep/MSS/FVG confluence, configurable UTC sessions, strict lot feasibility, partial exits, and chart visualization.

## Safety and status

This project is experimental. It does not guarantee profit or a win-rate target. It must be backtested with real spread/commission/slippage data and forward-tested before live use.

## Planned structure

- `MQL5/Experts/ICT_MultiSymbol/ICT_MultiSymbol.mq5`
- `MQL5/Include/ICT_MultiSymbol/RiskAndLotCalculator.mqh`
- `MQL5/Include/ICT_MultiSymbol/SessionAndNewsFilter.mqh`
- `MQL5/Include/ICT_MultiSymbol/MarketRegimeFilter.mqh`
- `MQL5/Include/ICT_MultiSymbol/ICTPatternEngine.mqh`
- `MQL5/Include/ICT_MultiSymbol/TradeExecutor.mqh`
- `MQL5/Include/ICT_MultiSymbol/ChartVisualizer.mqh`

## Core rules

- Evaluate M5 signals only after the bar closes.
- Confirm H1 and H4 bullish/bearish bias.
- Require ADX >= 25 and ATR expanding relative to its 20-bar average.
- Detect a liquidity sweep, displacement, market-structure shift, FVG, and premium/discount location.
- Limit entries to 6 bars and cancel if invalidated.
- Risk 1.5% by default with a hard 2.5% maximum.
- Reject trades when volume sizing cannot remain within the configured cap.
- Allow one active position per symbol.
- Never use martingale, grid, averaging, or hedging.

## Installation

Copy the `MQL5` directory into the MetaTrader 5 data directory, open `ICT_MultiSymbol.mq5` in MetaEditor, compile, then load it on an M5 chart.

## Testing

Before live deployment:

1. Use at least three years of M5 history with tick data where available.
2. Test EURUSD, GBPUSD, USDJPY, XAUUSD, and additional symbols separately.
3. Enable spread, commission, and adverse slippage in the Strategy Tester.
4. Run out-of-sample and walk-forward tests.
5. Confirm that minimum-lot feasibility rejects unsafe small-balance trades.
