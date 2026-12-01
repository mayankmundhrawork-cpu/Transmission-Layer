# Transmission Layer — board brief · 2026-12-01 06:46Z

data as of **2026-12-01** · 97 series · 8 red / 30 amber · 8 events surfaced (27 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.62, 12d in regime; vol-pct 0.615, breadth-off 0.625, Markov P(high-vol) 0.21)
- [WEAK] **safe_haven_gold** — corr20 -0.19, corr60 -0.28, contra nifty_50 corr20=0.03, last shift 2026-09-09. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.36, corr60 0.23, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.42, corr60 0.16, last shift 2026-09-03. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.06, corr60 0.06, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.17, corr60 -0.01, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.34, corr60 0.37, last shift 2026-10-09. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- **SETUP** dyn_hdb → nifty_50: leads 1d (ccf 0.289, β 0.1549, p 1e-05); driver zc 1.57 → expected 0.444%. Type hit-rate 0.813 (n=1911).
- Track record · residual_reversion: hit-rate **0.509** (n=1152) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.813** (n=1911) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.5** (n=16) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.16] usd_inr ↓
- usd_inr [FX]: last 92.03, z20 -2.16, zc -2.50, resid-z -0.17 [moved], 1d -1.03%, 20d range extreme; |z20|=2.16; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: usd_inr ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.419 via usd_inr, z 1.07, reacted); dyn_tataelxsi_ns (rho -0.397 via usd_inr, z 1.03, reacted); dyn_havells_ns (rho -0.395 via usd_inr, z -0.27, quiet)
- **India receivers**: nifty_it (rho -0.419, z 1.07); dyn_tataelxsi_ns (rho -0.397, z 1.03); dyn_havells_ns (rho -0.395, z -0.27)
- Source: Stronger rupee aids Indian bonds amid fears of larger RBI rate hike — ET Markets, 2026-12-01. https://economictimes.indiatimes.com/markets/bonds/stronger-rupee-aids-indian-bonds-amid-fears-of-larger-rbi-rate-hike/articleshow/136315690.cms
- Source: Indian rupee climbs past 92/USD as tide turns across speculators to hedgers — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/markets/forex/indian-rupee-climbs-past-92usd-as-tide-turns-across-speculators-to-hedgers/article71763741.ece
- Source: Stronger rupee aids govt bonds amid fears of larger RBI rate hike — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/markets/stronger-rupee-aids-govt-bonds-amid-fears-of-larger-rbi-rate-hike/article71763839.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [AMBER 6.37] brent ↓
- brent [COMMODITIES]: last 89.82, z20 -1.37, zc -2.00, resid-z 1.07 [moved], 1d -6.10%, 1-session move -6.10% ≥ 1.5%; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho -0.472 via brent, z 2.52, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.597 vs brent, historically leads by 5d
- Watch next: btc_usd (inverse) — not yet - watch; rho -0.533 vs brent
- Watch next: eth_usd (inverse) — not yet - watch; rho -0.52 vs brent
- **India receivers**: dyn_inoxindia_ns (rho -0.472, z 2.52)
- Source: Oil Prices Climb as Iran Intensifies Attacks on Tankers — OilPrice, 2026-12-01. https://oilprice.com/Latest-Energy-News/World-News/Oil-Prices-Climb-as-Iran-Intensifies-Attacks-on-Tankers.html
- Source: Crude oil prices today: Brent futures gain on reports of attacks in Strait of Hormuz — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/markets/commodities/crude-oil-prices-today-brent-futures-gain-on-reports-of-attacks-in-strait-of-hormuz/article71763776.ece
- Source: Oil edges higher as Mideast disruptions counter supply glut concern — ET Markets, 2026-12-01. https://economictimes.indiatimes.com/markets/commodities/news/oil-edges-higher-as-mideast-disruptions-counter-supply-glut-concern/articleshow/136311322.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 5.66] corn ↑
- corn [COMMODITIES]: last 460.00, z20 3.66, zc 3.19, resid-z 0.90 [moved], 1d 4.43%, |z20|=3.66
- **Mechanism**: corn ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (co-move) — not yet - watch; rho 0.721 vs corn
- Source: Corn Farmers Want More Ethanol in Your Gas. Refiners Say You'll Pay for It — OilPrice, 2026-11-30. https://oilprice.com/Alternative-Energy/Biofuels/Corn-Farmers-Want-More-Ethanol-in-Your-Gas-Refiners-Say-Youll-Pay-for-It.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-21 (d=0.01), 2025-12-31 (d=0.02)

