# Transmission Layer — board brief · 2026-12-25 18:41Z

data as of **2026-12-25** · 97 series · 10 red / 34 amber · 8 events surfaced (32 suppressed)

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
- Track record · transmission_follow: hit-rate **0.809** (n=1971) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 8.03] natgas ↓
- natgas [COMMODITIES]: last 3.12, z20 -3.03, zc -2.94, resid-z -3.49 [unexplained], 1d -11.91%, 1-session move -11.91% ≥ 5.0%; |z20|=3.03
- **Mechanism**: natgas ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: $320 Billion LNG Investment Boom Revives Oversupply Fears — OilPrice, 2026-12-23. https://oilprice.com/Energy/Natural-Gas/320-Billion-LNG-Investment-Boom-Revives-Oversupply-Fears.html
- Source: LNG Glut Pushed Back as Qatar’s Export Disruptions Drag Into 2027 — OilPrice, 2026-12-23. https://oilprice.com/Energy/Natural-Gas/LNG-Glut-Pushed-Back-as-Qatars-Export-Disruptions-Drag-Into-2027.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [RED 6.34] cross-asset · 4 series ↓
- nifty_midcap_100 [INDICES]: last 60914.30, z20 -2.68, zc -0.88, resid-z 0.28 [quiet], 1d -0.62%, |z20|=2.68
- nifty_metal [INDICES]: last 11404.35, z20 -1.85, zc -0.24, resid-z 0.57 [quiet], 1d -0.25%, |z20|=1.85
- dyn_jiofin_bo [EQUITIES]: last 202.75, z20 -1.81, zc -0.54, resid-z 0.15 [quiet], 1d -0.73%, 1y-pct=0
- dyn_muthootfin_ns [EQUITIES]: last 2479.00, z20 -0.65, zc 0.63, resid-z 1.12 [quiet], 1d 1.20%, 1y-pct=5
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-23 (z-distance 0.53).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_50 (rho 0.613 via nifty_midcap_100, z -2.93, reacted); nifty_fmcg (rho 0.59 via nifty_midcap_100, z -3.55, reacted); dyn_tatatech_ns (rho 0.574 via nifty_midcap_100, z -2.42, reacted); dyn_adanient_bo (rho 0.574 via dyn_muthootfin_ns, z -1.61, reacted); dyn_bajfinance_ns (rho 0.533 via nifty_midcap_100, z -1.41, reacted)
- Watch next: comex_gold (co-move) — not yet - watch; rho 0.552 vs dyn_muthootfin_ns
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.535 vs dyn_muthootfin_ns
- **India receivers**: nifty_50 (rho 0.613, z -2.93); nifty_fmcg (rho 0.59, z -3.55); dyn_tatatech_ns (rho 0.574, z -2.42); dyn_adanient_bo (rho 0.574, z -1.61)
- Source: TVS Motor completes acquisition of 100% equity shares in STPL Trading and Services Pvt Ltd — BusinessLine Mkts, 2026-12-24. https://www.thehindubusinessline.com/markets/tvs-motor-completes-acquisition-of-100-equity-shares-in-stpl-trading-and-services-pvt-ltd/article71852730.ece
- Source: Gold financier stocks under pressure: Muthoot Finance, Manappuram, IIFL fall up to 35% in 2026; buy or sell? — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/gold-financier-stocks-under-pressure-muthoot-finance-manappuram-iifl-fall-up-to-35-in-2026-buy-or-sell-11798108776144.html
- Source: Muthoot FinCorp bond issue: Get fixed return of 9.10% annually, minimum investment  ₹1,000; check rating, maturity — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/muthoot-fincorp-bond-issue-get-fixed-return-of-9-10-annually-minimum-investment-rs-1-000-check-rating-maturity-11798095411918.html
- Historical analogues: 2025-12-23 (d=0.53), 2025-12-31 (d=0.69), 2025-07-02 (d=0.77)

