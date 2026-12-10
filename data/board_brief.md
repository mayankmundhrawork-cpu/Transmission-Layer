# Transmission Layer — board brief · 2026-12-10 07:34Z

data as of **2026-12-10** · 97 series · 3 red / 31 amber · 8 events surfaced (24 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.49, 1d in regime; vol-pct 0.48, breadth-off 0.5, Markov P(high-vol) 0.02)
- [WEAK] **safe_haven_gold** — corr20 -0.03, corr60 -0.23, last shift 2026-10-20. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.89, last shift 2026-02-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.43, corr60 0.19, last shift 2026-09-25. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.25, corr60 0.05, last shift 2026-10-21. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.9, last shift 2026-09-29. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.01, corr60 0.05, last shift 2026-10-14. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.16, corr60 -0.0, last shift 2026-08-21. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.38, corr60 0.39, last shift 2026-10-20. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **2 of 88** scanned series survive multiplicity control (effective p ≤ 0.000262240308841033)
- **SETUP** dyn_coin → aud_usd: leads 1d (ccf 0.339, β 0.0433, p 0.0); driver zc 1.87 → expected 0.385%. Type hit-rate 0.815 (n=1674).
- Track record · residual_reversion: hit-rate **0.509** (n=1172) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.815** (n=1674) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.37] brent ↓
- brent [COMMODITIES]: last 87.82, z20 -2.37, zc -0.94, resid-z -0.39 [quiet], 1d -2.10%, 1-session move -2.10% ≥ 1.5%; |z20|=2.37
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_adanient_bo (rho -0.415 via brent, z -2.2, reacted); dyn_jiofin_bo (rho -0.402 via brent, z -1.81, reacted); dyn_inoxindia_ns (rho -0.396 via brent, z 1.3, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.665 vs brent, historically leads by 5d
- **India receivers**: dyn_adanient_bo (rho -0.415, z -2.2); dyn_jiofin_bo (rho -0.402, z -1.81); dyn_inoxindia_ns (rho -0.396, z 1.3)
- Source: Shell Eyes Revival of Idled Louisiana Oil Refinery — OilPrice, 2026-12-10. https://oilprice.com/Latest-Energy-News/World-News/Shell-Eyes-Revival-of-Idled-Louisiana-Oil-Refinery.html
- Source: Oil Prices Slip as Glut Fears Overshadow Middle East Tensions — OilPrice, 2026-12-10. https://oilprice.com/Latest-Energy-News/World-News/Oil-Prices-Slip-as-Glut-Fears-Overshadow-Middle-East-Tensions.html
- Source: Crude oil price today: Brent futures edge up despite US inventory build-up — BusinessLine Mkts, 2026-12-10. https://www.thehindubusinessline.com/markets/commodities/brent-crude-oil-futures-trade-flat-after-us-inventory-build-up/article71798303.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 5.62] dyn_eternal_ns ↑
- dyn_eternal_ns [EQUITIES]: last 405.30, z20 3.62, zc 0.26, resid-z 3.66 [unexplained], 1d 0.73%, |z20|=3.62; 1y-pct=100
- **Mechanism**: dyn_eternal_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Market Trading Guide: Eternal, Aether Industries among 4 stocks to buy on Thursday for healthy returns — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/stocks/news/market-trading-guide-eternal-aether-among-4-stocks-to-buy-on-thursday-for-healthy-returns/slideshow/136598585.cms
- Source: Eternal becomes 22nd largest firm by m-cap, surpassing ITC, Bajaj Auto; shares hit 52-week high  | Buy, sell or hold? — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/eternal-shares-hit-52-week-high-becomes-22nd-largest-firm-by-m-cap-surpassing-itc-bajaj-auto-buy-sell-or-hold-11796812917259.html
- Source: Eternal jumps 6.7% as Sensex, Nifty hold small gains before Fed decision — BusinessLine Mkts, 2026-12-09. https://www.thehindubusinessline.com/markets/eternal-jumps-67-as-sensex-nifty-hold-small-gains-before-fed-decision/article71794516.ece
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-28 (d=0.02), 2026-06-30 (d=0.04)

### [AMBER 4.62] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 48499.87, z20 -1.30, zc -0.82, resid-z 2.21 [unexplained], 1d -3.81%, 1y-pct=2
- eth_usd [CRYPTO]: last 1482.96, z20 -1.09, zc -0.41, resid-z 1.89 [unexplained], 1d -1.77%, 1y-pct=2
- dyn_coin [EQUITIES]: last 107.44, z20 -0.26, zc 1.87, resid-z -0.14 [priced], 1d 8.89%, 1y-pct=4
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-30 (z-distance 0.22).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.616 vs dyn_coin, historically leads by 1d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.508 vs eth_usd, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.605 vs eth_usd
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.592 vs eth_usd
- Watch next: vix (inverse) — not yet - watch; rho -0.55 vs eth_usd
- Source: Bitcoin price at $48,953 today; can investors hope for crypto rebound as Fed hike weighs on risky assets? Experts say… — Mint Markets, 2026-12-10. https://www.livemint.com/market/cryptocurrency/bitcoin-price-today-48953-holds-recovery-us-fed-hike-can-investors-hope-cryptocurrency-markets-rebound-experts-fed-rate-11796876856835.html
- Source: Global Market Today: Asian stocks rise as Fed seen less hawkish, Nvidia gains — ET Markets, 2026-12-10. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-rise-as-fed-seen-less-hawkish-nvidia-gains/articleshow/136608046.cms
- Source: Bitcoin’s Quantum nightmare: Why is Michael Burry calling it ‘rat poison’ while shorting Palo Alto & CrowdStrike? — Mint Markets, 2026-12-09. https://www.livemint.com/market/cryptocurrency/bitcoins-quantum-nightmare-why-is-michael-burry-calling-it-rat-poison-while-shorting-palo-alto-crowdstrike-11796809146262.html
- Historical analogues: 2025-10-30 (d=0.22), 2025-10-22 (d=0.27), 2026-04-02 (d=0.35)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Stocks to watch, Dec 10: HFCL, Coal India, SAIL, Zydus, Mphasis, Aditya Infotech, Dynamatic Tech, NTPC Green, JSW Infa — BusinessLine Mkts, 2026-12-10. https://www.thehindubusinessline.com/markets/stocks-to-watch-dec-10-hfcl-coal-india-sail-zydus-mphasis-aditya-infotech-dynamatic-tech-ntpc-green-jsw-infa/article71798162.ece
- Source: US market climbs higher after tech recovery; Fed meeting in focus: Fed Rate Meeting Live Updates — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/stock-market-live-updates-dow-jones-nasdaq-sp-500-nvidia-microsoft-amazon-apple-tesla-fed-rate-decision-treasury-yield-news-9th-december-2026/liveblog/136578902.cms
- Source: Jensen Huang spotlight hides bigger shift in U.S.-China tech race — CNBC Economy, 2026-12-09. https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.2] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2528.60, z20 -2.20, zc 0.36, resid-z -1.31 [quiet], 1d 0.70%, |z20|=2.20
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.718 via dyn_adanient_bo, z -0.88, quiet); dyn_jiofin_bo (rho 0.558 via dyn_adanient_bo, z -1.81, reacted); nifty_midcap_100 (rho 0.549 via dyn_adanient_bo, z 0.89, quiet); dyn_muthootfin_ns (rho 0.533 via dyn_adanient_bo, z -0.34, quiet); nifty_50 (rho 0.505 via dyn_adanient_bo, z 0.75, quiet)
- Watch next: nifty_metal (co-move) — not yet - watch; rho 0.718 vs dyn_adanient_bo, historically leads by 5d
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.533 vs dyn_adanient_bo, historically leads by 5d
- Watch next: nifty_50 (co-move) — not yet - watch; rho 0.505 vs dyn_adanient_bo, historically leads by 3d
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.549 vs dyn_adanient_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.505 vs dyn_adanient_bo
- **India receivers**: nifty_metal (rho 0.718, z -0.88); dyn_jiofin_bo (rho 0.558, z -1.81); nifty_midcap_100 (rho 0.549, z 0.89); dyn_muthootfin_ns (rho 0.533, z -0.34)
- Source: Investors pile into Adani’s latest retail bond sale on first day — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/stocks/news/investors-pile-into-adanis-latest-retail-bond-sale-on-first-day/articleshow/136590737.cms
- Source: ICICI Prudential, SBI Funds said to buy into Adani Power sale — BusinessLine Mkts, 2026-12-09. https://www.thehindubusinessline.com/markets/icici-prudential-sbi-funds-said-to-buy-into-adani-power-sale/article71794451.ece
- Source: Adani Power share price falls 5.5% after block deals; should you buy, sell or hold? Stock up 32% in 1 year — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/adani-power-share-price-falls-5-5-after-block-deals-should-you-buy-sell-or-hold-stock-up-32-in-1-year-11796786141923.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

