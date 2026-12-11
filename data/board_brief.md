# Transmission Layer — board brief · 2026-12-11 20:47Z

data as of **2026-12-11** · 97 series · 10 red / 28 amber · 8 events surfaced (25 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.817, 2d in regime; vol-pct 0.87, breadth-off 0.765, Markov P(high-vol) 0.435)
- [INVERTED] **safe_haven_gold** — corr20 -0.39, corr60 -0.25, last shift 2026-10-21. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.9, last shift 2026-01-29. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.49, corr60 0.22, last shift 2026-09-21. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.26, corr60 0.08, last shift 2026-10-22. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.91, last shift 2026-09-22. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.04, corr60 0.05, last shift 2026-10-15. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.13, corr60 -0.01, last shift 2026-08-17. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.57, corr60 0.42, last shift 2026-10-21. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **7 of 88** scanned series survive multiplicity control (effective p ≤ 0.0032821224683141637)
- **SETUP** ust_10y → usd_jpy: leads 1d (ccf 0.459, β 0.2366, p 0.0); driver zc -1.59 → expected -0.425%. Type hit-rate 0.82 (n=1701).
- **SETUP** dyn_hdb → asx_200: leads 1d (ccf 0.253, β 0.1323, p 1e-05); driver zc 1.73 → expected 0.405%. Type hit-rate 0.82 (n=1701).
- Track record · residual_reversion: hit-rate **0.51** (n=1176) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.82** (n=1701) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.588** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 10.54] commodities · 2 series ↓
- brent [COMMODITIES]: last 82.82, z20 -4.71, zc -3.91, resid-z -3.00 [unexplained], 1d -8.16%, 1-session move -8.16% ≥ 1.5%; |z20|=4.71
- wti [COMMODITIES]: last 76.96, z20 -3.35, zc -2.81, resid-z -2.00 [unexplained], 1d -6.04%, 1-session move -6.04% ≥ 1.5%; |z20|=3.35
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho -0.409 via brent, z 1.28, reacted); dyn_jiofin_bo (rho -0.404 via brent, z -1.74, reacted); nifty_fmcg (rho -0.388 via wti, z 0.44, quiet); dyn_adanient_bo (rho -0.361 via wti, z -2.61, reacted); nifty_midcap_100 (rho -0.36 via wti, z 0.75, quiet)
- **India receivers**: dyn_inoxindia_ns (rho -0.409, z 1.28); dyn_jiofin_bo (rho -0.404, z -1.74); nifty_fmcg (rho -0.388, z 0.44); dyn_adanient_bo (rho -0.361, z -2.61)
- Source: U.S. Oil Drilling Inches Up Just as Prices Crash — OilPrice, 2026-12-11. https://oilprice.com/Latest-Energy-News/World-News/US-Oil-Drilling-Inches-Up-Just-as-Prices-Crash.html
- Source: Gadi Eisenkot’s rise to power in Israel sends oil prices tumbling as traders bet on end to Iran war — MarketWatch Top, 2026-12-11. https://www.marketwatch.com/story/gadi-eisenkots-rise-to-power-in-israel-is-sending-oil-prices-tumbling-as-traders-hedge-bets-on-end-to-iran-war-2581a839?mod=mw_rss_topstories
- Source: U.S. Oil Rig Count Inches Up Just as Prices Crash — OilPrice, 2026-12-11. https://oilprice.com/Energy/Energy-General/US-Oil-Drilling-Inches-Up-Just-as-Prices-Crash.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [AMBER 6.6] cross-asset · 2 series ↑
- gold_silver_ratio [DERIVED]: last 85.66, z20 0.77, zc n/a, resid-z n/a [quiet], 1d 0.40%, GSR>85 (extreme high); 1y-pct=98
- comex_silver [COMMODITIES]: last 43.70, z20 -0.21, zc -0.15, resid-z -0.44 [quiet], 1d -0.46%, 1y-pct=3
- **Mechanism**: cross-asset · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.561 via comex_silver, z -1.09, reacted)
- Watch next: comex_gold (inverse) — not yet - watch; rho -0.659 vs gold_silver_ratio, historically leads by 4d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.53 vs gold_silver_ratio, historically leads by 5d
- Watch next: stoxx_50 (inverse) — not yet - watch; rho -0.506 vs gold_silver_ratio, historically leads by 3d
- Watch next: comex_copper (inverse) — not yet - watch; rho -0.676 vs gold_silver_ratio
- Watch next: dax (co-move) — not yet - watch; rho 0.567 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.561, z -1.09)
- Source: Silver price crashes 64% from record high! Will 2026 be worst year for white metal since 1981? Experts' views, target — Mint Markets, 2026-12-11. https://www.livemint.com/market/commodities/silver-price-crashes-64-from-record-high-will-2026-be-worst-year-for-white-metal-since-1981-experts-views-target-11796977845895.html
- Source: Gold, silver prices today, 11 Dec 2026: MCX Gold rate down to  ₹1.25 lakh, silver falls 3.5%: Should you buy the dip? — Mint Markets, 2026-12-11. https://www.livemint.com/market/commodities/gold-silver-prices-today-11-dec-2026-mcx-gold-rate-down-to-rs-1-25-lakh-silver-falls-3-5-should-you-buy-the-dip-11796965318857.html
- Source: Titan, Kalyan Jewellers, PC Jeweller to Lalithaa: Jewellery stocks dip up to 5% as gold, silver rate crash; buy or wait? — Mint Markets, 2026-12-11. https://www.livemint.com/market/stock-market-news/titan-kalyan-jewellers-pc-jeweller-to-lalithaa-jewellery-stocks-dip-up-to-5-as-gold-silver-rate-crash-buy-or-wait-11796962402627.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-29 (d=0.06), 2025-08-12 (d=0.14)

