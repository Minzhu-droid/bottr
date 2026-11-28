# EA build specification

## Files

- Main Expert Advisor: `MQL5/Experts/ICT_MultiSymbol/ICT_MultiSymbol.mq5`
- Risk: `MQL5/Include/ICT_MultiSymbol/RiskAndLotCalculator.mqh`
- Sessions/news: `MQL5/Include/ICT_MultiSymbol/SessionAndNewsFilter.mqh`
- Market regime: `MQL5/Include/ICT_MultiSymbol/MarketRegimeFilter.mqh`
- Pattern engine: `MQL5/Include/ICT_MultiSymbol/ICTPatternEngine.mqh`
- Execution: `MQL5/Include/ICT_MultiSymbol/TradeExecutor.mqh`
- Visualization: `MQL5/Include/ICT_MultiSymbol/ChartVisualizer.mqh`

## Configuration

- Base chart timeframes: M5 entries, H1/H4 confirmation.
- UTC London: 07:30–09:00.
- UTC New York: 12:30–14:00.
- Optional Friday 14:00 UTC cutoff and Monday 07:00 UTC opener guard.
- Default account risk: 1.5%.
- Hard risk cap: 2.5%.
- Daily loss stop: 2.5%.
- Consecutive-loss stop: 2 losses.
- Minimum lot: never rounded upward.
- Single active position per symbol.

## Implementation status

This repository currently contains the project specification and documentation. Source implementation is being added in separate commits.
