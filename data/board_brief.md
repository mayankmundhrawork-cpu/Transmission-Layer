# Transmission Layer — board brief · 2026-12-29 21:11Z

data as of **2026-12-29** · 97 series · 10 red / 34 amber · 8 events surfaced (28 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.357, 3d in regime; vol-pct 0.301, breadth-off 0.412, Markov P(high-vol) 0.047)
- [WEAK] **safe_haven_gold** — corr20 -0.17, corr60 -0.24, last shift 2026-10-29. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.91, last shift 2026-01-30. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.27, corr60 0.22, last shift 2026-09-22. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 -0.05, corr60 -0.09, last shift 2026-10-23. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.89, last shift 2026-11-03. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.01, corr60 0.06, last shift 2026-10-16. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.37, corr60 0.07, last shift 2026-10-22. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.46, corr60 0.42, last shift 2026-10-29. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **2 of 88** scanned series survive multiplicity control (effective p ≤ 3.221588122936936e-07)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.511** (n=1205) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.813** (n=1891) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 8.63] natgas ↓
- natgas [COMMODITIES]: last 2.79, z20 -3.63, zc -1.70, resid-z -2.55 [unexplained], 1d -6.73%, 1-session move -6.73% ≥ 5.0%; |z20|=3.63
- **Mechanism**: natgas ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: usd_inr (rho -0.38 via natgas, z 3.49, reacted)
- **India receivers**: usd_inr (rho -0.38, z 3.49)
- Source: Colombia Turns to More Imported LNG as Domestic Production Falls — OilPrice, 2026-12-29. https://oilprice.com/Latest-Energy-News/World-News/Colombia-Turns-to-More-Imported-LNG-as-Domestic-Production-Falls.html
- Source: U.S. natural gas pipeline exports to Mexico hit record high in 3rd quarter 2026 — EIA Today in Energy, 2026-12-29. https://www.eia.gov/todayinenergy/detail.php?id=68664
- Source: Another Qatari LNG Carrier Hit in the Strait of Hormuz — OilPrice, 2026-12-29. https://oilprice.com/Latest-Energy-News/World-News/Another-Qatari-LNG-Carrier-Hit-in-the-Strait-of-Hormuz.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [RED 8.49] usd_inr ↑
- usd_inr [FX]: last 93.57, z20 3.49, zc 2.26, resid-z 2.14 [unexplained], 1d 0.78%, 20d range extreme; |z20|=3.49
- **Mechanism**: usd_inr ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.385 via usd_inr, z -1.64, reacted)
- **India receivers**: nifty_it (rho -0.385, z -1.64)
- Source: Sensex, Nifty fall on F&O expiry; rupee weakens to six-week low — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/sensex-nifty-fall-on-fo-expiry-rupee-weakens-to-six-week-low/article71868474.ece
- Source: Sensex today | Stock Market Highlights: Sensex closed at 0.41%, Nifty down at 0.46% due to rising crude prices, rupee depreciation, elevated US Treasury yields — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-29th-december-2026/article71865352.ece
- Source: Rupee slides 2 paise to settle at 93.60 against US dollar — ET Markets, 2026-12-29. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-slides-2-paise-to-settle-at-93-60-against-us-dollar/articleshow/137137186.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [RED 6.49] cross-asset · 3 series ↓
- comex_gold [COMMODITIES]: last 3555.00, z20 -2.18, zc -0.92, resid-z 0.22 [quiet], 1d -1.33%, |z20|=2.18; 1y-pct=1; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 41.35, z20 -1.25, zc -0.17, resid-z 1.46 [quiet], 1d -0.48%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 85.96, z20 0.17, zc n/a, resid-z n/a [quiet], 1d -0.86%, GSR>85 (extreme high)
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.531 via comex_gold, z -0.35, quiet); nifty_metal (rho 0.466 via comex_gold, z -1.98, reacted); dyn_jiofin_bo (rho 0.423 via comex_gold, z -1.77, reacted)
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.648 vs comex_gold, historically leads by 1d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.544 vs gold_silver_ratio, historically leads by 4d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.541 vs comex_silver, historically leads by 4d
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.531 vs comex_gold, historically leads by 4d
- Watch next: dyn_nvda (inverse) — not yet - watch; rho -0.5 vs gold_silver_ratio, historically leads by 4d
- **India receivers**: dyn_muthootfin_ns (rho 0.531, z -0.35); nifty_metal (rho 0.466, z -1.98); dyn_jiofin_bo (rho 0.423, z -1.77)
- Source: Gold, silver rate forecast: Will US Fed minutes trigger fresh rally or extend correction? Price prediction, levels — Mint Markets, 2026-12-29. https://www.livemint.com/market/stock-market-news/gold-silver-rate-forecast-will-us-fed-minutes-trigger-fresh-rally-or-extend-correction-price-prediction-levels-11798542708346.html
- Source: India gold rate forecast 2027: After 33% correction from peak, is a rebound on the cards next year? Experts weigh in — Mint Markets, 2026-12-29. https://www.livemint.com/market/commodities/india-gold-rate-forecast-2027-after-33-correction-from-peak-is-gold-set-for-a-rebound-next-year-experts-weigh-in-11798544945172.html
- Source: Today’s Gold Rate in India December 29: Gold prices up in Delhi, Mumbai, Kolkata, Chennai, Bengaluru — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-delhi-mumbai-kolkata-chennai-bengaluru-hyderabad-pune-gold-rates-metro-cities-december-29-2026/article71868001.ece
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [AMBER 6.03] cross-asset · 4 series ↓
- nifty_50 [INDICES]: last 25223.30, z20 -2.37, zc -0.92, resid-z -0.98 [quiet], 1d -0.66%, |z20|=2.37
- nifty_midcap_100 [INDICES]: last 60840.55, z20 -2.09, zc -0.28, resid-z 0.77 [quiet], 1d -0.20%, |z20|=2.09
- nifty_metal [INDICES]: last 11294.05, z20 -1.98, zc -0.77, resid-z 0.10 [quiet], 1d -0.80%, |z20|=1.98
- dyn_jiofin_bo [EQUITIES]: last 201.35, z20 -1.77, zc -0.96, resid-z -0.34 [quiet], 1d -1.27%, 1y-pct=0
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-07-21 (z-distance 1.2).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.686 via nifty_metal, z -0.35, quiet); dyn_bajfinance_ns (rho 0.671 via nifty_50, z -0.0, quiet); dyn_idbi_ns (rho 0.656 via nifty_midcap_100, z -1.84, reacted); nifty_fmcg (rho 0.637 via nifty_50, z -2.52, reacted); dyn_adanient_bo (rho 0.599 via nifty_metal, z -1.61, reacted)
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.635 vs nifty_midcap_100, historically leads by 4d
- Watch next: dyn_bajfinance_ns (co-move) — not yet - watch; rho 0.671 vs nifty_50
- Watch next: kospi (inverse) — not yet - watch; rho -0.551 vs nifty_50
- **India receivers**: dyn_muthootfin_ns (rho 0.686, z -0.35); dyn_bajfinance_ns (rho 0.671, z -0.0); dyn_idbi_ns (rho 0.656, z -1.84); nifty_fmcg (rho 0.637, z -2.52)
- Source: Sensex, Nifty fall on F&O expiry; rupee weakens to six-week low — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/sensex-nifty-fall-on-fo-expiry-rupee-weakens-to-six-week-low/article71868474.ece
- Source: Nifty 50 prediction for tomorrow, Wednesday, December 30: A break below this level could trigger more selling — Mint Markets, 2026-12-29. https://www.livemint.com/market/stock-market-news/nifty-50-prediction-for-tomorrow-wednesday-december-30-a-break-below-this-level-could-trigger-more-selling-11798547462329.html
- Source: Sensex today | Stock Market Highlights: Sensex closed at 0.41%, Nifty down at 0.46% due to rising crude prices, rupee depreciation, elevated US Treasury yields — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-29th-december-2026/article71865352.ece
- Historical analogues: 2025-07-21 (d=1.2), 2025-12-26 (d=1.26), 2025-12-15 (d=1.32)