### [RED 5.69] cross-asset · 2 series ↓
- dyn_2545_tw [EQUITIES]: last 29.10, z20 -2.85, zc -2.71, resid-z 0.81 [moved], 1d -3.96%, |z20|=2.85; 1y-pct=0
- taiwan_weighted [INDICES]: last 36914.60, z20 -1.62, zc -3.57, resid-z -1.79 [unexplained], 1d -5.06%, |z20|=1.62
- **Mechanism**: cross-asset · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-06-18 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.354 via taiwan_weighted, z -0.78, quiet)
- Watch next: kospi (co-move) — not yet - watch; rho 0.58 vs dyn_2545_tw
- **India receivers**: midcap_largecap_ratio (rho 0.354, z -0.78)
- Source: Nvidia’s Jensen Huang frustrates Congress again. Is there a way Washington can oust him? — MarketWatch Top, 2026-12-11. https://www.marketwatch.com/story/nvidias-jensen-huang-frustrates-congress-again-is-there-a-way-washington-can-oust-him-b0961b00?mod=mw_rss_topstories
- Source: Nvidia's big money story: $1 for Jensen Huang, $20 million for Kress — ET Markets, 2026-12-11. https://economictimes.indiatimes.com/markets/stocks/nvidias-big-money-story-1-for-jensen-huang-20-million-for-kress/videoshow/136644793.cms
- Source: Nvidia has lost nearly $1 trillion in market cap since Jensen Huang’s return — MarketWatch Top, 2026-12-10. https://www.marketwatch.com/story/nvidia-has-lost-nearly-1-trillion-in-market-cap-since-jensen-huangs-return-61f70ce4?mod=mw_rss_topstories
- Historical analogues: 2026-06-18 (d=0.0), 2025-12-30 (d=0.14), 2026-06-04 (d=0.24)

### [RED 5.49] sofr ↑
- sofr [RATES]: last 4.15, z20 5.49, zc 10.32, resid-z 7.35 [unexplained], 1d 6.14%, |z20|=5.49; 1y-pct=100
- **Mechanism**: sofr ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-06 (d=0.0), 2025-04-17 (d=0.0)

