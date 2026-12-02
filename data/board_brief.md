# Transmission Layer — board brief · 2026-12-02 16:54Z

data as of **2026-12-02** · 97 series · 12 red / 26 amber · 8 events surfaced (27 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.573, 1d in regime; vol-pct 0.675, breadth-off 0.471, Markov P(high-vol) 0.03)
- [WEAK] **safe_haven_gold** — corr20 -0.17, corr60 -0.26, last shift 2026-09-09. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.32, corr60 0.23, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.06, corr60 0.0, last shift 2026-09-03. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.15, corr60 0.06, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.17, corr60 -0.01, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.37, corr60 0.37, last shift 2026-10-09. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.51** (n=1160) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.822** (n=1625) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.5** (n=16) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 6.24] corn ↑
- corn [COMMODITIES]: last 462.25, z20 4.24, zc 2.62, resid-z 2.42 [unexplained], 1d 3.64%, |z20|=4.24
- **Mechanism**: corn ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (co-move) — not yet - watch; rho 0.703 vs corn
- Source: Corn Farmers Want More Ethanol in Your Gas. Refiners Say You'll Pay for It — OilPrice, 2026-11-30. https://oilprice.com/Alternative-Energy/Biofuels/Corn-Farmers-Want-More-Ethanol-in-Your-Gas-Refiners-Say-Youll-Pay-for-It.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-21 (d=0.01), 2025-12-31 (d=0.02)

### [AMBER 5.46] brent ↓
- brent [COMMODITIES]: last 92.65, z20 -0.46, zc -0.80, resid-z -0.91 [quiet], 1d -2.26%, 1-session move -2.26% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wti (co-move) — not yet - watch; rho 0.625 vs brent, historically leads by 5d
- Watch next: dyn_gs (inverse) — not yet - watch; rho -0.528 vs brent
- Watch next: btc_usd (inverse) — not yet - watch; rho -0.515 vs brent
- Source: Buy on rumours, sell on news: Profit-booking, weak rupee, and costly crude drag markets — BusinessLine Mkts, 2026-12-02. https://www.thehindubusinessline.com/markets/buy-on-rumours-sell-on-news-profit-booking-weak-rupee-and-costly-crude-drag-markets/article71769485.ece
- Source: Brent Tops $96 as Iran Reports Two More Tanker Mine Strikes — OilPrice, 2026-12-02. https://oilprice.com/Latest-Energy-News/World-News/Brent-Tops-96-as-Iran-Reports-Two-More-Tanker-Mine-Strikes.html
- Source: Oil Prices Climb Despite Crude Inventory Build — OilPrice, 2026-12-02. https://oilprice.com/Energy/Crude-Oil/Oil-Prices-Climb-Despite-Crude-Inventory-Build.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 5.17] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 3.17, zc 1.09, resid-z -0.41 [quiet], 1d 0.15%, |z20|=3.17; 1y-pct=100
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_coalindia_ns (rho 0.52 via dyn_tech, z -0.47, quiet)
- Watch next: dyn_coalindia_ns (co-move) — not yet - watch; rho 0.52 vs dyn_tech, historically leads by 3d
- **India receivers**: dyn_coalindia_ns (rho 0.52, z -0.47)
- Source: Big Tech's Fusion Bet Gets a Reality Check From a Swiss Plasma Model — OilPrice, 2026-12-01. https://oilprice.com/Alternative-Energy/Nuclear-Power/Big-Techs-Fusion-Bet-Gets-a-Reality-Check-From-a-Swiss-Plasma-Model.html
- Source: VA Tech Wabag: Looking beyond the Saudi order cancellation — Mint Markets, 2026-12-01. https://www.livemint.com/market/mark-to-market/va-tech-wabag-share-price-falls-saudi-desalination-order-cancelled-11796107944569.html
- Source: Travelstack Tech to float ₹663-cr IPO on Dec 4 — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/markets/stock-markets/travelstack-tech-to-float-663-cr-ipo-on-dec-4/article71763838.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [RED 4.94] dyn_4417_t ↑
- dyn_4417_t [EQUITIES]: last 8500.00, z20 2.94, zc 0.03, resid-z -0.32 [quiet], 1d 0.12%, |z20|=2.94; 1y-pct=100
- **Mechanism**: dyn_4417_t ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Best telecom stock to buy: Vodafone Idea vs Jio Platforms vs Bharti Airtel — which is a better share? What experts say? — Mint Markets, 2026-12-02. https://www.livemint.com/market/stock-market-news/best-telecom-stock-to-buy-vodafone-idea-vs-jio-platforms-vs-bharti-airtel-which-is-a-better-share-what-experts-say-11796200559653.html
- Source: Best Gautam Adani stock to buy: Adani Green Energy, Adani Power to Adani Ports — which is better? Experts' views, target — Mint Markets, 2026-12-01. https://www.livemint.com/market/stock-market-news/best-gautam-adani-stock-to-buy-adani-green-energy-adani-power-to-adani-ports-which-is-better-experts-views-target-11796112289063.html
- Source: Small-cap dredging stock jumps 9% despite Sensex, Nifty fall; do you own? Experts' views, target price, stop-loss — Mint Markets, 2026-12-01. https://www.livemint.com/market/stock-market-news/smallcap-stock-dredging-corporation-of-india-jumps-9-despite-sensex-nifty-fall-do-you-own-11796111535586.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [RED 4.9] usd_jpy ↑
- usd_jpy [FX]: last 160.96, z20 2.90, zc 2.05, resid-z 1.50 [unexplained], 1d 0.85%, |z20|=2.90
- **Mechanism**: usd_jpy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.52 via usd_jpy, z -0.51, quiet); dyn_kaynes_ns (rho 0.395 via usd_jpy, z -1.24, reacted)
- Watch next: midcap_largecap_ratio (co-move) — not yet - watch; rho 0.52 vs usd_jpy
- **India receivers**: midcap_largecap_ratio (rho 0.52, z -0.51); dyn_kaynes_ns (rho 0.395, z -1.24)
- Source: Global Market Today: Asian equities advance on AI rally, yen weakens — ET Markets, 2026-12-02. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-equities-advance-on-ai-rally-yen-weakens/articleshow/136353633.cms
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-12 (d=0.0), 2025-07-30 (d=0.01)

