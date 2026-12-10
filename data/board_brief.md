# Transmission Layer — board brief · 2026-12-10 09:50Z

data as of **2026-12-10** · 97 series · 2 red / 33 amber · 8 events surfaced (25 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.575, 1d in regime; vol-pct 0.817, breadth-off 0.333, Markov P(high-vol) 0.02)
- [INVERTED] **safe_haven_gold** — corr20 -0.36, corr60 -0.24, last shift 2026-10-20. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.89, last shift 2026-02-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.43, corr60 0.2, last shift 2026-09-25. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.31, corr60 0.06, last shift 2026-10-21. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.9, last shift 2026-09-29. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.02, corr60 0.05, last shift 2026-10-14. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.16, corr60 -0.0, last shift 2026-08-21. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.54, corr60 0.39, last shift 2026-10-20. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- **SETUP** dyn_coin → aud_usd: leads 1d (ccf 0.339, β 0.0434, p 0.0); driver zc 1.87 → expected 0.386%. Type hit-rate 0.813 (n=1676).
- Track record · residual_reversion: hit-rate **0.51** (n=1172) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.813** (n=1676) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 5.74] dyn_eternal_ns ↑
- dyn_eternal_ns [EQUITIES]: last 406.35, z20 3.74, zc 0.36, resid-z 0.91 [quiet], 1d 0.99%, |z20|=3.74; 1y-pct=100
- **Mechanism**: dyn_eternal_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Swiggy, Eternal rally: is quick commerce finally turning a corner? — Mint Markets, 2026-12-10. https://www.livemint.com/market/mark-to-market/swiggy-eternal-rally-is-quick-commerce-finally-turning-a-corner-11796885734005.html
- Source: Market Trading Guide: Eternal, Aether Industries among 4 stocks to buy on Thursday for healthy returns — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/stocks/news/market-trading-guide-eternal-aether-among-4-stocks-to-buy-on-thursday-for-healthy-returns/slideshow/136598585.cms
- Source: Eternal becomes 22nd largest firm by m-cap, surpassing ITC, Bajaj Auto; shares hit 52-week high  | Buy, sell or hold? — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/eternal-shares-hit-52-week-high-becomes-22nd-largest-firm-by-m-cap-surpassing-itc-bajaj-auto-buy-sell-or-hold-11796812917259.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-28 (d=0.02), 2026-06-30 (d=0.04)