### [RED 4.85] dyn_eternal_ns ↑
- dyn_eternal_ns [EQUITIES]: last 407.20, z20 2.85, zc 0.05, resid-z -0.50 [quiet], 1d 0.14%, |z20|=2.85; 1y-pct=100
- **Mechanism**: dyn_eternal_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Swiggy, Eternal rally: is quick commerce finally turning a corner? — Mint Markets, 2026-12-10. https://www.livemint.com/market/mark-to-market/swiggy-eternal-rally-is-quick-commerce-finally-turning-a-corner-11796885734005.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-28 (d=0.02), 2026-06-30 (d=0.04)

### [AMBER 4.77] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 46570.59, z20 -1.46, zc -0.13, resid-z -0.83 [quiet], 1d -0.65%, 1y-pct=1
- eth_usd [CRYPTO]: last 1437.60, z20 -1.33, zc -0.18, resid-z -1.01 [quiet], 1d -0.72%, 1y-pct=1
- dyn_coin [EQUITIES]: last 97.72, z20 -1.03, zc -0.58, resid-z 2.36 [unexplained], 1d -2.85%, 1y-pct=1
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-22 (z-distance 0.21).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.591 vs eth_usd
- Watch next: vix (inverse) — not yet - watch; rho -0.552 vs eth_usd
- Source: Pulse of the Street: Nifty defies global sell-off to gain 1% this week but struggles to cross 26,000 — Mint Markets, 2026-12-11. https://www.livemint.com/market/stock-market-news/pulse-of-the-street-nifty-global-selloff-it-stocks-ai-spending-sticky-inflation-fresh-listings-range-bound-11796992685615.html
- Source: US Stock Market Live Updates: Nasdaq jumps 1% as easing oil, steadier AI stocks halt global sell-off — ET Markets, 2026-12-11. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/stock-market-live-updates-dow-jones-nasdaq-sp-500-fed-meta-tesla-micron-broadcom-dell-meta-treasury-yield-news-11th-december-2026/liveblog/136657375.cms
- Source: Global steel industry’s carbon emission intensity rises in 2025 — BusinessLine Mkts, 2026-12-11. https://www.thehindubusinessline.com/markets/commodities/global-steel-industrys-carbon-emission-intensity-rises-in-2025/article71803697.ece
- Historical analogues: 2025-10-22 (d=0.21), 2025-10-30 (d=0.3), 2025-03-31 (d=0.35)