### [AMBER 5.8] brent ↓
- brent [COMMODITIES]: last 87.73, z20 -0.80, zc -1.05, resid-z -1.20 [quiet], 1d -3.22%, 1-session move -3.22% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.447 via brent, z -1.81, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.758 vs brent, historically leads by 5d
- **India receivers**: dyn_jiofin_bo (rho -0.447, z -1.81)
- Source: Upcoming PSU dividend record dates next week, Dec 28-Jan 1 : Indian Oil, IRCON, RVNL and IRCTC - Amount, stock returns — Mint Markets, 2026-12-25. https://www.livemint.com/market/stock-market-news/upcoming-psu-dividend-record-dates-next-week-dec-28-jan-1-indian-oil-ircon-rvnl-and-irctc-amount-stock-returns-11798213348877.html
- Source: India’s oil demand likely to grow by 410,000 barrels/day in 2027: OPEC — BusinessLine Mkts, 2026-12-25. https://www.thehindubusinessline.com/markets/commodities/indias-oil-demand-likely-to-grow-by-410000-barrelsday-in-2027-opec/article71856712.ece
- Source: Oil industry seeks removal of windfall tax on fuel exports — BusinessLine Mkts, 2026-12-25. https://www.thehindubusinessline.com/markets/commodities/oil-industry-seeks-removal-of-windfall-tax-on-fuel-exports/article71855657.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 4.98] dyn_cartrade_ns ↓
- dyn_cartrade_ns [EQUITIES]: last 2331.00, z20 -4.98, zc -1.50, resid-z -1.27 [moved], 1d -4.95%, |z20|=4.98
- **Mechanism**: dyn_cartrade_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_fmcg (rho 0.362 via dyn_cartrade_ns, z -3.55, reacted)
- **India receivers**: nifty_fmcg (rho 0.362, z -3.55)
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-13 (d=0.0), 2025-07-18 (d=0.01)

### [RED 4.93] nifty_50 ↓
- nifty_50 [INDICES]: last 25263.35, z20 -2.93, zc -1.51, resid-z -1.67 [unexplained], 1d -1.03%, |z20|=2.93
- **Mechanism**: nifty_50 ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-01-14 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_bajfinance_ns (rho 0.669 via nifty_50, z -1.41, reacted); nifty_midcap_100 (rho 0.613 via nifty_50, z -2.68, reacted); dyn_jiofin_bo (rho 0.597 via nifty_50, z -1.81, reacted); nifty_it (rho 0.555 via nifty_50, z -2.15, reacted); nifty_fmcg (rho 0.516 via nifty_50, z -3.55, reacted)
- Watch next: nikkei_225 (inverse) — not yet - watch; rho -0.532 vs nifty_50, historically leads by 2d
- Watch next: kospi (inverse) — not yet - watch; rho -0.569 vs nifty_50
- **India receivers**: dyn_bajfinance_ns (rho 0.669, z -1.41); nifty_midcap_100 (rho 0.613, z -2.68); dyn_jiofin_bo (rho 0.597, z -1.81); nifty_it (rho 0.555, z -2.15)
- Source: Bank Nifty prediction: Index crashes 1,000 points this week, falls below 20-DMA; check support, resistance levels — Mint Markets, 2026-12-25. https://www.livemint.com/market/stock-market-news/bank-nifty-prediction-index-crashes-1-000-points-this-week-falls-below-20-dma-check-support-resistance-levels-11798191506579.html
- Source: Top Nifty stocks of 2026: Eternal, Adani Ports, 8 others defy weakness as Nifty dips almost 4% — ET Markets, 2026-12-25. https://economictimes.indiatimes.com/markets/stocks/news/top-nifty-stocks-of-2026-eternal-adani-ports-8-others-defy-weakness-as-nifty-dips-almost-4/slideshow/137036594.cms
- Source: Metal company stocks outperform Nifty on better prospects — BusinessLine Mkts, 2026-12-24. https://www.thehindubusinessline.com/markets/metal-company-stocks-outperform-nifty-on-better-prospects/article71852433.ece
- Historical analogues: 2026-01-14 (d=0.0), 2025-07-18 (d=0.05), 2025-01-27 (d=0.11)

