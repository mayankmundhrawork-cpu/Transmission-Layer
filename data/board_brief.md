# Transmission Layer — board brief · 2026-12-09 17:52Z

data as of **2026-12-09** · 97 series · 7 red / 32 amber · 8 events surfaced (29 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.703, 3d in regime; vol-pct 0.817, breadth-off 0.588, Markov P(high-vol) 0.021)
- [WEAK] **safe_haven_gold** — corr20 -0.03, corr60 -0.23, last shift 2026-10-19. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.43, corr60 0.2, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.29, corr60 0.07, last shift 2026-10-20. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.03, corr60 0.05, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.15, corr60 0.03, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.38, corr60 0.38, last shift 2026-10-19. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **3 of 88** scanned series survive multiplicity control (effective p ≤ 0.0004315467985893662)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.508** (n=1170) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.816** (n=1653) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.69] brent ↓
- brent [COMMODITIES]: last 87.63, z20 -2.69, zc -1.47, resid-z -1.43 [quiet], 1d -3.44%, 1-session move -3.44% ≥ 1.5%; |z20|=2.69
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho -0.425 via brent, z 1.77, reacted); dyn_jiofin_bo (rho -0.406 via brent, z -1.85, reacted)
- **India receivers**: dyn_inoxindia_ns (rho -0.425, z 1.77); dyn_jiofin_bo (rho -0.406, z -1.85)
- Source: The Architect of Iran's $220 Billion Shadow Oil Network Is Back in Business — OilPrice, 2026-12-09. https://oilprice.com/Latest-Energy-News/World-News/The-Architect-of-Irans-220-Billion-Shadow-Oil-Network-Is-Back-in-Business.html
- Source: Quality Problems Cut U.S. Demand for Venezuelan Oil — OilPrice, 2026-12-09. https://oilprice.com/Latest-Energy-News/World-News/Quality-Problems-Cut-US-Demand-for-Venezuelan-Oil.html
- Source: U.S. Oil Inventories Climb Again — OilPrice, 2026-12-09. https://oilprice.com/Energy/Crude-Oil/US-Oil-Inventories-Climb-Again.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 7.32] dyn_eternal_ns ↑
- dyn_eternal_ns [EQUITIES]: last 402.80, z20 5.32, zc 3.69, resid-z 3.94 [unexplained], 1d 6.17%, |z20|=5.32; 1y-pct=100
- **Mechanism**: dyn_eternal_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Market Trading Guide: Eternal, Aether Industries among 4 stocks to buy on Thursday for healthy returns — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/stocks/news/market-trading-guide-eternal-aether-among-4-stocks-to-buy-on-thursday-for-healthy-returns/slideshow/136598585.cms
- Source: Eternal becomes 22nd largest firm by m-cap, surpassing ITC, Bajaj Auto; shares hit 52-week high  | Buy, sell or hold? — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/eternal-shares-hit-52-week-high-becomes-22nd-largest-firm-by-m-cap-surpassing-itc-bajaj-auto-buy-sell-or-hold-11796812917259.html
- Source: Eternal jumps 6.7% as Sensex, Nifty hold small gains before Fed decision — BusinessLine Mkts, 2026-12-09. https://www.thehindubusinessline.com/markets/eternal-jumps-67-as-sensex-nifty-hold-small-gains-before-fed-decision/article71794516.ece
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-28 (d=0.02), 2026-06-30 (d=0.04)

