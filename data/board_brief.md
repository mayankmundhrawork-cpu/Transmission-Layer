# Transmission Layer — board brief · 2026-12-26 01:27Z

data as of **2026-12-26** · 97 series · 10 red / 35 amber · 8 events surfaced (31 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.5, 1d in regime; vol-pct None, breadth-off 0.5, Markov P(high-vol) 0.11)
- [INVERTED] **safe_haven_gold** — corr20 -0.41, corr60 -0.24, last shift 2026-11-04. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-02-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.56, corr60 0.22, last shift 2026-09-25. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.06, corr60 -0.05, last shift 2026-10-28. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.89, last shift 2026-10-29. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.09, corr60 0.02, last shift 2026-10-14. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.35, corr60 0.07, last shift 2026-08-21. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.58, corr60 0.43, last shift 2026-10-27. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **2 of 88** scanned series survive multiplicity control (effective p ≤ 0.00048302054713555975)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.507** (n=1192) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.81** (n=1953) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 6.86] cross-asset · 5 series ↓
- nifty_50 [INDICES]: last 25263.65, z20 -2.93, zc -1.51, resid-z -1.67 [unexplained], 1d -1.03%, |z20|=2.93
- nifty_midcap_100 [INDICES]: last 60914.30, z20 -2.68, zc -0.88, resid-z 0.28 [quiet], 1d -0.62%, |z20|=2.68
- nifty_metal [INDICES]: last 11404.35, z20 -1.85, zc -0.24, resid-z 0.57 [quiet], 1d -0.25%, |z20|=1.85
- dyn_jiofin_bo [EQUITIES]: last 202.75, z20 -1.81, zc -0.54, resid-z 0.15 [quiet], 1d -0.73%, 1y-pct=0
- dyn_muthootfin_ns [EQUITIES]: last 2479.00, z20 -0.65, zc 0.63, resid-z 1.12 [quiet], 1d 1.20%, 1y-pct=5
- **Mechanism**: cross-asset · 5 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-26 (z-distance 1.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_bajfinance_ns (rho 0.665 via nifty_50, z -1.41, reacted); nifty_fmcg (rho 0.605 via nifty_midcap_100, z -3.55, reacted); dyn_adanient_bo (rho 0.595 via dyn_muthootfin_ns, z -1.61, reacted); nifty_it (rho 0.576 via nifty_50, z -2.15, reacted); dyn_tatatech_ns (rho 0.576 via nifty_midcap_100, z -2.42, reacted)
- Watch next: kospi (inverse) — not yet - watch; rho -0.573 vs nifty_50
- Watch next: comex_gold (co-move) — not yet - watch; rho 0.545 vs dyn_muthootfin_ns
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.524 vs dyn_muthootfin_ns
- **India receivers**: dyn_bajfinance_ns (rho 0.665, z -1.41); nifty_fmcg (rho 0.605, z -3.55); dyn_adanient_bo (rho 0.595, z -1.61); nifty_it (rho 0.576, z -2.15)
- Source: Bank Nifty prediction: Index crashes 1,000 points this week, falls below 20-DMA; check support, resistance levels — Mint Markets, 2026-12-25. https://www.livemint.com/market/stock-market-news/bank-nifty-prediction-index-crashes-1-000-points-this-week-falls-below-20-dma-check-support-resistance-levels-11798191506579.html
- Source: Top Nifty stocks of 2026: Eternal, Adani Ports, 8 others defy weakness as Nifty dips almost 4% — ET Markets, 2026-12-25. https://economictimes.indiatimes.com/markets/stocks/news/top-nifty-stocks-of-2026-eternal-adani-ports-8-others-defy-weakness-as-nifty-dips-almost-4/slideshow/137036594.cms
- Source: Metal company stocks outperform Nifty on better prospects — BusinessLine Mkts, 2026-12-24. https://www.thehindubusinessline.com/markets/metal-company-stocks-outperform-nifty-on-better-prospects/article71852433.ece
- Historical analogues: 2025-12-26 (d=1.13), 2025-07-21 (d=1.18), 2025-05-30 (d=1.39)

### [RED 6.03] natgas ↓
- natgas [COMMODITIES]: last 3.12, z20 -3.03, zc -2.94, resid-z -3.49 [unexplained], 1d -11.91%, 1-session move -11.91% ≥ 5.0%; |z20|=3.03
- **Mechanism**: natgas ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [AMBER 5.8] brent ↓
- brent [COMMODITIES]: last 87.73, z20 -0.80, zc -1.05, resid-z -1.20 [quiet], 1d -3.22%, 1-session move -3.22% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.449 via brent, z -1.81, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.758 vs brent, historically leads by 5d
- **India receivers**: dyn_jiofin_bo (rho -0.449, z -1.81)
- Source: Can Nigeria Become an Oil Powerhouse and a Clean Energy Leader? — OilPrice, 2026-12-25. https://oilprice.com/Energy/Energy-General/Can-Nigeria-Become-an-Oil-Powerhouse-and-a-Clean-Energy-Leader.html
- Source: Upcoming PSU dividend record dates next week, Dec 28-Jan 1 : Indian Oil, IRCON, RVNL and IRCTC - Amount, stock returns — Mint Markets, 2026-12-25. https://www.livemint.com/market/stock-market-news/upcoming-psu-dividend-record-dates-next-week-dec-28-jan-1-indian-oil-ircon-rvnl-and-irctc-amount-stock-returns-11798213348877.html
- Source: India’s oil demand likely to grow by 410,000 barrels/day in 2027: OPEC — BusinessLine Mkts, 2026-12-25. https://www.thehindubusinessline.com/markets/commodities/indias-oil-demand-likely-to-grow-by-410000-barrelsday-in-2027-opec/article71856712.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 5.36] cross-asset · 3 series ↑
- vix [INDICES]: last 14.82, z20 -2.04, zc -0.58, resid-z n/a [quiet], 1d -5.48%, |z20|=2.04
- nasdaq_100 [INDICES]: last 28011.60, z20 1.62, zc 0.26, resid-z -1.32 [quiet], 1d 0.53%, |z20|=1.62
- ust_2y [RATES]: last 4.85, z20 1.18, zc -0.16, resid-z 0.10 [quiet], 1d -0.21%, 1y-pct=96
- **Mechanism**: cross-asset · 3 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-18 (z-distance 0.18).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (inverse) — not yet - watch; rho -0.858 vs vix, historically leads by 1d
- Watch next: dyn_nvda (inverse) — not yet - watch; rho -0.681 vs vix, historically leads by 4d
- Watch next: ust_10y (co-move) — not yet - watch; rho 0.871 vs ust_2y
- Watch next: tips_10y_real (co-move) — not yet - watch; rho 0.861 vs ust_2y
- Watch next: dyn_bond (inverse) — not yet - watch; rho -0.854 vs ust_2y
- Source: US Markets: Christmas Stock market holiday today or not? Check NYSE, Nasdaq official calendar - know schedule — Mint Markets, 2026-12-25. https://www.livemint.com/market/stock-market-news/us-markets-christmas-stock-market-holiday-today-or-not-check-nyse-nasdaq-official-calendar-know-schedule-11798174015724.html
- Source: US Markets: Xerox shares jump 172% in 6 sessions! What's behind this explosive rally in Nasdaq stock? Explained — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/us-markets-xerox-shares-pop-172-in-6-sessions-whats-behind-this-explosive-rally-in-nasdaq-listed-stock-explained-11798125384343.html
- Historical analogues: 2026-05-18 (d=0.18), 2026-05-05 (d=0.34), 2025-05-21 (d=0.4)

### [RED 4.98] dyn_cartrade_ns ↓
- dyn_cartrade_ns [EQUITIES]: last 2331.00, z20 -4.98, zc -1.50, resid-z -1.27 [moved], 1d -4.95%, |z20|=4.98
- **Mechanism**: dyn_cartrade_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_fmcg (rho 0.366 via dyn_cartrade_ns, z -3.55, reacted)
- **India receivers**: nifty_fmcg (rho 0.366, z -3.55)
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-13 (d=0.0), 2025-07-18 (d=0.01)

### [RED 4.59] shanghai_comp ↓
- shanghai_comp [INDICES]: last 3561.19, z20 -2.59, zc -0.89, resid-z 0.09 [quiet], 1d -0.63%, |z20|=2.59; 1y-pct=2
- **Mechanism**: shanghai_comp ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-06-18 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.468 via shanghai_comp, z -0.02, quiet); dyn_muthootfin_ns (rho 0.406 via shanghai_comp, z -0.65, quiet); nifty_50 (rho -0.364 via shanghai_comp, z -2.93, reacted)
- Watch next: nikkei_225 (co-move) — not yet - watch; rho 0.526 vs shanghai_comp, historically leads by 2d
- Watch next: kospi (co-move) — not yet - watch; rho 0.588 vs shanghai_comp
- **India receivers**: midcap_largecap_ratio (rho 0.468, z -0.02); dyn_muthootfin_ns (rho 0.406, z -0.65); nifty_50 (rho -0.364, z -2.93)
- Source: China Stocks Erase Rally Sparked by Authorities’ Rare Midday Vow — Mint Markets, 2026-12-25. https://www.livemint.com/market/china-stocks-erase-rally-sparked-by-authorities-rare-midday-vow-11798177918086.html
- Historical analogues: 2026-06-18 (d=0.0), 2025-12-19 (d=0.02), 2025-09-25 (d=0.03)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: 456% return in 1 year: Sterlite Tech bags  ₹906 cr hyperscaler order - Will optical fibre demand drive growth in 2027? — Mint Markets, 2026-12-25. https://www.livemint.com/market/stock-market-news/456-return-in-1-year-sterlite-tech-bags-rs-906-cr-hyperscaler-order-will-optical-fibre-demand-drive-growth-in-2027-11798197852374.html
- Source: Best IT stocks to buy in 2027: TCS, Infosys, HCL Tech, Coforge, others — experts suggest 10 shares for up to 16% returns — Mint Markets, 2026-12-25. https://www.livemint.com/market/stock-market-news/best-it-stocks-to-buy-in-2027-tcs-infosys-hcl-tech-coforge-others-experts-suggest-10-shares-for-up-to-16-returns-11798190516810.html
- Source: Japan's Nikkei falls as tech stocks mirror Wall Street losses — ET Markets, 2026-12-25. https://economictimes.indiatimes.com/markets/us-stocks/news/japans-nikkei-falls-as-tech-stocks-mirror-wall-street-losses/articleshow/137032212.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.48] dyn_301077_sz ↓
- dyn_301077_sz [EQUITIES]: last 18.47, z20 -2.48, zc -1.54, resid-z -0.34 [moved], 1d -3.95%, |z20|=2.48; 1y-pct=2
- **Mechanism**: dyn_301077_sz ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-06-18 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_indusindbk_bo (rho -0.475 via dyn_301077_sz, z 1.89, reacted); dyn_havells_ns (rho -0.405 via dyn_301077_sz, z -2.49, reacted); nifty_50 (rho -0.399 via dyn_301077_sz, z -2.93, reacted); dyn_jiofin_bo (rho -0.358 via dyn_301077_sz, z -1.81, reacted)
- **India receivers**: dyn_indusindbk_bo (rho -0.475, z 1.89); dyn_havells_ns (rho -0.405, z -2.49); nifty_50 (rho -0.399, z -2.93); dyn_jiofin_bo (rho -0.358, z -1.81)
- Source: China Stocks Erase Rally Sparked by Authorities’ Rare Midday Vow — Mint Markets, 2026-12-25. https://www.livemint.com/market/china-stocks-erase-rally-sparked-by-authorities-rare-midday-vow-11798177918086.html
- Historical analogues: 2026-06-18 (d=0.0), 2026-03-30 (d=0.02), 2026-06-03 (d=0.03)