### [AMBER 4.72] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 47894.05, z20 -1.40, zc -1.08, resid-z 2.21 [unexplained], 1d -5.01%, 1y-pct=2
- eth_usd [CRYPTO]: last 1461.26, z20 -1.26, zc -0.75, resid-z 1.89 [unexplained], 1d -3.20%, 1y-pct=2
- dyn_coin [EQUITIES]: last 107.44, z20 -0.26, zc 1.87, resid-z -0.14 [priced], 1d 8.89%, 1y-pct=4
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-22 (z-distance 0.22).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_karurvysya_ns (rho 0.35 via btc_usd, z -1.51, reacted)
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.616 vs dyn_coin, historically leads by 1d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.506 vs eth_usd, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.603 vs eth_usd
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.591 vs eth_usd
- Watch next: vix (inverse) — not yet - watch; rho -0.543 vs eth_usd
- **India receivers**: dyn_karurvysya_ns (rho 0.35, z -1.51)
- Source: Bitcoin price at $48,953 today; can investors hope for crypto rebound as Fed hike weighs on risky assets? Experts say… — Mint Markets, 2026-12-10. https://www.livemint.com/market/cryptocurrency/bitcoin-price-today-48953-holds-recovery-us-fed-hike-can-investors-hope-cryptocurrency-markets-rebound-experts-fed-rate-11796876856835.html
- Source: Global Market Today: Asian stocks rise as Fed seen less hawkish, Nvidia gains — ET Markets, 2026-12-10. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-rise-as-fed-seen-less-hawkish-nvidia-gains/articleshow/136608046.cms
- Source: Bitcoin’s Quantum nightmare: Why is Michael Burry calling it ‘rat poison’ while shorting Palo Alto & CrowdStrike? — Mint Markets, 2026-12-09. https://www.livemint.com/market/cryptocurrency/bitcoins-quantum-nightmare-why-is-michael-burry-calling-it-rat-poison-while-shorting-palo-alto-crowdstrike-11796809146262.html
- Historical analogues: 2025-10-22 (d=0.22), 2025-10-30 (d=0.26), 2025-03-31 (d=0.35)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Stocks to watch, Dec 10: HFCL, Coal India, SAIL, Zydus, Mphasis, Aditya Infotech, Dynamatic Tech, NTPC Green, JSW Infa — BusinessLine Mkts, 2026-12-10. https://www.thehindubusinessline.com/markets/stocks-to-watch-dec-10-hfcl-coal-india-sail-zydus-mphasis-aditya-infotech-dynamatic-tech-ntpc-green-jsw-infa/article71798162.ece
- Source: US market climbs higher after tech recovery; Fed meeting in focus: Fed Rate Meeting Live Updates — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/stock-market-live-updates-dow-jones-nasdaq-sp-500-nvidia-microsoft-amazon-apple-tesla-fed-rate-decision-treasury-yield-news-9th-december-2026/liveblog/136578902.cms
- Source: Jensen Huang spotlight hides bigger shift in U.S.-China tech race — CNBC Economy, 2026-12-09. https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.43] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2514.20, z20 -2.43, zc 0.12, resid-z 0.51 [quiet], 1d 0.24%, |z20|=2.43
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.715 via dyn_adanient_bo, z -1.03, reacted); dyn_jiofin_bo (rho 0.552 via dyn_adanient_bo, z -2.02, reacted); nifty_midcap_100 (rho 0.549 via dyn_adanient_bo, z 0.6, quiet); dyn_muthootfin_ns (rho 0.532 via dyn_adanient_bo, z -0.46, quiet); nifty_fmcg (rho 0.51 via dyn_adanient_bo, z 0.38, quiet)
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.532 vs dyn_adanient_bo, historically leads by 5d
- Watch next: nifty_50 (co-move) — not yet - watch; rho 0.503 vs dyn_adanient_bo, historically leads by 3d
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.549 vs dyn_adanient_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.51 vs dyn_adanient_bo
- **India receivers**: nifty_metal (rho 0.715, z -1.03); dyn_jiofin_bo (rho 0.552, z -2.02); nifty_midcap_100 (rho 0.549, z 0.6); dyn_muthootfin_ns (rho 0.532, z -0.46)
- Source: Investors pile into Adani’s latest retail bond sale on first day — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/stocks/news/investors-pile-into-adanis-latest-retail-bond-sale-on-first-day/articleshow/136590737.cms
- Source: ICICI Prudential, SBI Funds said to buy into Adani Power sale — BusinessLine Mkts, 2026-12-09. https://www.thehindubusinessline.com/markets/icici-prudential-sbi-funds-said-to-buy-into-adani-power-sale/article71794451.ece
- Source: Adani Power share price falls 5.5% after block deals; should you buy, sell or hold? Stock up 32% in 1 year — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/adani-power-share-price-falls-5-5-after-block-deals-should-you-buy-sell-or-hold-stock-up-32-in-1-year-11796786141923.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

### [AMBER 4.12] usd_jpy ↑
- usd_jpy [FX]: last 161.12, z20 2.12, zc 0.53, resid-z 0.41 [quiet], 1d 0.24%, |z20|=2.12
- **Mechanism**: usd_jpy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.573 via usd_jpy, z -0.07, quiet); dyn_aplapollo_ns (rho 0.415 via usd_jpy, z -0.67, quiet); nifty_midcap_100 (rho 0.358 via usd_jpy, z 0.6, quiet)
- Watch next: midcap_largecap_ratio (co-move) — not yet - watch; rho 0.573 vs usd_jpy
- **India receivers**: midcap_largecap_ratio (rho 0.573, z -0.07); dyn_aplapollo_ns (rho 0.415, z -0.67); nifty_midcap_100 (rho 0.358, z 0.6)
- Source: US dollar jumps against yen after Fed delivers hawkish rate hike — ET Markets, 2026-12-10. https://economictimes.indiatimes.com/markets/forex/forex-news/us-dollar-jumps-against-yen-after-fed-delivers-hawkish-rate-hike/articleshow/136608890.cms
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-12 (d=0.0), 2025-07-30 (d=0.01)

