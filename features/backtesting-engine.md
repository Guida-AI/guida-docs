# Backtesting Engine

Guida's backtesting engine lets you test any strategy against historical market data before you commit to it. It's how you move from "this sounds good" to "this has actually held up in real conditions."

*(For the concepts and cautions behind backtesting, see [Backtesting](../concepts/backtesting.md). This page focuses on the feature itself.)*

## What it does

Point the engine at a strategy and a time period, and it replays history trade by trade — applying your exact rules to real past prices and reporting how the strategy would have performed.

## What you get back

- **Performance summary** — total return, win rate, and risk-adjusted return at a glance.
- **Maximum drawdown** — the worst peak-to-trough decline, so you know the roughest patch the strategy would have put you through.
- **Equity curve** — a visual of your simulated balance over time. The *shape* of this curve often tells you more than the final number.
- **Trade log** — every simulated trade, so you can see precisely when and why the strategy acted.

## Designed to keep you honest

A backtest is only useful if it's realistic. The engine is built to reflect real trading frictions — like fees and slippage — rather than the flattering, frictionless results naive backtests produce. The goal is an honest picture, not a pretty one.

It's also built to make good habits easy:

- **Test across market regimes.** Run the same strategy through bull, bear, and sideways periods to see whether it's genuinely robust or just lucky in one kind of market.
- **Compare variations.** Adjust a threshold and re-run to see the effect, so you can tune deliberately rather than by guesswork.
- **See the drawdown front and center.** Because the number that ends strategies is rarely the return — it's the drawdown you couldn't stomach.

## How it fits the workflow

Backtesting is step one of proving a strategy:

1. **Backtest** to check the idea is fundamentally sound. ← *this feature*
2. **Refine** based on what you learn.
3. **[Paper-trade](paper-trading.md)** the refined version on live prices.
4. **Deploy** once you've earned the confidence.

Treat a strong backtest as a strategy earning the right to be paper-traded — not as a promise of profit. History informs the future; it doesn't dictate it.

---

**Related:** [Backtesting concept](../concepts/backtesting.md) · [Paper Trading](paper-trading.md) · [Testing Your Strategy](../getting-started/testing-your-strategy.md)
