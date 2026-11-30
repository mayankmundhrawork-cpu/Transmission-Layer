# Transmission Layer — board brief · 2026-11-30 15:17Z

data as of **2026-11-30** · 97 series · 5 red / 38 amber · 8 events surfaced (30 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.75, 11d in regime; vol-pct 0.853, breadth-off 0.647, Markov P(high-vol) 0.21)
- [WEAK] **safe_haven_gold** — corr20 -0.19, corr60 -0.28, contra nifty_50 corr20=0.04, last shift 2026-09-09. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.4, corr60 0.24, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.13, corr60 0.1, last shift 2026-09-03. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.07, corr60 -0.0, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.17, corr60 -0.01, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.34, corr60 0.37, last shift 2026-10-09. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- **SETUP** dyn_hdb → usd_inr: leads 1d (ccf -0.373, β -0.0949, p 0.0); driver zc 1.57 → expected -0.272%. Type hit-rate 0.816 (n=1887).
- **SETUP** dyn_hdb → nifty_50: leads 1d (ccf 0.289, β 0.1549, p 1e-05); driver zc 1.57 → expected 0.444%. Type hit-rate 0.816 (n=1887).
- Track record · residual_reversion: hit-rate **0.509** (n=1149) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.816** (n=1887) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.5** (n=16) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [AMBER 6.42] brent ↓
- brent [COMMODITIES]: last 89.06, z20 -1.42, zc 1.76, resid-z 1.07 [moved], 1d -6.68%, 1-session move -6.68% ≥ 1.5%; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_adanient_bo (rho -0.441 via brent, z 0.07, quiet)
- Watch next: wti (co-move) — not yet - watch; rho 0.686 vs brent, historically leads by 5d
- Watch next: dyn_gs (inverse) — not yet - watch; rho -0.525 vs brent
- **India receivers**: dyn_adanient_bo (rho -0.441, z 0.07)
- Source: Iraq Seeks 5.9 Million Bpd Oil Production Capacity in OPEC Deals — OilPrice, 2026-11-30. https://oilprice.com/Latest-Energy-News/World-News/Iraq-Seeks-59-Million-Bpd-Oil-Production-Capacity-in-OPEC-Deals.html
- Source: Rupee logs best month in eight years on foreign inflows, lower oil and RBI restraint — ET Markets, 2026-11-30. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-logs-best-month-in-eight-years-on-foreign-inflows-lower-oil-and-rbi-restraint/articleshow/136291869.cms
- Source: OPEC+ Deadlocked as Iraq Demands Higher Oil Production Quota — OilPrice, 2026-11-30. https://oilprice.com/Energy/Energy-General/OPEC-Deadlocked-as-Iraq-Demands-Higher-Oil-Production-Quota.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 4.61] dyn_chkp ↑
- dyn_chkp [EQUITIES]: last 169.68, z20 2.61, zc 1.01, resid-z 0.66 [quiet], 1d 0.66%, |z20|=2.61
- **Mechanism**: dyn_chkp ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Cupid share price soars nearly 300% in 2026: What's driving the rally, and can it continue? Check triggers, key levels — Mint Markets, 2026-11-30. https://www.livemint.com/market/stock-market-news/cupid-share-price-soars-nearly-300-in-2026-whats-driving-the-rally-and-can-it-continue-check-triggers-key-levels-11796024666261.html
- Source: Encube Ethicals, Swara Baby Products among 7 IPOs to raise Rs 5,122 crore this week. Check details — ET Markets, 2026-11-30. https://economictimes.indiatimes.com/markets/ipos/fpos/encube-ethicals-swara-baby-products-among-7-ipos-to-raise-rs-5122-crore-this-week-check-details/slideshow/136287718.cms
- Source: NSE shares: Buy or sell? 43% up from 52-week low, becomes the 3rd-largest exchange; check other 2 in terms of market cap — Mint Markets, 2026-11-30. https://www.livemint.com/market/stock-market-news/nse-shares-buy-or-sell-43-up-from-52-week-low-becomes-the-3rd-largest-exchange-check-other-2-in-terms-of-market-cap-11796017777018.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-07 (d=0.01), 2025-05-20 (d=0.04)

