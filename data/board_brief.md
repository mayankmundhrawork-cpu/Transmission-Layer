# Transmission Layer — board brief · 2026-12-24 00:15Z

data as of **2026-12-24** · 97 series · 6 red / 40 amber · 8 events surfaced (31 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.354, 4d in regime; vol-pct 0.295, breadth-off 0.412, Markov P(high-vol) 0.268)
- [INVERTED] **safe_haven_gold** — corr20 -0.44, corr60 -0.23, last shift 2026-10-27. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-02-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.55, corr60 0.23, last shift 2026-09-25. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.03, corr60 -0.07, last shift 2026-10-28. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.89, last shift 2026-10-29. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.08, corr60 0.04, last shift 2026-10-14. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.35, corr60 0.07, last shift 2026-08-21. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.56, corr60 0.43, last shift 2026-10-27. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 86** scanned series survive multiplicity control (effective p ≤ 0.0003708547938665596)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.509** (n=1159) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.804** (n=1962) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.444** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 6.67] cross-asset · 3 series ↓
- comex_gold [COMMODITIES]: last 3633.50, z20 -1.04, zc -0.01, resid-z -0.37 [quiet], 1d -0.02%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 42.21, z20 -0.78, zc -0.00, resid-z 1.39 [quiet], 1d -0.01%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 86.09, z20 0.35, zc n/a, resid-z n/a [quiet], 1d -0.01%, GSR>85 (extreme high); 1y-pct=96
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.557 via comex_gold, z -1.09, reacted); nifty_metal (rho 0.463 via comex_gold, z -1.97, reacted)
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.634 vs comex_gold, historically leads by 1d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.522 vs comex_silver, historically leads by 4d
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.517 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.557, z -1.09); nifty_metal (rho 0.463, z -1.97)
- Source: Silver prices crash 37.6% in 2026: Should investors hold, exit or buy the dip? — Mint Markets, 2026-12-23. https://www.livemint.com/market/commodities/silver-prices-crash-37-6-in-2026-should-investors-hold-exit-or-buy-the-dip-11798046263739.html
- Source: Gold may rise — BusinessLine Mkts, 2026-12-23. https://www.thehindubusinessline.com/opinion/columns/gnanasekaar-t/gold-may-rise/article64677690.ece
- Source: Mint Explainer: Will gold regain its shine in 2027? — Mint Markets, 2026-12-23. https://www.livemint.com/market/gold-price-correction-dollar-us-yields-fed-rates-11798017368402.html
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [AMBER 5.65] cross-asset · 4 series ↓
- nifty_midcap_100 [INDICES]: last 61294.65, z20 -1.98, zc 0.31, resid-z 0.34 [quiet], 1d 0.23%, |z20|=1.98
- nifty_metal [INDICES]: last 11409.70, z20 -1.97, zc -0.04, resid-z -0.02 [quiet], 1d -0.04%, |z20|=1.97
- dyn_jiofin_bo [EQUITIES]: last 204.00, z20 -1.82, zc 0.75, resid-z 0.66 [quiet], 1d 1.02%, 1y-pct=0
- dyn_muthootfin_ns [EQUITIES]: last 2461.20, z20 -1.09, zc 0.77, resid-z 0.49 [quiet], 1d 1.48%, 1y-pct=3
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-23 (z-distance 0.53).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_50 (rho 0.624 via dyn_jiofin_bo, z -1.96, reacted); dyn_adanient_bo (rho 0.616 via dyn_jiofin_bo, z -2.15, reacted); nifty_fmcg (rho 0.6 via nifty_midcap_100, z -1.55, reacted); dyn_tatatech_ns (rho 0.597 via nifty_midcap_100, z -2.81, reacted); dyn_bajfinance_ns (rho 0.548 via dyn_jiofin_bo, z -0.38, quiet)
- Watch next: dyn_bajfinance_ns (co-move) — not yet - watch; rho 0.542 vs nifty_midcap_100
- Watch next: hang_seng (co-move) — not yet - watch; rho 0.541 vs dyn_muthootfin_ns
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.54 vs dyn_muthootfin_ns
- **India receivers**: nifty_50 (rho 0.624, z -1.96); dyn_adanient_bo (rho 0.616, z -2.15); nifty_fmcg (rho 0.6, z -1.55); dyn_tatatech_ns (rho 0.597, z -2.81)
- Source: Muthoot, Manappuram, IIFL Finance: Gold loan shares rally post yesterday's dip post FM Sitharaman's gold auction remarks — Mint Markets, 2026-12-23. https://www.livemint.com/market/stock-market-news/muthoot-manappuram-iifl-finance-gold-loan-shares-rally-post-yesterdays-dip-post-fm-sitharamans-gold-auction-remarks-11798012684404.html
- Source: FPIs buy Financial Services shares worth  ₹1.06 lakh crore since November 2026; will this inflow sustain? — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/fpis-buy-financial-services-shares-worth-rs-1-06-lakh-crore-since-november-2026-will-this-inflow-sustain-11797927569393.html
- Historical analogues: 2025-12-23 (d=0.53), 2025-12-31 (d=0.69), 2025-07-02 (d=0.77)