### [AMBER 5.56] wti ↓
- wti [COMMODITIES]: last 83.97, z20 -0.56, zc 0.87, resid-z 0.51 [quiet], 1d 1.91%, 1-session move +1.91% ≥ 1.5%
- **Mechanism**: wti ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_adanient_bo (rho -0.488 via wti, z -1.28, reacted); nifty_metal (rho -0.459 via wti, z -0.87, quiet); nifty_fmcg (rho -0.432 via wti, z 1.27, reacted); dyn_muthootfin_ns (rho -0.405 via wti, z -1.01, reacted)
- **India receivers**: dyn_adanient_bo (rho -0.488, z -1.28); nifty_metal (rho -0.459, z -0.87); nifty_fmcg (rho -0.432, z 1.27); dyn_muthootfin_ns (rho -0.405, z -1.01)
- Source: Oil Prices Climb as Iran Intensifies Attacks on Tankers — OilPrice, 2026-12-01. https://oilprice.com/Latest-Energy-News/World-News/Oil-Prices-Climb-as-Iran-Intensifies-Attacks-on-Tankers.html
- Source: Crude oil prices today: Brent futures gain on reports of attacks in Strait of Hormuz — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/markets/commodities/crude-oil-prices-today-brent-futures-gain-on-reports-of-attacks-in-strait-of-hormuz/article71763776.ece
- Source: Oil edges higher as Mideast disruptions counter supply glut concern — ET Markets, 2026-12-01. https://economictimes.indiatimes.com/markets/commodities/news/oil-edges-higher-as-mideast-disruptions-counter-supply-glut-concern/articleshow/136311322.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-22 (d=0.01), 2025-04-29 (d=0.01)

### [RED 4.53] dyn_chkp ↑
- dyn_chkp [EQUITIES]: last 169.12, z20 2.53, zc 1.01, resid-z 0.66 [quiet], 1d 0.32%, |z20|=2.53
- **Mechanism**: dyn_chkp ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: How QIP is impacting PC Jewellers share?  ₹1k cr issue opens; check floor price, discount, important dates, key details — Mint Markets, 2026-12-01. https://www.livemint.com/market/stock-market-news/how-qip-is-impacting-pc-jewellers-share-rs-1k-cr-issue-opens-check-floor-price-discount-important-dates-key-details-11796097624929.html
- Source: Divis Lab, ICICI Bk, Oberoi Realty shares: Top 3 stocks to buy on 1 Dec; check expected returns, stop loss, target price — Mint Markets, 2026-12-01. https://www.livemint.com/market/stock-market-news/divis-lab-icici-bk-oberoi-realty-shares-top-3-stocks-to-buy-on-1-dec-check-expected-returns-stop-loss-target-price-11796086488835.html
- Source: Cupid share price soars nearly 300% in 2026: What's driving the rally, and can it continue? Check triggers, key levels — Mint Markets, 2026-11-30. https://www.livemint.com/market/stock-market-news/cupid-share-price-soars-nearly-300-in-2026-whats-driving-the-rally-and-can-it-continue-check-triggers-key-levels-11796024666261.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-07 (d=0.01), 2025-05-20 (d=0.04)