### [AMBER 3.91] usd_jpy ↑
- usd_jpy [FX]: last 160.99, z20 1.91, zc 0.36, resid-z 0.41 [quiet], 1d 0.16%, |z20|=1.91
- **Mechanism**: usd_jpy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.572 via usd_jpy, z -0.19, quiet); dyn_aplapollo_ns (rho 0.417 via usd_jpy, z -0.67, quiet); nifty_midcap_100 (rho 0.369 via usd_jpy, z 0.89, quiet)
- Watch next: midcap_largecap_ratio (co-move) — not yet - watch; rho 0.572 vs usd_jpy
- **India receivers**: midcap_largecap_ratio (rho 0.572, z -0.19); dyn_aplapollo_ns (rho 0.417, z -0.67); nifty_midcap_100 (rho 0.369, z 0.89)
- Source: US dollar jumps against yen after Fed delivers hawkish rate hike — ET Markets, 2026-12-10. https://economictimes.indiatimes.com/markets/forex/forex-news/us-dollar-jumps-against-yen-after-fed-delivers-hawkish-rate-hike/articleshow/136608890.cms
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-12 (d=0.0), 2025-07-30 (d=0.01)

### [AMBER 3.51] dyn_2545_tw ↓
- dyn_2545_tw [EQUITIES]: last 30.10, z20 -1.51, zc -0.54, resid-z -0.17 [quiet], 1d -0.82%, 1y-pct=0
- **Mechanism**: dyn_2545_tw ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-06-18 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: taiwan_weighted (co-move) — not yet - watch; rho 0.73 vs dyn_2545_tw
- Source: Nvidia shares rise after it files its delayed quarterly report, slashes CEO Huang's pay — ET Markets, 2026-12-10. https://economictimes.indiatimes.com/markets/us-stocks/news/nvidia-shares-rise-after-it-files-its-delayed-quarterly-report-slashes-ceo-huangs-pay/articleshow/136608004.cms
- Source: Jensen Huang’s Nvidia pay is now just $1 — while his fellow executives get big bonuses if they stay on — MarketWatch Top, 2026-12-09. https://www.marketwatch.com/story/jensen-huangs-nvidia-pay-is-now-just-1-while-his-fellow-executives-get-big-bonuses-if-they-stay-on-67d227d6?mod=mw_rss_topstories
- Source: Jensen Huang spotlight hides bigger shift in U.S.-China tech race — CNBC Economy, 2026-12-09. https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html
- Historical analogues: 2026-06-18 (d=0.0), 2025-12-30 (d=0.02), 2025-12-19 (d=0.03)

