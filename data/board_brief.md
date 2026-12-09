# Transmission Layer — board brief · 2026-12-09 05:58Z

data as of **2026-12-09** · 97 series · 4 red / 34 amber · 8 events surfaced (27 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.572, 1d in regime; vol-pct 0.518, breadth-off 0.625, Markov P(high-vol) 0.042)
- [WEAK] **safe_haven_gold** — corr20 -0.15, corr60 -0.24, last shift 2026-10-19. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.5, corr60 0.22, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.29, corr60 0.07, last shift 2026-10-20. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.03, corr60 0.05, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.15, corr60 0.03, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.41, corr60 0.39, last shift 2026-10-19. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.509** (n=1167) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.816** (n=1653) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.29] brent ↓
- brent [COMMODITIES]: last 88.44, z20 -2.29, zc -1.09, resid-z 0.51 [quiet], 1d -2.55%, 1-session move -2.55% ≥ 1.5%; |z20|=2.29
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_adanient_bo (rho -0.42 via brent, z -2.39, reacted); dyn_inoxindia_ns (rho -0.414 via brent, z 1.59, reacted); dyn_jiofin_bo (rho -0.41 via brent, z -1.79, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.662 vs brent, historically leads by 5d
- **India receivers**: dyn_adanient_bo (rho -0.42, z -2.39); dyn_inoxindia_ns (rho -0.414, z 1.59); dyn_jiofin_bo (rho -0.41, z -1.79)
- Source: Crude oil prices edge higher on reports of continued attacks on vessels, energy infrastructure — BusinessLine Mkts, 2026-12-09. https://www.thehindubusinessline.com/markets/commodities/crude-oil-prices-edge-higher-on-reports-of-continued-attacks-on-vessels-energy-infra/article71794145.ece
- Source: Oil edges lower as US crude and fuel inventories rise — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/commodities/news/oil-edges-lower-as-us-crude-and-fuel-inventories-rise/articleshow/136577596.cms
- Source: U.S. Sanctions Oil Smuggling Network With Russian Ties — OilPrice, 2026-12-08. https://oilprice.com/Latest-Energy-News/World-News/US-Sanctions-Oil-Smuggling-Network-With-Russian-Ties.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 7.22] dyn_eternal_ns ↑
- dyn_eternal_ns [EQUITIES]: last 402.20, z20 5.22, zc 3.60, resid-z 0.14 [priced], 1d 6.01%, |z20|=5.22; 1y-pct=100
- **Mechanism**: dyn_eternal_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Sensex today | Stock Market Live: Sensex up 100 pts, Nifty near 25,900; Eternal shares up 6% — BusinessLine Mkts, 2026-12-09. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-9-december-2026/article71791091.ece
- Source: Eternal shares hit new 52-week high; stock up 60% in 6 months: What's driving the rally? Should you buy, sell or hold? — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/eternal-shares-hit-new-52-week-high-stock-up-60-in-6-months-whats-driving-the-rally-should-you-buy-sell-or-hold-11796791800820.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-28 (d=0.02), 2026-06-30 (d=0.04)

### [AMBER 4.99] cross-asset · 3 series ↓
- eth_usd [CRYPTO]: last 1419.26, z20 -1.67, zc -0.38, resid-z -0.28 [quiet], 1d -1.59%, |z20|=1.67; 1y-pct=1
- btc_usd [CRYPTO]: last 47551.21, z20 -1.56, zc -0.01, resid-z -0.04 [quiet], 1d -0.06%, |z20|=1.56; 1y-pct=1
- dyn_coin [EQUITIES]: last 98.62, z20 -1.06, zc 0.01, resid-z -0.55 [quiet], 1d 0.07%, 1y-pct=1
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-22 (z-distance 0.27).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.623 vs dyn_coin, historically leads by 1d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.529 vs eth_usd, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.624 vs eth_usd
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.596 vs eth_usd
- Watch next: vix (inverse) — not yet - watch; rho -0.554 vs eth_usd
- Source: Global Market Today: Asian stocks fall ahead of Fed rate decision; Nvidia woes weigh on sentiment — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-fall-ahead-of-fed-rate-decision-nvidia-woes-weigh-on-sentiment/articleshow/136576813.cms
- Source: Bitcoin Pares Losses on Anthropic Move as $35,000 Puts Draw Bids — Mint Markets, 2026-12-08. https://www.livemint.com/market/bitcoin-pares-losses-on-anthropic-move-as-35-000-puts-draw-bids-11796758938413.html
- Source: China’s subsidies fuel global industrial policy arms race, report finds — SCMP Economy, 2026-12-08. https://www.scmp.com/news/china/article/3377200/chinas-subsidies-fuel-global-industrial-policy-arms-race-report-finds
- Historical analogues: 2025-10-22 (d=0.27), 2025-03-31 (d=0.35), 2025-10-30 (d=0.45)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (inverse) — not yet - watch; rho -0.528 vs dyn_tech, historically leads by 3d
- Source: Jensen Huang spotlight hides bigger shift in U.S.-China tech race — CNBC Economy, 2026-12-09. https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html
- Source: Strip out Nvidia and struggling tech stocks, and the S&P 500 actually looks fine this quarter — MarketWatch Top, 2026-12-08. https://www.marketwatch.com/story/aside-from-tech-u-s-stocks-are-actually-holding-up-this-quarter-a54b7bf5?mod=mw_rss_topstories
- Source: TMC Transformers & Integris Medtech IPOs see strong subscription, Travelstack Tech booked 96% — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/3-ipos-close-today-tmc-transformers-fully-subscribed-integris-medtech-and-travelstack-tech-see-weak-demand/article71790584.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.39] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2548.10, z20 -2.39, zc -0.23, resid-z -1.15 [quiet], 1d -0.43%, |z20|=2.39
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.732 via dyn_adanient_bo, z -0.44, quiet); dyn_jiofin_bo (rho 0.57 via dyn_adanient_bo, z -1.79, reacted); nifty_midcap_100 (rho 0.559 via dyn_adanient_bo, z 1.66, reacted); dyn_muthootfin_ns (rho 0.544 via dyn_adanient_bo, z -0.32, quiet); nifty_50 (rho 0.52 via dyn_adanient_bo, z 1.09, reacted)
- Watch next: nifty_metal (co-move) — not yet - watch; rho 0.732 vs dyn_adanient_bo, historically leads by 5d
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.544 vs dyn_adanient_bo, historically leads by 5d
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.503 vs dyn_adanient_bo
- **India receivers**: nifty_metal (rho 0.732, z -0.44); dyn_jiofin_bo (rho 0.57, z -1.79); nifty_midcap_100 (rho 0.559, z 1.66); dyn_muthootfin_ns (rho 0.544, z -0.32)
- Source: Adani Power share price falls 5.5% after block deals; should you buy, sell or hold? Stock up 32% in 1 year — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/adani-power-share-price-falls-5-5-after-block-deals-should-you-buy-sell-or-hold-stock-up-32-in-1-year-11796786141923.html
- Source: Top stocks to watch today: Aster DM, Adani Power, Britannia, Godrej Properties, HUDCO, Sky Gold, and 7 others in focus — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/top-stocks-to-watch-today-aster-dm-adani-power-britannia-godrej-properties-hudco-sky-gold-and-7-others-in-focus-11796782212991.html
- Source: GQG is said to sell Adani Power shares worth $1.35 billion — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/gqg-is-said-to-sell-adani-power-shares-worth-135-billion/article71791881.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

