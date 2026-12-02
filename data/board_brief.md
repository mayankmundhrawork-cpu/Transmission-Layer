# Transmission Layer — board brief · 2026-12-02 05:44Z

data as of **2026-12-02** · 97 series · 8 red / 28 amber · 8 events surfaced (25 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.587, 1d in regime; vol-pct 0.674, breadth-off 0.5, Markov P(high-vol) 0.09)
- [WEAK] **safe_haven_gold** — corr20 -0.16, corr60 -0.26, last shift 2026-09-09. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.3, corr60 0.22, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.06, corr60 0.0, last shift 2026-09-03. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.21, corr60 0.05, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.17, corr60 -0.01, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.36, corr60 0.38, last shift 2026-10-09. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.51** (n=1159) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.813** (n=1929) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.5** (n=16) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 6.45] corn ↑
- corn [COMMODITIES]: last 463.25, z20 4.45, zc 2.79, resid-z 0.81 [moved], 1d 3.87%, |z20|=4.45
- **Mechanism**: corn ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Corn Farmers Want More Ethanol in Your Gas. Refiners Say You'll Pay for It — OilPrice, 2026-11-30. https://oilprice.com/Alternative-Energy/Biofuels/Corn-Farmers-Want-More-Ethanol-in-Your-Gas-Refiners-Say-Youll-Pay-for-It.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-21 (d=0.01), 2025-12-31 (d=0.02)

### [AMBER 5.48] brent ↓
- brent [COMMODITIES]: last 92.60, z20 -0.48, zc -0.82, resid-z 0.02 [quiet], 1d -2.31%, 1-session move -2.31% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wti (co-move) — not yet - watch; rho 0.624 vs brent, historically leads by 5d
- Watch next: dyn_gs (inverse) — not yet - watch; rho -0.529 vs brent
- Source: Crude oil futures extend gains on reports of more attacks on vessels in Strait of Hormuz — BusinessLine Mkts, 2026-12-02. https://www.thehindubusinessline.com/markets/commodities/crude-oil-futures-extend-gains-on-reports-of-more-attacks-on-vessels-in-strait-of-hormuz/article71767806.ece
- Source: Sensex sinks 1,000 points as crude, US yields rise; Warren Buffett’s legacy in focus — BusinessLine Mkts, 2026-12-02. https://www.thehindubusinessline.com/markets/sensex-sinks-1000-points-as-crude-us-yields-rise-warren-buffetts-legacy-in-focus/article71767818.ece
- Source: Indian shares set for a muted start as higher crude, US yields weigh — Mint Markets, 2026-12-02. https://www.livemint.com/market/stock-market-news/indian-shares-set-for-a-muted-start-as-higher-crude-us-yields-weigh-11796180073814.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 5.17] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 3.17, zc 1.09, resid-z -0.41 [quiet], 1d 0.15%, |z20|=3.17; 1y-pct=100
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_coalindia_ns (rho 0.52 via dyn_tech, z -0.46, quiet)
- Watch next: dyn_coalindia_ns (co-move) — not yet - watch; rho 0.52 vs dyn_tech, historically leads by 3d
- **India receivers**: dyn_coalindia_ns (rho 0.52, z -0.46)
- Source: Big Tech's Fusion Bet Gets a Reality Check From a Swiss Plasma Model — OilPrice, 2026-12-01. https://oilprice.com/Alternative-Energy/Nuclear-Power/Big-Techs-Fusion-Bet-Gets-a-Reality-Check-From-a-Swiss-Plasma-Model.html
- Source: VA Tech Wabag: Looking beyond the Saudi order cancellation — Mint Markets, 2026-12-01. https://www.livemint.com/market/mark-to-market/va-tech-wabag-share-price-falls-saudi-desalination-order-cancelled-11796107944569.html
- Source: Travelstack Tech to float ₹663-cr IPO on Dec 4 — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/markets/stock-markets/travelstack-tech-to-float-663-cr-ipo-on-dec-4/article71763838.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [RED 4.94] dyn_4417_t ↑
- dyn_4417_t [EQUITIES]: last 8500.00, z20 2.94, zc 0.03, resid-z -0.32 [quiet], 1d 0.12%, |z20|=2.94; 1y-pct=100
- **Mechanism**: dyn_4417_t ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Best Gautam Adani stock to buy: Adani Green Energy, Adani Power to Adani Ports — which is better? Experts' views, target — Mint Markets, 2026-12-01. https://www.livemint.com/market/stock-market-news/best-gautam-adani-stock-to-buy-adani-green-energy-adani-power-to-adani-ports-which-is-better-experts-views-target-11796112289063.html
- Source: Small-cap dredging stock jumps 9% despite Sensex, Nifty fall; do you own? Experts' views, target price, stop-loss — Mint Markets, 2026-12-01. https://www.livemint.com/market/stock-market-news/smallcap-stock-dredging-corporation-of-india-jumps-9-despite-sensex-nifty-fall-do-you-own-11796111535586.html
- Source: Gold price forecast: Jefferies, Goldman Sachs, UBS: What global experts predicting for yellow metal? Targets, rationale — Mint Markets, 2026-12-01. https://www.livemint.com/market/commodities/gold-price-forecast-jefferies-goldman-sachs-ubs-what-global-experts-predicting-for-yellow-metal-targets-rationale-11796112437010.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [AMBER 4.48] usd_jpy ↑
- usd_jpy [FX]: last 160.69, z20 2.48, zc 1.64, resid-z -0.14 [moved], 1d 0.68%, |z20|=2.48
- **Mechanism**: usd_jpy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.55 via usd_jpy, z -0.31, quiet); dyn_kaynes_ns (rho 0.397 via usd_jpy, z -1.29, reacted)
- Watch next: midcap_largecap_ratio (co-move) — not yet - watch; rho 0.55 vs usd_jpy
- **India receivers**: midcap_largecap_ratio (rho 0.55, z -0.31); dyn_kaynes_ns (rho 0.397, z -1.29)
- Source: Global Market Today: Asian equities advance on AI rally, yen weakens — ET Markets, 2026-12-02. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-equities-advance-on-ai-rally-yen-weakens/articleshow/136353633.cms
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-12 (d=0.0), 2025-07-30 (d=0.01)

