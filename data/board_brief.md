# Transmission Layer — board brief · 2026-12-12 11:17Z

data as of **2026-12-12** · 97 series · 9 red / 29 amber · 8 events surfaced (26 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.804, 2d in regime; vol-pct 0.843, breadth-off 0.765, Markov P(high-vol) 0.413)
- [INVERTED] **safe_haven_gold** — corr20 -0.39, corr60 -0.25, last shift 2026-10-22. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.9, last shift 2026-01-30. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.49, corr60 0.22, last shift 2026-09-22. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.27, corr60 0.08, last shift 2026-10-23. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.91, last shift 2026-09-23. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.04, corr60 0.05, last shift 2026-10-16. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.14, corr60 0.0, last shift 2026-08-11. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.56, corr60 0.42, last shift 2026-10-22. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **9 of 88** scanned series survive multiplicity control (effective p ≤ 0.009322376047437464)
- **SETUP** dyn_hdb → asx_200: leads 1d (ccf 0.252, β 0.132, p 1e-05); driver zc 1.72 → expected 0.402%. Type hit-rate 0.821 (n=1665).
- Track record · residual_reversion: hit-rate **0.511** (n=1174) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.821** (n=1665) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 10.43] commodities · 2 series ↓
- brent [COMMODITIES]: last 83.04, z20 -4.60, zc -3.80, resid-z -2.84 [unexplained], 1d -7.92%, 1-session move -7.92% ≥ 1.5%; |z20|=4.60
- wti [COMMODITIES]: last 77.20, z20 -3.23, zc -2.67, resid-z -1.91 [unexplained], 1d -5.75%, 1-session move -5.75% ≥ 1.5%; |z20|=3.23
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho -0.408 via brent, z 1.28, reacted); dyn_jiofin_bo (rho -0.405 via brent, z -1.74, reacted); nifty_fmcg (rho -0.388 via wti, z 0.44, quiet); nifty_midcap_100 (rho -0.362 via wti, z 0.75, quiet); dyn_adanient_bo (rho -0.362 via wti, z -2.61, reacted)
- **India receivers**: dyn_inoxindia_ns (rho -0.408, z 1.28); dyn_jiofin_bo (rho -0.405, z -1.74); nifty_fmcg (rho -0.388, z 0.44); nifty_midcap_100 (rho -0.362, z 0.75)
- Source: The Harsh Economics Behind Venezuela’s Oil Comeback — OilPrice, 2026-12-11. https://oilprice.com/Energy/Energy-General/The-Harsh-Economics-Behind-Venezuelas-Oil-Comeback.html
- Source: U.S. Oil Drilling Inches Up Just as Prices Crash — OilPrice, 2026-12-11. https://oilprice.com/Latest-Energy-News/World-News/US-Oil-Drilling-Inches-Up-Just-as-Prices-Crash.html
- Source: Gadi Eisenkot’s rise to power in Israel sends oil prices tumbling as traders bet on end to Iran war — MarketWatch Top, 2026-12-11. https://www.marketwatch.com/story/gadi-eisenkots-rise-to-power-in-israel-is-sending-oil-prices-tumbling-as-traders-hedge-bets-on-end-to-iran-war-2581a839?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [AMBER 6.62] cross-asset · 2 series ↑
- gold_silver_ratio [DERIVED]: last 85.70, z20 0.79, zc n/a, resid-z n/a [quiet], 1d 0.45%, GSR>85 (extreme high); 1y-pct=98
- comex_silver [COMMODITIES]: last 43.68, z20 -0.22, zc -0.16, resid-z -0.56 [quiet], 1d -0.50%, 1y-pct=3
- **Mechanism**: cross-asset · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.563 via comex_silver, z -1.09, reacted)
- Watch next: comex_gold (inverse) — not yet - watch; rho -0.665 vs gold_silver_ratio, historically leads by 4d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.536 vs gold_silver_ratio, historically leads by 5d
- Watch next: stoxx_50 (inverse) — not yet - watch; rho -0.504 vs gold_silver_ratio, historically leads by 3d
- Watch next: comex_copper (inverse) — not yet - watch; rho -0.684 vs gold_silver_ratio
- Watch next: dax (co-move) — not yet - watch; rho 0.569 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.563, z -1.09)
- Source: Gold vs silver vs copper: What lies ahead for these three metals in 2027? Expert decodes outlook, key levels — Mint Markets, 2026-12-12. https://www.livemint.com/market/commodities/gold-vs-silver-vs-copper-what-lies-ahead-for-these-three-metals-in-2027-expert-decodes-outlook-key-levels-11797069849517.html
- Source: Gold, silver rates today, 12 December 2026: MCX gold falls 2%, silver tanks 5% this week - Where are prices headed? — Mint Markets, 2026-12-12. https://www.livemint.com/market/commodities/gold-silver-rates-today-12-december-2026-mcx-gold-falls-2-silver-tanks-5-this-week-where-are-prices-headed-11797051830263.html
- Source: Silver price crashes 64% from record high! Will 2026 be worst year for white metal since 1981? Experts' views, target — Mint Markets, 2026-12-11. https://www.livemint.com/market/commodities/silver-price-crashes-64-from-record-high-will-2026-be-worst-year-for-white-metal-since-1981-experts-views-target-11796977845895.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-29 (d=0.06), 2025-08-12 (d=0.14)

