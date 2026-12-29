# Transmission Layer — board brief · 2026-12-29 03:50Z

data as of **2026-12-29** · 97 series · 8 red / 33 amber · 8 events surfaced (26 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.454, 3d in regime; vol-pct 0.283, breadth-off 0.625, Markov P(high-vol) 0.11)
- [INVERTED] **safe_haven_gold** — corr20 -0.41, corr60 -0.24, last shift 2026-10-29. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.91, last shift 2026-01-30. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.3, corr60 0.22, last shift 2026-09-22. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.07, corr60 -0.04, last shift 2026-10-23. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.89, last shift 2026-10-26. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.11, corr60 0.01, last shift 2026-10-16. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.37, corr60 0.07, last shift 2026-10-22. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.58, corr60 0.43, last shift 2026-10-29. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 0.00010883535326744465)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.507** (n=1219) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.813** (n=1891) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 8.87] usd_inr ↑
- usd_inr [FX]: last 93.68, z20 3.87, zc 2.62, resid-z 0.32 [moved], 1d 0.91%, 20d range extreme; |z20|=3.87
- **Mechanism**: usd_inr ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.376 via usd_inr, z -1.61, reacted)
- **India receivers**: nifty_it (rho -0.376, z -1.61)
- Source: Rupee fell the most in six months on slower FII inflow — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/money-and-banking/rupee-fell-the-most-in-six-months-on-slower-fii-inflow/article71865755.ece
- Source: Upbeat dollar drags rupee to one-month low, forward premiums slide — ET Markets, 2026-12-28. https://economictimes.indiatimes.com/markets/forex/forex-news/upbeat-dollar-drags-rupee-to-one-month-low-forward-premiums-slide/articleshow/137107008.cms
- Source: Upbeat dollar drags rupee to one-month low of 93.49 — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/markets/forex/upbeat-dollar-drags-rupee-to-one-month-low-of-9349/article71864715.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [AMBER 6.0] cross-asset · 5 series ↓
- nifty_midcap_100 [INDICES]: last 60853.05, z20 -2.07, zc -0.25, resid-z 0.20 [quiet], 1d -0.18%, |z20|=2.07
- nifty_50 [INDICES]: last 25328.05, z20 -1.88, zc -0.34, resid-z -1.12 [quiet], 1d -0.25%, |z20|=1.88
- nifty_metal [INDICES]: last 11343.90, z20 -1.74, zc -0.35, resid-z 0.57 [quiet], 1d -0.36%, |z20|=1.74
- dyn_jiofin_bo [EQUITIES]: last 203.80, z20 -1.51, zc -0.38, resid-z 0.53 [quiet], 1d 0.30%, 1y-pct=1
- dyn_muthootfin_ns [EQUITIES]: last 2444.60, z20 -1.11, zc -0.03, resid-z 1.04 [quiet], 1d -0.06%, 1y-pct=3
- **Mechanism**: cross-asset · 5 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-26 (z-distance 1.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_bajfinance_ns (rho 0.67 via nifty_50, z 0.18, quiet); dyn_idbi_ns (rho 0.657 via nifty_midcap_100, z -1.87, reacted); nifty_fmcg (rho 0.636 via nifty_50, z -2.79, reacted); dyn_havells_ns (rho 0.585 via nifty_50, z -1.89, reacted); dyn_tatatech_ns (rho 0.58 via nifty_midcap_100, z -2.01, reacted)
- Watch next: dyn_bajfinance_ns (co-move) — not yet - watch; rho 0.552 vs nifty_midcap_100
- Watch next: kospi (inverse) — not yet - watch; rho -0.547 vs nifty_50
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.52 vs dyn_muthootfin_ns
- **India receivers**: dyn_bajfinance_ns (rho 0.67, z 0.18); dyn_idbi_ns (rho 0.657, z -1.87); nifty_fmcg (rho 0.636, z -2.79); dyn_havells_ns (rho 0.585, z -1.89)
- Source: Sensex today | Stock Market Live: Markets set for muted open as Hormuz tanker attacks lift crude above $91 — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-29th-december-2026/article71865352.ece
- Source: Sensex Today | Nifty 50 | Stock Market Live Updates: GIFT Nifty signals a positive start; Asian shares trade higher — ET Markets, 2026-12-29. https://economictimes.indiatimes.com/markets/stocks/live-blog/bse-sensex-today-nifty50-stock-market-live-updates-gift-nifty-tata-motors-ola-electric-share-price-29-december-2026/liveblog/137125332.cms
- Source: Stock market outlook today, Dec 29: Sensex, Nifty prediction-DJIA, S&P, NASDAQ, GIFT Nifty, Kospi, Nikkei, Taiwan cues — Mint Markets, 2026-12-29. https://www.livemint.com/market/stock-market-news/stock-market-outlook-today-dec-29-sensex-nifty-prediction-djia-s-p-nasdaq-gift-nifty-kospi-nikkei-taiwan-11798505112199.html
- Historical analogues: 2025-12-26 (d=1.13), 2025-07-21 (d=1.18), 2025-05-30 (d=1.39)

### [RED 5.26] natgas ↓
- natgas [COMMODITIES]: last 2.74, z20 -3.26, zc -0.04, resid-z -0.68 [quiet], 1d -0.15%, |z20|=3.26
- **Mechanism**: natgas ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Europe’s Russian LNG Ban Arrives With Gas Storage at Five-Year Low — OilPrice, 2026-12-28. https://oilprice.com/Energy/Crude-Oil/Europes-Russian-LNG-Ban-Arrives-With-Gas-Storage-at-Five-Year-Low.html
- Source: Patagonia Wants a Share of Argentina’s $51 Billion LNG Boom — OilPrice, 2026-12-28. https://oilprice.com/Energy/Natural-Gas/Patagonia-Wants-a-Share-of-Argentinas-51-Billion-LNG-Boom.html
- Source: Trump’s LNG Play to Pull Iraq Out of Iran’s Orbit — OilPrice, 2026-12-28. https://oilprice.com/Energy/Natural-Gas/Trumps-LNG-Play-to-Pull-Iraq-Out-of-Irans-Orbit.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [RED 5.16] dyn_yesbank_ns ↑
- dyn_yesbank_ns [EQUITIES]: last 20.89, z20 3.16, zc -0.63, resid-z 2.39 [unexplained], 1d -1.46%, |z20|=3.16
- **Mechanism**: dyn_yesbank_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-01-23 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_indianb_ns (rho 0.456 via dyn_yesbank_ns, z -1.81, reacted); dyn_muthootfin_ns (rho 0.42 via dyn_yesbank_ns, z -1.11, reacted); dyn_idbi_ns (rho 0.402 via dyn_yesbank_ns, z -1.87, reacted); dyn_techm_ns (rho -0.392 via dyn_yesbank_ns, z -1.71, reacted); nifty_50 (rho 0.373 via dyn_yesbank_ns, z -1.88, reacted)
- **India receivers**: dyn_indianb_ns (rho 0.456, z -1.81); dyn_muthootfin_ns (rho 0.42, z -1.11); dyn_idbi_ns (rho 0.402, z -1.87); dyn_techm_ns (rho -0.392, z -1.71)
- Source: Japan's SMFG plans to raise stake in Yes Bank; open offer, fresh equity issue likely: Report. Shares up 18% in December — Mint Markets, 2026-12-28. https://www.livemint.com/market/stock-market-news/japans-smfg-plans-to-raise-stake-in-yes-bank-open-offer-fresh-equity-issue-likely-report-shares-up-18-in-december-11798452941983.html
- Source: Yes Bank rises as Japan's SMFG aims to increase stake — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/money-and-banking/yes-bank-rises-as-japans-smfg-aims-to-increase-stake/article71864027.ece
- Historical analogues: 2026-01-23 (d=0.0), 2025-08-04 (d=0.09), 2025-12-18 (d=0.15)

### [AMBER 4.71] fx · 3 series ↓
- eur_usd [FX]: last 1.07, z20 -1.40, zc -0.64, resid-z -0.06 [quiet], 1d -0.28%, 1y-pct=0
- gbp_usd [FX]: last 1.28, z20 -1.12, zc -0.27, resid-z -0.41 [quiet], 1d -0.10%, 1y-pct=1
- aud_usd [FX]: last 0.65, z20 -0.27, zc -0.04, resid-z 0.36 [quiet], 1d -0.02%, 1y-pct=4
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_havells_ns (rho -0.434 via aud_usd, z -1.89, reacted); dyn_coalindia_ns (rho -0.355 via gbp_usd, z -1.69, reacted)
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.598 vs aud_usd
- **India receivers**: dyn_havells_ns (rho -0.434, z -1.89); dyn_coalindia_ns (rho -0.355, z -1.69)
- Source: Euro set for worst year since 2015; yen on intervention watch — ET Markets, 2026-12-28. https://economictimes.indiatimes.com/markets/forex/euro-set-for-worst-year-since-2015-yen-on-intervention-watch/articleshow/137094842.cms
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: U.S. strikes Cuba. Why tech stocks were already falling. — MarketWatch Top, 2026-12-28. https://www.marketwatch.com/story/u-s-strikes-cuba-why-tech-stocks-were-already-falling-04261818?mod=mw_rss_topstories
- Source: European shares muted as energy gains offset tech losses — ET Markets, 2026-12-28. https://economictimes.indiatimes.com/markets/us-stocks/news/european-shares-muted-as-energy-gains-offset-tech-losses/articleshow/137105985.cms
- Source: Tech picks: Eternal among 4 stocks to buy for healthy returns in short term — ET Markets, 2026-12-28. https://economictimes.indiatimes.com/markets/stocks/news/tech-picks-eternal-among-4-stocks-to-buy-for-healthy-returns-in-short-term/slideshow/137097054.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.3] usd_jpy ↑
- usd_jpy [FX]: last 162.73, z20 2.30, zc 1.27, resid-z 0.04 [quiet], 1d 0.51%, |z20|=2.30; 1y-pct=97
- **Mechanism**: usd_jpy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.562 via usd_jpy, z -1.15, reacted); dyn_idbi_ns (rho 0.419 via usd_jpy, z -1.87, reacted)
- **India receivers**: midcap_largecap_ratio (rho 0.562, z -1.15); dyn_idbi_ns (rho 0.419, z -1.87)
- Source: Strategists Downplay Intervention Threat Despite Yen Weakness — Mint Markets, 2026-12-29. https://www.livemint.com/market/strategists-downplay-intervention-threat-despite-yen-weakness-11798512353946.html
- Source: Dollar stands strong as strikes on Cuba lift safe-haven demand, yen lingers — ET Markets, 2026-12-29. https://economictimes.indiatimes.com/markets/forex/forex-news/dollar-stands-strong-as-strikes-on-cuba-lift-safe-haven-demand-yen-lingers/articleshow/137125621.cms
- Source: Euro set for worst year since 2015; yen on intervention watch — ET Markets, 2026-12-28. https://economictimes.indiatimes.com/markets/forex/euro-set-for-worst-year-since-2015-yen-on-intervention-watch/articleshow/137094842.cms
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-12 (d=0.0), 2025-07-30 (d=0.01)

