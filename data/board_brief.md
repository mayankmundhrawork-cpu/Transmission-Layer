# Transmission Layer — board brief · 2026-12-24 11:25Z

data as of **2026-12-24** · 97 series · 8 red / 37 amber · 8 events surfaced (30 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_ON** (score 0.315, 1d in regime; vol-pct 0.267, breadth-off 0.364, Markov P(high-vol) 0.254)
- [INVERTED] **safe_haven_gold** — corr20 -0.4, corr60 -0.24, last shift 2026-11-04. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-02-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.56, corr60 0.22, last shift 2026-09-25. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.05, corr60 -0.06, last shift 2026-10-28. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.89, last shift 2026-10-29. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.09, corr60 0.02, last shift 2026-10-14. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.35, corr60 0.07, last shift 2026-08-21. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.57, corr60 0.43, last shift 2026-10-27. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **2 of 87** scanned series survive multiplicity control (effective p ≤ 0.0001230343103664211)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.507** (n=1178) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.807** (n=1975) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.444** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.84] natgas ↓
- natgas [COMMODITIES]: last 3.15, z20 -2.84, zc -2.71, resid-z -0.53 [moved], 1d -10.98%, 1-session move -10.98% ≥ 5.0%; |z20|=2.84
- **Mechanism**: natgas ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: $320 Billion LNG Investment Boom Revives Oversupply Fears — OilPrice, 2026-12-23. https://oilprice.com/Energy/Natural-Gas/320-Billion-LNG-Investment-Boom-Revives-Oversupply-Fears.html
- Source: LNG Glut Pushed Back as Qatar’s Export Disruptions Drag Into 2027 — OilPrice, 2026-12-23. https://oilprice.com/Energy/Natural-Gas/LNG-Glut-Pushed-Back-as-Qatars-Export-Disruptions-Drag-Into-2027.html
- Source: European Gas Prices Jump as Two LNG Tankers Are Hit Near Hormuz — OilPrice, 2026-12-23. https://oilprice.com/Energy/Energy-General/European-Gas-Prices-Jump-as-Two-LNG-Tankers-Are-Hit-Near-Hormuz.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [RED 6.64] cross-asset · 3 series ↓
- comex_gold [COMMODITIES]: last 3657.50, z20 -0.65, zc 0.69, resid-z -0.43 [quiet], 1d 1.07%, 1y-pct=4; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 42.47, z20 -0.56, zc 0.85, resid-z 0.77 [quiet], 1d 2.43%, 1y-pct=4; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 86.12, z20 0.33, zc n/a, resid-z n/a [quiet], 1d -1.33%, GSR>85 (extreme high); 1y-pct=96
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.552 via comex_gold, z -0.65, quiet); nifty_metal (rho 0.451 via comex_gold, z -1.85, reacted)
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.639 vs comex_gold, historically leads by 1d
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.552 vs comex_gold, historically leads by 4d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.523 vs comex_silver, historically leads by 4d
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.517 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.552, z -0.65); nifty_metal (rho 0.451, z -1.85)
- Source: Gold financier stocks under pressure: Muthoot Finance, Manappuram, IIFL fall up to 35% in 2026; buy or sell? — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/gold-financier-stocks-under-pressure-muthoot-finance-manappuram-iifl-fall-up-to-35-in-2026-buy-or-sell-11798108776144.html
- Source: This bullish set-up for gold and silver has only occurred twice in 27 years. Here’s what could trigger it. — MarketWatch Top, 2026-12-24. https://www.marketwatch.com/story/this-bullish-set-up-for-gold-and-silver-has-only-occurred-twice-in-27-years-heres-what-could-trigger-it-349e1d49?mod=mw_rss_topstories
- Source: Today’s Gold Rate in India December 24: Gold prices up in Coimbatore, Nagpur, Visakhapatnam, Surat, Jaipur — BusinessLine Mkts, 2026-12-24. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-coimbatore-nagpur-visakhapatnam-surat-jaipur-lucknow-chandigarh-gold-rates-other-cities-december-24-2026/article71852075.ece
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [RED 6.34] cross-asset · 4 series ↓
- nifty_midcap_100 [INDICES]: last 60914.30, z20 -2.68, zc -0.88, resid-z 0.38 [quiet], 1d -0.62%, |z20|=2.68
- nifty_metal [INDICES]: last 11404.35, z20 -1.85, zc -0.24, resid-z 0.68 [quiet], 1d -0.25%, |z20|=1.85
- dyn_jiofin_bo [EQUITIES]: last 202.75, z20 -1.81, zc -0.54, resid-z 0.21 [quiet], 1d -0.73%, 1y-pct=0
- dyn_muthootfin_ns [EQUITIES]: last 2479.00, z20 -0.65, zc 0.63, resid-z 1.14 [quiet], 1d 1.20%, 1y-pct=5
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-23 (z-distance 0.53).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_50 (rho 0.629 via nifty_midcap_100, z -2.93, reacted); nifty_fmcg (rho 0.605 via nifty_midcap_100, z -3.55, reacted); dyn_adanient_bo (rho 0.6 via dyn_jiofin_bo, z -1.61, reacted); dyn_tatatech_ns (rho 0.594 via nifty_midcap_100, z -2.42, reacted); dyn_bajfinance_ns (rho 0.555 via dyn_jiofin_bo, z -1.41, reacted)
- Watch next: comex_gold (co-move) — not yet - watch; rho 0.552 vs dyn_muthootfin_ns
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.534 vs dyn_muthootfin_ns
- **India receivers**: nifty_50 (rho 0.629, z -2.93); nifty_fmcg (rho 0.605, z -3.55); dyn_adanient_bo (rho 0.6, z -1.61); dyn_tatatech_ns (rho 0.594, z -2.42)
- Source: Gold financier stocks under pressure: Muthoot Finance, Manappuram, IIFL fall up to 35% in 2026; buy or sell? — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/gold-financier-stocks-under-pressure-muthoot-finance-manappuram-iifl-fall-up-to-35-in-2026-buy-or-sell-11798108776144.html
- Source: Muthoot FinCorp bond issue: Get fixed return of 9.10% annually, minimum investment  ₹1,000; check rating, maturity — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/muthoot-fincorp-bond-issue-get-fixed-return-of-9-10-annually-minimum-investment-rs-1-000-check-rating-maturity-11798095411918.html
- Source: Muthoot, Manappuram, IIFL Finance: Gold loan shares rally post yesterday's dip post FM Sitharaman's gold auction remarks — Mint Markets, 2026-12-23. https://www.livemint.com/market/stock-market-news/muthoot-manappuram-iifl-finance-gold-loan-shares-rally-post-yesterdays-dip-post-fm-sitharamans-gold-auction-remarks-11798012684404.html
- Historical analogues: 2025-12-23 (d=0.53), 2025-12-31 (d=0.69), 2025-07-02 (d=0.77)