## Watchlist (below surfacing floor)
dyn_tatatech_ns ↓ (4.42), dyn_coalindia_ns ↓ (4.17), dyn_chkp ↑ (4.02), commodities · 2 series ↓ (3.67), indices · 3 series ↑ (3.62), nifty_fmcg ↓ (3.55), gold_silver_ratio ↓ (3.05), dyn_eternal_ns ↑ (2.89), dyn_boschltd_ns ↑ (2.79), dyn_glo_pa ↑ (2.76), dyn_motilalofs_bo ↑ (2.75), dyn_havells_ns ↓ (2.49)

## India macro
- nifty_50: 25263.6504 (1d -1.03%, z20 -2.93, flag red)
- nifty_midcap_100: 60914.3008 (1d -0.62%, z20 -2.68, flag red)
- usd_inr: 92.9300 (1d 0.09%, z20 1.43, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4111 (1d 0.41%, z20 -0.02, flag none)
- Next India prints: NSDL FPI flows T-2d · IMD weekly rainfall T-2d · RBI Weekly Statistical Supplement T-6d · Kharif sowing data T-6d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 68.0 — "The near 94,000-crore cushion to India's FPI sell-off"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 64.8 — "The near 94,000-crore cushion to India's FPI sell-off"
- INOXINDIA.NS (INOX INDIA LIMITED) score 64.8 — "The near 94,000-crore cushion to India's FPI sell-off"
- INDIANB.NS (INDIAN BANK) score 42.5 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- BAC (Bank of America Corporation) score 33.8 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- CHKP (Check Point Software Technolog) score 32.9 — "Ashish Kacholia portfolio shares: Ace investor adds these 4 new stocks in 2026 - Do you ow"
- HDB (HDFC Bank Limited) score 31.7 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 31.1 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- IDBI.NS (IDBI BANK LIMITED) score 31.0 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 31.0 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- TECHM.NS (TECH MAHINDRA LIMITED) score 29.5 — "456% return in 1 year: Sterlite Tech bags  ₹906 cr hyperscaler order - Will optical fibre "
- CARTRADE.NS (CARTRADE TECH LIMITED) score 28.8 — "456% return in 1 year: Sterlite Tech bags  ₹906 cr hyperscaler order - Will optical fibre "
- TECH (Bio-Techne Corp) score 28.8 — "456% return in 1 year: Sterlite Tech bags  ₹906 cr hyperscaler order - Will optical fibre "
- TGT (Target Corporation) score 23.4 — "RR Kabel shares fall 38% in 3 months - Is cable stock a value buy now? Choice sees 50% ret"
- 301077.SZ (CHINASTARS) score 21.7 — "China's yuan weakens as US chip curbs threaten renewed trade tensions"
- OHI (Omega Healthcare Investors, In) score 19.6 — "Stock market holidays in 2027: No extra day off for investors as 9 trading holidays fall o"
- NVDA (NVIDIA Corporation) score 17.3 — "US markets today: Anthropic vs Nvidia vs Broadcom vs AMD: Which AI chip stock to buy amid "
- BOND (PIMCO Active Bond Exchange-Tra) score 15.3 — "Corporate bond issuances may not be met with adequate demand"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 13.8 — "Can Nigeria Become an Oil Powerhouse and a Clean Energy Leader?"
- LTH (Life Time Group Holdings, Inc.) score 13.6 — "Japan’s Nuclear Comeback Is Running Out of Time"
- COIN (Coinbase Global, Inc.) score 13.2 — "Global investors return to Indian financial stocks, favour banks over NBFCs: Nuvama"
- BLLN (BillionToOne, Inc.) score 12.4 — "Carlyle-backed Quest Global files for $1.2 billion IPO"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 11.1 — "US markets today: Anthropic vs Nvidia vs Broadcom vs AMD: Which AI chip stock to buy amid "
- GLO.PA (GL Events) score 8.4 — "SEBI proposes wider automated trading curbs to prevent insider trading"
- JIOFIN.BO (Jio Financial Services Limited) score 8.1 — "Global investors return to Indian financial stocks, favour banks over NBFCs: Nuvama"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 7.3 — "Top Nifty stocks of 2026: Eternal, Adani Ports, 8 others defy weakness as Nifty dips almos"
- TATASTEEL.BO (TATA STEEL LTD.) score 6.3 — "Tata Sons shareholding: Tata Steel, Tata Chemicals, TMPV, Tata Power, Tata Investment and "
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.1 — "Stock to buy for long term: 5 reasons why Jefferies is bullish on AU Small Finance Bank; c"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 5.7 — "Stock to buy for long term: 5 reasons why Jefferies is bullish on AU Small Finance Bank; c"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.1 — "Last dividend shares of 2026: RVNL vs IRCON - Which railway PSU stock to buy before record"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 4.9 — "Tata Sons shareholding: Tata Steel, Tata Chemicals, TMPV, Tata Power, Tata Investment and "
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 4.9 — "Tata Sons shareholding: Tata Steel, Tata Chemicals, TMPV, Tata Power, Tata Investment and "
- JUSTDIAL.BO (JUST DIAL LTD.) score 4.2 — "‘I’m no Warren Buffett’: I just sold a property for $2.5 million. How do I replace the $15"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 4.2 — "Nvidia to overhaul compliance, says CEO Jensen Huang"
- MOTILALOFS.BO (MOTILAL OSWAL FINANCIAL SERVIC) score 3.2 — "IT Q3 preview: Where Motilal Oswal sees growth, margin pressure and value in tech stocks"
- JEF (Jefferies Financial Group Inc.) score 2.9 — "Stock to buy for long term: 5 reasons why Jefferies is bullish on AU Small Finance Bank; c"
- MU (Micron Technology, Inc.) score 2.8 — "Dow Jones Highlights: US stocks extend rally for third day as Micron drags on chipmakers"
- ETERNAL.NS (ETERNAL LIMITED) score 2.5 — "Top Nifty stocks of 2026: Eternal, Adani Ports, 8 others defy weakness as Nifty dips almos"
- BOSCHLTD.NS (BOSCH LIMITED) score 1.8 — "Bosch among 3 stocks closed crossing above VWAP. Do you own any?"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.0 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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