### [RED 4.09] commodities · 2 series ↓
- comex_gold [COMMODITIES]: last 3617.50, z20 -1.26, zc 0.03, resid-z 0.22 [quiet], 1d 0.04%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 42.45, z20 -0.56, zc 0.01, resid-z 1.07 [quiet], 1d 0.02%, 1y-pct=4; co-occur[gold_silver] same-direction (channel VALID)
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.544 via comex_gold, z -1.11, reacted); nifty_metal (rho 0.456 via comex_gold, z -1.74, reacted); midcap_largecap_ratio (rho 0.424 via comex_gold, z -1.15, reacted)
- Watch next: gold_silver_ratio (inverse) — not yet - watch; rho -0.708 vs comex_gold, historically leads by 2d
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.663 vs comex_gold, historically leads by 1d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.541 vs comex_silver, historically leads by 4d
- **India receivers**: dyn_muthootfin_ns (rho 0.544, z -1.11); nifty_metal (rho 0.456, z -1.74); midcap_largecap_ratio (rho 0.424, z -1.15)
- Source: Gold inches higher as investors await Fed minutes for rate clues — ET Markets, 2026-12-29. https://economictimes.indiatimes.com/markets/commodities/news/gold-inches-higher-as-investors-await-fed-minutes-for-rate-clues/articleshow/137125640.cms
- Source: Gold, Silver prices forecast 2027: Dollar strength, Fed rate hike bets cloud recovery prospects | Experts shares rates — Mint Markets, 2026-12-28. https://www.livemint.com/market/gold-silver-prices-forecast-2027-dollar-strength-fed-rate-hike-bets-cloud-recovery-prospects-experts-shares-rates-11798457493852.html
- Source: Gold may rebound next year after sharp correction in 2026, say experts — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/markets/commodities/gold-may-rebound-40-to-5000-in-2027-after-sharp-correction-says-experts/article71861389.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-15 (d=0.09), 2026-05-15 (d=0.16)