### [AMBER 4.0] dyn_chkp ↑
- dyn_chkp [EQUITIES]: last 181.51, z20 2.00, zc 0.73, resid-z 0.78 [quiet], 1d 2.07%, |z20|=2.00
- **Mechanism**: dyn_chkp ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho 0.092 via dyn_chkp, leads 1d, z 2.35, reacted)
- **India receivers**: nifty_it (rho 0.092, z 2.35)
- Source: Dr Reddy's, Infosys, UNO Minda shares: Top 3 stocks to buy; check ratings, target price, stop loss by Jay Thakkar — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/dr-reddys-infosys-uno-minda-shares-top-3-stocks-to-buy-check-ratings-target-price-stop-loss-by-jay-thakkar-11796778761244.html
- Source: Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key details, should you participate? — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/tata-steels-16-756-crore-open-offer-for-apl-apollo-check-dates-price-and-other-key-details-should-you-participate-11796725657691.html
- Source: Jio Platforms shares up 25% from IPO price; HDFC Securities sees further 20% returns with buy rating; check target price — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/jio-platforms-shares-up-25-from-ipo-price-hdfc-securities-sees-further-20-returns-with-buy-rating-check-target-price-11796723254903.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-07 (d=0.01), 2025-05-20 (d=0.04)

### [AMBER 3.92] dyn_nvda ↓
- dyn_nvda [EQUITIES]: last 129.72, z20 -1.92, zc -0.17, resid-z -1.57 [unexplained], 1d -0.88%, 1y-pct=0
- **Mechanism**: dyn_nvda ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.846 vs dyn_nvda
- Watch next: sp500 (co-move) — not yet - watch; rho 0.787 vs dyn_nvda
- Watch next: ust_10y (co-move) — not yet - watch; rho 0.535 vs dyn_nvda, historically leads by 1d
- Watch next: vix (inverse) — not yet - watch; rho -0.658 vs dyn_nvda
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.583 vs dyn_nvda
- Source: Global Market Today: Asian stocks fall ahead of Fed rate decision; Nvidia woes weigh on sentiment — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-fall-ahead-of-fed-rate-decision-nvidia-woes-weigh-on-sentiment/articleshow/136576813.cms
- Source: DOJ charges 3 people with smuggling Nvidia chips into China. None of them work for the company. — MarketWatch Top, 2026-12-08. https://www.marketwatch.com/story/doj-charges-chinese-executive-working-on-megaspeeds-behalf-of-diverting-nvidia-chips-with-two-others-also-accused-1608f700?mod=mw_rss_topstories
- Source: Strip out Nvidia and struggling tech stocks, and the S&P 500 actually looks fine this quarter — MarketWatch Top, 2026-12-08. https://www.marketwatch.com/story/aside-from-tech-u-s-stocks-are-actually-holding-up-this-quarter-a54b7bf5?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-24 (d=0.03), 2026-05-04 (d=0.03)