### [RED 5.69] cross-asset · 2 series ↓
- dyn_2545_tw [EQUITIES]: last 29.10, z20 -2.85, zc -2.72, resid-z 0.90 [moved], 1d -3.96%, |z20|=2.85; 1y-pct=0
- taiwan_weighted [INDICES]: last 36914.60, z20 -1.62, zc -3.56, resid-z -1.75 [unexplained], 1d -5.06%, |z20|=1.62
- **Mechanism**: cross-asset · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-06-18 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.353 via taiwan_weighted, z -0.78, quiet)
- Watch next: shanghai_comp (co-move) — not yet - watch; rho 0.513 vs taiwan_weighted, historically leads by 2d
- Watch next: kospi (co-move) — not yet - watch; rho 0.588 vs dyn_2545_tw
- **India receivers**: midcap_largecap_ratio (rho 0.353, z -0.78)
- Source: Nvidia’s Jensen Huang frustrates Congress again. Is there a way Washington can oust him? — MarketWatch Top, 2026-12-11. https://www.marketwatch.com/story/nvidias-jensen-huang-frustrates-congress-again-is-there-a-way-washington-can-oust-him-b0961b00?mod=mw_rss_topstories
- Source: REP. WATERS ASKS SEC TO PROBE JENSEN HUANG'S REINSTATEMENT: WSJ — DeItaone, 2026-12-11. https://t.me/walter_bloomberg/39702
- Source: Nvidia's big money story: $1 for Jensen Huang, $20 million for Kress — ET Markets, 2026-12-11. https://economictimes.indiatimes.com/markets/stocks/nvidias-big-money-story-1-for-jensen-huang-20-million-for-kress/videoshow/136644793.cms
- Historical analogues: 2026-06-18 (d=0.0), 2025-12-30 (d=0.14), 2026-06-04 (d=0.24)

### [RED 5.49] sofr ↑
- sofr [RATES]: last 4.15, z20 5.49, zc 10.33, resid-z 7.35 [unexplained], 1d 6.14%, |z20|=5.49; 1y-pct=100
- **Mechanism**: sofr ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-06 (d=0.0), 2025-04-17 (d=0.0)

