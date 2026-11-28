# equities

Companies' financial statements, read from what they file (SEC EDGAR, Japan's
EDINET, Taiwan's MOPS), valued against their prices and the rates (FRED), and
served to an app; and a portfolio measured against r.

    equities/          the accounting: items, Reported, Filed, Statements,
                       derived quarters, valuation, the company modules
                       (equities/tsla, gs, tm, ...): pure, no IO
    edgar/ edinet/ mops/   the sources: fetch, cache, and read their own
                       formats into equities' items
    fred/ equities/tiingo/ rates and prices
    plaid/             the portfolio, read-only
    equities/store/    Postgres and the batch jobs (store-equities, ...)
    equities/api/      the API the app reads (api.atec.pub), over Connect
    equities/backtest/ backtests

The notes: equities/CAPITAL.md (r, the equity premium, rates of return),
VALUATION.md, FORECASTING.md, TAIWAN.md, DATA.md.

From atecce/lib, where it began on 2026-05-25: this history is that
repository's, filtered to these folders.