### [AMBER 5.25] cross-asset · 3 series ↑
- vix [INDICES]: last 15.68, z20 -1.93, zc -1.03, resid-z n/a [quiet], 1d -9.68%, |z20|=1.93
- nasdaq_100 [INDICES]: last 27859.79, z20 1.57, zc 0.58, resid-z -1.30 [quiet], 1d 1.23%, |z20|=1.57
- dyn_nvda [EQUITIES]: last 140.72, z20 0.18, zc 0.87, resid-z -1.31 [quiet], 1d 4.31%, 1y-pct=5
- **Mechanism**: cross-asset · 3 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-04 (z-distance 0.1).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (inverse) — not yet - watch; rho -0.852 vs vix, historically leads by 1d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.675 vs nasdaq_100, historically leads by 1d
- Watch next: dow_jones (inverse) — not yet - watch; rho -0.786 vs vix
- Watch next: eth_usd (inverse) — not yet - watch; rho -0.58 vs vix, historically leads by 5d
- Watch next: hy_oas (co-move) — not yet - watch; rho 0.698 vs vix
- Source: US stocks end higher on Nvidia but trade choppy as inflation data spurs caution — ET Markets, 2026-12-23. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/us-stocks-end-higher-on-nvidia-but-trade-choppy-as-inflation-data-spurs-caution/articleshow/136996086.cms
- Source: Wall St rises with Nvidia but trade choppy as inflation data spurs caution — Mint Markets, 2026-12-23. https://www.livemint.com/market/wall-st-rises-with-nvidia-but-trade-choppy-as-inflation-data-spurs-caution-11798054169655.html
- Source: US Market Highlights: US stocks end higher as Nvidia leads chip rally, inflation concerns keep markets choppy — ET Markets, 2026-12-23. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/stock-market-live-updates-dow-jones-nasdaq-sp-500-fed-inflation-data-nvidia-news-23rd-december-2026/liveblog/136985721.cms
- Historical analogues: 2026-05-04 (d=0.1), 2025-04-24 (d=0.27), 2025-08-28 (d=0.32)