### [AMBER 5.78] brent ↓
- brent [COMMODITIES]: last 87.79, z20 -0.78, zc -1.03, resid-z -1.13 [quiet], 1d -3.15%, 1-session move -3.15% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.444 via brent, z -1.81, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.753 vs brent, historically leads by 5d
- **India receivers**: dyn_jiofin_bo (rho -0.444, z -1.81)
- Source: Indian Oil Corporation dividend 2026: PSU stock announces interim payout | Here's amount, record date, history, returns — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/indian-oil-corporation-dividend-2026-psu-stock-announces-interim-payout-heres-amount-record-date-history-returns-11798093424539.html
- Source: India bonds hemmed in by debt supply, oil-led caution — ET Markets, 2026-12-24. https://economictimes.indiatimes.com/markets/bonds/india-bonds-hemmed-in-by-debt-supply-oil-led-caution/articleshow/137003672.cms
- Source: Crude oil price today: Brent futures fall after Trump announces Russia-Ukraine Christmas ceasefire — BusinessLine Mkts, 2026-12-24. https://www.thehindubusinessline.com/markets/commodities/crude-oil-price-today-brent-futures-fall-after-trump-announces-russia-ukraine-christmas-ceasefire/article71851457.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 5.12] cross-asset · 3 series ↑
- vix [INDICES]: last 15.57, z20 -1.80, zc -0.07, resid-z n/a [quiet], 1d -0.70%, |z20|=1.80
- nasdaq_100 [INDICES]: last 27859.79, z20 1.57, zc 0.56, resid-z -1.32 [quiet], 1d 1.20%, |z20|=1.57
- dyn_nvda [EQUITIES]: last 140.72, z20 0.18, zc 0.87, resid-z -1.31 [quiet], 1d 4.29%, 1y-pct=5
- **Mechanism**: cross-asset · 3 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-04 (z-distance 0.1).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (inverse) — not yet - watch; rho -0.861 vs vix, historically leads by 1d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.675 vs nasdaq_100, historically leads by 1d
- Watch next: dow_jones (inverse) — not yet - watch; rho -0.794 vs vix
- Watch next: eth_usd (inverse) — not yet - watch; rho -0.579 vs vix, historically leads by 5d
- Watch next: hy_oas (co-move) — not yet - watch; rho 0.706 vs vix
- Source: Stock market outlook today, Dec 24: Sensex, Nifty prediction-DJIA, S&P, NASDAQ, GIFT Nifty, Kospi, Nikkei, Taiwan cues — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/stock-market-outlook-today-dec-24-sensex-nifty-prediction-djia-s-p-nasdaq-gift-nifty-kospi-nikkei-taiwan-11798072657412.html
- Source: US stocks end higher on Nvidia but trade choppy as inflation data spurs caution — ET Markets, 2026-12-23. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/us-stocks-end-higher-on-nvidia-but-trade-choppy-as-inflation-data-spurs-caution/articleshow/136996086.cms
- Source: Wall St rises with Nvidia but trade choppy as inflation data spurs caution — Mint Markets, 2026-12-23. https://www.livemint.com/market/wall-st-rises-with-nvidia-but-trade-choppy-as-inflation-data-spurs-caution-11798054169655.html
- Historical analogues: 2026-05-04 (d=0.1), 2025-04-24 (d=0.27), 2025-08-28 (d=0.32)

