# AAM

One of the app's features lets you select AAM ETFs in the Watchlist and aggregate their holdings to see how often each ticker appears across the selected funds. Repeated holdings make overlapping exposure visible: the more selected funds include a ticker, the greater its potential influence on the portfolio; gains in that holding may help, while declines may hurt, and actual impact also depends on each fund's position size.  Another feature makes it faster and easier to find funds with stronger growth over different periods, higher dividend yields or distributions, greater Total Return (price performance plus dividends), and other key performance metrics. A single-file client-side tool that reads the generated `./api/aam` static feed (aamlive.com catalog/detail HTML and full holdings XLS exports - official NAV returns, expenses and yields - with SEC EDGAR N-PORT-P as holdings fallback and Yahoo Finance market-price history/dividends) into a searchable ETF/asset-class catalog with per-fund tabs, watchlist aggregation, ticker copy and CSV/TXT export - the same look, feel, columns and business logic as the sibling applications.

## Using Bun

```bash
bunx degit daggerok/AAM#main ./12345 && cd $_
bun install
bun run serve
```

`bun run serve` starts the Parcel dev server (it copies `api/` to `dist/api` first, the address is printed, usually `http://localhost:1234`). `bun run build` writes the production site to `dist/`, `bun run build-github-pages` does the same with the `/AAM/` public URL used by the GitHub Pages workflow.

The published application is available at <https://daggerok.github.io/AAM/>.

### Column types and filters

Every column of the ETF catalog and of the Watchlist, Holdings, History and Distributions tabs has a type: text (`ABC`), number (`123`), percentage (`%`), money (`$`), date (`D`), date and time (`DT`) or time of day (`T`). The type is detected from the texts the column shows (80% of the filled cells must agree, otherwise text) and is written in the badge next to the column title: click it to cycle the type, Shift+click to return to auto-detection. Dates are read as `2024-06-15`, `6/15/2024`, `15.06.2024`, `Jun 15, 2024` or `15-Jun-2024`, date and time as `2024-06-15T09:30:00Z` or `2024-06-15 09:30`, time as `09:30`, `16:00:00` or `9:30 PM`

A row of filter inputs sits under the column headers (the `Filters` button hides it; `Clear Filters`, a button above the table while something narrows it, empties these filters and the search). Filters of different columns are combined with AND, the search box applies on top, and Copy Tickers and the exports use the filtered rows. Filters and type overrides are remembered in the browser. `Sticky #` (next to `Filters`, off by default, remembered in the browser) numbers the rows by their rank in the table sorted by the current column before the column filters, so a filtered fund keeps its rank and the numbers keep gaps; the sort, the search and the category and blacklist choices rank again. The catalog starts sorted by Net Assets, largest first, unavailable values sort last in both directions, and every export starts with the `#` column. The action buttons (Copy Tickers, Upload / Drop N-PORT XML, Export .csv, Export .txt, Clear, Blacklist) sit in the `☰ Actions` menu at the right end of the toolbar: `Enter`, `Space` or the down arrow opens it, the arrows move between the items, `Esc` or a click outside closes it. The 📖 button right before ☰ opens the Guide: how the page works and a reference of every column with its type badge and header tooltip, found by one search; ✕, `Esc` or a click on the dim page closes it. The red `Clear` item opens a dialog that lists what can be reset (the selection, searches, sort order, open tab, shown columns, column filters, remembered table views and the blacklist), all ticked the first time and afterwards as they were left at the last OK; `Enter` confirms, `Esc` or a click outside cancels, the theme is always kept, so the page looks like a first visit (also after a reload)

Inside one filter: a space means AND, a comma means OR, a leading `!` means NOT, `?` matches an empty or unavailable value and `!?` a value that is there; a value that is unavailable matches only `?` and negated conditions. An unquoted space ends the value, so quote values that contain one (`>="2024-06-15 09:30"`)

| Type | Examples |
| --- | --- |
| Text | `bank` contains, `"two words"`, `!bank`, `=exact`, `^starts`, `ends$`, `/regex/`, `tech, health` |
| Number, percentage, money | `>10`, `>=10 <50`, `=22` (matches what rounds to 22), `!=22`, `10..50`, `..50`, `10..`, `>1B` and `K` `M` `B` `T` suffixes, an optional `$` or `%` |
| Date, date and time | `>2024-06-01`, `2024` (the whole year), `2024-06` (the whole month), `2024-01..2024-06`, `today`, `yesterday`, `-7d..` (the last 7 days), `+2w`, `-3m`, `-1y` |
| Time | `>09:30`, `09:30..16:00`, `=12:00` (the whole minute) |