### [AMBER 4.53] cross-asset · 3 series ↓
- dyn_coin [EQUITIES]: last 105.62, z20 -1.21, zc 0.28, resid-z 0.25 [quiet], 1d -1.33%, 1y-pct=1
- btc_usd [CRYPTO]: last 58892.73, z20 -1.10, zc -0.35, resid-z 0.25 [quiet], 1d -0.72%, 1y-pct=1
- eth_usd [CRYPTO]: last 1636.63, z20 -1.08, zc -0.15, resid-z 0.07 [quiet], 1d -0.57%, 1y-pct=4
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-30 (z-distance 0.16).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.669 vs dyn_coin, historically leads by 5d
- Watch next: dyn_gs (co-move) — not yet - watch; rho 0.621 vs dyn_coin, historically leads by 2d
- Watch next: vix (inverse) — not yet - watch; rho -0.583 vs dyn_coin, historically leads by 2d
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.577 vs dyn_coin, historically leads by 1d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.669 vs dyn_coin
- Source: China Cuts LNG Imports as High Global Gas Prices Bite — OilPrice, 2026-11-30. https://oilprice.com/Latest-Energy-News/World-News/China-Cuts-LNG-Imports-as-High-Global-Gas-Prices-Bite.html
- Source: PetroChina Bets $6.3 Billion on Ethylene Despite Global Supply Glut — OilPrice, 2026-11-30. https://oilprice.com/Latest-Energy-News/World-News/PetroChina-Bets-63-Billion-on-Ethylene-Despite-Global-Supply-Glut.html
- Source: Sensex, Nifty open higher on global rebound — BusinessLine Mkts, 2026-11-30. https://www.thehindubusinessline.com/markets/sensex-nifty-open-higher-on-global-rebound/article71759683.ece
- Historical analogues: 2025-10-30 (d=0.16), 2025-12-29 (d=0.3), 2025-10-23 (d=0.3)