### [RED 4.81] dyn_tatatech_ns ↓
- dyn_tatatech_ns [EQUITIES]: last 657.00, z20 -2.81, zc -0.49, resid-z -0.01 [quiet], 1d -0.92%, |z20|=2.81
- **Mechanism**: dyn_tatatech_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.597 via dyn_tatatech_ns, z -1.98, reacted); dyn_jiofin_bo (rho 0.507 via dyn_tatatech_ns, z -1.82, reacted); dyn_indusindbk_bo (rho 0.496 via dyn_tatatech_ns, z 1.07, reacted); nifty_metal (rho 0.455 via dyn_tatatech_ns, z -1.97, reacted); dyn_havells_ns (rho 0.449 via dyn_tatatech_ns, z -2.2, reacted)
- **India receivers**: nifty_midcap_100 (rho 0.597, z -1.98); dyn_jiofin_bo (rho 0.507, z -1.82); dyn_indusindbk_bo (rho 0.496, z 1.07); nifty_metal (rho 0.455, z -1.97)
- Source: Tata AIA launches Global Leaders Fund — BusinessLine Mkts, 2026-12-23. https://www.thehindubusinessline.com/markets/tata-aia-launches-global-leaders-fund/article71848651.ece
- Source: Tata Steel outlook remains negative — BusinessLine Mkts, 2026-12-23. https://www.thehindubusinessline.com/markets/tata-steel-outlook-remains-negative/article64677683.ece
- Source: Tata Capital eyes dollar debt sale in 2027, bankers say — ET Markets, 2026-12-23. https://economictimes.indiatimes.com/markets/bonds/tata-capital-eyes-dollar-debt-sale-in-2027-bankers-say/articleshow/136969208.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-12-26 (d=0.0), 2025-02-20 (d=0.02)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Retailers are patenting tech that could use your data to set in-store prices — and takes it further online — MarketWatch Top, 2026-12-23. https://www.marketwatch.com/story/retailers-are-patenting-tech-that-could-use-your-data-to-set-in-store-prices-and-takes-it-further-online-de179efa?mod=mw_rss_topstories
- Source: India tech funding reaches $11.9 billion in 2026: Tracxn  report — BusinessLine Mkts, 2026-12-23. https://www.thehindubusinessline.com/markets/india-tech-funding-reaches-119-billion-in-2026-tracxn-report/article71848507.ece
- Source: Sensex, Nifty slip as Tech Mahindra, Indigo, Suzuki drags — BusinessLine Mkts, 2026-12-23. https://www.thehindubusinessline.com/markets/sensex-nifty-slip-as-tech-mahindra-drags/article71847658.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.26] dyn_indianb_ns ↓
- dyn_indianb_ns [EQUITIES]: last 875.00, z20 -2.26, zc -0.46, resid-z -0.42 [quiet], 1d -0.88%, |z20|=2.26
- **Mechanism**: dyn_indianb_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho 0.505 via dyn_indianb_ns, z -1.26, reacted); dyn_tataelxsi_ns (rho 0.499 via dyn_indianb_ns, z -0.77, quiet); nifty_midcap_100 (rho 0.481 via dyn_indianb_ns, z -1.98, reacted); nifty_50 (rho 0.474 via dyn_indianb_ns, z -1.96, reacted); dyn_bajfinance_ns (rho 0.474 via dyn_indianb_ns, z -0.38, quiet)
- **India receivers**: nifty_it (rho 0.505, z -1.26); dyn_tataelxsi_ns (rho 0.499, z -0.77); nifty_midcap_100 (rho 0.481, z -1.98); nifty_50 (rho 0.474, z -1.96)
- Source: South Indian Bank share price crash: Bank stock down 5% - Buying opportunity or value trap? Check technical targets — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/south-indian-bank-share-price-crash-bank-stock-down-5-buying-opportunity-or-value-trap-check-technical-targets-11797926894898.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-02-06 (d=0.0), 2026-01-23 (d=0.02)