### [RED 5.2] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2511.00, z20 -3.20, zc -1.15, resid-z -1.44 [quiet], 1d -2.14%, |z20|=3.20
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.734 via dyn_adanient_bo, z -0.6, quiet); dyn_jiofin_bo (rho 0.562 via dyn_adanient_bo, z -1.85, reacted); nifty_midcap_100 (rho 0.558 via dyn_adanient_bo, z 1.66, reacted); dyn_muthootfin_ns (rho 0.541 via dyn_adanient_bo, z -0.15, quiet); nifty_50 (rho 0.522 via dyn_adanient_bo, z 1.1, reacted)
- Watch next: nifty_metal (co-move) — not yet - watch; rho 0.734 vs dyn_adanient_bo, historically leads by 5d
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.541 vs dyn_adanient_bo, historically leads by 5d
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.516 vs dyn_adanient_bo
- **India receivers**: nifty_metal (rho 0.734, z -0.6); dyn_jiofin_bo (rho 0.562, z -1.85); nifty_midcap_100 (rho 0.558, z 1.66); dyn_muthootfin_ns (rho 0.541, z -0.15)
- Source: Investors pile into Adani’s latest retail bond sale on first day — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/stocks/news/investors-pile-into-adanis-latest-retail-bond-sale-on-first-day/articleshow/136590737.cms
- Source: ICICI Prudential, SBI Funds said to buy into Adani Power sale — BusinessLine Mkts, 2026-12-09. https://www.thehindubusinessline.com/markets/icici-prudential-sbi-funds-said-to-buy-into-adani-power-sale/article71794451.ece
- Source: Adani Power share price falls 5.5% after block deals; should you buy, sell or hold? Stock up 32% in 1 year — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/adani-power-share-price-falls-5-5-after-block-deals-should-you-buy-sell-or-hold-stock-up-32-in-1-year-11796786141923.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (inverse) — not yet - watch; rho -0.575 vs dyn_tech, historically leads by 3d
- Source: US market climbs higher after tech recovery; Fed meeting in focus: Fed Rate Meeting Live Updates — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/stock-market-live-updates-dow-jones-nasdaq-sp-500-nvidia-microsoft-amazon-apple-tesla-fed-rate-decision-treasury-yield-news-9th-december-2026/liveblog/136578902.cms
- Source: Jensen Huang spotlight hides bigger shift in U.S.-China tech race — CNBC Economy, 2026-12-09. https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html
- Source: Strip out Nvidia and struggling tech stocks, and the S&P 500 actually looks fine this quarter — MarketWatch Top, 2026-12-08. https://www.marketwatch.com/story/aside-from-tech-u-s-stocks-are-actually-holding-up-this-quarter-a54b7bf5?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.4] dyn_techm_ns ↑
- dyn_techm_ns [EQUITIES]: last 970.20, z20 2.40, zc 0.61, resid-z 0.01 [quiet], 1d 1.23%, |z20|=2.40
- **Mechanism**: dyn_techm_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho 0.409 via dyn_techm_ns, z 1.77, reacted); dyn_havells_ns (rho -0.357 via dyn_techm_ns, z -1.27, reacted)
- **India receivers**: dyn_inoxindia_ns (rho 0.409, z 1.77); dyn_havells_ns (rho -0.357, z -1.27)
- Source: Tech Mahindra's AI pivot is exciting, but the road isn’t smooth — Mint Markets, 2026-12-08. https://www.livemint.com/market/mark-to-market/tech-mahindra-techm-ai-strategy-growth-margin-targets-share-price-outlook-11796712977336.html
- Source: Top IT stocks to buy: Nifty IT index up 24% since September 2026 end; Tech Mahindra, Coforge, TCS among 6 shares; list — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/top-it-stocks-to-buy-nifty-it-index-up-24-since-september-2026-end-tech-mahindra-coforge-tcs-among-6-shares-list-11796703530660.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-12-11 (d=0.03), 2025-02-10 (d=0.09)

### [AMBER 4.36] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 50796.89, z20 -1.04, zc 1.68, resid-z 2.70 [unexplained], 1d 7.40%, 1y-pct=2
- eth_usd [CRYPTO]: last 1503.04, z20 -1.02, zc 1.25, resid-z 1.97 [unexplained], 1d 5.19%, 1y-pct=2
- dyn_coin [EQUITIES]: last 106.94, z20 -0.30, zc 1.77, resid-z -0.55 [priced], 1d 8.38%, 1y-pct=3
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-30 (z-distance 0.17).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.6 vs dyn_coin, historically leads by 1d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.502 vs eth_usd, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.599 vs eth_usd
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.584 vs eth_usd
- Watch next: vix (inverse) — not yet - watch; rho -0.539 vs eth_usd
- Source: Bitcoin’s Quantum nightmare: Why is Michael Burry calling it ‘rat poison’ while shorting Palo Alto & CrowdStrike? — Mint Markets, 2026-12-09. https://www.livemint.com/market/cryptocurrency/bitcoins-quantum-nightmare-why-is-michael-burry-calling-it-rat-poison-while-shorting-palo-alto-crowdstrike-11796809146262.html
- Source: Global Market Today: Asian stocks fall ahead of Fed rate decision; Nvidia woes weigh on sentiment — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-fall-ahead-of-fed-rate-decision-nvidia-woes-weigh-on-sentiment/articleshow/136576813.cms
- Source: Bitcoin Pares Losses on Anthropic Move as $35,000 Puts Draw Bids — Mint Markets, 2026-12-08. https://www.livemint.com/market/bitcoin-pares-losses-on-anthropic-move-as-35-000-puts-draw-bids-11796758938413.html
- Historical analogues: 2025-10-30 (d=0.17), 2025-12-29 (d=0.26), 2025-10-23 (d=0.29)