### [AMBER 4.86] cross-asset · 2 series ↓
- dyn_bac [EQUITIES]: last 45.33, z20 -2.03, zc 0.01, resid-z 1.22 [quiet], 1d 0.01%, |z20|=2.03; 1y-pct=0
- dow_jones [INDICES]: last 48994.68, z20 -1.55, zc -0.23, resid-z -1.81 [unexplained], 1d -0.31%, |z20|=1.55
- **Mechanism**: cross-asset · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: vix (inverse) — not yet - watch; rho -0.64 vs dyn_bac, historically leads by 1d
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.519 vs dyn_bac, historically leads by 1d
- Watch next: ftse_100 (co-move) — not yet - watch; rho 0.564 vs dow_jones
- Watch next: dax (co-move) — not yet - watch; rho 0.56 vs dow_jones
- Watch next: cac_40 (co-move) — not yet - watch; rho 0.534 vs dow_jones
- Source: Will America's New Permitting Law Actually Lower Your Power Bill? — OilPrice, 2026-12-11. https://oilprice.com/Energy/Energy-General/Will-Americas-New-Permitting-Law-Actually-Lower-Your-Power-Bill.html
- Source: Inside the New Law Designed to Unlock America’s Energy Potential — OilPrice, 2026-12-11. https://oilprice.com/Energy/Energy-General/Inside-the-New-Law-Designed-to-Unlock-Americas-Energy-Potential.html
- Source: Investors hiding out in Walmart, Apple and Costco could be walking into a recession trap, Bank of America warns — MarketWatch Top, 2026-12-11. https://www.marketwatch.com/story/investors-hiding-out-in-walmart-apple-and-costco-could-be-walking-into-a-recession-trap-bank-of-america-warns-d6d80c98?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-03 (d=0.64), 2025-10-21 (d=0.69)

### [RED 4.85] dyn_eternal_ns ↑
- dyn_eternal_ns [EQUITIES]: last 407.20, z20 2.85, zc 0.05, resid-z -0.48 [quiet], 1d 0.14%, |z20|=2.85; 1y-pct=100
- **Mechanism**: dyn_eternal_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: ​Beyond the IPO buzz: How Eternal, Swiggy and 5 other new-age stocks fared since listing — ET Markets, 2026-12-12. https://economictimes.indiatimes.com/markets/stocks/news/beyond-the-ipo-buzz-how-eternal-swiggy-and-5-other-new-age-stocks-fared-since-listing/slideshow/136677261.cms
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-28 (d=0.02), 2026-06-30 (d=0.04)

### [RED 4.61] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2481.35, z20 -2.61, zc -0.74, resid-z -1.87 [unexplained], 1d -1.38%, |z20|=2.61
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.728 via dyn_adanient_bo, z -1.24, reacted); nifty_midcap_100 (rho 0.677 via dyn_adanient_bo, z 0.75, quiet); dyn_jiofin_bo (rho 0.639 via dyn_adanient_bo, z -1.74, reacted); nifty_fmcg (rho 0.611 via dyn_adanient_bo, z 0.44, quiet); dyn_muthootfin_ns (rho 0.609 via dyn_adanient_bo, z -1.09, reacted)
- Watch next: dyn_indianb_ns (co-move) — not yet - watch; rho 0.526 vs dyn_adanient_bo, historically leads by 3d
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.677 vs dyn_adanient_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.611 vs dyn_adanient_bo
- **India receivers**: nifty_metal (rho 0.728, z -1.24); nifty_midcap_100 (rho 0.677, z 0.75); dyn_jiofin_bo (rho 0.639, z -1.74); nifty_fmcg (rho 0.611, z 0.44)
- Source: Top 4 stocks to buy for up to 34% return: Jindal Stainless, Adani Energy Solutions, Astral, PNB Housing Finance — Mint Markets, 2026-12-11. https://www.livemint.com/market/stock-market-news/top-4-stocks-to-buy-for-up-to-34-return-jindal-stainless-adani-energy-solutions-astral-pnb-housing-finance-11796975155846.html
- Source: Top stocks to watch today: Adani Green, Aditya Birla Capital, AU Small Finance Bank, Meesho, and 10 others in focus — Mint Markets, 2026-12-11. https://www.livemint.com/market/stock-market-news/top-stocks-to-watch-today-adani-green-aditya-birla-capital-au-small-finance-bank-meesho-and-10-others-in-focus-11796954939274.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

