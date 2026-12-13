# Fact Sheet

How GrindURUS presents itself to investors: what a fact sheet **is** and what every published sheet **must** declare. Narrative aligns with the [Manifesto](manifesto.md) and [Overview](overview.md). Numeric evidence must cite a **complete backtest result** ([methodology](../../architecture/docs/backtest_methodology.md) §7).

---

## 1. Purpose

A fact sheet is a **short declaration** for one market window: GrindURUS vs HODL on the same capital, with params, book PnL, drawdown.

It is **NOT** a prospectus, a guarantee, or a live NAV feed. Live economics happen on-chain via GRAI distribute / claim; historical sheets cite frozen result directories.

---

## 2. How produced

| Step                       | Action                                                                                         |
| -------------------------- | ---------------------------------------------------------------------------------------------- |
| 1. Pick the story window   | One pair + calendar window (e.g. ETHUSDT Jan 2022), or a multi-window pack                     |
| 2. Run a complete instance | Same params as production intent: `quote0`, `base0`, `risk_lambda`, `loop_period`, fees/sizing |
| 3. Freeze artifacts        | Complete result: `stats.json` + `trail.csv` (not checkpoint-only)                              |
| 4. Compute metrics         | Fields in §3                                                                                   |
| 5. Version & date          | Sheet date, result path, code / config tag                                                     |

Lead with structure and excess vs HODL, show max DD next to return. Per-asset `pnl_quote` / `pnl_base` stay in native units; the headline comparison with HODL uses `total_pnl` marked to quote at `end_spot_price` over invested `capital_in` — not residual / final wallet balance, and not `capital_out − capital_in`.

---

## 3. Metrics declaration (required on every sheet)

One formula per row.

| #   | Field              | Formula                                                                                                        | Definition                                                         |
| --- | ------------------ | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| 0   | Market description | window, `start_spot_price`, `end_spot_price`, `end_spot_price/start_spot_price − 1`, regime ∈ {up, down, flat} | Window period and whether the market rose, fell, or did not change |
| 1   | Grinder params     | `risk_lambda`, `loop_period`, `drawdown`, fees/sizing, adapter                                                 | Strategy configuration used for the run                            |
| 2   | Capital in         | `capital_in = deposited_quote [+ base0·start_spot_price]`                                                      | Committed capital in quote                                         |
| 3   | Capital out        | `capital_out = mark_nav = quote + base·end_spot_price`                                                         | End mark-to-market equity in quote (HODL: all capital in base) |
| 4   | PnL quote          | `pnl_quote`                                                                                                    | Quote residual (`fetch_pnl`)                                       |
| 5   | PnL base           | `pnl_base`                                                                                                     | Base residual (`fetch_pnl`)                                        |
| 6   | Total PnL          | `total_pnl = pnl_quote + pnl_base · end_spot_price`                                                            | Earned PnL marked to quote at end spot                             |
| 7   | Total PnL%         | `total_pnl% = total_pnl / capital_in`                                                                          | Total PnL over invested `capital_in`                               |
| 8   | Drawdown           | `max_dd = min(equity / equity.cummax − 1)`                                                                     | Path max drawdown of strategy equity                               |
| 9   | HODL PnL           | `hodl_pnl = capital_out − capital_in`                                                                          | Buy-and-hold PnL on the same capital                               |
| 10  | HODL PnL%          | `hodl_pnl% = hodl_pnl / capital_in`                                                                            | Buy-and-hold return on the same capital                            |
| 11  | HODL drawdown      | `hodl_dd = min(spot / spot.cummax − 1)`                                                                        | Path max drawdown of spot (HODL equity)                            |
| 12  | Excess             | `excess = total_pnl − hodl_pnl`                                                                                | Absolute edge of GrindURUS total PnL vs HODL PnL (quote)           |
| 13  | Excess%            | `excess% = (total_pnl − hodl_pnl) / capital_in`                                                                | Relative edge vs HODL on invested `capital_in`                     |

---

## 4. Fact sheet as comparison

The published face of a fact sheet is a **side-by-side of GrindURUS vs HODL** on the same market window and the same `capital_in` — not a standalone return line.

| | GrindURUS | HODL |
| - | --------- | ---- |
| Capital in | `capital_in` | `capital_in` (same) |
| Capital out | `capital_out` | `capital_out` |
| PnL quote | `pnl_quote` | — |
| PnL base | `pnl_base` | — |
| Total PnL | `total_pnl` | `hodl_pnl` |
| Total PnL% | `total_pnl%` | `hodl_pnl%` |
| Excess | `excess` | — |
| Excess% | `excess%` | — |
| Drawdown | `max_dd` | `hodl_dd` |
| Risk profile | low / medium / high | low / medium / high |

Same window, same capital: capital path, PnL by asset, `total_pnl` **vs** `hodl_pnl`, relative edge `excess%`, drawdown, risk profile.

---

## 5. Read next

| Want | Go |
| ---- | -- |
| Beliefs | [Manifesto](manifesto.md) |
| Product map | [Overview](overview.md) |
| Forward APR band | [Indicative APR](indicative_apr.md) |
| Backtest / factsheet metrics | [Backtest methodology](../../architecture/docs/backtest_methodology.md) |
| Strategy layer | [Strategy](../protocol/grinders/strategy.md) |