### [RED 4.98] dyn_cartrade_ns ↓
- dyn_cartrade_ns [EQUITIES]: last 2331.00, z20 -4.98, zc -1.50, resid-z -1.28 [moved], 1d -4.95%, |z20|=4.98
- **Mechanism**: dyn_cartrade_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-13 (d=0.0), 2025-07-18 (d=0.01)

### [RED 4.93] nifty_50 ↓
- nifty_50 [INDICES]: last 25263.35, z20 -2.93, zc -1.51, resid-z 0.02 [moved], 1d -1.03%, |z20|=2.93
- **Mechanism**: nifty_50 ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-01-14 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_bajfinance_ns (rho 0.683 via nifty_50, z -1.41, reacted); nifty_midcap_100 (rho 0.629 via nifty_50, z -2.68, reacted); dyn_jiofin_bo (rho 0.626 via nifty_50, z -1.81, reacted); nifty_it (rho 0.595 via nifty_50, z -2.15, reacted); nifty_fmcg (rho 0.54 via nifty_50, z -3.55, reacted)
- Watch next: nikkei_225 (inverse) — not yet - watch; rho -0.515 vs nifty_50, historically leads by 2d
- Watch next: dyn_hdb (co-move) — not yet - watch; rho 0.614 vs nifty_50
- Watch next: kospi (inverse) — not yet - watch; rho -0.593 vs nifty_50
- Watch next: taiwan_weighted (inverse) — not yet - watch; rho -0.54 vs nifty_50
- Watch next: dyn_eternal_ns (co-move) — not yet - watch; rho 0.505 vs nifty_50
- **India receivers**: dyn_bajfinance_ns (rho 0.683, z -1.41); nifty_midcap_100 (rho 0.629, z -2.68); dyn_jiofin_bo (rho 0.626, z -1.81); nifty_it (rho 0.595, z -2.15)
- Source: Sensex today | Stock Market Highlights: Sensex drops 786 points, Nifty sheds 246; broader market sees more losers than gainers — BusinessLine Mkts, 2026-12-24. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-24th-december-2026/article71849509.ece
- Source: Nifty 50 target 2027: Can index hit 36,500 by year-end? Smallcase managers bet on defence, AI, manufacturing and financi — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/nifty-50-target-2027-can-index-hit-36-500-by-year-end-smallcase-managers-bet-on-defence-ai-manufacturing-and-financi-11798101332999.html
- Source: Sensex slumps over 600 points as IT, FMCG stocks drag; Nifty near 25,300 — BusinessLine Mkts, 2026-12-24. https://www.thehindubusinessline.com/markets/sensex-slumps-over-600-points-as-it-fmcg-stocks-drag-nifty-near-25300/article71851997.ece
- Historical analogues: 2026-01-14 (d=0.0), 2025-07-18 (d=0.05), 2025-01-27 (d=0.11)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Global Market Today: Asian stocks gain on tech rebound, trade truce — ET Markets, 2026-12-24. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-gain-on-tech-rebound-trade-truce/articleshow/137000012.cms
- Source: Retailers are patenting tech that could use your data to set in-store prices — and takes it further online — MarketWatch Top, 2026-12-23. https://www.marketwatch.com/story/retailers-are-patenting-tech-that-could-use-your-data-to-set-in-store-prices-and-takes-it-further-online-de179efa?mod=mw_rss_topstories
- Source: India tech funding reaches $11.9 billion in 2026: Tracxn  report — BusinessLine Mkts, 2026-12-23. https://www.thehindubusinessline.com/markets/india-tech-funding-reaches-119-billion-in-2026-tracxn-report/article71848507.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