The `Columns` menu next to `Filters` lists every column of the ETF table from the first to the last, all of them shown by default, with a search box and the `All`, `Clear`, `Toggle` and `Reset` buttons. `Use` and `Ticker` are listed but locked. Hiding a column only removes it from the table: the filters, the sorting, the exports and Copy Tickers still use it. The choice is remembered in the browser (localStorage, never the data) and the menu is shown on the ETF catalog only

The asset classes are one `Asset classes` multi-select next to the `All ETFs` pill instead of one tab per class: every class is selected by default (= all ETFs), `Only` or unchecking narrows the table, and the `All ETFs` pill is lit only while nothing narrows it (all or none of the classes checked); clicking the pill clears the selection. The choice is remembered in the browser (localStorage, never the data)

## Updating the static AAM data

```bash
bun test
bun scripts/update-data.ts
```

Run `bun scripts/update-data.ts --help` (or `-h`) to print every control with its default and the effective value. `scripts/update-data.config.json` holds the default for every control; edit it to change the defaults for scheduled and local runs.

The **Update AAM ETF data** GitHub Actions workflow runs every workday at 9:32 and 20:02 New York time or manually, never on push. Its data commit is the shared `scripts/data-commit.ts`: a run whose values did not change commits nothing (our own `generatedAt`-like stamps are ignored, issuer dates such as `asOf` are data), every data commit is `chore(data): update data`, and 10 or more data commits in a row at the tip of `main` become one commit (`--force-with-lease`, the files stay the same and no other commit is rewritten; repository variable `SQUASH_AFTER`, `0` = never). It has 24 individual inputs plus an `advanced` JSON object (25 inputs, GitHub's limit). Controls without an individual input (`SEC_UA`, `VERBOSE`, `USE_SYSTEM_CA`, `TOTAL_RETURN_10Y`) are set through `advanced`, for example `{"TOTAL_RETURN_10Y": "5:", "VERBOSE": true}`. The workflow and the CLI share one resolver (`resolveControls`, which also checks every value), so precedence is the same everywhere: config file defaults < `advanced` JSON < nonblank individual inputs < protected Actions variable or environment (the repository secret `SEC_UA`; locally any `<CONTROL>` or `AAM_<CONTROL>` environment variable, the alias winning). Blank inputs inherit the file value; `advanced` may set any key to an empty string, and an explicitly set environment variable wins even when empty - an empty value returns the control to its built-in default (no allowlist, no bound). All supplied filters use **AND** logic. Output goes to the fixed `api/aam` directory. Offline PR checks never fetch providers.

### Data sources

| Block | Source |
| --- | --- |
| Catalog (all US AAM ETFs) | [aamlive.com/ETF](https://www.aamlive.com/ETF), server-rendered ticker/asset-class catalog |
| Holdings per fund | `https://www.aamlive.com/ETF/Detail/{TICKER}`, fresh WebForms `btnETFHoldingsExport` POST returning the complete BIFF8 XLS workbook; e.g. [SPDV](https://www.aamlive.com/ETF/Detail/SPDV) |
| Headline fields, performance, recent distributions | The same official detail HTML: NAV/close/AUM, gross/net expenses, SEC yields, dated NAV-performance table and recent distribution grid |
| Daily history, distributions | Yahoo Finance chart API, rounded adjusted market-price closes (not official NAV); recent issuer distribution totals take precedence by calendar ex-date |
| Fallback | Identity-verified SEC EDGAR N-PORT-P for holdings -> previously published data; Yahoo failure -> previously published history/events |

The HTML holdings grid is only a **10-row preview**, never a complete portfolio. The current official exports were independently decoded and the actual updater separately published all nine funds: (row counts are in `api/aam/index.json` `counts`). Source weights and cash are retained without rescaling; the export lists a security once per SEDOL (PFLD, LODI), so rows that differ only in the SEDOL are published as one position with both SEDOLs; unavailable market values stay blank. The dependency-free XLS reader supports the observed one-sheet CFB/BIFF8 dialect and fails closed on truncation or a changed dialect instead of publishing partial rows.

SEC trust registrant **ETF Series Solutions, CIK 0001540305** is not itself a fund identity. SEC EDGAR N-PORT-P is used only when the official export is unavailable, `EDGAR_FALLBACK` is on, the filing names the fund's own series (a fund not yet in SEC's ticker table: the exact fund name within the trust's own filings) and its report period is strictly newer than the published holdings (the newest report period first, read from the trust's own EDGAR folder); the previous run is the last resort. An N-PORT sheet has the same columns and row order as the export (SEDOL stays empty); identifiers are the position's own (a derivative never takes its reference security's CUSIP or ticker), a ticker is set only for a U.S. common stock traded in USD and never on two different securities (the trust files a preferred under its issuer's common ticker, so a preferred, bond or cash row keeps `-`), and a missing weight, value or share count stays empty, never `0`.

### Metrics and caveats

Official performance can be older than the NAV headline: performance is as of the last month-end (`metrics.performanceAsOf`), NAV/AUM as of the latest published date, holdings as of the export date. Published NAV returns are preferred; missing return metrics use Yahoo adjusted market prices at the same reporting date, not mislabeled NAV. A fund younger than one year (calendar anniversary of its inception, inclusive) publishes no 1-year or since-inception return, and no 3, 5 or 10-year one before those anniversaries, official or derived; the issuer's cumulative young-fund SI is preserved separately, not relabeled annualized. Dates (`Mon DD YYYY`, U.S. `MM/DD/YYYY` and ISO) are read as plain calendar text, never through the local time zone, so local runs match CI. The expense ratio (`terValue`, the `TER` filter) is the net ratio after the adviser's contractual fee waiver (CLOC 0.18%, LODI 0.15%), the gross ratio is `terGrossValue` (CLOC 0.49%, LODI 0.39%); a fund page with one ratio publishes it as both. Both SEC-yield variants remain in metadata, with unsubsidized SEC yield primary where separately published.

The actual isolated CLI acceptance used `TICKERS="SPDV PFLD CLOC" VERBOSE=1` twice with normal pacing and no provider skips. All three official portfolios and Yahoo histories were freshly validated; production and six unrequested entries/files were untouched. The repeat changed only PFLD's 2023-07-03 adjusted close **16.91 -> 16.92**, a Yahoo cent-boundary value variation, not timestamp churn. It was documented, not forced back to a cached value. Offline replays of identical inputs are byte-identical; timestamps are stripped recursively for write comparisons. No smoke output was copied into production.

Each fund carries a derived `metrics` object that powers the catalog columns shared with the sibling sites:

- `ytd` / `tr1y` - official YTD and 1-year returns -> *YTD Return*, *TR 1Y*
- `cagr3y` / `cagr5y` / `cagr10y` - published annualized 3Y/5Y/10Y figures -> *CAGR 3Y/5Y/10Y*
- `tr3y` / `tr5y` / `tr10y` - cumulative 3Y/5Y/10Y figures `(1 + CAGR)^n - 1` -> *TR 3Y/5Y/10Y*
- `siAnn` - since-inception annualized -> *SI Ann.*
- `dividendYield` - indicated yield (regular distributions of a year / last close), not a published trailing yield
- `dividendYieldBasis` - code for the definition behind `dividendYield`, `null` exactly when `dividendYield` is null (table below)
- `secYield` - published 30-day SEC yield (unsubsidized where separately published); `-` otherwise
- Swing metrics (shared `swing` block, the formulas of the Stocks feed) from the split-adjusted, not dividend-adjusted daily `Close` column of the published history, with the last close as the price; `null` (never `0`) when the history is too short:
  - `pctFrom52wHigh` - last close against the highest close of the last 52 weeks, in percent
  - `athPrice`, `athDate`, `athBasis` - highest close of the whole history, its date and the history it covers (`daily closes since <first date>`)
  - `pctFromAth` - last close against `athPrice`, in percent
  - `volatility1y` - annualized volatility of the last 252 daily log returns, in percent (needs 253 closes)
  - `sigmaFromMean60d` - distance of the last close from the mean of the last 60 closes, in sample standard deviations
  - `high60d`, `low60d` - highest and lowest of the last 60 closes
- Dividend metrics (shared `dividends` block, the formulas of the Stocks feed) from the Yahoo Finance dividend events of the daily chart since listing (split adjusted; the published distribution table is not), one request per fund the run updates; a failed or truncated chart keeps the published values; `null` (never `0`) when unknown:
  - `dividendRate` - the last N regular distributions (N 52, 12, 4, 2, 1 by `payFrequency`) counted back from the newest while it is within 1.5 periods of the last bar, else the regular ones of the last 12 calendar months; a special distribution (more than 3 times the usual one) is left out, a cut of a quarterly or slower payer counts at its new level
  - `dividendGrowth`, `dividendGrowth3y`, `dividendGrowth5y` - last complete calendar year against 1, 3, 5 years earlier (3 and 5 as a yearly rate), the listing year is never a base
  - `dividendStreak` - complete calendar years in a row with a higher sum
  - `dividendCut10y` - `true` when a year of the last 10 paid more than 20% less than its base year and the next year did not come back
  - `paymentsPerYear` - the regular distributions summed in `dividendRate`
  - `payFrequency` - `weekly`, `monthly`, `quarterly`, `semiannual`, `annual` or `irregular` from the calendar months of the distributions with ex-dates in the last 12 months; `null` for a fund under a year old that is not visibly monthly
- Benchmark metrics (shared `benchmark` block) against SPY and QQQ from the same Yahoo daily chart (`close` for price metrics, `adjclose` for total-return metrics), read from the same Yahoo request as the dividend metrics, plus one SPY and one QQQ chart per run; horizons start on the calendar date 1, 3, 5 or 10 years before the last bar; a failed or incomplete chart keeps the published values; `null` (never `0`) for a fund younger than the horizon:
  - `perf1y`, `perf3y`, `perf5y`, `perf10y`, `perfSi` - price return over the horizon and since listing (split adjusted, dividends not included), in percent
  - `maxDrawdown1y`, `maxDrawdown3y`, `maxDrawdown5y`, `maxDrawdown10y` - deepest fall from a running peak of the adjusted close, in percent
  - `vsSpy1y` ... `vsSpy10y`, `vsQqq1y` ... `vsQqq10y` - total-return CAGR minus the benchmark's over the same dates, in percentage points a year
  - `beta1ySpy`, `corr1ySpy`, `beta1yQqq`, `corr1yQqq` - beta and correlation of the last 252 daily log returns against the benchmark
  - `upCapture3ySpy`, `downCapture3ySpy`, `upCapture3yQqq`, `downCapture3yQqq` - upside and downside capture over the last 36 complete months, in percent
  - `relStrength3mSpy`, `relStrength3mQqq` - 3-month price return minus the benchmark's, in percentage points
  - `stressReturnSpy`, `stressBasisSpy`, `stressReturnQqq`, `stressBasisQqq` - total return during the benchmark's latest fall of 10% or more in the last 5 years, and that episode (`SPY -19% 2025-02-19 to 2025-04-08`)
  - `benchmarkAsOf` - last date the fund and SPY (else QQQ) have in common
- Price ranges (shared `price-ranges` block, the rules of the Stocks feed and of the workspace pattern `price-ranges-feed`) in `api/aam/ranges.json`, not in `index.json`: per fund the lowest and highest daily close (split adjusted, not dividend adjusted) of nine windows `1W`, `1M`, `1Q`, `6M`, `1Y`, `2Y`, `3Y`, `5Y`, `10Y`, with the last close (`close`, `asOf`) and the first one (`since`), one fund per line. Read from the same Yahoo request as the dividend metrics (no extra request). A window starts 7 days (1W) or 1 to 120 calendar months before the last close and includes that day; a window the fund is too young for is `null` in `low` and `high` (never a range since listing). A failed or truncated chart keeps the published entry, a fund without data has none, `generatedAt` moves only when a range moved
- Candles (shared `candles` block, the rules of the Stocks feed and of the workspace pattern `candles-feed`) in `api/aam/candles.json`, not in `index.json`: per fund the last three candles (the one before the previous, the previous, the current) of `D`, `W`, `M`, `Q`, `Y` by daily closes (split adjusted, not dividend adjusted; a candle is `[start, low, high, close]`, a week starts on Monday, `null` for a period without bars) and the highest close before the previous and before the current month (`ath`), with the last close (`close`, `asOf`) and the first one (`since`), one fund per line. Read from the same Yahoo request as the dividend metrics (no extra request). A failed or truncated chart keeps the published entry, a fund without data has none, `generatedAt` moves only when a candle moved
- `returnsBasis` - mandatory non-empty label of how the returns were computed: `official AAM NAV total returns (aamlive.com ...)`, the same plus a note that missing metrics are estimated from Yahoo adjusted market prices at the same reporting date, or `derived from Yahoo adjusted market-price closes (estimate)` when AAM publishes no returns; never empty or `-`
- `performanceAsOf` - mandatory ISO `YYYY-MM-DD` date the returns are as of: the performance-table date from aamlive.com, or the last Yahoo close date when derived; not the NAV date; `null` only when truly unknown

| `dividendYieldBasis` | Meaning for AAM |
| --- | --- |
| `indicated` | Updater estimate: regular distributions of a year / last close (every AAM yield today, also yields retained from a previous run) |
| `official-other` | A yield published by the provider with an unclear definition (supported by the code path, AAM publishes none today) |
| `null` | No yield available |

Codes `official-trailing-12m`, `official-distribution-rate` and `computed-trailing-12m` exist in the shared standard but are not produced for AAM.

`returnsBasis` and `performanceAsOf` are always the last two keys of `metrics` (`dividendYieldBasis` follows `dividendYieldText`); per-fund `meta.json` repeats them as `returns.derivedFrom` and `returns.performanceAsOf`.

### Update controls

| Environment variable | Default | Meaning |
| --- | --: | --- |
| `MAX_FETCHES` | `0` | Batch size: positive resumes the cursor in `api/aam/update-state.json`; `0` is a full selected pass and clears the cursor after success. The cursor is scoped to the `TICKERS` set: a `TICKERS` run keeps its own entry under `scopes` and never reads, moves or deletes the global cursor. The cursor counts funds in sorted queue order, before the AUM/TER/yield/return filters, because those filters need the fetched data. |
| `REQUEST_SLEEP` | `1` | Minimum seconds between outgoing request starts per independent lane, including retries. Keep ≥1 for live sources. |
| `CONCURRENCY` | `2` | Parallel fund workers/request lanes. Starts are independently paced, not globally serialized. |
| `HOLDINGS_PAGE_SIZE` | `250` | Rows in each generated current-holdings JSON page. |
| `HISTORY_PAGE_SIZE` | `1000` | Rows in each generated daily market-price history JSON page. |
| `MAX_RETRIES` | `2` | Integer >= 1: retries after the initial request. Only network errors and HTTP 408/425/429/5xx; exponential backoff, no 403/404 hammering. |
| `TICKERS` | all | Space-, comma- or semicolon-separated allowlist, e.g. `SPDV PFLD CLOC`; an invalid entry, or a ticker that is neither in the live catalog nor a published fund, is an error before any fund request (nothing is written). |
| `HISTORY_RANGE` | `max` | Yahoo coverage: `max` or `Ny`, applied as an explicit `period1`/`period2` request window; a window keeps the older published history (rescaled by the overlapping days, so derived returns, used only where AAM publishes none, keep their full span on one adjusted-close basis), and a window that does not join it keeps the fund as published. |
| `EDGAR_FALLBACK` | `true` | Identity-verified SEC N-PORT holdings fallback when complete official holdings are unavailable. |
| `SKIP_AAM` | `false` | Skip AAM provider calls, retain published catalog/headlines/holdings and run enabled fallbacks. |
| `SKIP_YAHOO` | `false` | Skip Yahoo requests and retain published history/dividend events. |
| `SEC_UA` | the line of `~/.config/daggerok/sec-ua` | SEC User-Agent with your contact (`<your name> <your email>`); SEC policy requires automated tools to declare one. Never in a repo file. Order: the environment variable `SEC_UA` (your shell; in the workflow the repository secret `SEC_UA`, masked, passed only to the updater step, never a workflow input), else the one line of `~/.config/daggerok/sec-ua` (outside every repo: the first run of `investments/scripts/update-data.sh` asks for it once and saves it there), else blank: no request reaches SEC EDGAR, the EDGAR fallback is skipped with one `[ notice    ]` line and the published data is kept. Redacted in logs |
| `AUM` | `:` | Net Assets min:max; each USD bound may use K/M/B/T, or nano/micro/small/mid/large presets. |
| `TER` | `:` | Gross expense ratio percentage range; strict `min:max`, `min:`, `:max`, or `:`. |
| `DIVIDEND_YIELD` | `:` | Indicated dividend-yield percentage range; colon required. |
| `SEC_YIELD` | `:` | 30-day SEC-yield percentage range (primary unsubsidized figure); colon required. |
| `PERFORMANCE_YTD` | `:` | YTD performance percentage range; annualized for 3Y+; colon required. |
| `PERFORMANCE_1Y` | `:` | 1Y performance percentage range; annualized for 3Y+; colon required. |
| `PERFORMANCE_3Y` | `:` | 3Y performance percentage range; annualized for 3Y+; colon required. |
| `PERFORMANCE_5Y` | `:` | 5Y performance percentage range; annualized for 3Y+; colon required. |
| `PERFORMANCE_10Y` | `:` | 10Y performance percentage range; annualized for 3Y+; colon required. |
| `TOTAL_RETURN_YTD` | `:` | YTD cumulative total-return percentage range; colon required. |
| `TOTAL_RETURN_1Y` | `:` | 1Y cumulative total-return percentage range; colon required. |
| `TOTAL_RETURN_3Y` | `:` | 3Y cumulative total-return percentage range; colon required. |
| `TOTAL_RETURN_5Y` | `:` | 5Y cumulative total-return percentage range; colon required. |
| `TOTAL_RETURN_10Y` | `:` | 10Y cumulative total-return percentage range; colon required. Not an individual workflow input: use `advanced`. |
| `VERBOSE` | `false` | Detailed provider/retry/fallback notices only; no change to data. Not an individual workflow input: use `advanced`, the config file or CLI environment. |
| `USE_SYSTEM_CA` | `auto` | TLS trust store: `auto` restarts the updater once with Bun's `--use-system-ca` when a request fails with an untrusted-certificate error; `true` always uses the system CA store; `false` never restarts. Not an individual workflow input: use `advanced`, the config file or the CLI environment. |

`TICKERS` combines with AUM, TER, both yield filters and all performance/total-return ranges using AND logic; it does not override them. Funds not selected for a successful update keep their prior published metadata and data files. Missing values fail bounded filters; zero/negative figures are retained. Per-fund failures are reported while other workers continue; cached data is the last resort, never replaced by an empty success. A failed batch does not advance its cursor. The run stops taking new funds after a 25-minute soft deadline (the workflow timeout is 30 minutes) and still writes `index.json`; unstarted funds keep their published state. Per fund, pages are written first, then `meta.json`, and stale pages are removed only after that; leftover `*.json.tmp` files from a killed run are deleted at the next start. `NEW FUNDS: A, B` is printed (and added to `$GITHUB_STEP_SUMMARY`) when a fund is published for the first time, also when its first read failed and a later run succeeds; `NEW FUNDS (not published yet): C` names new catalog funds whose first read failed. A catalog-only row that the live catalog no longer lists (for example an old mistyped `TICKERS` entry) is dropped. CLI failures return nonzero. The workflow still commits after a partial run, which is safe because every fund is either fully updated or fully kept: if the AAM detail page, the holdings export (with its SEC fallback) or the Yahoo history fails for a fund that already has a complete published state, that fund keeps all its previous files, so no fresh column is ever published next to stale ones. A SEC N-PORT filing replaces published holdings only when its report date is strictly newer.

The data schedule of the workflow: it starts every workday at 8:15, 10:07, 12:19, 14:17, 16:29, 19:18 and 22:20, and on Saturday at 8:15 New York time, minutes computed for this repo from measured run times so that the data apps sharing a source start one after another instead of all at once. `scripts/slot-guard.ts` lets one successful run serve a slot (from one planned start to the next, read from the workflow's own cron lines): a late or second automatic start (the schedule, or a dispatch with `advanced` `{"starter":"..."}`) ends green in seconds, a manual run always runs.

### Examples

```bash
./scripts/update-data.ts -l 3   # for tests: 3 funds, same as MAX_FETCHES=3
MAX_FETCHES=10 ./scripts/update-data.ts
TICKERS="SPDV PFLD CLOC" ./scripts/update-data.ts
AUM="1B:" TER=":0.5" ./scripts/update-data.ts
PERFORMANCE_1Y="15:" ./scripts/update-data.ts
```

## TypeScript and verification

The browser app lives in `src/`: `index.html` carries the markup and the theme bootstrap, `main.tsx` is the TypeScript app and `index.css` holds Tailwind v4 and the component styles. Parcel bundles them into `dist/` with `bun run build`, and `.github/workflows/github-pages.yml` deploys `dist/` to GitHub Pages - no `tsconfig.json` needed. Bun runs the updater TypeScript out of the box.

Verification before every publish:

```bash
bun install --frozen-lockfile
bun test
bun build --target=bun scripts/update-data.ts --outfile=/dev/null
git diff --check
```

The README controls table, the config file, `CONTROL_NAMES`, `--help` output and the workflow inputs are kept in sync by the offline tests in `scripts/update-data.test.ts`.

## Brands table

| Brand | Where to get the data |
| --- | --- |
| **AAM** | [aamlive.com](https://www.aamlive.com/ETF) \| [AAM](https://daggerok.github.io/AAM/) |
| **abrdn (Aberdeen)** | [aberdeeninvestments.com](https://www.aberdeeninvestments.com/en-us/investor/funds/etfs) \| [aberdeen](https://daggerok.github.io/aberdeen/) |
| **Amplify** | [amplifyetfs.com](https://amplifyetfs.com/) \| [Amplify](https://daggerok.github.io/Amplify/) |
| **ARK Invest** | [ark-funds.com](https://www.ark-funds.com/our-etfs/) \| [ARK](https://daggerok.github.io/ARK/) |
| **Capital Group** | [capitalgroup.com](https://www.capitalgroup.com/advisor/investments/exchange-traded-funds.html) \| [Capital-Group](https://daggerok.github.io/Capital-Group/) |
| **Fidelity** | [fidelity.com](https://www.fidelity.com/etfs) \| [Fidelity](https://daggerok.github.io/Fidelity/) |
| **First Trust** | [ftportfolios.com](https://www.ftportfolios.com/Retail/etf/etflist.aspx) \| [First-Trust](https://daggerok.github.io/First-Trust/) |
| **Franklin Templeton** | [franklintempleton.com](https://www.franklintempleton.com/investments/options/exchange-traded-funds) \| [Franklin](https://daggerok.github.io/Franklin/) |
| **Global X** | [globalxetfs.com/explore](https://www.globalxetfs.com/explore) \| [Global-X](https://daggerok.github.io/Global-X/) |
| **Goldman Sachs** | [am.gs.com](https://am.gs.com/en-us/individual/funds?locale=en-us&audience=individual&sf=funds&filters=funds%7CETF&limit=100) \| [Goldman-Sachs](https://daggerok.github.io/Goldman-Sachs/) |
| **Invesco** | [invesco.com](https://www.invesco.com/us/en/financial-products/etfs.html) \| [Invesco](https://daggerok.github.io/Invesco/) |
| **iShares** | [ishares.com](https://www.ishares.com/) \| [iShares](https://daggerok.github.io/iShares/) |
| **JPMorgan** | [am.jpmorgan.com](https://am.jpmorgan.com/us/en/asset-management/adv/products/fund-explorer/etf) \| [JPMorgan](https://daggerok.github.io/JPMorgan/) |
| **NEOS** | [neosfunds.com](https://neosfunds.com/#explore-etfs) \| [Neos](https://daggerok.github.io/Neos/) |
| **Northern Trust** | [etfs.ntam.northerntrust.com](https://etfs.ntam.northerntrust.com/us/en/individual/funds) \| [Northern-Trust](https://daggerok.github.io/Northern-Trust/) |
| **Pacer ETFs** | [paceretfs.com](https://www.paceretfs.com/products/) \| [Pacer](https://daggerok.github.io/Pacer/) |
| **Parametric** | [eatonvance.com](https://www.eatonvance.com/products/etfs.html) \| [Parametric](https://daggerok.github.io/Parametric/) |
| **ProShares** | [proshares.com](https://www.proshares.com/our-etfs/find-proshares-etfs) \| [ProShares](https://daggerok.github.io/ProShares/) |
| **Schwab** | [schwabassetmanagement.com](https://www.schwabassetmanagement.com/products) \| [Schwab](https://daggerok.github.io/Schwab/) |
| **SP Funds** | [sp-funds.com](https://www.sp-funds.com/) \| [SP-Funds](https://daggerok.github.io/SP-Funds/) |
| **SPDR** | [ssga.com](https://www.ssga.com/us/en/intermediary/etfs/fund-finder) \| [SPDR](https://daggerok.github.io/SPDR/) |
| **Sprott ETFs** | [sprottetfs.com](https://sprottetfs.com/) \| [Sprott](https://daggerok.github.io/Sprott/) |
| **Tema ETFs** | [temaetfs.com](https://temaetfs.com/funds) \| [Tema](https://daggerok.github.io/Tema/) |
| **Themes ETFs** | [themesetfs.com/etfs](https://themesetfs.com/etfs) \| [Themes](https://daggerok.github.io/Themes/) |
| **VanEck** | [vaneck.com](https://www.vaneck.com/us/en/etf-mutual-fund-finder/) \| [VanEck](https://daggerok.github.io/VanEck/) |
| **Vanguard** | [investor.vanguard.com](https://investor.vanguard.com/etf/list) \| [Vanguard](https://daggerok.github.io/Vanguard/) |
| **VictoryShares** | [vcm.com VictoryShares ETFs](https://www.vcm.com/products/victoryshares-etfs/victoryshares-etfs-list) \| [VictoryShares](https://daggerok.github.io/VictoryShares/) |
| **WisdomTree** | [wisdomtree.com](https://www.wisdomtree.com/investments) \| [WisdomTree](https://daggerok.github.io/WisdomTree/) |
| **Xtrackers** | [etf.dws.com](https://etf.dws.com/en-us/etf-products/) \| [Xtrackers](https://daggerok.github.io/Xtrackers/) |

## Sibling applications

| Application | Data provider | Repository |
| --- | --- | --- |
| AAM | Official AAM catalog/detail HTML + full holdings XLS + SEC N-PORT holdings fallback + Yahoo market history/dividends | [AAM](https://github.com/daggerok/AAM) |
| abrdn (Aberdeen) | Official Aberdeen gateway + SEC N-PORT holdings fallback + Yahoo history/dividends | [aberdeen](https://github.com/daggerok/aberdeen) |
| Amplify | Amplify ETFs Firestore data feed + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [Amplify](https://github.com/daggerok/Amplify) |
| ARK Invest | ark-funds.com fund pages + overview/NAV-history/performance JSON + official daily holdings CSV + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance distributions/history fallback | [ARK](https://github.com/daggerok/ARK) |
| Capital Group | Official Capital Group fund data + SEC N-PORT holdings fallback + Yahoo history fallback | [Capital-Group](https://github.com/daggerok/Capital-Group) |
| Fidelity | SEC EDGAR N-PORT-P + Yahoo Finance | [Fidelity](https://github.com/daggerok/Fidelity) |
| First Trust | ftportfolios.com official ETF list + fund summary, holdings, distribution and price-history export pages + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history fallback | [First-Trust](https://github.com/daggerok/First-Trust) |
| Franklin Templeton | franklintempleton.com ETF listings + product pages + SEC EDGAR N-PORT-P | [Franklin](https://github.com/daggerok/Franklin) |
| Global X | globalxetfs.com Next.js catalog and fund pages + dated full-holdings CSV | [Global-X](https://github.com/daggerok/Global-X) |
| Goldman Sachs | am.gs.com fund data API (catalog, fund details, daily full holdings) + SEC EDGAR N-PORT-P holdings fallback | [Goldman-Sachs](https://github.com/daggerok/Goldman-Sachs) |
| Invesco | invesco.com fund pages and sitemap + official Invesco fund API (monthly returns, NAV, AUM, yields, daily holdings, expense ratio) + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [Invesco](https://github.com/daggerok/Invesco) |
| iShares | iShares (BlackRock) product workbooks | [iShares](https://github.com/daggerok/iShares) |
| JPMorgan | am.jpmorgan.com fund explorer + product-data JSON | [JPMorgan](https://github.com/daggerok/JPMorgan) |
| NEOS | neosfunds.com lineup table + official fund pages + daily holdings CSV | [Neos](https://github.com/daggerok/Neos) |
| Northern Trust | etfs.ntam.northerntrust.com funds list + per-fund CSV/JSON downloads | [Northern-Trust](https://github.com/daggerok/Northern-Trust) |
| Pacer ETFs | paceretfs.com product catalog and fund pages (Cloudflare WAF; r.jina.ai proxy fallback) + SEC EDGAR N-PORT-P (Pacer Funds Trust) + Yahoo Finance history/dividends | [Pacer](https://github.com/daggerok/Pacer) |
| Parametric | eatonvance.com ETF catalog and Parametric product pages + SEC EDGAR N-PORT-P holdings + Yahoo Finance history/dividends | [Parametric](https://github.com/daggerok/Parametric) |
| ProShares | proshares.com ETF finder + fund pages + official data host | [ProShares](https://github.com/daggerok/ProShares) |
| Schwab | schwabassetmanagement.com product pages + CSV exports | [Schwab](https://github.com/daggerok/Schwab) |
| SP Funds | sp-funds.com homepage catalog, fund pages and daily holdings CSV + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [SP-Funds](https://github.com/daggerok/SP-Funds) |
| SPDR | SSGA / State Street public feeds | [SPDR](https://github.com/daggerok/SPDR) |
| Sprott ETFs | sprottetfs.com fund pages + SEC EDGAR N-PORT-P (Sprott Funds Trust) + Yahoo Finance history/dividends | [Sprott](https://github.com/daggerok/Sprott) |
| Tema ETFs | Tema official fund pages + dated daily holdings CSV; SEC EDGAR N-PORT-P holdings fallback only + Yahoo Finance price/history/dividend fallback | [Tema](https://github.com/daggerok/Tema) |
| Themes ETFs | themesetfs.com catalog + daily holdings CSV + Yahoo Finance history/dividends + SEC N-PORT-P holdings fallback | [Themes](https://github.com/daggerok/Themes) |
| VanEck | vaneck.com ETF finder + product pages | [VanEck](https://github.com/daggerok/VanEck) |
| Vanguard | Vanguard product pages + SEC EDGAR N-PORT-P | [Vanguard](https://github.com/daggerok/Vanguard) |
| VictoryShares | VCM VictoryShares catalog and product JSON + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance adjusted-market-price history | [VictoryShares](https://github.com/daggerok/VictoryShares) |
| WisdomTree | WisdomTree product table + SEC EDGAR N-PORT-P + Yahoo Finance | [WisdomTree](https://github.com/daggerok/WisdomTree) |
| Xtrackers | Official DWS catalog/US sitemap + PDP/XLSX + SEC N-PORT-P holdings fallback + Yahoo Finance daily prices/history/dividends | [Xtrackers](https://github.com/daggerok/Xtrackers) |

## License

[MIT - same as all sibling ETF repositories.](./LICENSE)

AAM and the fund names/tickers referenced here are trademarks of their respective owners. This is an independent, unofficial tool; it is not affiliated with, endorsed by, or sponsored by Advisors Asset Management, Inc. All data is reproduced from AAM's own public fund pages and downloads, public SEC EDGAR filings and Yahoo Finance for research purposes. All other trademarks, including index names, are the property of their respective owners.