### [RED 4.0] dyn_tataelxsi_ns ↑
- dyn_tataelxsi_ns [EQUITIES]: last 4180.00, z20 4.00, zc 3.17, resid-z 3.55 [unexplained], 1d 6.44%, |z20|=4.00
- **Mechanism**: dyn_tataelxsi_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho 0.562 via dyn_tataelxsi_ns, z 2.79, reacted); dyn_indianb_ns (rho 0.533 via dyn_tataelxsi_ns, z -0.64, quiet); usd_inr (rho -0.504 via dyn_tataelxsi_ns, z -1.08, reacted); dyn_jiofin_bo (rho 0.442 via dyn_tataelxsi_ns, z -1.85, reacted); nifty_midcap_100 (rho 0.427 via dyn_tataelxsi_ns, z 1.66, reacted)
- Watch next: dyn_indianb_ns (co-move) — not yet - watch; rho 0.533 vs dyn_tataelxsi_ns
- **India receivers**: nifty_it (rho 0.562, z 2.79); dyn_indianb_ns (rho 0.533, z -0.64); usd_inr (rho -0.504, z -1.08); dyn_jiofin_bo (rho 0.442, z -1.85)
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-16 (d=0.01), 2026-06-26 (d=0.03)

### [AMBER 3.7] natgas ↑
- natgas [COMMODITIES]: last 3.67, z20 1.70, zc 0.39, resid-z 0.24 [quiet], 1d 1.77%, |z20|=1.70
- **Mechanism**: natgas ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho 0.374 via natgas, z -1.85, reacted)
- Watch next: gold_silver_ratio (inverse) — not yet - watch; rho -0.056 vs natgas, historically leads by 4d
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.055 vs natgas, historically leads by 4d
- Watch next: comex_gold (co-move) — not yet - watch; rho 0.036 vs natgas, historically leads by 4d
- **India receivers**: dyn_jiofin_bo (rho 0.374, z -1.85)
- Source: LNG Exports Could Lift Canadian Gas Prices to U.S. Levels, Not Asia's — OilPrice, 2026-12-09. https://oilprice.com/Energy/Natural-Gas/LNG-Exports-Could-Lift-Canadian-Gas-Prices-to-US-Levels-Not-Asias.html
- Source: EU Gas Storage Retreat Leaves Europe Exposed to LNG Prices — OilPrice, 2026-12-08. https://oilprice.com/Energy/Natural-Gas/EU-Gas-Storage-Retreat-Leaves-Europe-Exposed-to-LNG-Prices.html
- Source: Papua LNG Signs Marubeni to 15-Year Supply Deal — OilPrice, 2026-12-08. https://oilprice.com/Latest-Energy-News/World-News/Papua-LNG-Signs-Marubeni-to-15-Year-Supply-Deal.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

## Watchlist (below surfacing floor)
dyn_nvda ↓ (3.53), dyn_2545_tw ↓ (3.33), rates · 2 series ↑ (3.3), corn ↑ (2.84), nifty_it ↑ (2.79), dyn_kaynes_ns ↓ (2.74), dyn_4417_t ↑ (2.7), dyn_aplapollo_ns ↓ (2.69), dyn_tgt ↑ (2.53), usd_jpy ↑ (2.36), soybeans ↑ (1.84), india_vix ↓ (1.81)