### [AMBER 6.0] brent ↓
- brent [COMMODITIES]: last 86.90, z20 -1.00, zc -1.28, resid-z -1.37 [quiet], 1d -3.61%, 1-session move -3.61% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.415 via brent, z -1.77, reacted)
- **India receivers**: dyn_jiofin_bo (rho -0.415, z -1.77)
- Source: Brent Near $90, Russian Oil Below $50 as Discounts Hit Records — OilPrice, 2026-12-29. https://oilprice.com/Latest-Energy-News/World-News/Brent-Near-90-Russian-Oil-Below-50-as-Discounts-Hit-Records.html
- Source: Dangote Refinery Increasingly Relies on Domestic Nigerian Crude — OilPrice, 2026-12-29. https://oilprice.com/Latest-Energy-News/World-News/Dangote-Refinery-Increasingly-Relies-on-Domestic-Nigerian-Crude.html
- Source: Hormuz Tensions Keep Brent Above $90 Into Year-End — OilPrice, 2026-12-29. https://oilprice.com/Energy/Crude-Oil/Hormuz-Tensions-Keep-Brent-Above-90-Into-Year-End.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 5.48] dyn_yesbank_ns ↑
- dyn_yesbank_ns [EQUITIES]: last 21.16, z20 3.48, zc -0.08, resid-z -0.34 [quiet], 1d -0.19%, |z20|=3.48
- **Mechanism**: dyn_yesbank_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-01-23 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_indianb_ns (rho 0.449 via dyn_yesbank_ns, z -2.54, reacted); dyn_muthootfin_ns (rho 0.418 via dyn_yesbank_ns, z -0.35, quiet); dyn_idbi_ns (rho 0.4 via dyn_yesbank_ns, z -1.84, reacted); dyn_techm_ns (rho -0.394 via dyn_yesbank_ns, z -1.61, reacted); dyn_jiofin_bo (rho 0.373 via dyn_yesbank_ns, z -1.77, reacted)
- **India receivers**: dyn_indianb_ns (rho 0.449, z -2.54); dyn_muthootfin_ns (rho 0.418, z -0.35); dyn_idbi_ns (rho 0.4, z -1.84); dyn_techm_ns (rho -0.394, z -1.61)
- Source: Yes Bank shares slips after rally on SMFG stake reports — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/stock-markets/yes-bank-slips-after-rally-on-smfg-stake-reports/article71867645.ece
- Source: Japan's SMFG plans to raise stake in Yes Bank; open offer, fresh equity issue likely: Report. Shares up 18% in December — Mint Markets, 2026-12-28. https://www.livemint.com/market/stock-market-news/japans-smfg-plans-to-raise-stake-in-yes-bank-open-offer-fresh-equity-issue-likely-report-shares-up-18-in-december-11798452941983.html
- Source: Yes Bank rises as Japan's SMFG aims to increase stake — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/money-and-banking/yes-bank-rises-as-japans-smfg-aims-to-increase-stake/article71864027.ece
- Historical analogues: 2026-01-23 (d=0.0), 2025-08-04 (d=0.09), 2025-12-18 (d=0.15)

