# ai-financial-portfolio

## Problem

How much is my hypothetical portfolio worth, where is it concentrated, and how would it change if a holding or asset class fell in value?

## Target user

Self-directed retail investors and learners who want to compare hypothetical allocations across stocks, ETFs, and cryptocurrencies before committing money.

## MVP

1. **Portfolio management.** Add, edit, and remove hypothetical holdings by symbol, asset type, and quantity.
2. **Portfolio analytics.** Calculate total value, weights by holding and asset class, and exposure to the largest positions using timestamped prices in one currency.
3. **AI-powered insights.** Explain allocation, concentration, and the impact of user-defined price shocks using figures calculated by the app.

## Non-goals

The MVP excludes brokerage connections, trade execution, live quotes, backtesting, and recurring investment suggestions.

## Architecture

Build a single Next.js app in TypeScript with SQLite for holdings and cached prices. Start with USD-priced assets and fetch daily prices on demand from a market-data API. Show price timestamps and flag unavailable quotes. Server-side TypeScript calculates portfolio metrics and scenario results, then passes those results to a language model for explanation.

**Recurring suggestions are feasible as a follow-up.** Start with a small U.S. stock watchlist and run a TypeScript screen weekly via cron. Use valuation metrics for the value strategy, dividend metrics for the dividend strategy, and both for the hybrid. Include price trends such as a moving average as technical context. Save dated candidates and their metrics in SQLite for the model to explain. Confirm symbol coverage, endpoint access, and request limits before setting the watchlist size and refresh cadence. [Alpha Vantage API documentation](https://www.alphavantage.co/documentation/)

Consider Python for a separate batch job when features such as historical backtesting, advanced risk simulations, or statistical screening benefit from its analytics libraries. Next.js can display the results saved by the job.