### [AMBER 4.21] natgas ↓
- natgas [COMMODITIES]: last 3.19, z20 -2.21, zc 0.01, resid-z -3.56 [unexplained], 1d 0.03%, |z20|=2.21
- **Mechanism**: natgas ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: $320 Billion LNG Investment Boom Revives Oversupply Fears — OilPrice, 2026-12-23. https://oilprice.com/Energy/Natural-Gas/320-Billion-LNG-Investment-Boom-Revives-Oversupply-Fears.html
- Source: LNG Glut Pushed Back as Qatar’s Export Disruptions Drag Into 2027 — OilPrice, 2026-12-23. https://oilprice.com/Energy/Natural-Gas/LNG-Glut-Pushed-Back-as-Qatars-Export-Disruptions-Drag-Into-2027.html
- Source: European Gas Prices Jump as Two LNG Tankers Are Hit Near Hormuz — OilPrice, 2026-12-23. https://oilprice.com/Energy/Energy-General/European-Gas-Prices-Jump-as-Two-LNG-Tankers-Are-Hit-Near-Hormuz.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [AMBER 4.17] dyn_chkp ↑
- dyn_chkp [EQUITIES]: last 185.12, z20 2.17, zc 1.22, resid-z 0.11 [quiet], 1d 3.47%, |z20|=2.17
- **Mechanism**: dyn_chkp ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_kaynes_ns (rho 0.514 via dyn_chkp, z -0.2, quiet); dyn_karurvysya_ns (rho -0.379 via dyn_chkp, z -1.53, reacted); nifty_it (rho -0.006 via dyn_chkp, leads 1d, z -1.26, reacted)
- Watch next: dyn_kaynes_ns (co-move) — not yet - watch; rho 0.514 vs dyn_chkp
- **India receivers**: dyn_kaynes_ns (rho 0.514, z -0.2); dyn_karurvysya_ns (rho -0.379, z -1.53); nifty_it (rho -0.006, z -1.26)
- Source: Nifty prediction for tomorrow, December 24: Bulls eye 26,000, but this crucial level could spoil the party; check levels — Mint Markets, 2026-12-23. https://www.livemint.com/market/stock-market-news/nifty-prediction-for-tomorrow-december-24-bulls-eye-26000-but-this-crucial-level-could-spoil-the-party-check-levels-11798028682107.html
- Source: Stock market holidays 2027 India full list: Check NSE, BSE calendar for trading and non-trading days - Download PDF — Mint Markets, 2026-12-23. https://www.livemint.com/market/stock-market-news/stock-market-holidays-2027-india-full-list-check-nse-bse-calendar-for-trading-and-non-trading-days-download-pdf-11798022426062.html
- Source: Stocks to buy tomorrow, December 24: SBI Securities picks Groww, SJS Enterprises; check target prices — Mint Markets, 2026-12-23. https://www.livemint.com/market/stock-market-news/stocks-to-buy-tomorrow-december-24-sbi-securities-picks-groww-sjs-enterprises-check-target-prices-11798023932573.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-07 (d=0.01), 2025-05-20 (d=0.04)

## Watchlist (below surfacing floor)
dyn_adanient_bo ↓ (4.15), dyn_glo_pa ↑ (4.12), nifty_50 ↓ (3.96), indices · 3 series ↑ (3.61), dyn_eternal_ns ↑ (3.2), cross-asset · 2 series ↓ (3.04), fx · 3 series ↓ (2.95), dyn_coalindia_ns ↓ (2.89), dyn_cartrade_ns ↓ (2.84), dyn_2545_tw ↓ (2.83), dyn_idbi_ns ↓ (2.32), dyn_havells_ns ↓ (2.2)