### [RED 4.75] natgas ↑
- natgas [COMMODITIES]: last 4.01, z20 2.75, zc 0.18, resid-z 0.03 [quiet], 1d 0.93%, |z20|=2.75
- **Mechanism**: natgas ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: gold_silver_ratio (co-move) — not yet - watch; rho 0.007 vs natgas, historically leads by 4d
- Watch next: comex_gold (inverse) — not yet - watch; rho -0.003 vs natgas, historically leads by 4d
- Watch next: comex_silver (inverse) — not yet - watch; rho -0.001 vs natgas, historically leads by 4d
- Source: LNG Ships Gain an Edge as IMO Softens Net-Zero Framework — OilPrice, 2026-12-11. https://oilprice.com/Energy/Energy-General/LNG-Ships-Gain-an-Edge-as-IMO-Softens-Net-Zero-Framework.html
- Source: South Africa Pitches LNG and Mineral Deals to Thaw U.S. Relations — OilPrice, 2026-12-11. https://oilprice.com/Latest-Energy-News/World-News/South-Africa-Pitches-LNG-and-Mineral-Deals-to-Thaw-US-Relations.html
- Source: Europe’s Gas Prices Slide as LNG Imports Near Record Highs — OilPrice, 2026-12-11. https://oilprice.com/Latest-Energy-News/World-News/Europes-Gas-Prices-Slide-as-LNG-Imports-Near-Record-Highs.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [RED 4.61] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2481.35, z20 -2.61, zc -0.74, resid-z -1.91 [unexplained], 1d -1.38%, |z20|=2.61
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.734 via dyn_adanient_bo, z -1.24, reacted); nifty_midcap_100 (rho 0.671 via dyn_adanient_bo, z 0.75, quiet); dyn_jiofin_bo (rho 0.639 via dyn_adanient_bo, z -1.74, reacted); nifty_fmcg (rho 0.615 via dyn_adanient_bo, z 0.44, quiet); dyn_muthootfin_ns (rho 0.599 via dyn_adanient_bo, z -1.09, reacted)
- Watch next: dyn_indianb_ns (co-move) — not yet - watch; rho 0.501 vs dyn_adanient_bo, historically leads by 3d
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.671 vs dyn_adanient_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.615 vs dyn_adanient_bo
- **India receivers**: nifty_metal (rho 0.734, z -1.24); nifty_midcap_100 (rho 0.671, z 0.75); dyn_jiofin_bo (rho 0.639, z -1.74); nifty_fmcg (rho 0.615, z 0.44)
- Source: Top 4 stocks to buy for up to 34% return: Jindal Stainless, Adani Energy Solutions, Astral, PNB Housing Finance — Mint Markets, 2026-12-11. https://www.livemint.com/market/stock-market-news/top-4-stocks-to-buy-for-up-to-34-return-jindal-stainless-adani-energy-solutions-astral-pnb-housing-finance-11796975155846.html
- Source: Top stocks to watch today: Adani Green, Aditya Birla Capital, AU Small Finance Bank, Meesho, and 10 others in focus — Mint Markets, 2026-12-11. https://www.livemint.com/market/stock-market-news/top-stocks-to-watch-today-adani-green-aditya-birla-capital-au-small-finance-bank-meesho-and-10-others-in-focus-11796954939274.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

## Watchlist (below surfacing floor)
dyn_tech ↑ (4.5), usd_jpy ↑ (4.23), dyn_bac ↓ (3.95), dyn_nvda ↓ (3.57), tips_10y_real ↓ (3.44), fx · 2 series ↓ (3.0), ust_2s10s ↓ (2.95), usd_cny ↑ (2.81), dyn_4417_t ↑ (2.46), comex_gold ↑ (2.31), rates · 2 series ↑ (2.13), aud_usd ↓ (2.12)