## India macro
- nifty_50: 25911.6504 (1d -0.09%, z20 1.10, flag none)
- nifty_midcap_100: 62729.1992 (1d -0.02%, z20 1.66, flag amber)
- usd_inr: 92.4270 (1d -0.32%, z20 -1.08, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4209 (1d 0.07%, z20 0.05, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-2d · Kharif sowing data T-2d · India CPI T-5d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 72.0 — "Indian bonds bolted in place as Fed decision looms"
- INOXINDIA.NS (INOX INDIA LIMITED) score 69.0 — "Indian bonds bolted in place as Fed decision looms"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 69.0 — "Indian bonds bolted in place as Fed decision looms"
- INDIANB.NS (INDIAN BANK) score 51.0 — "Indian bonds bolted in place as Fed decision looms"
- BAC (Bank of America Corporation) score 38.4 — "HDFC Bank shares slips 1% as early gains fade"
- HDB (HDFC Bank Limited) score 37.4 — "HDFC Bank shares slips 1% as early gains fade"
- IDBI.NS (IDBI BANK LIMITED) score 34.4 — "HDFC Bank shares slips 1% as early gains fade"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 34.4 — "HDFC Bank shares slips 1% as early gains fade"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 34.4 — "HDFC Bank shares slips 1% as early gains fade"
- TECHM.NS (TECH MAHINDRA LIMITED) score 32.5 — "Stock Market Highlights: Sensex rises 105 pts, Nifty ends above 25,950; HCLTech jumps 3%, "
- CARTRADE.NS (CARTRADE TECH LIMITED) score 31.9 — "Stock Market Highlights: Sensex rises 105 pts, Nifty ends above 25,950; HCLTech jumps 3%, "
- TECH (Bio-Techne Corp) score 31.9 — "Stock Market Highlights: Sensex rises 105 pts, Nifty ends above 25,950; HCLTech jumps 3%, "
- NVDA (NVIDIA Corporation) score 30.7 — "Nvidia stock rebounds 3% after five-day losing streak as investors await delayed 10-Q fili"
- OHI (Omega Healthcare Investors, In) score 29.6 — "Why Bajaj Finance's ambitious roadmap has left investors cautious"
- TGT (Target Corporation) score 29.5 — "PhysicsWallah share price surges 8% today, nears 52-week high: What's driving rally in edu"
- 301077.SZ (CHINASTARS) score 28.9 — "Opinion | Why China's stock market can't keep up with India's"
- BLLN (BillionToOne, Inc.) score 21.4 — "Carlsberg is said to value India unit at $2.7 billion for IPO"
- CHKP (Check Point Software Technolog) score 19.2 — "PhysicsWallah share price surges 8% today, nears 52-week high: What's driving rally in edu"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 18.0 — "Crude oil prices edge higher on reports of continued attacks on vessels, energy infrastruc"
- LTH (Life Time Group Holdings, Inc.) score 16.3 — "US Fed meeting December 2026: Here's date, time, expectations, where to watch upcoming Kev"
- COIN (Coinbase Global, Inc.) score 14.7 — "Global Market Today: Asian stocks fall ahead of Fed rate decision; Nvidia woes weigh on se"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 14.5 — "Stock Market Highlights: Sensex rises 105 pts, Nifty ends above 25,950; HCLTech jumps 3%, "
- TATASTEEL.BO (TATA STEEL LTD.) score 13.9 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- BOND (PIMCO Active Bond Exchange-Tra) score 13.7 — "Indian bonds bolted in place as Fed decision looms"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 12.8 — "Jensen Huang spotlight hides bigger shift in U.S.-China tech race"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 12.2 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 12.2 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 10.7 — "Britannia invests ₹200 crore in NIIF Infrastructure Finance through preference shares"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.6 — "How US Fed rate hike decision may impact silver prices in India: 4 scenarios decoded by ex"
- GLO.PA (GL Events) score 10.0 — "U.S. Tightens the Noose on Iran’s Oil Revenues"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 9.6 — "Britannia invests ₹200 crore in NIIF Infrastructure Finance through preference shares"
- TSLA (Tesla, Inc.) score 8.0 — "Tesla’s stock could fall another 26% now that a SpaceX merger is off the table, analyst sa"
- JIOFIN.BO (Jio Financial Services Limited) score 6.6 — "Planning to pay off debt and save more in 2027? Why Wednesday’s Fed decision is critical f"
- MS (Morgan Stanley) score 6.6 — "Morgan Stanley Cuts Oil Price Forecast as 2027 Supply Glut Looms"
- ETERNAL.NS (ETERNAL LIMITED) score 6.2 — "Eternal jumps 6.7% as Sensex, Nifty hold small gains before Fed decision"
- BZ=F (Brent Crude Oil Last Day Finan) score 6.2 — "Peterson: Why this could be the last boring Fed meeting"
- JUSTDIAL.BO (JUST DIAL LTD.) score 5.0 — "Saudi Arabia’s Siemens Deal Is About More Than Just Electricity"
- META (Meta) score 4.6 — "SEBI, Meta launch WhatsApp scam alerts to flag suspicious investment messages"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 3.9 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 1.0 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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