### [RED 4.55] natgas ↑
- natgas [COMMODITIES]: last 3.97, z20 2.55, zc -0.01, resid-z -0.54 [quiet], 1d -0.08%, |z20|=2.55
- **Mechanism**: natgas ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: gold_silver_ratio (co-move) — not yet - watch; rho 0.008 vs natgas, historically leads by 4d
- Watch next: comex_gold (inverse) — not yet - watch; rho -0.003 vs natgas, historically leads by 4d
- Watch next: comex_silver (inverse) — not yet - watch; rho -0.002 vs natgas, historically leads by 4d
- Source: LNG Ships Gain an Edge as IMO Softens Net-Zero Framework — OilPrice, 2026-12-11. https://oilprice.com/Energy/Energy-General/LNG-Ships-Gain-an-Edge-as-IMO-Softens-Net-Zero-Framework.html
- Source: South Africa Pitches LNG and Mineral Deals to Thaw U.S. Relations — OilPrice, 2026-12-11. https://oilprice.com/Latest-Energy-News/World-News/South-Africa-Pitches-LNG-and-Mineral-Deals-to-Thaw-US-Relations.html
- Source: Europe’s Gas Prices Slide as LNG Imports Near Record Highs — OilPrice, 2026-12-11. https://oilprice.com/Latest-Energy-News/World-News/Europes-Gas-Prices-Slide-as-LNG-Imports-Near-Record-Highs.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

## Watchlist (below surfacing floor)
dyn_tech ↑ (4.5), cross-asset · 3 series ↓ (4.45), dyn_nvda ↓ (3.62), fx · 2 series ↓ (3.0), usd_cny ↑ (2.81), dyn_4417_t ↑ (2.46), comex_gold ↑ (2.31), ust_2s10s ↓ (2.22), usd_jpy ↑ (2.21), rates · 2 series ↑ (2.13), aud_usd ↓ (2.12), dxy ↑ (2.05)