## India macro
- nifty_50: 25942.5508 (1d 0.87%, z20 1.07, flag none)
- nifty_midcap_100: 62379.5508 (1d 0.20%, z20 0.75, flag none)
- usd_inr: 92.3180 (1d -0.19%, z20 -1.10, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4045 (1d -0.66%, z20 -0.78, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-0d · Kharif sowing data T-0d · India CPI T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 70.0 — "Reliance to Pay $1.8 Billion to End Decade-Long Indian Gas Dispute"
- INOXINDIA.NS (INOX INDIA LIMITED) score 66.7 — "Reliance to Pay $1.8 Billion to End Decade-Long Indian Gas Dispute"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 65.9 — "Reliance to Pay $1.8 Billion to End Decade-Long Indian Gas Dispute"
- INDIANB.NS (INDIAN BANK) score 49.4 — "Reliance to Pay $1.8 Billion to End Decade-Long Indian Gas Dispute"
- BAC (Bank of America Corporation) score 37.4 — "Federal Reserve Board issues enforcement actions with former employee of BancFirst, former"
- HDB (HDFC Bank Limited) score 34.1 — "Federal Reserve Board issues enforcement actions with former employee of BancFirst, former"
- IDBI.NS (IDBI BANK LIMITED) score 32.2 — "Federal Reserve Board issues enforcement actions with former employee of BancFirst, former"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 32.2 — "Federal Reserve Board issues enforcement actions with former employee of BancFirst, former"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 32.2 — "Federal Reserve Board issues enforcement actions with former employee of BancFirst, former"
- NVDA (NVIDIA Corporation) score 30.5 — "Nvidia chip smuggling probe puts Megaspeed in spotlight. 5 things to know about the Singap"
- OHI (Omega Healthcare Investors, In) score 30.5 — "Dear retail investors: Is market loss the only antidote to overconfidence?"
- TECHM.NS (TECH MAHINDRA LIMITED) score 29.4 — "Is it time to take Buffett’s advice to ‘be greedy’ while tech and AI fears run high?"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 29.0 — "Is it time to take Buffett’s advice to ‘be greedy’ while tech and AI fears run high?"
- TECH (Bio-Techne Corp) score 29.0 — "Is it time to take Buffett’s advice to ‘be greedy’ while tech and AI fears run high?"
- 301077.SZ (CHINASTARS) score 28.3 — "China Is Past Peak Oil Demand, Top Refiner Sinopec Says"
- TGT (Target Corporation) score 28.2 — "Swiggy shares deliver blockbuster rally! Up 21% in week- What's fuelling the surge? More u"
- CHKP (Check Point Software Technolog) score 25.6 — "OYO IPO Live Updates: OYO's Rs 3,350 crore IPO booked 40% on Day 1. Check price band, valu"
- BLLN (BillionToOne, Inc.) score 20.2 — "DeepSeek IPO: AI pioneer eyes $250 billion valuation, likely to file papers by Feb 2027"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 18.8 — "GQG Partners pares 1% stake in JSW Energy for Rs 713 crore"
- LTH (Life Time Group Holdings, Inc.) score 18.0 — "Tata Sons IPO news: Rahul Gandhi calls listing a ‘coerced transfer of control’ as company "
- TATASTEEL.BO (TATA STEEL LTD.) score 17.0 — "Tata Sons IPO news: Rahul Gandhi calls listing a ‘coerced transfer of control’ as company "
- COIN (Coinbase Global, Inc.) score 16.8 — "Global steel industry’s carbon emission intensity rises in 2025"
- BOND (PIMCO Active Bond Exchange-Tra) score 16.1 — "India bonds notch first weekly gain in three as oil, US yields slide"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 14.6 — "Nvidia’s Jensen Huang frustrates Congress again. Is there a way Washington can oust him?"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 12.6 — "Tata Sons IPO news: Rahul Gandhi calls listing a ‘coerced transfer of control’ as company "
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 12.6 — "Tata Sons IPO news: Rahul Gandhi calls listing a ‘coerced transfer of control’ as company "
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 12.3 — "SAIL OFS for retail investors opens today, should you subscribe? Experts answer"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 12.1 — "Ananya Birla’s Svatantra Microfinance set to raise ₹2,115 crore via IPO"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 11.5 — "Ananya Birla’s Svatantra Microfinance set to raise ₹2,115 crore via IPO"
- JUSTDIAL.BO (JUST DIAL LTD.) score 11.0 — "U.S. Oil Rig Count Inches Up Just as Prices Crash"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 10.7 — "Top stocks to watch today: Adani Green, Aditya Birla Capital, AU Small Finance Bank, Meesh"
- GLO.PA (GL Events) score 9.9 — "Ashiana Housing inks pact to build senior living homes with Rs 1k cr revenue potential in "
- BZ=F (Brent Crude Oil Last Day Finan) score 7.2 — "S&P 500, NASDAQ EXTEND FALL, LAST DOWN 2% EACH"
- MS (Morgan Stanley) score 6.7 — "K-shaped recovery continues; urban-rural consumption gap may widen: Upasana Chachra of Mor"
- JIOFIN.BO (Jio Financial Services Limited) score 6.0 — "Wealthy households’ consumption shift to services, experiences: KKR"
- SPICEJET.BO (SPICEJET LTD.) score 4.9 — "SpiceJet trading suspension puts 4 lakh shareholders in a fix. What happens next?"
- TSLA (Tesla, Inc.) score 4.9 — "Tesla’s stock could fall another 26% now that a SpaceX merger is off the table, analyst sa"
- ETERNAL.NS (ETERNAL LIMITED) score 4.5 — "Swiggy, Eternal rally: is quick commerce finally turning a corner?"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.4 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.6 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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