### [AMBER 4.66] fx · 2 series ↓
- eur_usd [FX]: last 1.08, z20 -1.83, zc -1.08, resid-z -1.13 [quiet], 1d -0.39%, |z20|=1.83; 1y-pct=0
- gbp_usd [FX]: last 1.30, z20 -1.47, zc -0.60, resid-z -0.60 [quiet], 1d -0.23%, 1y-pct=0
- **Mechanism**: fx · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: aud_usd (co-move) — not yet - watch; rho 0.546 vs gbp_usd, historically leads by 5d
- Source: Philip R. Lane: The euro yield curve: 2026 versus 2019 — ECB press, 2026-12-02. https://www.ecb.europa.eu//press/key/date/2026/html/ecb.sp261202_1~29936d0754.en.html
- Source: ECB publishes new digital euro progress report — ECB press, 2026-12-02. https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261202~8d3afd2a05.en.html
- Source: Euro zone inflation eases from three-year high — but rate hike still looms — CNBC Economy, 2026-12-01. https://www.cnbc.com/2026/12/01/euro-zone-inflation-interest-rates.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-06 (d=0.12), 2025-08-15 (d=0.3)

### [RED 4.63] dxy ↑
- dxy [FX]: last 104.84, z20 1.63, zc 0.35, resid-z -0.13 [quiet], 1d 0.12%, 20d range extreme; |z20|=1.63; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.415 via dxy, z -0.47, quiet)
- Watch next: usd_brl (co-move) — not yet - watch; rho 0.165 vs dxy, historically leads by 1d
- **India receivers**: dyn_techm_ns (rho -0.415, z -0.47)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [RED 4.01] cross-asset · 3 series ↓
- comex_gold [COMMODITIES]: last 3668.30, z20 -0.69, zc 0.58, resid-z -0.31 [quiet], 1d 1.12%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 44.31, z20 -0.50, zc 0.96, resid-z 1.40 [quiet], 1d 3.53%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 82.79, z20 0.17, zc n/a, resid-z n/a [quiet], 1d -2.33%, 1y-pct=96
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.572 via comex_gold, z -1.33, reacted)
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.582 vs comex_gold, historically leads by 4d
- Watch next: dyn_coin (co-move) — not yet - watch; rho 0.531 vs comex_silver, historically leads by 5d
- Watch next: dax (co-move) — not yet - watch; rho 0.572 vs comex_gold
- Watch next: stoxx_50 (co-move) — not yet - watch; rho 0.55 vs comex_gold
- Watch next: btc_usd (co-move) — not yet - watch; rho 0.522 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.572, z -1.33)
- Source: Gold price prediction: How US Fed FOMC meeting outcome will impact precious metal rates? Right time to buy now? — Mint Markets, 2026-12-02. https://www.livemint.com/market/stock-market-news/gold-price-prediction-how-us-fed-fomc-meeting-outcome-will-impact-precious-metal-rates-right-time-to-buy-now-11796222058625.html
- Source: Gold vs Silver prices: Which one can offer better rate returns to investors? Tata Mutual Fund suggests this strategy — Mint Markets, 2026-12-02. https://www.livemint.com/market/commodities/gold-vs-silver-prices-which-one-can-offer-better-rate-returns-to-investors-tata-mutual-fund-suggests-this-strategy-11796207268672.html
- Source: Today’s Gold Rate in India December 2: Gold prices down in Coimbatore, Nagpur, Visakhapatnam, Surat, Jaipur — BusinessLine Mkts, 2026-12-02. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-coimbatore-nagpur-visakhapatnam-surat-jaipur-lucknow-chandigarh-gold-rates-other-cities-december-2-2026/article71768350.ece
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

