# Red Shift: multi-asset forward tracker

A live dashboard that tracks a multi-asset allocation rule **forward in time**, on data it has never seen, after the rule was tested on decades of history.

**Live page:** see the link in this repository's About section.

## The rule being tracked: `tf_55_25_20`

- Target weights: **55% S&P 500, 25% US Treasuries (IEF), 20% gold (GC=F)**.
- **Trend filter:** each sleeve is held only while its price is above its 200-day moving average. A sleeve below its average moves to cash (T-bill accrual). The cash is not reallocated to the remaining assets, so the rule never overweights a survivor.
- The comparison is **buy-and-hold at the same 55/25/20 weights**, with the filter switched off.

## What the dashboard shows

- Net return since tracking began (29 July 2026), against buy-and-hold and against cash.
- The spread between the rule and buy-and-hold, and the maximum drawdown.
- Each asset's close against its 200-day average, and the allocation held today.
- A day-by-day return series.

## How it's produced

The page is regenerated after each market close from fresh prices. Every run rebuilds the whole forward window from scratch, so a missed run, a repeated run and a first run all give the same numbers.

The research behind the rule (the historical study, which was set a pass bar before it was run and then independently reproduced) and the page generator live in a private repository. **This repository contains only the generated page.**

## How to read it

This is **operational tracking**: it checks that the follow-the-rule process works in real time. A few months of forward data is far too short to confirm or reject the strategy itself.

*Not investment advice.*

## Updating (maintainer note)

Regenerate and stage with `py -3 publish_pages.py` from the strategy repo, then `git push` from here.