### [AMBER 5.23] fx · 3 series ↓
- eur_usd [FX]: last 1.06, z20 -1.91, zc -1.48, resid-z -1.71 [unexplained], 1d -0.64%, |z20|=1.91; 1y-pct=0
- gbp_usd [FX]: last 1.27, z20 -1.50, zc -1.10, resid-z -1.17 [quiet], 1d -0.41%, 1y-pct=0
- aud_usd [FX]: last 0.65, z20 -0.42, zc -0.36, resid-z -0.03 [quiet], 1d -0.17%, 1y-pct=3
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_havells_ns (rho -0.432 via aud_usd, z -1.8, reacted)
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.601 vs aud_usd
- **India receivers**: dyn_havells_ns (rho -0.432, z -1.8)
- Source: Euro set for worst year since 2015; yen on intervention watch — ET Markets, 2026-12-28. https://economictimes.indiatimes.com/markets/forex/euro-set-for-worst-year-since-2015-yen-on-intervention-watch/articleshow/137094842.cms
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [AMBER 5.09] cross-asset · 2 series ↑
- dyn_thrc [EQUITIES]: last 0.30, z20 -2.26, zc -3.99, resid-z -6.73 [unexplained], 1d 0.00%, |z20|=2.26; 1y-pct=1
- sofr [RATES]: last 4.22, z20 1.27, zc 0.66, resid-z 0.57 [quiet], 1d 0.00%, 1y-pct=99
- **Mechanism**: cross-asset · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). 
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: What Comes Next for Cuba After the U.S. Strikes on Havana? — OilPrice, 2026-12-29. https://oilprice.com/Geopolitics/International/What-Comes-Next-for-Cuba-After-the-US-Strikes-on-Havana.html
- Source: TRUMP CONFIRMS U.S. STRIKES ON CUBA, THREATENS FURTHER ATTACKS President Trump says U.S. forces destroyed a military facility and naval shipyard in Havana, allegedly used to develop aerial and amphibious attack drones. In a statement issued at 2:08 a.m. ET, Trump claimed the operation had eliminated — DeItaone, 2026-12-28. https://t.me/walter_bloomberg/40032
- Source: TRUMP ANNOUNCES U.S. MILITARY STRIKES ON CUBA President Trump says U.S. forces launched precision strikes on military targets in Havana, targeting Cuba’s alleged drone and missile program, Reuters reports. U.S. F-35 fighter jets struck a military facility and naval shipyard, according to Defense Sec — DeItaone, 2026-12-28. https://t.me/walter_bloomberg/40028

