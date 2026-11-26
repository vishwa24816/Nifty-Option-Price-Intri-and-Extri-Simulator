# Nifty Option Price Simulator (Intrinsic + Extrinsic)

A single-file, dependency-free option pricing simulator built around the **Black-Scholes-Merton** model. It prices 71 Nifty strikes (22,250–25,750 at 50-point intervals around a spot of 24,000), decomposes each option price into **intrinsic** and **extrinsic** (time) value, and renders a unified price-vs-strike graph plus a full sortable option chain.

> Educational tool. No market data feed, no brokerage connection, no trading.

---

## Table of contents

1. [Quick start](#quick-start)
2. [What it does](#what-it-does)
3. [Controls](#controls)
4. [The model](#the-model)
5. [Intrinsic vs extrinsic](#intrinsic-vs-extrinsic)
6. [Moneyness (ITM / ATM / OTM)](#moneyness-itm--atm--otm)
7. [Modes and views](#modes-and-views)
8. [Graph guide](#graph-guide)
9. [Implementation](#implementation)
10. [Responsive design](#responsive-design)
11. [Limitations](#limitations)

---

## Quick start

Everything is in `index.html` — no build step, no npm, no dependencies.

```powershell
# from this folder
python -m http.server 8080 --bind 127.0.0.1
```

Open <http://127.0.0.1:8080/index.html>. It also works by opening the file directly (`file://`) since there are no network calls.

---

## What it does

- Prices **both CE (calls) and PE (puts)** for 71 strikes: 35 below spot, 1 ATM, 35 above spot.
- Shows each option price split into **intrinsic value** (discounted payoff) and **extrinsic value** (remaining time value).
- Renders a unified price-vs-strike graph: CE above zero (green), PE below zero (red), with intrinsic as solid fill and extrinsic as a lighter fill.
- Provides a full option-chain table with price, intrinsic, extrinsic, Delta, Gamma, Theta, and Vega for both CE and PE, sortable on any column.
- Recomputes instantly as you change any input.

---

## Controls

| Control | Range | Default | Meaning |
|---|---|---|---|
| ATM IV | 5% – 80% | 18% | Implied volatility at the ATM strike |
| IV Smile (per 1000 pts from ATM) | 0% – 6% | 0% | Adds IV symmetrically as strikes move away from ATM: `IV = ATM IV + smile × |K−24000|/1000`. Lowest IV at ATM, rising both ways |
| Days to Expiry | 0 – 60 days | 0 | Whole calendar days |
| Intraday time | 09:30 – 15:30 (30-min steps) | 09:30 | Time of day within market hours; combined with days to get `T` |
| Risk-free rate `r` | 0% – 20% | 6% | Continuously compounded |
| Dividend yield `q` | 0% – 10% | 0% | Continuously compounded |
| Strikes each side of ATM | 5 – 35 | 35 | How many strikes appear on each side of the graph (table always shows all 71) |
| Value display | Intr + Extr / Extrinsic only | Intr + Extr | Whether the graph shows the full stacked price or only time value |
| Mode (header) | Chain Mode / Graph Mode | Graph Mode | Show only the table or only the graph |

**Time to expiry** is `T = (days × 1440 + minutes-from-midnight) / (365 × 1440)`. At the default (0 days, 09:30) that is `570 / 525600 ≈ 0.00108` years.

---

## The model

Black-Scholes-Merton with continuous dividend yield `q`:

```
d1 = [ln(S/K) + (r − q + ½σ²)T] / (σ√T)
d2 = d1 − σ√T

CE = S·e^(−qT)·N(d1) − K·e^(−rT)·N(d2)
PE = K·e^(−rT)·N(−d2) − S·e^(−qT)·N(−d1)
```

Greeks:

- **Delta** — `e^(−qT)·N(d1)` for calls, `−e^(−qT)·N(−d1)` for puts
- **Gamma** — `e^(−qT)·φ(d1) / (Sσ√T)` (same for calls and puts)
- **Theta** — per calendar day (divided by 365)
- **Vega** — per 1 percentage point of IV (divided by 100)

The normal CDF `N(x)` uses an Abramowitz–Stegun 7.1.26 error-function approximation, and PDF `φ(x) = exp(−x²/2)/√(2π)`.

---

## Intrinsic vs extrinsic

Intrinsic is the **present value of the payoff if exercised now**, not the naive undiscounted `S−K`:

```
CE intrinsic = max(0, S·e^(−qT) − K·e^(−rT))
PE intrinsic = max(0, K·e^(−rT) − S·e^(−qT))

extrinsic = price − intrinsic   (time value, always ≥ 0)
```

Why discounted? At 6% rates and 12 DTE, an undiscounted intrinsic of 1000 (strike 25,000 put) exceeds the BSM price (~974), which would make `price − intrinsic` negative and clamp to zero — misleadingly suggesting no time value. Discounting keeps extrinsic a genuine, small positive number that decays toward zero as the option goes deeper ITM.

---

## Moneyness (ITM / ATM / OTM)

With spot = 24,000:

- **Call (CE)** is ITM when **spot > strike** (strikes below 24,000).
- **Put (PE)** is ITM when **spot < strike** (strikes above 24,000).
- At 24,000 both are ATM.

Verified examples at 12 DTE / 15% IV:

| Strike | CE | PE |
|---|---|---|
| 22,250 | ~1750 (ITM) | 0 (OTM) |
| 24,000 | ~58 (ATM) | ~56 (ATM) |
| 25,750 | 0 (OTM) | ~1748 (ITM) |

The code stores separate `ceItm` and `peItm` flags — a single moneyness flag would be wrong for one of the two option types.

---

## Modes and views

- **Graph Mode** (default) — only the unified price-vs-strike chart.
- **Chain Mode** — only the 71-row option chain table. All sliders remain active, so values update live while you inspect the chain.

Click a column header in the table to sort; click again to reverse. The ATM row is highlighted.

---

## Graph guide

- **Vertical axis**: absolute price magnitude (green labels above zero for CE, red below for PE — no negative price numbers).
- **Horizontal axis**: strike price. Tick spacing adapts to the selected "strikes each side" setting.
- **Gold dashed line**: ATM / spot at 24,000.
- **CE (green, above zero)**: solid fill = intrinsic, lighter fill = extrinsic; the bright outline is total option price.
- **PE (red, below zero)**: same structure mirrored downward.
- **Extrinsic-only mode**: shows just the time-value hump, peaking at ATM and decaying toward zero at the wings.
- **Touch / hover a strike**: an amber crosshair line appears at that strike and a card shows all chain data — IV, Price, Intrinsic, Extrinsic, Delta, Gamma, Theta, Vega — for both CE and PE. Touch-drag scrubs across strikes.

---

## Implementation

One HTML file with inline CSS and a single JavaScript IIFE:

- `bsm(S, K, T, r, q, sigma, isCall)` — pricing and Greeks; handles `T ≤ 0` or `σ ≤ 0` by returning intrinsic-only values.
- `erf(x)` / `cdf(x)` / `pdf(x)` — normal distribution helpers.
- `compute()` — reads the controls, builds the 71-row dataset with a symmetric IV smile, updates labels, table, and graph.
- `renderTable()` — builds sortable rows with ATM highlighting.
- `drawChart()` — canvas renderer with adaptive padding/fonts, crosshair, and stacked areas.
- `showStrikeCard()` / `hideStrikeCard()` — crosshair and detail-card interaction (mouse + touch).

State is held in `rows`, `sortKey`, `sortDir`, `geo`, and `hoverStrike`.

---

## Responsive design

- **≤1024px (tablet)**: tighter padding, smaller text, narrower control minimums.
- **≤600px (phone)**: subtitle hidden, mode toggle on its own full-width row, controls in a scrollable two-column panel capped at 34vh, smaller legend/table text, capped tooltip, `touch-action: none` on the canvas for reliable touch scrubbing.
- **≤380px**: controls drop to one per row.
- The canvas uses smaller paddings, fonts, and wider tick spacing when its width is under 600px.

---

## Limitations

- Pure BSM: no early exercise (European-style), no discrete dividends, no skew surface beyond the symmetric smile control.
- IV is purely illustrative — the smile is linear in absolute distance from ATM, not a calibrated volatility surface.
- "Spot" is fixed at 24,000; there is no live market feed.
- Theta is per calendar day (not trading days).
- Intrinsic uses discounted payoff; exchange displays sometimes quote undiscounted intrinsic, so the split here may differ slightly from a broker's chain at longer DTEs.