## Watchlist (below surfacing floor)
dyn_glo_pa ↑ (4.46), dyn_tatatech_ns ↓ (4.42), dyn_techm_ns ↓ (4.27), dyn_chkp ↑ (4.17), nifty_fmcg ↓ (3.55), usd_inr ↑ (3.53), indices · 2 series ↑ (3.13), dyn_eternal_ns ↑ (2.89), dyn_boschltd_ns ↑ (2.79), fx · 3 series ↓ (2.75), dyn_havells_ns ↓ (2.49), dyn_coalindia_ns ↓ (2.17)

## India macro
- nifty_50: 25263.3496 (1d -1.03%, z20 -2.93, flag red)
- nifty_midcap_100: 60914.3008 (1d -0.62%, z20 -2.68, flag red)
- usd_inr: 92.9200 (1d 0.19%, z20 1.53, flag amber)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4112 (1d 0.41%, z20 -0.02, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-1d · Kharif sowing data T-1d · IMD weekly rainfall T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 75.0 — "Weak opening seen for Indian stocks ahead of holidays"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 71.6 — "Weak opening seen for Indian stocks ahead of holidays"
- INOXINDIA.NS (INOX INDIA LIMITED) score 71.6 — "Weak opening seen for Indian stocks ahead of holidays"
- INDIANB.NS (INDIAN BANK) score 49.7 — "Weak opening seen for Indian stocks ahead of holidays"
- BAC (Bank of America Corporation) score 41.0 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- HDB (HDFC Bank Limited) score 38.0 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 37.0 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- IDBI.NS (IDBI BANK LIMITED) score 36.8 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 36.8 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- CHKP (Check Point Software Technolog) score 35.0 — "IPO listings today: Carlsberg India vs Ujin Pharma vs Hotel Polo Towers vs APPL Containers"
- TECHM.NS (TECH MAHINDRA LIMITED) score 34.2 — "Stock Market Highlights: Sensex settles 786 pts lower post CAS, Nifty below 25,300; TechM,"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 33.2 — "Stock Market Highlights: Sensex settles 786 pts lower post CAS, Nifty below 25,300; TechM,"
- TECH (Bio-Techne Corp) score 33.2 — "Stock Market Highlights: Sensex settles 786 pts lower post CAS, Nifty below 25,300; TechM,"
- 301077.SZ (CHINASTARS) score 28.8 — "Secondary explosions risk after at least 2 killed in chemical plant blast in Shanxi, China"
- TGT (Target Corporation) score 26.3 — "Nifty 50 target 2027: Can index hit 36,500 by year-end? Smallcase managers bet on defence,"
- OHI (Omega Healthcare Investors, In) score 23.5 — "Sebi approves removal of additional disclosure framework for FPIs. Here the key changes in"
- NVDA (NVIDIA Corporation) score 21.1 — "US Market Highlights: US stocks end higher as Nvidia leads chip rally, inflation concerns "
- BOND (PIMCO Active Bond Exchange-Tra) score 17.5 — "India bonds hemmed in by debt supply, oil-led caution"
- LTH (Life Time Group Holdings, Inc.) score 17.5 — "How IPO-bound PhonePe became a profitable fintech firm in H1FY27: Check expected timeline,"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 16.4 — "Adani Enterprises vs Adani Energy Solutions vs Adani Power vs Adani Green Energy: Best Ada"
- BLLN (BillionToOne, Inc.) score 15.6 — "Battered Bitcoin braces for $9 billion Christmas expiry"
- COIN (Coinbase Global, Inc.) score 14.4 — "Global Market Today: Asian stocks gain on tech rebound, trade truce"
- GLO.PA (GL Events) score 9.9 — "Index funds suffer worst year in seven as subdued equity returns, redemptions weigh on flo"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.5 — "Quick Heal, TechD, TAC Infosec to eMudhra - 6 cybersecurity stocks to benefit as AI-cybera"
- JIOFIN.BO (Jio Financial Services Limited) score 9.4 — "Carlsberg India IPO makes strong debut! Check gains, company financials, other details you"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 9.2 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- TATASTEEL.BO (TATA STEEL LTD.) score 7.8 — "Can Tata Capital’s diversified book cushion it against headwinds?"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 7.5 — "Gold financier stocks under pressure: Muthoot Finance, Manappuram, IIFL fall up to 35% in "
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 6.9 — "Muthoot FinCorp bond issue: Get fixed return of 9.10% annually, minimum investment  ₹1,000"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.1 — "‘I’m no Warren Buffett’: I just sold a property for $2.5 million. How do I replace the $15"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 6.1 — "Nvidia to overhaul compliance, says CEO Jensen Huang"
- BZ=F (Brent Crude Oil Last Day Finan) score 6.1 — "Secondary explosions risk after at least 2 killed in chemical plant blast in Shanxi, China"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 5.8 — "Can Tata Capital’s diversified book cushion it against headwinds?"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 5.8 — "Can Tata Capital’s diversified book cushion it against headwinds?"
- MU (Micron Technology, Inc.) score 4.1 — "Dow Jones Highlights: US stocks extend rally for third day as Micron drags on chipmakers"
- JEF (Jefferies Financial Group Inc.) score 2.9 — "Stock to buy: Down 11% in 3 months, AU Small Finance Bank is Jefferies' preferred midcap b"
- BOSCHLTD.NS (BOSCH LIMITED) score 2.6 — "Bosch among 3 stocks closed crossing above VWAP. Do you own any?"
- ETL-SM.NS (EMKAY TOOLS LIMITED) score 2.6 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- ETERNAL.NS (ETERNAL LIMITED) score 2.4 — "Eternal among 3 stocks flashing White Marubozu pattern"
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