### [RED 4.52] dxy ↑
- dxy [FX]: last 104.45, z20 1.52, zc 0.57, resid-z -0.13 [quiet], 1d 0.43%, 20d range extreme; |z20|=1.52; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.413 via dxy, z -0.51, quiet)
- Watch next: dyn_bond (inverse) — not yet - watch; rho -0.556 vs dxy, historically leads by 1d
- Watch next: usd_brl (co-move) — not yet - watch; rho 0.168 vs dxy, historically leads by 1d
- **India receivers**: dyn_techm_ns (rho -0.413, z -0.51)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [RED 4.24] cross-asset · 3 series ↓
- gold_silver_ratio [DERIVED]: last 84.76, z20 0.92, zc n/a, resid-z n/a [quiet], 1d 0.52%, 1y-pct=98
- comex_silver [COMMODITIES]: last 43.29, z20 -0.92, zc 0.62, resid-z 1.22 [quiet], 1d 0.30%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- comex_gold [COMMODITIES]: last 3669.50, z20 -0.85, zc 0.22, resid-z -0.31 [quiet], 1d 0.82%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.594 via comex_gold, z -0.89, quiet)
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.588 vs comex_silver, historically leads by 4d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.527 vs gold_silver_ratio, historically leads by 5d
- Watch next: dyn_nvda (co-move) — not yet - watch; rho 0.509 vs comex_silver, historically leads by 5d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.505 vs comex_silver, historically leads by 5d
- Watch next: dyn_gs (co-move) — not yet - watch; rho 0.555 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.594, z -0.89)
- Source: US, China lead exits from gold ETFs as outflows topped inflows last week — BusinessLine Mkts, 2026-11-30. https://www.thehindubusinessline.com/markets/gold/us-china-lead-exits-from-gold-etfs-as-outflows-topped-inflows-last-week/article71761774.ece
- Source: 5 bold predictions on AI, gold prices, Anthropic, Nvidia and real estate - Interesting forecast by ex-OpenAI Researcher — Mint Markets, 2026-11-30. https://www.livemint.com/market/stock-market-news/5-bold-predictions-on-ai-gold-prices-anthropic-nvidia-and-real-estate-interesting-forecast-by-ex-openai-researcher-11796041340275.html
- Source: Gold and silver ETFs decline amid precious metals selloff: Key things and levels investors should watch — Mint Markets, 2026-11-30. https://www.livemint.com/market/commodities/gold-and-silver-etfs-decline-amid-precious-metals-selloff-key-things-and-levels-investors-should-watch-11796027818453.html
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [AMBER 3.85] usd_inr ↓
- usd_inr [FX]: last 92.29, z20 -1.85, zc 0.56, resid-z -0.17 [quiet], 1d -0.17%, |z20|=1.85; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: usd_inr ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.545 via usd_inr, z 1.9, reacted); dyn_tataelxsi_ns (rho -0.463 via usd_inr, z 1.46, reacted); dyn_indianb_ns (rho -0.415 via usd_inr, z 1.41, reacted); dyn_havells_ns (rho -0.401 via usd_inr, z -0.35, quiet)
- **India receivers**: nifty_it (rho -0.545, z 1.9); dyn_tataelxsi_ns (rho -0.463, z 1.46); dyn_indianb_ns (rho -0.415, z 1.41); dyn_havells_ns (rho -0.401, z -0.35)
- Source: Rupee logs best month in eight years on foreign inflows, lower oil and RBI restraint — ET Markets, 2026-11-30. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-logs-best-month-in-eight-years-on-foreign-inflows-lower-oil-and-rbi-restraint/articleshow/136291869.cms
- Source: Rupee rallies to 92.50 on corporate dollar sales, stock rebound — BusinessLine Mkts, 2026-11-30. https://www.thehindubusinessline.com/markets/forex/rupee-rallies-to-9250-on-corporate-dollar-sales-stock-rebound/article71760146.ece
- Source: Rupee climbs 19 paise to 92.81 against US dollar in early trade — BusinessLine Mkts, 2026-11-30. https://www.thehindubusinessline.com/markets/forex/rupee-climbs-19-paise-to-9281-against-us-dollar-in-early-trade/article71759713.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [AMBER 3.79] equities · 2 series ↓
- dyn_nvda [EQUITIES]: last 148.45, z20 -0.96, zc -0.62, resid-z -1.36 [quiet], 1d -1.36%, 1y-pct=1
- dyn_crwv [EQUITIES]: last 47.44, z20 -0.26, zc -0.01, resid-z 0.23 [quiet], 1d 7.45%, 1y-pct=3
- **Mechanism**: equities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.855 vs dyn_nvda
- Watch next: sp500 (co-move) — not yet - watch; rho 0.797 vs dyn_nvda
- Watch next: dyn_gs (co-move) — not yet - watch; rho 0.693 vs dyn_nvda
- Watch next: vix (inverse) — not yet - watch; rho -0.656 vs dyn_nvda
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.579 vs dyn_nvda
- Source: 5 bold predictions on AI, gold prices, Anthropic, Nvidia and real estate - Interesting forecast by ex-OpenAI Researcher — Mint Markets, 2026-11-30. https://www.livemint.com/market/stock-market-news/5-bold-predictions-on-ai-gold-prices-anthropic-nvidia-and-real-estate-interesting-forecast-by-ex-openai-researcher-11796041340275.html
- Source: AI stocks crash: CoreWeave, SoftBank and SK Hynix plunge up to 69% from peaks — ET Markets, 2026-11-30. https://economictimes.indiatimes.com/markets/stocks/news/ai-stocks-crash-coreweave-softbank-and-sk-hynix-plunge-up-to-69-from-peaks/slideshow/136284984.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-25 (d=0.23), 2025-10-20 (d=0.37)