## Watchlist (below surfacing floor)
dxy ↑ (4.76), dyn_tech ↑ (4.5), dyn_glo_pa ↑ (4.44), usd_jpy ↑ (4.27), dyn_chkp ↑ (4.12), dyn_tatatech_ns ↓ (4.09), indices · 3 series ↑ (3.59), dyn_eternal_ns ↑ (3.01), dyn_motilalofs_bo ↑ (2.88), dyn_cartrade_ns ↓ (2.6), dyn_indianb_ns ↓ (2.54), nifty_fmcg ↓ (2.52)

## India macro
- nifty_50: 25223.3008 (1d -0.66%, z20 -2.37, flag amber)
- nifty_midcap_100: 60840.5508 (1d -0.20%, z20 -2.09, flag amber)
- usd_inr: 93.5670 (1d 0.78%, z20 3.49, flag red)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4121 (1d 0.46%, z20 0.04, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-3d · Kharif sowing data T-3d · IMD weekly rainfall T-6d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 58.1 — "India bonds slide as US debt selloff compounds supply pain"
- INOXINDIA.NS (INOX INDIA LIMITED) score 57.6 — "India bonds slide as US debt selloff compounds supply pain"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 55.9 — "India bonds slide as US debt selloff compounds supply pain"
- INDIANB.NS (INDIAN BANK) score 34.4 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- CHKP (Check Point Software Technolog) score 29.4 — "Mukul Agrawal portfolio stock up 440% in 5 years, SBI Sec bullish on Daawat rice maker, LT"
- TECHM.NS (TECH MAHINDRA LIMITED) score 28.9 — "US Stock Market live updates: US stocks edge lower as Cuba tensions and tech jitters dent "
- CARTRADE.NS (CARTRADE TECH LIMITED) score 28.6 — "US Stock Market live updates: US stocks edge lower as Cuba tensions and tech jitters dent "
- TECH (Bio-Techne Corp) score 28.6 — "US Stock Market live updates: US stocks edge lower as Cuba tensions and tech jitters dent "
- BAC (Bank of America Corporation) score 26.0 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- HDB (HDFC Bank Limited) score 23.5 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 23.3 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- IDBI.NS (IDBI BANK LIMITED) score 23.2 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 23.2 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- OHI (Omega Healthcare Investors, In) score 21.3 — "PE-backed IPO exits hit record 50 in 2026 as investors turn to public markets"
- TGT (Target Corporation) score 21.0 — "Multibagger auto ancillary stock up 620% in 3 years, Motilal Oswal sees another 25% upside"
- 301077.SZ (CHINASTARS) score 20.5 — "US markets today: USA Rare Earth, MP Materials and other rare earth stocks jump after esca"
- BOND (PIMCO Active Bond Exchange-Tra) score 15.1 — "India bonds slide as US debt selloff compounds supply pain"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 15.0 — "Vedanta Aluminium vs NALCO: Which stock could gain as experts see aluminium prices stabili"
- NVDA (NVIDIA Corporation) score 13.8 — "US Markets Today: Nvidia shares struggle to stage year-end rebound, down 24% in 2026; what"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 13.0 — "Wars Cost Energy Importers $680 Billion in Extra Fuel Costs"
- BLLN (BillionToOne, Inc.) score 12.9 — "Wars Cost Energy Importers $680 Billion in Extra Fuel Costs"
- COIN (Coinbase Global, Inc.) score 11.1 — "8 remarkable trades in global markets in 2026"
- GLO.PA (GL Events) score 9.3 — "Stock market tax revenue rises 8.4 times in 9 years, trade body seeks investor relief in B"
- LTH (Life Time Group Holdings, Inc.) score 9.0 — "NBFC stocks down up to 30% in 3 months! InCred sees up to 70% upside in these 9 stocks. Ti"
- MOTILALOFS.BO (MOTILAL OSWAL FINANCIAL SERVIC) score 7.8 — "Multibagger auto ancillary stock up 620% in 3 years, Motilal Oswal sees another 25% upside"
- BZ=F (Brent Crude Oil Last Day Finan) score 7.5 — "US markets: Xerox shares fly 245% in 8 days, Eastman Kodak rises 45%; what's behind big ju"
- TATASTEEL.BO (TATA STEEL LTD.) score 7.5 — "This Tata group stock falls over 5% today; what’s driving the decline? Experts weigh in"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 6.9 — "This Tata group stock falls over 5% today; what’s driving the decline? Experts weigh in"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 6.9 — "This Tata group stock falls over 5% today; what’s driving the decline? Experts weigh in"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.7 — "Singer Børns sells charming L.A. bungalow for $1.3 million, just 2 years after buying it"
- YESBANK.NS (YES BANK LIMITED) score 6.6 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 5.9 — "Adani Group steals the Dalal Street show, leaves Tata and Reliance behind in 2026"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 5.0 — "Broker’s Call: IIFL Finance (Buy)"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 4.8 — "Broker’s Call: IIFL Finance (Buy)"
- JIOFIN.BO (Jio Financial Services Limited) score 4.4 — "Should I start tax-loss harvesting and sell my mutual funds by Dec. 31? My financial advis"
- RC (Ready Capital Corporation) score 3.4 — "Want to work less but not ready to retire? Here’s how to make the shift."
- THRC (Havana Roasters Coffee Compani) score 2.6 — "What Comes Next for Cuba After the U.S. Strikes on Havana?"
- ETERNAL.NS (ETERNAL LIMITED) score 2.5 — "Tech picks: Eternal among 4 stocks to buy for healthy returns in short term"
- GOOGL (Google) score 2.5 — "Alphabet Stock: Why Google parent shares are under pressure"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 1.7 — "Nvidia to overhaul compliance, says CEO Jensen Huang"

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