## Watchlist (below surfacing floor)
dyn_tatatech_ns ↓ (4.01), dyn_chkp ↑ (3.88), indices · 3 series ↑ (3.81), gold_silver_ratio ↓ (3.22), dyn_eternal_ns ↑ (3.07), nifty_fmcg ↓ (2.79), dyn_cartrade_ns ↓ (2.72), dyn_motilalofs_bo ↑ (2.63), dyn_rc ↓ (2.5), dyn_coin ↓ (2.09), dyn_301077_sz ↓ (2.02), dyn_havells_ns ↓ (1.89)

## India macro
- nifty_50: 25328.0508 (1d -0.25%, z20 -1.88, flag amber)
- nifty_midcap_100: 60853.0508 (1d -0.18%, z20 -2.07, flag amber)
- usd_inr: 93.6800 (1d 0.91%, z20 3.87, flag red)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4026 (1d 0.07%, z20 -1.15, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-3d · Kharif sowing data T-3d · IMD weekly rainfall T-6d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 57.6 — "Stock recommendations for 29 December from MarketSmith India"
- INOXINDIA.NS (INOX INDIA LIMITED) score 55.9 — "Stock recommendations for 29 December from MarketSmith India"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 55.0 — "Stock recommendations for 29 December from MarketSmith India"
- INDIANB.NS (INDIAN BANK) score 34.2 — "Indian shares likely to see muted start as Hormuz attacks lift oil prices"
- TECHM.NS (TECH MAHINDRA LIMITED) score 27.5 — "Anjali Labtech share price & IPO listing Highlights: Anjali LabTech shares soar 55% in str"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 27.2 — "Anjali Labtech share price & IPO listing Highlights: Anjali LabTech shares soar 55% in str"
- TECH (Bio-Techne Corp) score 27.2 — "Anjali Labtech share price & IPO listing Highlights: Anjali LabTech shares soar 55% in str"
- BAC (Bank of America Corporation) score 26.4 — "Bandhan Bank stock in focus today after lender reports cyber security incident; read full "
- CHKP (Check Point Software Technolog) score 25.8 — "We fear our 401(k) will run out — so why do we treat our paychecks as infinite?"
- 301077.SZ (CHINASTARS) score 24.2 — "US markets today: USA Rare Earth, MP Materials and other rare earth stocks jump after esca"
- HDB (HDFC Bank Limited) score 23.4 — "Bandhan Bank stock in focus today after lender reports cyber security incident; read full "
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 23.1 — "Bandhan Bank stock in focus today after lender reports cyber security incident; read full "
- IDBI.NS (IDBI BANK LIMITED) score 23.1 — "Bandhan Bank stock in focus today after lender reports cyber security incident; read full "
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 23.1 — "Bandhan Bank stock in focus today after lender reports cyber security incident; read full "
- OHI (Omega Healthcare Investors, In) score 19.4 — "Gold inches higher as investors await Fed minutes for rate clues"
- TGT (Target Corporation) score 15.9 — "TRUMP ANNOUNCES U.S. MILITARY STRIKES ON CUBA President Trump says U.S. forces launched pr"
- NVDA (NVIDIA Corporation) score 14.1 — "US markets today: How Nvidia, Broadcom, AMD and other AI stocks performed amid fall in Wal"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 13.1 — "The 10 Biggest Energy Stories of 2026"
- BOND (PIMCO Active Bond Exchange-Tra) score 11.2 — "Bonds to be rangebound amid thin volumes"
- COIN (Coinbase Global, Inc.) score 10.9 — "Global Market Today: Asian shares gain on hopes Cuba tensions will be brief"
- BLLN (BillionToOne, Inc.) score 10.8 — "U.S. EQUITY FUNDS SEE BIGGEST INFLOWS IN FIVE WEEKS U.S. equity funds attracted $34.45 bil"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 8.9 — "Small-cap stock rises 9% today despite Sensex, Nifty 50 fall | Should you add in your port"
- GLO.PA (GL Events) score 8.8 — "GOOGL - GOOGLE RESTRICTS GEMINI OVER ENCRYPTION-BREAKING RISKS Google DeepMind is rolling "
- LTH (Life Time Group Holdings, Inc.) score 8.4 — "Gold Declines With Equities as Chip Concerns Dampen Sentiment"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 7.0 — "Adani Group steals the Dalal Street show, leaves Tata and Reliance behind in 2026"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.8 — "U.S. LAWMAKERS WARN TRUMP AGAINST MILITARY STRIKES ON CUBA Democrats and several Republica"
- TATASTEEL.BO (TATA STEEL LTD.) score 6.7 — "Top stocks to watch today: Tata Motors, Ola Electric, Nykaa, RVNL shares in focus on Tuesd"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 6.0 — "Top stocks to watch today: Tata Motors, Ola Electric, Nykaa, RVNL shares in focus on Tuesd"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 6.0 — "Top stocks to watch today: Tata Motors, Ola Electric, Nykaa, RVNL shares in focus on Tuesd"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 4.7 — "Tech Query: Tata Steel, Bharat Petroleum Corporation Limited (BPCL), Jaiprakash Power Vent"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 4.5 — "Tech Query: Tata Steel, Bharat Petroleum Corporation Limited (BPCL), Jaiprakash Power Vent"
- BZ=F (Brent Crude Oil Last Day Finan) score 4.5 — "TRUMP ON CUBA: HAVEN'T HEARD THAT STRIKE VIOLATED INTERNATIONAL LAW TRUMP ON CUBA: RUBIO C"
- JIOFIN.BO (Jio Financial Services Limited) score 4.0 — "Global investors return to Indian financial stocks, favour banks over NBFCs: Nuvama"
- YESBANK.NS (YES BANK LIMITED) score 3.5 — "Bandhan Bank stock in focus today after lender reports cyber security incident; read full "
- ETERNAL.NS (ETERNAL LIMITED) score 3.0 — "Tech picks: Eternal among 4 stocks to buy for healthy returns in short term"
- RC (Ready Capital Corporation) score 2.8 — "TRUMP: WE MAY GO ALL THE WAY IN CUBA TRUMP: CUBA IS READY TO COLLAPSE TRUMP: CUBA WILL BE "
- MOTILALOFS.BO (MOTILAL OSWAL FINANCIAL SERVIC) score 2.4 — "Top 10 stocks to buy in 2027: Motilal Oswal sees up to 37% upside in these shares; check t"
- MU (Micron Technology, Inc.) score 2.2 — "US Markets today: Nasdaq Futures down 1%; Nvidia, Anthropic, Micron fall up to 4%; can Cub"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 2.1 — "Nvidia to overhaul compliance, says CEO Jensen Huang"
- BOSCHLTD.NS (BOSCH LIMITED) score 1.8 — "Bosch among 4 stocks close crossing below VWAP. Do you own any?"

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