### [AMBER 4.15] cross-asset · 2 series ↓
- dyn_coin [EQUITIES]: last 103.95, z20 -1.32, zc 0.28, resid-z 0.25 [quiet], 1d -2.89%, 1y-pct=1
- btc_usd [CRYPTO]: last 60268.67, z20 -0.77, zc 1.15, resid-z 0.25 [quiet], 1d 2.34%, 1y-pct=4
- **Mechanism**: cross-asset · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-04-03 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.656 vs dyn_coin, historically leads by 5d
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.574 vs dyn_coin, historically leads by 1d
- Watch next: vix (inverse) — not yet - watch; rho -0.566 vs dyn_coin, historically leads by 2d
- Watch next: eth_usd (co-move) — not yet - watch; rho 0.757 vs dyn_coin
- Watch next: sp500 (co-move) — not yet - watch; rho 0.655 vs dyn_coin
- Source: Bitcoin is struggling but Coinbase has found other ways to grow — Mint Markets, 2026-12-01. https://www.livemint.com/market/bitcoin-is-struggling-but-coinbase-has-found-other-ways-to-grow-11796086819824.html
- Source: Global Market Today: Asian stocks rise on AI trade, bonds hold losses — ET Markets, 2026-12-01. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-update-asian-stocks-rise-on-ai-trade-bonds-hold-losses/articleshow/136310759.cms
- Source: Global Central Banks Hike Interest Rates Amid High Energy Prices — OilPrice, 2026-12-01. https://oilprice.com/Energy/Oil-Prices/Global-Central-Banks-Hike-Interest-Rates-Amid-High-Energy-Prices.html
- Historical analogues: 2025-04-03 (d=0.13), 2025-12-29 (d=0.19), 2026-03-31 (d=0.23)

### [RED 4.12] cross-asset · 3 series ↓
- comex_gold [COMMODITIES]: last 3663.10, z20 -0.80, zc -0.03, resid-z -0.31 [quiet], 1d -0.07%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 43.67, z20 -0.73, zc 0.45, resid-z 1.22 [quiet], 1d 1.76%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 83.87, z20 0.56, zc n/a, resid-z n/a [quiet], 1d -1.81%, 1y-pct=97
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.594 via comex_gold, z -1.01, reacted)
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.573 vs comex_gold, historically leads by 4d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.5 vs gold_silver_ratio, historically leads by 5d
- Watch next: btc_usd (co-move) — not yet - watch; rho 0.558 vs comex_silver
- Watch next: dax (co-move) — not yet - watch; rho 0.543 vs comex_gold
- Watch next: eth_usd (co-move) — not yet - watch; rho 0.53 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.594, z -1.01)
- Source: Gold, silver prices today: Crash or recovery? Fed rate hike fears trigger decline; what's next? Kitco shares targets — Mint Markets, 2026-12-01. https://www.livemint.com/market/commodities/gold-silver-prices-today-crash-or-recovery-fed-rate-hike-fears-trigger-decline-whats-next-kitco-shares-targets-11796103441979.html
- Source: Gold prices slip as strong dollar, Fed hike bets weigh — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/markets/gold/gold-prices-slip-as-strong-dollar-fed-hike-bets-weigh/article71763680.ece
- Source: MCX Gold prices crash 20% in 3 months: What should investors do amid rate fluctuations? Average, hold or book losses? — Mint Markets, 2026-12-01. https://www.livemint.com/market/commodities/mcx-gold-prices-crash-20-in-3-months-what-should-investors-do-amid-rate-fluctuations-average-hold-or-book-losses-11796094177685.html
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [AMBER 3.92] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.88, z20 1.92, zc -2.06, resid-z -0.41 [moved], 1d 0.08%, 1y-pct=100
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_coalindia_ns (rho 0.504 via dyn_tech, z 0.03, quiet); eur_inr (rho -0.359 via dyn_tech, z -1.53, reacted)
- Watch next: dyn_coalindia_ns (co-move) — not yet - watch; rho 0.504 vs dyn_tech, historically leads by 3d
- **India receivers**: dyn_coalindia_ns (rho 0.504, z 0.03); eur_inr (rho -0.359, z -1.53)
- Source: Travelstack Tech to float ₹663-cr IPO on Dec 4 — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/markets/stock-markets/travelstack-tech-to-float-663-cr-ipo-on-dec-4/article71763838.ece
- Source: Top stocks to watch today: HDFC Bank, Tata Group Cos, Tech Mahindra, Power Grid, NCC, Dr Reddy’s in focus on 1 December — Mint Markets, 2026-12-01. https://www.livemint.com/market/stock-market-news/top-stocks-to-watch-today-hdfc-bank-tata-group-cos-tech-mahindra-power-grid-ncc-dr-reddy-s-in-focus-on-1-december-11796090198753.html
- Source: Big Oil Turns Electricity Supplier to Big Tech — OilPrice, 2026-11-30. https://oilprice.com/Energy/Energy-General/Big-Oil-Turns-Electricity-Supplier-to-Big-Tech.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