### [RED 3.29] corn ↑
- corn [COMMODITIES]: last 459.00, z20 3.29, zc 0.95, resid-z 0.90 [quiet], 1d 2.74%, |z20|=3.29
- **Mechanism**: corn ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-21 (d=0.01), 2025-12-31 (d=0.02)

## Watchlist (below surfacing floor)
dyn_tech ↑ (3.28), tips_10y_real ↓ (3.09), rates · 2 series ↑ (2.84), dyn_lth ↑ (2.63), fx · 2 series ↓ (2.53), dyn_4417_t ↑ (2.51), soybeans ↑ (2.5), sofr ↑ (2.39), usd_mxn ↑ (2.34), bovespa ↑ (2.31), usd_cny ↓ (2.2), dyn_eternal_ns ↑ (2.13)

## India macro
- nifty_50: 25971.5508 (1d 1.42%, z20 1.23, flag none)
- nifty_midcap_100: 62977.3516 (1d 1.83%, z20 1.53, flag amber)
- usd_inr: 92.2900 (1d -0.17%, z20 -1.85, flag amber)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4249 (1d 0.40%, z20 -0.46, flag none)
- Next India prints: NSDL FPI flows T-0d · IMD weekly rainfall T-0d · RBI MPC decision T-4d · RBI Weekly Statistical Supplement T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 60.4 — "Tech Query: Mazagon Dock Shipbuilders, Inox Wind, Indian Hume Pipe Company, Ahluwalia Cont"
- INOXINDIA.NS (INOX INDIA LIMITED) score 56.6 — "Tech Query: Mazagon Dock Shipbuilders, Inox Wind, Indian Hume Pipe Company, Ahluwalia Cont"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 56.5 — "Tech Query: Mazagon Dock Shipbuilders, Inox Wind, Indian Hume Pipe Company, Ahluwalia Cont"
- INDIANB.NS (INDIAN BANK) score 48.2 — "C - CITIGROUP’S $35 BILLION ACCOUNTING ERROR SPARKS SHAKE-UP Citigroup understated risk-we"
- BAC (Bank of America Corporation) score 34.2 — "C - CITIGROUP’S $35 BILLION ACCOUNTING ERROR SPARKS SHAKE-UP Citigroup understated risk-we"
- NVDA (NVIDIA Corporation) score 32.5 — "5 bold predictions on AI, gold prices, Anthropic, Nvidia and real estate - Interesting for"
- HDB (HDFC Bank Limited) score 31.8 — "C - CITIGROUP’S $35 BILLION ACCOUNTING ERROR SPARKS SHAKE-UP Citigroup understated risk-we"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 30.1 — "C - CITIGROUP’S $35 BILLION ACCOUNTING ERROR SPARKS SHAKE-UP Citigroup understated risk-we"
- IDBI.NS (IDBI BANK LIMITED) score 30.1 — "C - CITIGROUP’S $35 BILLION ACCOUNTING ERROR SPARKS SHAKE-UP Citigroup understated risk-we"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 30.1 — "C - CITIGROUP’S $35 BILLION ACCOUNTING ERROR SPARKS SHAKE-UP Citigroup understated risk-we"
- TECHM.NS (TECH MAHINDRA LIMITED) score 26.4 — "Taiwan elections: KMT loses 25-year hold on Hsinchu tech hub in magistrate vote"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 25.5 — "Taiwan elections: KMT loses 25-year hold on Hsinchu tech hub in magistrate vote"
- TECH (Bio-Techne Corp) score 25.5 — "Taiwan elections: KMT loses 25-year hold on Hsinchu tech hub in magistrate vote"
- 301077.SZ (CHINASTARS) score 20.4 — "‘The moon is too bright’: is China’s 12345 hotline a victim of its own success?"
- BLLN (BillionToOne, Inc.) score 19.8 — "C - CITIGROUP’S $35 BILLION ACCOUNTING ERROR SPARKS SHAKE-UP Citigroup understated risk-we"
- TGT (Target Corporation) score 19.1 — "Major OPEC+ members end meeting without disclosing 2027 production targets"
- OHI (Omega Healthcare Investors, In) score 17.7 — "Gold and silver ETFs decline amid precious metals selloff: Key things and levels investors"
- COIN (Coinbase Global, Inc.) score 15.9 — "India overhauls deepwater oil block auctions to woo global majors, scraps revenue-share bi"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 15.8 — "Top stocks to watch today: APL Apollo Tube, BPCL, Dr Reddy's, Tata Group Companies, Lupin,"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 15.8 — "Top stocks to watch today: APL Apollo Tube, BPCL, Dr Reddy's, Tata Group Companies, Lupin,"
- CHKP (Check Point Software Technolog) score 15.6 — "Today’s Gold Rate, November 28: Check Gold Rates in Delhi, Mumbai, Chennai"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 14.5 — "NVIDIA SHARES UP 0.1%; REPORT SAYS CO'S CHIPS TURN UP AT CHINA SITE TIED TO ALICE HUANG"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 14.4 — "The World’s Energy Transition Is Outpacing Climate Diplomacy"
- TATASTEEL.BO (TATA STEEL LTD.) score 13.0 — "Top stocks to watch today: APL Apollo Tube, BPCL, Dr Reddy's, Tata Group Companies, Lupin,"
- LTH (Life Time Group Holdings, Inc.) score 11.9 — "Time to buy gold or bet on silver’s recovery as Gold-Silver ratio crosses 80 amid crash an"
- BOND (PIMCO Active Bond Exchange-Tra) score 11.1 — "Bond market to stay cautious ahead of RBI policy: Equirus"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 9.6 — "Binance widens stock trading in push into traditional finance"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 7.8 — "Jindal Drilling shares surge 17% after ONGC awards 2 rig contracts; experts see further up"
- META (Meta) score 7.7 — "Gold and silver ETFs decline amid precious metals selloff: Key things and levels investors"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 7.1 — "Binance widens stock trading in push into traditional finance"
- BZ=F (Brent Crude Oil Last Day Finan) score 6.5 — "US, China lead exits from gold ETFs as outflows topped inflows last week"
- JIOFIN.BO (Jio Financial Services Limited) score 6.2 — "Best 3 stocks to buy under  ₹200: NCC, Geojit Financial, Patel Engineering shares by Mehul"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.0 — "Taipei plans a key dialogue with Shanghai but uncertainties remain on both sides"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 4.9 — "Adani Ports SEZ Share Price Highlights: Adani Ports SEZ Stock Price History"
- CRWV (CoreWeave, Inc.) score 4.2 — "AI stocks crash: CoreWeave, SoftBank and SK Hynix plunge up to 69% from peaks"
- MS (Morgan Stanley) score 3.7 — "The next phase of the bull market is about to begin. Here’s what to buy, according to Morg"
- GS (Goldman Sachs Group, Inc. (The) score 2.5 — "SPY $QQQ - GOLDMAN SACHS WARNS OF $100 BILLION IN AUTOMATED STOCK SELLING AHEAD Goldman Sa"
- ETERNAL.NS (ETERNAL LIMITED) score 1.4 — "Eternal, Adani Enterprises among 10 stocks with highest FII buying in Q2. How many do you "
- COCHINSHIP.NS (COCHIN SHIPYARD LIMITED) score 0.7 — "BEML, BEL, HAL, Cochin Shipyard, Bharat Dynamics shares: Defence stocks rise up to 14%; he"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.4 — "Tech Query: ICICI Bank, Gujarat Energy, Kaynes Technology Limited, Cochin Shipyard — What "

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