## India macro
- nifty_50: 25942.5508 (1d 0.87%, z20 1.07, flag none)
- nifty_midcap_100: 62379.5508 (1d 0.20%, z20 0.75, flag none)
- usd_inr: 92.3180 (1d -0.19%, z20 -1.10, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4045 (1d -0.66%, z20 -0.78, flag none)
- Next India prints: India CPI T-2d · India WPI T-2d · NSDL FPI flows T-2d · IMD weekly rainfall T-2d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 63.9 — "How 2026 shaped India’s gold and jewellery industry: A year in review"
- INOXINDIA.NS (INOX INDIA LIMITED) score 61.0 — "How 2026 shaped India’s gold and jewellery industry: A year in review"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 60.3 — "How 2026 shaped India’s gold and jewellery industry: A year in review"
- INDIANB.NS (INDIAN BANK) score 45.9 — "Best 3 stocks to buy under  ₹200: Mehul Kothari of Anand Rathi recommends IGL, Bank of Mah"
- BAC (Bank of America Corporation) score 36.5 — "Will America's New Permitting Law Actually Lower Your Power Bill?"
- HDB (HDFC Bank Limited) score 32.6 — "Best 3 stocks to buy under  ₹200: Mehul Kothari of Anand Rathi recommends IGL, Bank of Mah"
- TECHM.NS (TECH MAHINDRA LIMITED) score 31.6 — "Nasdaq, S&P 500 end higher with pause in tech selling, decline in oil: Stock Market Highli"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 31.3 — "Nasdaq, S&P 500 end higher with pause in tech selling, decline in oil: Stock Market Highli"
- TECH (Bio-Techne Corp) score 31.3 — "Nasdaq, S&P 500 end higher with pause in tech selling, decline in oil: Stock Market Highli"
- IDBI.NS (IDBI BANK LIMITED) score 31.0 — "Best 3 stocks to buy under  ₹200: Mehul Kothari of Anand Rathi recommends IGL, Bank of Mah"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 31.0 — "Best 3 stocks to buy under  ₹200: Mehul Kothari of Anand Rathi recommends IGL, Bank of Mah"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 31.0 — "Best 3 stocks to buy under  ₹200: Mehul Kothari of Anand Rathi recommends IGL, Bank of Mah"
- OHI (Omega Healthcare Investors, In) score 30.5 — "The 10-year Treasury yield is falling fast in December as investors flip between relief an"
- NVDA (NVIDIA Corporation) score 29.6 — "NVDA - CONGRESS EXPANDS NVIDIA INVESTIGATION TO TRUMP ADMINISTRATION U.S. lawmakers from b"
- TGT (Target Corporation) score 26.5 — "Best 3 stocks to buy: Sumeet Bagadia recommends Asian Paints, Eicher Motors, Bajaj Finance"
- 301077.SZ (CHINASTARS) score 25.6 — "NVDA - CONGRESS EXPANDS NVIDIA INVESTIGATION TO TRUMP ADMINISTRATION U.S. lawmakers from b"
- CHKP (Check Point Software Technolog) score 24.2 — "GAIL Dividend 2026: Up 16% in 3 months, Maharatna PSU stock to consider payout on 16 Decem"
- BLLN (BillionToOne, Inc.) score 18.6 — "AMAZON - INVESTS $3 BILLION IN SIDNEY, OHIO DATA CENTER CAMPUS AMAZON - INVESTS $3 BILLION"
- COIN (Coinbase Global, Inc.) score 17.7 — "Upcoming Bonus issue and reverse stock split record dates next week Dec 14-18 - Shreeji Gl"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 17.3 — "Europe's STOXX 600 ends at two-week low as energy and banks weigh; rate outlook in focus"
- TATASTEEL.BO (TATA STEEL LTD.) score 16.8 — "Best 3 stocks to buy under  ₹200: Mehul Kothari of Anand Rathi recommends IGL, Bank of Mah"
- LTH (Life Time Group Holdings, Inc.) score 16.7 — "‘I work full time’: I have a $4,000-a-month income and $146,000 in debt. At 69, how do I d"
- BOND (PIMCO Active Bond Exchange-Tra) score 14.0 — "India bonds notch first weekly gain in three as oil, US yields slide"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 13.7 — "REP. WATERS ASKS SEC TO PROBE JENSEN HUANG'S REINSTATEMENT: WSJ"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 12.0 — "Best 3 stocks to buy under  ₹200: Mehul Kothari of Anand Rathi recommends IGL, Bank of Mah"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 12.0 — "Best 3 stocks to buy under  ₹200: Mehul Kothari of Anand Rathi recommends IGL, Bank of Mah"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 11.6 — "Best 3 stocks to buy: Sumeet Bagadia recommends Asian Paints, Eicher Motors, Bajaj Finance"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 11.0 — "Best 3 stocks to buy: Sumeet Bagadia recommends Asian Paints, Eicher Motors, Bajaj Finance"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.7 — "SAIL OFS for retail investors opens today, should you subscribe? Experts answer"
- GLO.PA (GL Events) score 9.6 — "Nvidia is changing the way it supplies its new chips. Here’s what that could mean for reve"
- JUSTDIAL.BO (JUST DIAL LTD.) score 9.6 — "U.S. Oil Rig Count Inches Up Just as Prices Crash"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 9.3 — "Top stocks to watch today: Adani Green, Aditya Birla Capital, AU Small Finance Bank, Meesh"
- BZ=F (Brent Crude Oil Last Day Finan) score 6.3 — "S&P 500, NASDAQ EXTEND FALL, LAST DOWN 2% EACH"
- JIOFIN.BO (Jio Financial Services Limited) score 6.2 — "Principal Financial’s stock tumbles as Wall Street wakes up to cyber incident locking thou"
- MS (Morgan Stanley) score 5.8 — "K-shaped recovery continues; urban-rural consumption gap may widen: Upasana Chachra of Mor"
- ETERNAL.NS (ETERNAL LIMITED) score 4.9 — "​Beyond the IPO buzz: How Eternal, Swiggy and 5 other new-age stocks fared since listing"
- SPICEJET.BO (SPICEJET LTD.) score 4.3 — "SpiceJet trading suspension puts 4 lakh shareholders in a fix. What happens next?"
- TSLA (Tesla, Inc.) score 4.3 — "Tesla’s stock could fall another 26% now that a SpaceX merger is off the table, analyst sa"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.1 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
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