## Watchlist (below surfacing floor)
cross-asset · 2 series ↓ (3.62), dyn_lth ↑ (3.38), usd_cny ↓ (3.34), dyn_tgt ↑ (3.34), dyn_aplapollo_ns ↓ (3.28), dyn_kaynes_ns ↓ (3.24), dyn_2545_tw ↓ (3.12), dyn_atherenerg_ns ↑ (2.94), dyn_idbi_ns ↓ (2.85), dyn_nvda ↓ (2.67), sofr ↑ (2.58), ust_2s10s ↓ (2.56)

## India macro
- nifty_50: 25670.0000 (1d -0.86%, z20 0.70, flag none)
- nifty_midcap_100: 62070.1016 (1d -1.04%, z20 0.71, flag none)
- usd_inr: 92.9700 (1d 0.76%, z20 -0.71, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4180 (1d -0.18%, z20 -0.51, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI MPC decision T-2d · RBI Weekly Statistical Supplement T-2d · Kharif sowing data T-2d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 62.0 — "Today’s Gold Rate in India December 2: Gold prices down in Delhi, Mumbai, Kolkata, Chennai"
- INOXINDIA.NS (INOX INDIA LIMITED) score 58.7 — "Today’s Gold Rate in India December 2: Gold prices down in Delhi, Mumbai, Kolkata, Chennai"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 58.6 — "Today’s Gold Rate in India December 2: Gold prices down in Delhi, Mumbai, Kolkata, Chennai"
- INDIANB.NS (INDIAN BANK) score 58.3 — "Axis Bank Share Price Live Updates: Axis Bank Stock Price History"
- BAC (Bank of America Corporation) score 45.1 — "Axis Bank Share Price Live Updates: Axis Bank Stock Price History"
- HDB (HDFC Bank Limited) score 40.5 — "Axis Bank Share Price Live Updates: Axis Bank Stock Price History"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 39.5 — "Axis Bank Share Price Live Updates: Axis Bank Stock Price History"
- IDBI.NS (IDBI BANK LIMITED) score 39.5 — "Axis Bank Share Price Live Updates: Axis Bank Stock Price History"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 39.5 — "Axis Bank Share Price Live Updates: Axis Bank Stock Price History"
- NVDA (NVIDIA Corporation) score 30.6 — "TRUMP: THINK IT'S BIG STATEMENT THAT NVIDIA'S HUANG DIDN'T THINK ALICE HUANG WAS A SPY"
- TECHM.NS (TECH MAHINDRA LIMITED) score 28.8 — "Stocks to buy: Jio, Infosys, NTPC - 3 technical picks by Ventura for up to 21% gains | Che"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 27.2 — "Stocks to buy: Jio, Infosys, NTPC - 3 technical picks by Ventura for up to 21% gains | Che"
- TECH (Bio-Techne Corp) score 27.2 — "Stocks to buy: Jio, Infosys, NTPC - 3 technical picks by Ventura for up to 21% gains | Che"
- 301077.SZ (CHINASTARS) score 25.3 — "TRUMP SAYS HUANG WANTS TO BE ABLE TO SELL CHIPS TO CHINA"
- TGT (Target Corporation) score 25.1 — "Stocks to buy: Jio, Infosys, NTPC - 3 technical picks by Ventura for up to 21% gains | Che"
- TATASTEEL.BO (TATA STEEL LTD.) score 23.5 — "JSW Steel Share Price Highlights: JSW Steel Stock Price History"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 23.3 — "Tata Steel Share Price Live Updates: Tata Steel Stock Price History"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 23.3 — "Tata Steel Share Price Live Updates: Tata Steel Stock Price History"
- BLLN (BillionToOne, Inc.) score 20.8 — "The EU’s Russian LNG Import Bill Hits $11 Billion Ahead of Ban"
- OHI (Omega Healthcare Investors, In) score 20.5 — "Encube Ethicals IPO: Ace investors RK Damani, Amansa, Enam, Tarun Jain invests  ₹170 cr in"
- CHKP (Check Point Software Technolog) score 20.1 — "Stocks to buy: Jio, Infosys, NTPC - 3 technical picks by Ventura for up to 21% gains | Che"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 17.6 — "TRUMP: THINK IT'S BIG STATEMENT THAT NVIDIA'S HUANG DIDN'T THINK ALICE HUANG WAS A SPY"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 17.5 — "U.S. House Passes Landmark Energy Permitting Reform Bill"
- COIN (Coinbase Global, Inc.) score 17.2 — "Makaibari farm takes Darjeeling tea heritage to a global fashion platform"
- LTH (Life Time Group Holdings, Inc.) score 15.6 — "RBI MPC meeting: 25 bps or 50 bps — what rate hike may Governor Sanjay Malhotra declare? C"
- BOND (PIMCO Active Bond Exchange-Tra) score 15.2 — "RBI's Jain calls for stronger repo, derivatives markets to improve bond liquidity"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.5 — "Best telecom stock to buy: Vodafone Idea vs Jio Platforms vs Bharti Airtel — which is a be"
- BZ=F (Brent Crude Oil Last Day Finan) score 8.9 — "ANT - ANTHROPIC SURPASSES IPO OPEN PRICE OF $111.5, LAST UP 5% AT $111.8"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.9 — "Bajaj Life launches global equity fund tracking S&P Global 100"
- META (Meta) score 6.5 — "Gold price prediction: How US Fed FOMC meeting outcome will impact precious metal rates? R"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.4 — "US-based FPI GQG Partners trims stake in Adani Enterprises to 3.35% by offloading 2,674,70"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 6.2 — "Apollo Hospital Share Price Highlights: Apollo Hospital Stock Price History"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.0 — "FRANCE'S LARGEST COMPANIES ARE BORROWING MORE CHEAPLY THAN THE GOVERNMENT Around 38% of ou"
- JIOFIN.BO (Jio Financial Services Limited) score 4.8 — "Christine Lagarde: Why financial literacy matters for Europe’s future"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 4.4 — "Binance widens stock trading in push into traditional finance"
- MS (Morgan Stanley) score 4.0 — "Tata Steel shares: Jefferies, CLSA, Nuvama, Morgan Stanley see up to 50% rise; should you "
- GS (Goldman Sachs Group, Inc. (The) score 3.9 — "Goldman’s New AI Trade: Buy SpaceX Chip Debt, Sell Data Centers"
- CRWV (CoreWeave, Inc.) score 2.6 — "AI stocks crash: CoreWeave, SoftBank and SK Hynix plunge up to 69% from peaks"
- ETERNAL.NS (ETERNAL LIMITED) score 1.6 — "Market Trading Guide: Eternal, Airtel among 5 stock recommendations to buy for Tuesday"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 1.3 — "Kaynes Technology among 5 stocks hitting 52-week low; shares slipped up to 16% in a month"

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