### [AMBER 4.45] fx · 2 series ↓
- eur_usd [FX]: last 1.09, z20 -1.62, zc -0.49, resid-z -1.08 [quiet], 1d -0.18%, |z20|=1.62; 1y-pct=0
- gbp_usd [FX]: last 1.30, z20 -1.43, zc -0.48, resid-z -0.93 [quiet], 1d -0.18%, 1y-pct=0
- **Mechanism**: fx · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Euro zone inflation eases from three-year high — but rate hike still looms — CNBC Economy, 2026-12-01. https://www.cnbc.com/2026/12/01/euro-zone-inflation-interest-rates.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-06 (d=0.12), 2025-08-15 (d=0.3)

### [RED 4.18] cross-asset · 3 series ↓
- comex_gold [COMMODITIES]: last 3632.60, z20 -0.87, zc 0.07, resid-z -0.31 [quiet], 1d 0.14%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 43.56, z20 -0.68, zc 0.49, resid-z 0.80 [quiet], 1d 1.78%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 83.39, z20 0.35, zc n/a, resid-z n/a [quiet], 1d -1.62%, 1y-pct=96
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.587 via comex_gold, z -1.28, reacted)
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.565 vs comex_gold, historically leads by 4d
- Watch next: dyn_coin (co-move) — not yet - watch; rho 0.536 vs comex_silver, historically leads by 5d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.508 vs gold_silver_ratio, historically leads by 5d
- Watch next: dax (co-move) — not yet - watch; rho 0.566 vs comex_gold
- Watch next: stoxx_50 (co-move) — not yet - watch; rho 0.541 vs comex_gold
- **India receivers**: dyn_muthootfin_ns (rho 0.587, z -1.28)
- Source: Gold drops as dollar firms; US jobs data in focus — BusinessLine Mkts, 2026-12-02. https://www.thehindubusinessline.com/markets/gold/gold-drops-as-dollar-firms-us-jobs-data-in-focus/article71767761.ece
- Source: Gold, silver slip as dollar strengthens, Fed rate hike bets rise: Gold Silver Rates Live Updates — ET Markets, 2026-12-02. https://economictimes.indiatimes.com/markets/stocks/live-blog/live-updates-gold-rate-today-2nd-december-24k-22k-20k-18-carat-mcx-gold-silver-price-in-delhi-hyderabad-chennai-bengaluru-citywise/liveblog/136356890.cms
- Source: Gold edges lower as dollar firms, focus shifts to US jobs data — ET Markets, 2026-12-02. https://economictimes.indiatimes.com/markets/commodities/news/gold-edges-lower-as-dollar-firms-focus-shifts-to-us-jobs-data/articleshow/136354117.cms
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [RED 3.93] sofr ↑
- sofr [RATES]: last 4.03, z20 3.93, zc 0.34, resid-z 0.12 [quiet], 1d 1.26%, |z20|=3.93; 1y-pct=98
- **Mechanism**: sofr ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-06 (d=0.0), 2025-04-17 (d=0.0)