### [AMBER 3.5] dyn_nvda ↓
- dyn_nvda [EQUITIES]: last 132.96, z20 -1.50, zc 0.50, resid-z -0.57 [quiet], 1d 2.39%, 1y-pct=1
- **Mechanism**: dyn_nvda ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.846 vs dyn_nvda
- Watch next: sp500 (co-move) — not yet - watch; rho 0.781 vs dyn_nvda
- Watch next: dyn_coin (co-move) — not yet - watch; rho 0.563 vs dyn_nvda, historically leads by 4d
- Watch next: ust_10y (co-move) — not yet - watch; rho 0.527 vs dyn_nvda, historically leads by 1d
- Watch next: vix (inverse) — not yet - watch; rho -0.661 vs dyn_nvda
- Source: Nvidia stock after delayed 10-Q filing: Shares down 39% since October; will shares bounce back or slide further? — Mint Markets, 2026-12-10. https://www.livemint.com/market/stock-market-news/nvidia-stock-after-delayed-10-q-filing-shares-down-39-since-october-will-shares-bounce-back-or-slide-further-11796871240246.html
- Source: Nvidia warns of stock volatility and investor lawsuits as it finally files its 10-Q — MarketWatch Top, 2026-12-10. https://www.marketwatch.com/story/nvidia-warns-of-stock-volatility-and-investor-lawsuits-as-it-finally-files-its-10-q-470f8667?mod=mw_rss_topstories
- Source: Global Market Today: Asian stocks rise as Fed seen less hawkish, Nvidia gains — ET Markets, 2026-12-10. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-rise-as-fed-seen-less-hawkish-nvidia-gains/articleshow/136608046.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-24 (d=0.03), 2026-05-04 (d=0.03)