### [AMBER 3.54] rates · 2 series ↑
- hy_oas [RATES]: last 3.63, z20 0.71, zc 0.85, resid-z -0.40 [quiet], 1d 2.25%, 1y-pct=97
- ig_oas [RATES]: last 0.96, z20 0.64, zc 0.70, resid-z -0.30 [quiet], 1d 2.13%, 1y-pct=97
- **Mechanism**: rates · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.788 vs hy_oas, historically leads by 5d
- Watch next: sp500 (inverse) — not yet - watch; rho -0.757 vs hy_oas, historically leads by 5d
- Watch next: vix (co-move) — not yet - watch; rho 0.65 vs hy_oas, historically leads by 5d
- Watch next: ust_2y (inverse) — not yet - watch; rho -0.656 vs hy_oas
- Watch next: stoxx_50 (inverse) — not yet - watch; rho -0.655 vs hy_oas
- Source: Junk bond investors call it a year after suffering bruising losses — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/us-stocks/news/junk-bond-investors-call-it-a-year-after-suffering-bruising-losses/articleshow/136577788.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-01 (d=0.48), 2026-07-01 (d=0.59)

## Watchlist (below surfacing floor)
dyn_2545_tw ↓ (3.33), dyn_tataelxsi_ns ↑ (3.18), dyn_tgt ↑ (2.85), dyn_aplapollo_ns ↓ (2.73), dyn_kaynes_ns ↓ (2.72), dyn_4417_t ↑ (2.7), comex_gold ↑ (2.43), nifty_it ↑ (2.35), usd_jpy ↑ (2.27), corn ↑ (1.86), usd_cny ↑ (1.84), fx · 2 series ↓ (1.83)