### [AMBER 4.87] indices · 2 series ↑
- vix [INDICES]: last 14.82, z20 -2.04, zc -0.58, resid-z n/a [quiet], 1d -5.48%, |z20|=2.04
- nasdaq_100 [INDICES]: last 28011.60, z20 1.62, zc 0.26, resid-z -1.32 [quiet], 1d 0.53%, |z20|=1.62
- **Mechanism**: indices · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-04 (z-distance 0.12).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (inverse) — not yet - watch; rho -0.854 vs vix, historically leads by 1d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.684 vs nasdaq_100, historically leads by 1d
- Watch next: dyn_nvda (inverse) — not yet - watch; rho -0.683 vs vix, historically leads by 4d
- Watch next: dow_jones (inverse) — not yet - watch; rho -0.788 vs vix
- Watch next: hy_oas (co-move) — not yet - watch; rho 0.707 vs vix
- Source: US Markets: Christmas Stock market holiday today or not? Check NYSE, Nasdaq official calendar - know schedule — Mint Markets, 2026-12-25. https://www.livemint.com/market/stock-market-news/us-markets-christmas-stock-market-holiday-today-or-not-check-nyse-nasdaq-official-calendar-know-schedule-11798174015724.html
- Source: US Markets: Xerox shares jump 172% in 6 sessions! What's behind this explosive rally in Nasdaq stock? Explained — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/us-markets-xerox-shares-pop-172-in-6-sessions-whats-behind-this-explosive-rally-in-nasdaq-listed-stock-explained-11798125384343.html
- Source: Stock market outlook today, Dec 24: Sensex, Nifty prediction-DJIA, S&P, NASDAQ, GIFT Nifty, Kospi, Nikkei, Taiwan cues — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/stock-market-outlook-today-dec-24-sensex-nifty-prediction-djia-s-p-nasdaq-gift-nifty-kospi-nikkei-taiwan-11798072657412.html
- Historical analogues: 2026-05-04 (d=0.12), 2025-10-23 (d=0.14), 2026-05-20 (d=0.14)

### [RED 4.59] shanghai_comp ↓
- shanghai_comp [INDICES]: last 3561.19, z20 -2.59, zc -0.89, resid-z 0.09 [quiet], 1d -0.63%, |z20|=2.59; 1y-pct=2
- **Mechanism**: shanghai_comp ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-06-18 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.451 via shanghai_comp, z -0.02, quiet); dyn_muthootfin_ns (rho 0.414 via shanghai_comp, z -0.65, quiet)
- Watch next: nikkei_225 (co-move) — not yet - watch; rho 0.519 vs shanghai_comp, historically leads by 2d
- Watch next: kospi (co-move) — not yet - watch; rho 0.585 vs shanghai_comp
- **India receivers**: midcap_largecap_ratio (rho 0.451, z -0.02); dyn_muthootfin_ns (rho 0.414, z -0.65)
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

## Watchlist (below surfacing floor)
dyn_301077_sz ↓ (4.48), dyn_tatatech_ns ↓ (4.42), dyn_coalindia_ns ↓ (4.17), dyn_chkp ↑ (4.02), commodities · 2 series ↓ (3.67), indices · 3 series ↑ (3.62), nifty_fmcg ↓ (3.55), gold_silver_ratio ↓ (3.05), dyn_eternal_ns ↑ (2.89), dyn_boschltd_ns ↑ (2.79), dyn_glo_pa ↑ (2.76), dyn_motilalofs_bo ↑ (2.75)