## Watchlist (below surfacing floor)
equities · 2 series ↓ (3.61), dyn_lth ↑ (3.54), tips_10y_real ↑ (3.4), dyn_tgt ↑ (3.33), dyn_atherenerg_ns ↑ (3.23), dyn_eternal_ns ↑ (3.19), dyn_idbi_ns ↓ (2.71), bovespa ↑ (2.59), dyn_2545_tw ↓ (2.58), dyn_4417_t ↑ (2.53), dyn_inoxindia_ns ↑ (2.52), sofr ↑ (2.39)

## India macro
- nifty_50: 25944.5508 (1d -0.79%, z20 1.11, flag none)
- nifty_midcap_100: 62666.6016 (1d -0.49%, z20 1.21, flag none)
- usd_inr: 92.0325 (1d -1.03%, z20 -2.16, flag red)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4154 (1d 0.30%, z20 -0.67, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI MPC decision T-3d · RBI Weekly Statistical Supplement T-3d · Kharif sowing data T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 61.0 — "Nestle India Share Price Highlights: Nestle India Stock Price History"
- INOXINDIA.NS (INOX INDIA LIMITED) score 57.8 — "Nestle India Share Price Highlights: Nestle India Stock Price History"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 57.7 — "Nestle India Share Price Highlights: Nestle India Stock Price History"
- INDIANB.NS (INDIAN BANK) score 52.5 — "Kotak Bank Share Price Highlights: Kotak Bank Stock Price History"
- BAC (Bank of America Corporation) score 39.4 — "Kotak Bank Share Price Highlights: Kotak Bank Stock Price History"
- HDB (HDFC Bank Limited) score 35.4 — "Kotak Bank Share Price Highlights: Kotak Bank Stock Price History"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 34.0 — "Kotak Bank Share Price Highlights: Kotak Bank Stock Price History"
- IDBI.NS (IDBI BANK LIMITED) score 34.0 — "Kotak Bank Share Price Highlights: Kotak Bank Stock Price History"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 34.0 — "Kotak Bank Share Price Highlights: Kotak Bank Stock Price History"
- NVDA (NVIDIA Corporation) score 29.0 — "NVDA - NVIDIA EXPANDS NATIONAL SECURITY AND EXPORT-CONTROL MEASURES Nvidia announced tight"
- TECHM.NS (TECH MAHINDRA LIMITED) score 28.7 — "This biotech’s stock rocketed 92% after lung-cancer drug outperforms Merck’s Keytruda"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 27.9 — "This biotech’s stock rocketed 92% after lung-cancer drug outperforms Merck’s Keytruda"
- TECH (Bio-Techne Corp) score 27.9 — "This biotech’s stock rocketed 92% after lung-cancer drug outperforms Merck’s Keytruda"
- 301077.SZ (CHINASTARS) score 21.6 — "Niger Strips China’s CNPC of Undeveloped Oil Fields"
- TGT (Target Corporation) score 20.5 — "Iraqi Panel Targets Kurdish Government, Oil Firms and Barzani's Son"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 19.6 — "Tata Steel board seen reviewing valuation, funding concerns in APL Apollo deal"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 19.6 — "Tata Steel board seen reviewing valuation, funding concerns in APL Apollo deal"
- BLLN (BillionToOne, Inc.) score 19.1 — "India leads global IPO market with 46 listings, raises USD 4.9 billion in October: SEBI"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 18.4 — "IEA Warns Harsh Winter Could Send European Energy Bills Soaring"
- TATASTEEL.BO (TATA STEEL LTD.) score 17.2 — "Tata Steel board seen reviewing valuation, funding concerns in APL Apollo deal"
- COIN (Coinbase Global, Inc.) score 16.7 — "India leads global IPO market with 46 listings, raises USD 4.9 billion in October: SEBI"
- OHI (Omega Healthcare Investors, In) score 16.2 — "MCX Gold prices crash 20% in 3 months: What should investors do amid rate fluctuations? Av"
- CHKP (Check Point Software Technolog) score 15.4 — "Divis Lab, ICICI Bk, Oberoi Realty shares: Top 3 stocks to buy on 1 Dec; check expected re"
- LTH (Life Time Group Holdings, Inc.) score 14.3 — "US AIR TRAVELERS ON SUNDAY TOPPED 3 MILLION ON SINGLE DAY FOR FIRST TIME SINCE NOVEMBER 20"
- BOND (PIMCO Active Bond Exchange-Tra) score 13.5 — "American Dream Bondholders to Get 37% of Interest Due to Them"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 12.5 — "NVIDIA SHARES UP 0.1%; REPORT SAYS CO'S CHIPS TURN UP AT CHINA SITE TIED TO ALICE HUANG"
- BZ=F (Brent Crude Oil Last Day Finan) score 8.6 — "HEDGE FUNDS RETURN TO BUYING U.S. STOCKS FOR FIRST TIME IN A MONTH Hedge funds turned net "
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 8.3 — "Binance widens stock trading in push into traditional finance"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 7.7 — "Jio Platforms shares jump 27% so far from IPO price band after a month of listing; buy, se"
- META (Meta) score 6.7 — "Gold and silver ETFs decline amid precious metals selloff: Key things and levels investors"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.2 — "How Baghdad Just Killed Kurdistan’s Oil Dream -- And Why Trump Allowed It"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 6.1 — "Binance widens stock trading in push into traditional finance"
- JIOFIN.BO (Jio Financial Services Limited) score 5.3 — "Best 3 stocks to buy under  ₹200: NCC, Geojit Financial, Patel Engineering shares by Mehul"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 5.2 — "Reliance, Adani Power among 10 stocks with sharpest fall in promoter holdings in Q2. Own a"
- MS (Morgan Stanley) score 4.2 — "Morgan Stanley Sees Asean Stock Opportunity Despite US Chip Curb"
- CRWV (CoreWeave, Inc.) score 3.6 — "AI stocks crash: CoreWeave, SoftBank and SK Hynix plunge up to 69% from peaks"
- GS (Goldman Sachs Group, Inc. (The) score 3.1 — "HEDGE FUNDS RETURN TO BUYING U.S. STOCKS FOR FIRST TIME IN A MONTH Hedge funds turned net "
- ETERNAL.NS (ETERNAL LIMITED) score 2.2 — "Market Trading Guide: Eternal, Airtel among 5 stock recommendations to buy for Tuesday"
- COCHINSHIP.NS (COCHIN SHIPYARD LIMITED) score 0.6 — "BEML, BEL, HAL, Cochin Shipyard, Bharat Dynamics shares: Defence stocks rise up to 14%; he"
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