### [AMBER 4.02] dyn_jiofin_bo ↓
- dyn_jiofin_bo [EQUITIES]: last 213.00, z20 -2.02, zc -0.63, resid-z 0.11 [quiet], 1d -0.98%, |z20|=2.02; 1y-pct=5
- **Mechanism**: dyn_jiofin_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.8 via dyn_jiofin_bo, z 0.6, quiet); nifty_50 (rho 0.685 via dyn_jiofin_bo, z 0.47, quiet); nifty_metal (rho 0.685 via dyn_jiofin_bo, z -1.03, reacted); dyn_muthootfin_ns (rho 0.621 via dyn_jiofin_bo, z -0.46, quiet); nifty_fmcg (rho 0.598 via dyn_jiofin_bo, z 0.38, quiet)
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.8 vs dyn_jiofin_bo
- Watch next: nifty_50 (co-move) — not yet - watch; rho 0.685 vs dyn_jiofin_bo
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.621 vs dyn_jiofin_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.598 vs dyn_jiofin_bo
- Watch next: dyn_indianb_ns (co-move) — not yet - watch; rho 0.557 vs dyn_jiofin_bo
- **India receivers**: nifty_midcap_100 (rho 0.8, z 0.6); nifty_50 (rho 0.685, z 0.47); nifty_metal (rho 0.685, z -1.03); dyn_muthootfin_ns (rho 0.621, z -0.46)
- Source: U.S. TRADE DEFICIT WIDENS TO $120.27 BILLION IN OCTOBER The U.S. trade deficit reached $120.27B in October, above the $119B consensus, compared with a revised $104.54B in September. 🔸 Exports: $331.36B (+2.8%) 🔸 Imports: $451.62B (+5.8%) 🔸 Goods deficit: $150.25B 🔸 Services surplus: $29.99B 🔸 Capita — DeItaone, 2026-12-08. https://t.me/walter_bloomberg/39607
- Historical analogues: 2026-07-10 (d=0.0), 2025-08-14 (d=0.01), 2025-08-06 (d=0.03)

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
- Watch next: vix (inverse) — not yet - watch; rho -0.668 vs dyn_nvda
- Source: Nvidia stock after delayed 10-Q filing: Shares down 39% since October; will shares bounce back or slide further? — Mint Markets, 2026-12-10. https://www.livemint.com/market/stock-market-news/nvidia-stock-after-delayed-10-q-filing-shares-down-39-since-october-will-shares-bounce-back-or-slide-further-11796871240246.html
- Source: Nvidia warns of stock volatility and investor lawsuits as it finally files its 10-Q — MarketWatch Top, 2026-12-10. https://www.marketwatch.com/story/nvidia-warns-of-stock-volatility-and-investor-lawsuits-as-it-finally-files-its-10-q-470f8667?mod=mw_rss_topstories
- Source: Global Market Today: Asian stocks rise as Fed seen less hawkish, Nvidia gains — ET Markets, 2026-12-10. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-rise-as-fed-seen-less-hawkish-nvidia-gains/articleshow/136608046.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-24 (d=0.03), 2026-05-04 (d=0.03)

## Watchlist (below surfacing floor)
rates · 2 series ↑ (3.3), dyn_coalindia_ns ↓ (2.98), dyn_aplapollo_ns ↓ (2.67), dyn_4417_t ↑ (2.52), dyn_tgt ↑ (2.47), dyn_atherenerg_ns ↑ (2.23), corn ↑ (2.15), ust_2s10s ↓ (2.01), nifty_it ↑ (1.76), fx · 2 series ↓ (1.74), dyn_bac ↓ (1.7), india_vix ↓ (1.66)