## India macro
- nifty_50: 25263.3496 (1d -1.03%, z20 -2.93, flag red)
- nifty_midcap_100: 60914.3008 (1d -0.62%, z20 -2.68, flag red)
- usd_inr: 92.9300 (1d 0.09%, z20 1.43, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4112 (1d 0.41%, z20 -0.02, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-0d · Kharif sowing data T-0d · IMD weekly rainfall T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 71.5 — "Banking cyber attack: Bank of Maharashtra, Indian Bank, CSB, Bank of India; stocks to watc"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 68.1 — "Banking cyber attack: Bank of Maharashtra, Indian Bank, CSB, Bank of India; stocks to watc"
- INOXINDIA.NS (INOX INDIA LIMITED) score 68.0 — "Banking cyber attack: Bank of Maharashtra, Indian Bank, CSB, Bank of India; stocks to watc"
- INDIANB.NS (INDIAN BANK) score 44.4 — "Banking cyber attack: Bank of Maharashtra, Indian Bank, CSB, Bank of India; stocks to watc"
- CHKP (Check Point Software Technolog) score 35.1 — "Ashish Kacholia portfolio shares: Ace investor adds these 4 new stocks in 2026 - Do you ow"
- BAC (Bank of America Corporation) score 35.0 — "Banking cyber attack: Bank of Maharashtra, Indian Bank, CSB, Bank of India; stocks to watc"
- HDB (HDFC Bank Limited) score 32.8 — "Banking cyber attack: Bank of Maharashtra, Indian Bank, CSB, Bank of India; stocks to watc"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 32.1 — "Banking cyber attack: Bank of Maharashtra, Indian Bank, CSB, Bank of India; stocks to watc"
- IDBI.NS (IDBI BANK LIMITED) score 32.0 — "Banking cyber attack: Bank of Maharashtra, Indian Bank, CSB, Bank of India; stocks to watc"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 32.0 — "Banking cyber attack: Bank of Maharashtra, Indian Bank, CSB, Bank of India; stocks to watc"
- TECHM.NS (TECH MAHINDRA LIMITED) score 31.5 — "456% return in 1 year: Sterlite Tech bags  ₹906 cr hyperscaler order - Will optical fibre "
- CARTRADE.NS (CARTRADE TECH LIMITED) score 30.8 — "456% return in 1 year: Sterlite Tech bags  ₹906 cr hyperscaler order - Will optical fibre "
- TECH (Bio-Techne Corp) score 30.8 — "456% return in 1 year: Sterlite Tech bags  ₹906 cr hyperscaler order - Will optical fibre "
- TGT (Target Corporation) score 25.0 — "RR Kabel shares fall 38% in 3 months - Is cable stock a value buy now? Choice sees 50% ret"
- 301077.SZ (CHINASTARS) score 23.2 — "China's yuan weakens as US chip curbs threaten renewed trade tensions"
- OHI (Omega Healthcare Investors, In) score 20.9 — "Stock market holidays in 2027: No extra day off for investors as 9 trading holidays fall o"
- NVDA (NVIDIA Corporation) score 17.4 — "AI skeptic Michael Burry has found a chip stock to love, and it's his wager on what comes "
- BOND (PIMCO Active Bond Exchange-Tra) score 16.3 — "Corporate bond issuances may not be met with adequate demand"
- LTH (Life Time Group Holdings, Inc.) score 14.6 — "Japan’s Nuclear Comeback Is Running Out of Time"
- COIN (Coinbase Global, Inc.) score 14.0 — "Global investors return to Indian financial stocks, favour banks over NBFCs: Nuvama"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 13.7 — "Syria’s Energy Comeback Threatens Russia’s Middle Eastern Ambitions"
- BLLN (BillionToOne, Inc.) score 13.2 — "Carlyle-backed Quest Global files for $1.2 billion IPO"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.7 — "Gold rate down nearly 30% from record high: Experts unveil investment strategy for 2027"
- GLO.PA (GL Events) score 8.9 — "SEBI proposes wider automated trading curbs to prevent insider trading"
- JIOFIN.BO (Jio Financial Services Limited) score 8.7 — "Global investors return to Indian financial stocks, favour banks over NBFCs: Nuvama"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 7.7 — "Top Nifty stocks of 2026: Eternal, Adani Ports, 8 others defy weakness as Nifty dips almos"
- TATASTEEL.BO (TATA STEEL LTD.) score 6.7 — "Tata Sons shareholding: Tata Steel, Tata Chemicals, TMPV, Tata Power, Tata Investment and "
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.5 — "Stock to buy for long term: 5 reasons why Jefferies is bullish on AU Small Finance Bank; c"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 6.1 — "Stock to buy for long term: 5 reasons why Jefferies is bullish on AU Small Finance Bank; c"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.4 — "Last dividend shares of 2026: RVNL vs IRCON - Which railway PSU stock to buy before record"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 5.2 — "Tata Sons shareholding: Tata Steel, Tata Chemicals, TMPV, Tata Power, Tata Investment and "
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 5.2 — "Tata Sons shareholding: Tata Steel, Tata Chemicals, TMPV, Tata Power, Tata Investment and "
- JUSTDIAL.BO (JUST DIAL LTD.) score 4.5 — "‘I’m no Warren Buffett’: I just sold a property for $2.5 million. How do I replace the $15"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 4.5 — "Nvidia to overhaul compliance, says CEO Jensen Huang"
- MOTILALOFS.BO (MOTILAL OSWAL FINANCIAL SERVIC) score 3.4 — "IT Q3 preview: Where Motilal Oswal sees growth, margin pressure and value in tech stocks"
- JEF (Jefferies Financial Group Inc.) score 3.1 — "Stock to buy for long term: 5 reasons why Jefferies is bullish on AU Small Finance Bank; c"
- MU (Micron Technology, Inc.) score 3.0 — "Dow Jones Highlights: US stocks extend rally for third day as Micron drags on chipmakers"
- ETERNAL.NS (ETERNAL LIMITED) score 2.7 — "Top Nifty stocks of 2026: Eternal, Adani Ports, 8 others defy weakness as Nifty dips almos"
- BOSCHLTD.NS (BOSCH LIMITED) score 2.0 — "Bosch among 3 stocks closed crossing above VWAP. Do you own any?"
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