## Watchlist (below surfacing floor)
cross-asset · 2 series ↓ (3.66), dyn_aplapollo_ns ↓ (3.37), dyn_tgt ↑ (3.28), dyn_2545_tw ↓ (3.03), dyn_eternal_ns ↑ (2.79), dyn_idbi_ns ↓ (2.64), dyn_atherenerg_ns ↑ (2.59), ust_2s10s ↓ (2.56), dyn_nvda ↓ (2.49), dyn_techm_ns ↓ (2.48), dyn_justdial_bo ↑ (2.25), soybeans ↑ (2.19)

## India macro
- nifty_50: 25597.0996 (1d -1.14%, z20 0.60, flag none)
- nifty_midcap_100: 62033.3008 (1d -1.10%, z20 0.68, flag none)
- usd_inr: 92.9375 (1d 0.72%, z20 -0.75, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4235 (1d 0.05%, z20 -0.31, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI MPC decision T-2d · RBI Weekly Statistical Supplement T-2d · Kharif sowing data T-2d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 62.4 — "Indonesia’s DSI assures Indian buyers of uninterrupted palm oil trade"
- INOXINDIA.NS (INOX INDIA LIMITED) score 59.8 — "Indonesia’s DSI assures Indian buyers of uninterrupted palm oil trade"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 59.7 — "Indonesia’s DSI assures Indian buyers of uninterrupted palm oil trade"
- INDIANB.NS (INDIAN BANK) score 58.3 — "Broker’s call: Axis Bank (Buy)"
- BAC (Bank of America Corporation) score 43.6 — "Broker’s call: Axis Bank (Buy)"
- HDB (HDFC Bank Limited) score 39.5 — "Broker’s call: Axis Bank (Buy)"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 38.4 — "Broker’s call: Axis Bank (Buy)"
- IDBI.NS (IDBI BANK LIMITED) score 38.4 — "Broker’s call: Axis Bank (Buy)"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 38.4 — "Broker’s call: Axis Bank (Buy)"
- NVDA (NVIDIA Corporation) score 29.6 — "NVDA $BABA - REUTERS UNCOVERS $13.3 BILLION IN NVIDIA CHIP DEALS LINKED TO CHINA Internal "
- TECHM.NS (TECH MAHINDRA LIMITED) score 28.7 — "HCL Tech Share Price Highlights: HCL Tech Stock Price History"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 28.1 — "HCL Tech Share Price Highlights: HCL Tech Stock Price History"
- TECH (Bio-Techne Corp) score 28.1 — "HCL Tech Share Price Highlights: HCL Tech Stock Price History"
- TGT (Target Corporation) score 24.6 — "Stock to buy: Already up 30% in 6 months, why Axis Securities sees more rally in this phar"
- 301077.SZ (CHINASTARS) score 23.8 — "NVDA $BABA - REUTERS UNCOVERS $13.3 BILLION IN NVIDIA CHIP DEALS LINKED TO CHINA Internal "
- TATAELXSI.NS (TATA ELXSI LIMITED) score 21.5 — "Big development on Tata Steel-APL Apollo Tubes  ₹28k deal - How news will impact shares, s"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 21.5 — "Big development on Tata Steel-APL Apollo Tubes  ₹28k deal - How news will impact shares, s"
- BLLN (BillionToOne, Inc.) score 21.0 — "NVDA $BABA - REUTERS UNCOVERS $13.3 BILLION IN NVIDIA CHIP DEALS LINKED TO CHINA Internal "
- TATASTEEL.BO (TATA STEEL LTD.) score 20.6 — "Big development on Tata Steel-APL Apollo Tubes  ₹28k deal - How news will impact shares, s"
- OHI (Omega Healthcare Investors, In) score 19.5 — "Lenskart, Paytm, Meesho set for $593 million block deals as investors cash in"
- CHKP (Check Point Software Technolog) score 19.0 — "Grasim and Aditya Birla Capital shares in focus on Wednesday after  ₹799 crore block deal "
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 18.4 — "Russia Targets Ukraine’s Energy Grid as Ceasefire Diplomacy Continues"
- COIN (Coinbase Global, Inc.) score 18.1 — "Bajaj Life launches global equity fund tracking S&P Global 100"
- LTH (Life Time Group Holdings, Inc.) score 15.1 — "SEBI eyes three-day listing timeline for REITs, InvITs"
- BOND (PIMCO Active Bond Exchange-Tra) score 14.7 — "Indian bonds inch up in thin trade ahead of RBI meet"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 12.9 — "US firms use Chinese AI, Jensen Huang’s return, new tariffs: 7 US-China relations reads"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.5 — "Health stock close to 52-week high jumps despite stock market crash; what's driving the ra"
- BZ=F (Brent Crude Oil Last Day Finan) score 7.7 — "ANT - ANTHROPIC SURGES 9%, RECLAIMS $100 Anthropic shares climbed to $100.44, on track for"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 7.6 — "Bajaj Life launches global equity fund tracking S&P Global 100"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.6 — "FRANCE'S LARGEST COMPANIES ARE BORROWING MORE CHEAPLY THAN THE GOVERNMENT Around 38% of ou"
- META (Meta) score 6.2 — "Gold price forecast: Jefferies, Goldman Sachs, UBS: What global experts predicting for yel"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.0 — "Adani Ent Share Price Live Updates: Adani Ent. Stock Price History"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 4.9 — "Binance widens stock trading in push into traditional finance"
- GS (Goldman Sachs Group, Inc. (The) score 4.3 — "Goldman’s New AI Trade: Buy SpaceX Chip Debt, Sell Data Centers"
- JIOFIN.BO (Jio Financial Services Limited) score 4.3 — "Best 3 stocks to buy under  ₹200: NCC, Geojit Financial, Patel Engineering shares by Mehul"
- MS (Morgan Stanley) score 3.3 — "Morgan Stanley Sees Asean Stock Opportunity Despite US Chip Curb"
- CRWV (CoreWeave, Inc.) score 2.9 — "AI stocks crash: CoreWeave, SoftBank and SK Hynix plunge up to 69% from peaks"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.5 — "APL Apollo share price jumps 5%, Tata Steel down 1% as deal revised: Should you buy the st"
- ETERNAL.NS (ETERNAL LIMITED) score 1.8 — "Market Trading Guide: Eternal, Airtel among 5 stock recommendations to buy for Tuesday"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.3 — "Tech Query: ICICI Bank, Gujarat Energy, Kaynes Technology Limited, Cochin Shipyard — What "

---
## Appendix — how every statistic in this brief is computed

**z20 (primary z-score).** For a series with daily observations x:
`z20 = (x_today − mean(x_prev20)) / std(x_prev20)`
where `x_prev20` is the 20 most recent observations STRICTLY BEFORE today
(the window excludes today, so today's move is measured against yesterday's
baseline) and std is the population standard deviation (ddof=0). Computed on
LEVELS, not returns. `z60` is identical with a 60-observation window.
A series needs the full prior window; otherwise z is n/a.

**1-year percentile (pct_1y).** Over the trailing window of up to 252
observations INCLUDING today (n = actual observations available, min 20):
`pct_1y = 100 × (count of window values strictly below today) / n`.
0 = lowest of the year, 100 = highest. (The Patterns query engine uses a
rank-based variant that treats ties by average rank — equivalent in
practice.)

**1d% / 5d%.** Simple percent change vs the observation 1 (resp. 5) trading
observations ago: `100 × (x_today/x_prev − 1)`. Reported as n/a when the
prior value is ~0 (zero-crossing spreads like 2s10s).

**Flag thresholds.**
- amber: |z20| ≥ 1.5 (backbone) or ≥ 2.0 (news-admitted names), OR pct_1y ≤5
  or ≥95, OR a named framework trigger (e.g. WTI/Brent 1-session ≥1.5%,
  TIPS 1-day ≥5bp, VIX 1-session ≥15%, gold/silver ratio >85 or <75).
- red: |z20| ≥ 2.5, OR framework trigger with |z20| above the amber bar.
- Series with <30 observations never flag (sparse guard).
- Data hygiene: an isolated print deviating >15% from BOTH neighbours in the
  same direction (spike-and-revert) is replaced by the neighbour mean before
  any statistic is computed (VIX exempt — that pattern is its signal).

**Events.** Flagged series are clustered when their 60-day daily-return
correlation satisfies |ρ| ≥ 0.65 AND today's moves are consistent with ρ's
sign. Event score = (strongest member's engine score, i.e. |z20| + 3 if a
framework trigger fired) + 1.2·ln(n_members) + 2 if corroborating news is
attached. Events surface only above a floor of 3.2, max 8 cards; the rest
are suppressed to the watchlist.

**Correlations / lead-lag (rho in "India receivers" and "watch next").**
Pearson correlation of daily percent-change returns over trailing 60d
(rho60) and 252d (rho252) windows; pairs kept at |ρ| ≥ 0.35. "Leads by k
days" means corr(return_A at t−k, return_B at t) over the 252d window is
the strongest lagged relationship, k ∈ 1..5. A "receiver/laggard" is a
correlated instrument whose own |z20| < 1.0 (it has not yet moved).

**Historical analogues.** Nearest past dates by Euclidean distance between
today's member z20 vector and every historical date's vector (last 10
sessions excluded, episodes ≥5 sessions apart). Aftermath stats are the
median/hit-rate of forward percent changes +5 and +20 observations after
each analogue date.

**zc (vol-conditional return z).** `zc = r_today / sigma_EWMA(t|t-1)` where
sigma is the RiskMetrics EWMA (lambda 0.94) of squared returns strictly
before today; GARCH(1,1) refines the latest sigma when the fit converges.
This is the "unusual" gate: it sees a 2-sigma move in a quiet regime that
the 20-day levels-z drowns. Daily series only.

**resid_z (unexplained z).** Rolling 60d OLS of the instrument's returns on
its configured factor block (betas from the window ending t-1 applied to
today's factor returns). `resid = actual − predicted`; resid_z = resid vs
the std of the prior 60 residuals. Large raw move + small resid_z = PRICED
(factors explain it); large resid_z = genuinely unexplained. Move labels:
priced / unexplained / moved / quiet per these thresholds (1.5/1.0, r2>=.25).

**Assumption statuses.** Each standing prior (safe-haven gold, oil->INR,
etc.) is scored live: VALID = 20d AND 60d return corr clear (|corr|>=0.25)
in the expected sign; INVERTED = clearly wrong sign on 20d or the contra
check fires (e.g. gold trading WITH nifty); WEAK = neither clear;
INSUFFICIENT_DATA = too few paired observations. Change-point dates mark
the last shift of the 60d rolling correlation (PELT/rbf). Co-occurrence
escalation and thesis mechanisms are gated on these statuses.

**Regime.** Rules-based risk-on/off score = mean(vol 1y-percentile,
share of equity indices below 50DMA, sign-scaled 20d equity-rates corr);
RISK_OFF >= 0.6, RISK_ON <= 0.35. Markov 2-state switching-variance
P(high-vol) reported as corroborating evidence, never as a gate.

**Data.** Daily closes: yfinance (indices/FX/commodities/equities/crypto)
and FRED (rates/credit/India macro), ~2 years of history, refreshed every
2h on weekdays with an intraday provisional last price that the official
close later overwrites. All statistics use this daily series — intraday
prints enter as today's provisional observation.

---
## How to use this brief (instruction to the assistant)
You are helping draft a macro article for an audience of Indian market
practitioners. Work ONLY from the data above — never invent numbers.
Priorities: (1) the event-to-price gap — what the news implies that price
has not yet reflected; (2) the transmission chain into Indian instruments,
using the INDIA lines and laggards; (3) historical precedent where given.
A sceptical 'no gap here' is a valid conclusion. Cite specifics (levels,
z-scores, dates) from the brief. The owner's hypotheses and journal intents
show what they are already thinking — engage with them directly.