## India macro
- nifty_50: 25459.9492 (1d 0.05%, z20 -1.96, flag amber)
- nifty_midcap_100: 61294.6484 (1d 0.23%, z20 -1.98, flag amber)
- usd_inr: 92.7483 (1d 0.40%, z20 0.91, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4075 (1d 0.17%, z20 -0.29, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-1d · Kharif sowing data T-1d · IMD weekly rainfall T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 68.1 — "FPIs pour record ₹1.56-lakh crore into Indian equities in November"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 65.4 — "FPIs pour record ₹1.56-lakh crore into Indian equities in November"
- INOXINDIA.NS (INOX INDIA LIMITED) score 65.4 — "FPIs pour record ₹1.56-lakh crore into Indian equities in November"
- INDIANB.NS (INDIAN BANK) score 50.9 — "FPIs pour record ₹1.56-lakh crore into Indian equities in November"
- BAC (Bank of America Corporation) score 43.4 — "'The first bank to bet on me was Kotak': Swatantra's founder Ananya Birla recalls first lo"
- HDB (HDFC Bank Limited) score 40.1 — "'The first bank to bet on me was Kotak': Swatantra's founder Ananya Birla recalls first lo"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 39.0 — "'The first bank to bet on me was Kotak': Swatantra's founder Ananya Birla recalls first lo"
- IDBI.NS (IDBI BANK LIMITED) score 38.8 — "'The first bank to bet on me was Kotak': Swatantra's founder Ananya Birla recalls first lo"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 38.8 — "'The first bank to bet on me was Kotak': Swatantra's founder Ananya Birla recalls first lo"
- CHKP (Check Point Software Technolog) score 28.9 — "Nifty prediction for tomorrow, December 24: Bulls eye 26,000, but this crucial level could"
- TGT (Target Corporation) score 28.1 — "ITC Hotels shares up 45% from 52-week low; Nomura hikes target price by 17% on valuation c"
- TECHM.NS (TECH MAHINDRA LIMITED) score 27.0 — "Retailers are patenting tech that could use your data to set in-store prices — and takes i"
- 301077.SZ (CHINASTARS) score 26.6 — "China Makes New Inroads Into Central Asia’s Energy and Mining Sectors"
- OHI (Omega Healthcare Investors, In) score 26.2 — "Sebi approves removal of additional disclosure framework for FPIs. Here the key changes in"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 25.9 — "Retailers are patenting tech that could use your data to set in-store prices — and takes i"
- TECH (Bio-Techne Corp) score 25.9 — "Retailers are patenting tech that could use your data to set in-store prices — and takes i"
- NVDA (NVIDIA Corporation) score 23.4 — "US Market Highlights: US stocks end higher as Nvidia leads chip rally, inflation concerns "
- LTH (Life Time Group Holdings, Inc.) score 18.3 — "NVDA $SPCX - SPACEX TO BUY $250 BILLION IN NVIDIA CHIPS IN 2027 SpaceX is reportedly on tr"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 17.1 — "China Makes New Inroads Into Central Asia’s Energy and Mining Sectors"
- BLLN (BillionToOne, Inc.) score 16.4 — "$320 Billion LNG Investment Boom Revives Oversupply Fears"
- BOND (PIMCO Active Bond Exchange-Tra) score 16.2 — "India bonds climb as oil slide sparks bargain buying"
- COIN (Coinbase Global, Inc.) score 15.1 — "Tata AIA launches Global Leaders Fund"
- GLO.PA (GL Events) score 9.9 — "Russia’s Oil Revenue Heads for Six-Year Low Despite Price Surge"
- JIOFIN.BO (Jio Financial Services Limited) score 9.4 — "SEBI chief calls for evidence-led regulation, stronger AI safeguards in financial markets"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 8.3 — "US Markets Today: AMD stock drops 6%, still up 113% YTD; Should you buy after multibagger "
- TATASTEEL.BO (TATA STEEL LTD.) score 7.6 — "Tata AIA launches Global Leaders Fund"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 7.2 — "Stock to buy: Down 11% in 3 months, AU Small Finance Bank is Jefferies' preferred midcap b"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.9 — "Adani says no ‘material engagement’ with Gangwal on airline"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.8 — "‘I’m no Warren Buffett’: I just sold a property for $2.5 million. How do I replace the $15"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 6.8 — "Nvidia to overhaul compliance, says CEO Jensen Huang"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.6 — "Dividend stock alert! Last chance to buy shares for cash reward! Check record date, divide"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 5.5 — "Stock to buy: Down 11% in 3 months, AU Small Finance Bank is Jefferies' preferred midcap b"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 5.3 — "Tata AIA launches Global Leaders Fund"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 5.3 — "Tata AIA launches Global Leaders Fund"
- MU (Micron Technology, Inc.) score 4.5 — "Dow Jones Highlights: US stocks extend rally for third day as Micron drags on chipmakers"
- JEF (Jefferies Financial Group Inc.) score 3.2 — "Stock to buy: Down 11% in 3 months, AU Small Finance Bank is Jefferies' preferred midcap b"
- SVATANTRA.NS (Svatantra Microfin Limited) score 2.7 — "Ananya Birla’s Svatantra Microfin and Sillverton Industries end with 2% listing gains"
- ETL-SM.NS (EMKAY TOOLS LIMITED) score 1.8 — "Nifty may rally to 29,500 by December 2027: Emkay"
- ETERNAL.NS (ETERNAL LIMITED) score 1.6 — "Stock Market Highlights: Sensex settles 134 pts higher post CAS; Nifty above 25,500; Etern"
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