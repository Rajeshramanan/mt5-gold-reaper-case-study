# Gold Reaper MT5 Case Study
## Part 1 of 3: Initial analysis

**Project update · 18 December 2026**

Today I’m sharing the first step in my Gold Reaper replication project: figuring out what I could learn from the original EA’s visible behavior before writing my own rules.

I started with the visible MT5 inputs and an H1 preset. There were separate settings for buy and sell offsets, plus controls for managing stops and exits. That gave me a starting hypothesis: the EA may place breakout orders around recent highs and lows, then manage the orders and positions separately. The settings didn’t tell me which high or low it picked, when it placed an order, or exactly what triggered the first stop change.

The main takeaway from this first pass: **a setting tells you what can be configured, not when the bot acts on it.** I narrowed the problem to three questions: What level did it choose? When did it place or update the pending order? What changed after the trade opened? Those are the events I’ll use to check my implementation later.

### The three-part series

1. **Initial analysis (this post):** Separate visible inputs from assumptions and identify which events to check.
2. **Independent implementation (up next):** Explain how I translated those hypotheses into MQL5 rules for setup selection, pending orders, and position management.
3. **Side-by-side validation (later):** Use matched MT5 Strategy Tester runs to compare the order lifecycle and report the first meaningful difference.

This is a documentation-only engineering case study. It does not include source code, compiled EAs, preset files, account details, or claims about live trading returns.

### Reference evidence

[Two historical Gold Reaper backtests](evidence/historical-backtests.md) show why I’m comparing drawdown and order behavior, not just net profit. They are not replica results.