## India macro
- nifty_50: 25909.6504 (1d -0.10%, z20 1.09, flag none)
- nifty_midcap_100: 62732.8516 (1d -0.02%, z20 1.66, flag amber)
- usd_inr: 92.4000 (1d -0.35%, z20 -1.12, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4212 (1d 0.08%, z20 0.07, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-2d · Kharif sowing data T-2d · India CPI T-5d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 65.0 — "Polycab India among four stocks showing RSI Trending Up"
- INOXINDIA.NS (INOX INDIA LIMITED) score 61.7 — "Polycab India among four stocks showing RSI Trending Up"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 61.6 — "Polycab India among four stocks showing RSI Trending Up"
- INDIANB.NS (INDIAN BANK) score 51.6 — "Stock Market Live Updates: Sensex gains 100 pts, Nifty below 25,900; PSU bank stocks rally"
- BAC (Bank of America Corporation) score 38.5 — "Stock Market Live Updates: Sensex gains 100 pts, Nifty below 25,900; PSU bank stocks rally"
- HDB (HDFC Bank Limited) score 37.5 — "Stock Market Live Updates: Sensex gains 100 pts, Nifty below 25,900; PSU bank stocks rally"
- IDBI.NS (IDBI BANK LIMITED) score 34.0 — "Stock Market Live Updates: Sensex gains 100 pts, Nifty below 25,900; PSU bank stocks rally"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 34.0 — "Stock Market Live Updates: Sensex gains 100 pts, Nifty below 25,900; PSU bank stocks rally"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 34.0 — "Stock Market Live Updates: Sensex gains 100 pts, Nifty below 25,900; PSU bank stocks rally"
- NVDA (NVIDIA Corporation) score 33.3 — "NVDA $SMCI - U.S. CHARGES CHINESE EXECUTIVE IN ALLEGED $2.5B CHIP DIVERSION SCHEME Federal"
- TECHM.NS (TECH MAHINDRA LIMITED) score 30.8 — "US stocks end higher as big technology companies shake off a two-day sell-off: Stock Marke"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 30.1 — "US stocks end higher as big technology companies shake off a two-day sell-off: Stock Marke"
- TECH (Bio-Techne Corp) score 30.1 — "US stocks end higher as big technology companies shake off a two-day sell-off: Stock Marke"
- OHI (Omega Healthcare Investors, In) score 28.7 — "Manchester United shares surge 22% as Saudi investors reportedly eye takeover; how much co"
- 301077.SZ (CHINASTARS) score 27.9 — "NVDA $SMCI - U.S. CHARGES CHINESE EXECUTIVE IN ALLEGED $2.5B CHIP DIVERSION SCHEME Federal"
- TGT (Target Corporation) score 27.4 — "PLA targets ‘pernicious influence’ of disgraced officials in China-wide campaign"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 20.2 — "Crude oil prices edge higher on reports of continued attacks on vessels, energy infrastruc"
- BLLN (BillionToOne, Inc.) score 18.4 — "U.S. TRADE DEFICIT WIDENS TO $120.27 BILLION IN OCTOBER The U.S. trade deficit reached $12"
- COIN (Coinbase Global, Inc.) score 16.5 — "Global Market Today: Asian stocks fall ahead of Fed rate decision; Nvidia woes weigh on se"
- LTH (Life Time Group Holdings, Inc.) score 16.1 — "US Fed Meeting Today Live Update: FOMC interest rate hike decision tonight; time in India,"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 14.3 — "Jensen Huang spotlight hides bigger shift in U.S.-China tech race"
- CHKP (Check Point Software Technolog) score 13.7 — "Dr Reddy's, Infosys, UNO Minda shares: Top 3 stocks to buy; check ratings, target price, s"
- BOND (PIMCO Active Bond Exchange-Tra) score 13.2 — "India bonds bolted in place as Fed decision looms"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 12.9 — "Top stocks to watch today: Aster DM, Adani Power, Britannia, Godrej Properties, HUDCO, Sky"
- TATASTEEL.BO (TATA STEEL LTD.) score 12.2 — "JSW Steel’s November output rises 16% to 24.40 lakh tonnes"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 10.3 — "Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key de"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 10.3 — "Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key de"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.6 — "IDFC First Bank shares oscillate around preferential issue price; what's next for banking "
- GLO.PA (GL Events) score 9.0 — "NIIF IFL raises ₹500 crore via first listed NCRPS issue in seven years"
- TSLA (Tesla, Inc.) score 9.0 — "Tesla’s stock could fall another 26% now that a SpaceX merger is off the table, analyst sa"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 8.7 — "Veritas Finance IPO opens today in ₹333-351 price band"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 8.5 — "Veritas Finance IPO opens today in ₹333-351 price band"
- BZ=F (Brent Crude Oil Last Day Finan) score 6.9 — "Peterson: Why this could be the last boring Fed meeting"
- JIOFIN.BO (Jio Financial Services Limited) score 6.3 — "U.S. TRADE DEFICIT WIDENS TO $120.27 BILLION IN OCTOBER The U.S. trade deficit reached $12"
- JUSTDIAL.BO (JUST DIAL LTD.) score 5.6 — "Saudi Arabia’s Siemens Deal Is About More Than Just Electricity"
- META (Meta) score 5.2 — "SEBI, Meta launch WhatsApp scam alerts to flag suspicious investment messages"
- MS (Morgan Stanley) score 5.1 — "JPM - JPMORGAN: WE ARE AWARE OF CLAIMS TODAY ON X OF A DATA LEAK OF OUR COMPANY INFORMATIO"
- ETERNAL.NS (ETERNAL LIMITED) score 3.6 — "Eternal shares hit new 52-week high; stock up 60% in 6 months: What's driving the rally? S"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 3.2 — "Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key de"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 1.2 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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