## Watchlist (below surfacing floor)
rates · 2 series ↑ (3.3), dyn_aplapollo_ns ↓ (2.67), dyn_4417_t ↑ (2.52), dyn_tgt ↑ (2.47), corn ↑ (2.39), ust_2s10s ↓ (2.01), india_vix ↓ (1.92), dyn_atherenerg_ns ↑ (1.92), nifty_it ↑ (1.84), brent_wti_spread ↓ (1.72), dyn_bac ↓ (1.7), fx · 2 series ↓ (1.67)

## India macro
- nifty_50: 25840.5000 (1d -0.47%, z20 0.75, flag none)
- nifty_midcap_100: 62418.8008 (1d -0.49%, z20 0.89, flag none)
- usd_inr: 92.7125 (1d 0.18%, z20 -0.52, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4155 (1d -0.02%, z20 -0.19, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-1d · Kharif sowing data T-1d · India CPI T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 77.1 — "US Fed meeting: What FOMC rate outcome means for Sensex, Nifty, gold, silver rates in Indi"
- INOXINDIA.NS (INOX INDIA LIMITED) score 72.5 — "US Fed meeting: What FOMC rate outcome means for Sensex, Nifty, gold, silver rates in Indi"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 72.4 — "US Fed meeting: What FOMC rate outcome means for Sensex, Nifty, gold, silver rates in Indi"
- INDIANB.NS (INDIAN BANK) score 49.7 — "Gift Nifty at 25,955 signals negative opening for Indian markets"
- BAC (Bank of America Corporation) score 35.6 — "Fed rate hike impact on Indian stock market: How will Nifty and Bank Nifty react? Check su"
- HDB (HDFC Bank Limited) score 34.8 — "Fed rate hike impact on Indian stock market: How will Nifty and Bank Nifty react? Check su"
- IDBI.NS (IDBI BANK LIMITED) score 32.1 — "Fed rate hike impact on Indian stock market: How will Nifty and Bank Nifty react? Check su"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 32.1 — "Fed rate hike impact on Indian stock market: How will Nifty and Bank Nifty react? Check su"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 32.1 — "Fed rate hike impact on Indian stock market: How will Nifty and Bank Nifty react? Check su"
- NVDA (NVIDIA Corporation) score 31.9 — "Jensen Huang’s Nvidia pay is now just $1 — while his fellow executives get big bonuses if "
- TECHM.NS (TECH MAHINDRA LIMITED) score 30.4 — "Stocks to watch, Dec 10: HFCL, Coal India, SAIL, Zydus, Mphasis, Aditya Infotech, Dynamati"
- 301077.SZ (CHINASTARS) score 30.3 — "China Expands Its AI and Energy Footprint Across Central Asia"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 29.9 — "Stocks to watch, Dec 10: HFCL, Coal India, SAIL, Zydus, Mphasis, Aditya Infotech, Dynamati"
- TECH (Bio-Techne Corp) score 29.9 — "Stocks to watch, Dec 10: HFCL, Coal India, SAIL, Zydus, Mphasis, Aditya Infotech, Dynamati"
- OHI (Omega Healthcare Investors, In) score 29.0 — "Why is SAIL share price falling after OFS announcement and what it means for retail invest"
- TGT (Target Corporation) score 27.8 — "US Fed meeting: What FOMC rate outcome means for Sensex, Nifty, gold, silver rates in Indi"
- CHKP (Check Point Software Technolog) score 21.9 — "US Fed meeting 25 bps rate hike decision impact on gold, silver rates - check latest price"
- BLLN (BillionToOne, Inc.) score 18.7 — "Carlsberg is said to value India unit at $2.7 billion for IPO"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 17.8 — "China Expands Its AI and Energy Footprint Across Central Asia"
- LTH (Life Time Group Holdings, Inc.) score 16.3 — "The Fed just raised rates for the second time in four months. Why it may take 3 more hikes"
- BOND (PIMCO Active Bond Exchange-Tra) score 14.0 — "Indian bonds lose steam ahead of new 10-year supply"
- COIN (Coinbase Global, Inc.) score 13.9 — "Global Market Today: Asian stocks rise as Fed seen less hawkish, Nvidia gains"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 13.2 — "Jensen Huang’s Nvidia pay is now just $1 — while his fellow executives get big bonuses if "
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 12.7 — "Stock Market Highlights: Sensex rises 105 pts, Nifty ends above 25,950; HCLTech jumps 3%, "
- TATASTEEL.BO (TATA STEEL LTD.) score 12.2 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 11.3 — "Why is SAIL share price falling after OFS announcement and what it means for retail invest"
- GLO.PA (GL Events) score 10.8 — "Broadcom’s stock rises as the chip maker expects revenue to double"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 10.7 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 10.7 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- JUSTDIAL.BO (JUST DIAL LTD.) score 10.4 — "The Fed just raised rates for the second time in four months. Why it may take 3 more hikes"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 9.4 — "Britannia invests ₹200 crore in NIIF Infrastructure Finance through preference shares"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 8.4 — "Britannia invests ₹200 crore in NIIF Infrastructure Finance through preference shares"
- TSLA (Tesla, Inc.) score 7.0 — "Tesla’s stock could fall another 26% now that a SpaceX merger is off the table, analyst sa"
- BZ=F (Brent Crude Oil Last Day Finan) score 6.4 — "240% and 140% multibagger returns! Jojo, Avenique set for stock split and 6:1 bonus issue:"
- JIOFIN.BO (Jio Financial Services Limited) score 5.8 — "Planning to pay off debt and save more in 2027? Why Wednesday’s Fed decision is critical f"
- MS (Morgan Stanley) score 5.8 — "Morgan Stanley Cuts Oil Price Forecast as 2027 Supply Glut Looms"
- ETERNAL.NS (ETERNAL LIMITED) score 5.5 — "Eternal jumps 6.7% as Sensex, Nifty hold small gains before Fed decision"
- META (Meta) score 4.0 — "SEBI, Meta launch WhatsApp scam alerts to flag suspicious investment messages"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 3.4 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.9 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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