## India macro
- nifty_50: 25758.0508 (1d -0.79%, z20 0.47, flag none)
- nifty_midcap_100: 62275.8008 (1d -0.72%, z20 0.60, flag none)
- usd_inr: 92.7000 (1d 0.17%, z20 -0.54, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4177 (1d 0.07%, z20 -0.07, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-1d · Kharif sowing data T-1d · India CPI T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 81.4 — "From Ambani to Poonawalla: The 5 richest Indians and their fortunes"
- INOXINDIA.NS (INOX INDIA LIMITED) score 76.9 — "From Ambani to Poonawalla: The 5 richest Indians and their fortunes"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 76.9 — "From Ambani to Poonawalla: The 5 richest Indians and their fortunes"
- INDIANB.NS (INDIAN BANK) score 52.6 — "From Ambani to Poonawalla: The 5 richest Indians and their fortunes"
- BAC (Bank of America Corporation) score 35.9 — "India IPO market set for third straight record year, bankers see stronger 2027"
- HDB (HDFC Bank Limited) score 35.0 — "India IPO market set for third straight record year, bankers see stronger 2027"
- IDBI.NS (IDBI BANK LIMITED) score 32.4 — "India IPO market set for third straight record year, bankers see stronger 2027"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 32.4 — "India IPO market set for third straight record year, bankers see stronger 2027"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 32.4 — "India IPO market set for third straight record year, bankers see stronger 2027"
- NVDA (NVIDIA Corporation) score 31.2 — "Jensen Huang’s Nvidia pay is now just $1 — while his fellow executives get big bonuses if "
- 301077.SZ (CHINASTARS) score 30.7 — "China Faces Its Biggest Oil Demand Slump on Record"
- OHI (Omega Healthcare Investors, In) score 30.3 — "Oyo parent Prism is set to check into D-Street. Should investors stay?"
- TECHM.NS (TECH MAHINDRA LIMITED) score 29.8 — "Stocks to watch, Dec 10: HFCL, Coal India, SAIL, Zydus, Mphasis, Aditya Infotech, Dynamati"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 29.3 — "Stocks to watch, Dec 10: HFCL, Coal India, SAIL, Zydus, Mphasis, Aditya Infotech, Dynamati"
- TECH (Bio-Techne Corp) score 29.3 — "Stocks to watch, Dec 10: HFCL, Coal India, SAIL, Zydus, Mphasis, Aditya Infotech, Dynamati"
- TGT (Target Corporation) score 28.2 — "Stocks to buy: Kotak Neo picks JSW Steel, Indian Hotels and Maruti Suzuki as US Fed hikes "
- CHKP (Check Point Software Technolog) score 24.4 — "Stocks to buy: Kotak Neo picks JSW Steel, Indian Hotels and Maruti Suzuki as US Fed hikes "
- BLLN (BillionToOne, Inc.) score 18.3 — "Carlsberg is said to value India unit at $2.7 billion for IPO"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 17.4 — "China Expands Its AI and Energy Footprint Across Central Asia"
- LTH (Life Time Group Holdings, Inc.) score 15.9 — "The Fed just raised rates for the second time in four months. Why it may take 3 more hikes"
- COIN (Coinbase Global, Inc.) score 14.6 — "Global economy to add 89 million net new jobs by 2032 — but worker skills gap looms"
- BOND (PIMCO Active Bond Exchange-Tra) score 13.7 — "Indian bonds lose steam ahead of new 10-year supply"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 12.9 — "Jensen Huang’s Nvidia pay is now just $1 — while his fellow executives get big bonuses if "
- TATASTEEL.BO (TATA STEEL LTD.) score 12.9 — "Stocks to buy: Kotak Neo picks JSW Steel, Indian Hotels and Maruti Suzuki as US Fed hikes "
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 12.5 — "Stock Market Highlights: Sensex rises 105 pts, Nifty ends above 25,950; HCLTech jumps 3%, "
- GLO.PA (GL Events) score 11.6 — "Broadcom’s stock rises as the chip maker expects revenue to double — as analyst says Space"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 11.0 — "Why is SAIL share price falling after OFS announcement and what it means for retail invest"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 10.4 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 10.4 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- JUSTDIAL.BO (JUST DIAL LTD.) score 10.2 — "The Fed just raised rates for the second time in four months. Why it may take 3 more hikes"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 9.2 — "Britannia invests ₹200 crore in NIIF Infrastructure Finance through preference shares"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 8.2 — "Britannia invests ₹200 crore in NIIF Infrastructure Finance through preference shares"
- TSLA (Tesla, Inc.) score 6.9 — "Tesla’s stock could fall another 26% now that a SpaceX merger is off the table, analyst sa"
- ETERNAL.NS (ETERNAL LIMITED) score 6.3 — "Swiggy, Eternal rally: is quick commerce finally turning a corner?"
- BZ=F (Brent Crude Oil Last Day Finan) score 6.3 — "240% and 140% multibagger returns! Jojo, Avenique set for stock split and 6:1 bonus issue:"
- JIOFIN.BO (Jio Financial Services Limited) score 5.7 — "Planning to pay off debt and save more in 2027? Why Wednesday’s Fed decision is critical f"
- MS (Morgan Stanley) score 5.6 — "Morgan Stanley Cuts Oil Price Forecast as 2027 Supply Glut Looms"
- META (Meta) score 4.0 — "SEBI, Meta launch WhatsApp scam alerts to flag suspicious investment messages"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 3.3 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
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