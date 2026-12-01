# Transmission Layer — board brief · 2026-12-01 10:02Z

data as of **2026-12-01** · 97 series · 8 red / 29 amber · 8 events surfaced (26 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.703, 12d in regime; vol-pct 0.823, breadth-off 0.583, Markov P(high-vol) 0.21)
- [WEAK] **safe_haven_gold** — corr20 -0.18, corr60 -0.28, contra nifty_50 corr20=0.01, last shift 2026-09-09. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.92, corr60 0.88, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.33, corr60 0.22, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.34, corr60 0.12, last shift 2026-09-03. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.05, corr60 0.07, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.17, corr60 -0.01, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.35, corr60 0.37, last shift 2026-10-09. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- **SETUP** dyn_hdb → nifty_50: leads 1d (ccf 0.289, β 0.1549, p 1e-05); driver zc 1.57 → expected 0.444%. Type hit-rate 0.813 (n=1911).
- Track record · residual_reversion: hit-rate **0.509** (n=1152) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.813** (n=1911) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.5** (n=16) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 6.59] brent ↓
- brent [COMMODITIES]: last 89.12, z20 -1.59, zc -2.24, resid-z 1.07 [moved], 1d -6.84%, 1-session move -6.84% ≥ 1.5%; |z20|=1.59; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho -0.46 via brent, z 2.39, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.606 vs brent, historically leads by 5d
- Watch next: btc_usd (inverse) — not yet - watch; rho -0.53 vs brent
- Watch next: eth_usd (inverse) — not yet - watch; rho -0.503 vs brent
- **India receivers**: dyn_inoxindia_ns (rho -0.46, z 2.39)
- Source: Rystad Warns of Massive 5 Million Bpd Oil Glut in 2027 — OilPrice, 2026-12-01. https://oilprice.com/Latest-Energy-News/World-News/Rystad-Warns-of-Massive-5-Million-Bpd-Oil-Glut-in-2027.html
- Source: Asia’s Crude Oil Imports Hit Record High as Middle Eastern Shipments Rebound — OilPrice, 2026-12-01. https://oilprice.com/Latest-Energy-News/World-News/Asias-Crude-Oil-Imports-Hit-Record-High-as-Middle-Eastern-Shipments-Rebound.html
- Source: Iraq Rules Out OPEC Exit Despite Dispute Over Oil Production Quotas — OilPrice, 2026-12-01. https://oilprice.com/Latest-Energy-News/World-News/Iraq-Rules-Out-OPEC-Exit-Despite-Dispute-Over-Oil-Production-Quotas.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 5.0] corn ↑
- corn [COMMODITIES]: last 456.75, z20 3.00, zc 2.66, resid-z 0.90 [moved], 1d 3.69%, |z20|=3.00
- **Mechanism**: corn ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (co-move) — not yet - watch; rho 0.698 vs corn
- Source: Corn Farmers Want More Ethanol in Your Gas. Refiners Say You'll Pay for It — OilPrice, 2026-11-30. https://oilprice.com/Alternative-Energy/Biofuels/Corn-Farmers-Want-More-Ethanol-in-Your-Gas-Refiners-Say-Youll-Pay-for-It.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-21 (d=0.01), 2025-12-31 (d=0.02)

### [RED 4.53] dyn_chkp ↑
- dyn_chkp [EQUITIES]: last 169.12, z20 2.53, zc 1.01, resid-z 0.66 [quiet], 1d 0.32%, |z20|=2.53
- **Mechanism**: dyn_chkp ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Up 109% in 6 months, this multibagger small-cap stock announces stock split. Do you own? Check record date, ratio — Mint Markets, 2026-12-01. https://www.livemint.com/market/stock-market-news/up-109-in-6-months-this-multibagger-small-cap-stock-announces-stock-split-do-you-own-check-record-date-ratio-11796109998030.html
- Source: Why are gold, silver prices falling? Check rates in major cities & key factors to watch — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/markets/gold-silver-prices-today-december-1-rupee-strength-weighs-on-bullion-what-should-investors-watch/article71764226.ece
- Source: How QIP is impacting PC Jewellers share?  ₹1k cr issue opens; check floor price, discount, important dates, key details — Mint Markets, 2026-12-01. https://www.livemint.com/market/stock-market-news/how-qip-is-impacting-pc-jewellers-share-rs-1k-cr-issue-opens-check-floor-price-discount-important-dates-key-details-11796097624929.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-07 (d=0.01), 2025-05-20 (d=0.04)

### [RED 4.05] cross-asset · 3 series ↓
- comex_gold [COMMODITIES]: last 3677.00, z20 -0.73, zc 0.14, resid-z -0.31 [quiet], 1d 0.31%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 44.30, z20 -0.59, zc 0.81, resid-z 2.30 [unexplained], 1d 3.22%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 83.00, z20 0.31, zc n/a, resid-z n/a [quiet], 1d -2.82%, 1y-pct=96
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.591 via comex_gold, z -1.01, reacted)
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.579 vs comex_gold, historically leads by 4d
- Watch next: btc_usd (co-move) — not yet - watch; rho 0.563 vs comex_silver
- Watch next: dax (co-move) — not yet - watch; rho 0.54 vs comex_gold
- Watch next: eth_usd (co-move) — not yet - watch; rho 0.529 vs comex_silver
- Watch next: stoxx_50 (co-move) — not yet - watch; rho 0.523 vs comex_gold
- **India receivers**: dyn_muthootfin_ns (rho 0.591, z -1.01)
- Source: Gold price forecast: Jefferies, Goldman Sachs, UBS: What global experts predicting for yellow metal? Targets, rationale — Mint Markets, 2026-12-01. https://www.livemint.com/market/commodities/gold-price-forecast-jefferies-goldman-sachs-ubs-what-global-experts-predicting-for-yellow-metal-targets-rationale-11796112437010.html
- Source: Today’s Gold Rate: Gold prices down in Coimbatore, Nagpur, Visakhapatnam, Surat, Jaipur — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-coimbatore-nagpur-visakhapatnam-surat-jaipur-lucknow-chandigarh-gold-rates-other-cities-december-1-2026/article71764414.ece
- Source: Today’s Gold Rate: Gold prices down in Delhi, Mumbai, Kolkata, Chennai, Bengaluru — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-delhi-mumbai-kolkata-chennai-bengaluru-hyderabad-pune-gold-rates-metro-cities-december-1-2026/article71764413.ece
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [AMBER 3.92] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.88, z20 1.92, zc -2.06, resid-z -0.41 [moved], 1d 0.08%, 1y-pct=100
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_coalindia_ns (rho 0.502 via dyn_tech, z 0.14, quiet)
- Watch next: dyn_coalindia_ns (co-move) — not yet - watch; rho 0.502 vs dyn_tech, historically leads by 3d
- **India receivers**: dyn_coalindia_ns (rho 0.502, z 0.14)
- Source: VA Tech Wabag: Looking beyond the Saudi order cancellation — Mint Markets, 2026-12-01. https://www.livemint.com/market/mark-to-market/va-tech-wabag-share-price-falls-saudi-desalination-order-cancelled-11796107944569.html
- Source: Travelstack Tech to float ₹663-cr IPO on Dec 4 — BusinessLine Mkts, 2026-12-01. https://www.thehindubusinessline.com/markets/stock-markets/travelstack-tech-to-float-663-cr-ipo-on-dec-4/article71763838.ece
- Source: Top stocks to watch today: HDFC Bank, Tata Group Cos, Tech Mahindra, Power Grid, NCC, Dr Reddy’s in focus on 1 December — Mint Markets, 2026-12-01. https://www.livemint.com/market/stock-market-news/top-stocks-to-watch-today-hdfc-bank-tata-group-cos-tech-mahindra-power-grid-ncc-dr-reddy-s-in-focus-on-1-december-11796090198753.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 3.61] equities · 2 series ↓
- dyn_nvda [EQUITIES]: last 152.37, z20 -0.78, zc -0.62, resid-z -1.36 [quiet], 1d 1.25%, 1y-pct=2
- dyn_crwv [EQUITIES]: last 48.03, z20 -0.14, zc -0.01, resid-z 0.23 [quiet], 1d 8.78%, 1y-pct=3
- **Mechanism**: equities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.85 vs dyn_nvda
- Watch next: eth_usd (co-move) — not yet - watch; rho 0.612 vs dyn_nvda, historically leads by 5d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.79 vs dyn_nvda
- Watch next: vix (inverse) — not yet - watch; rho -0.65 vs dyn_nvda
- Watch next: btc_usd (co-move) — not yet - watch; rho 0.65 vs dyn_nvda
- Source: NVDA - NVIDIA BOARD NOT PLANNING SWEEPING CHANGES AT THIS TIME -PERSON FAMILIAR WITH BOARD'S THINKING — DeItaone, 2026-11-30. https://t.me/walter_bloomberg/39300
- Source: NVDA — NVIDIA ANNOUNCES MASSIVE 200,000+ GPU AI BUILDOUT IN ISRAEL Nvidia has announced a major AI infrastructure expansion in Israel, partnering with Crusoe, Highrise AI, Nebius ($NBIS) and SDS AI. More than 200,000 Nvidia GPUs are set to come online through 2030, expanding computing capacity for I — DeItaone, 2026-11-30. https://t.me/walter_bloomberg/39298
- Source: NVDA - NVIDIA WEIGHS MAJOR BOARD SHAKEUP Nvidia is considering expanding or replacing board members, according to Semafor, citing sources. The potential overhaul follows criticism of the board's handling of Jensen Huang's ouster, return, and reported extramarital affair. No final decision has been a — DeItaone, 2026-11-30. https://t.me/walter_bloomberg/39290
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-25 (d=0.23), 2025-10-20 (d=0.37)

### [RED 3.56] dyn_justdial_bo ↑
- dyn_justdial_bo [EQUITIES]: last 720.00, z20 3.56, zc 1.58, resid-z 2.61 [unexplained], 1d 6.30%, |z20|=3.56
- **Mechanism**: dyn_justdial_bo ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.473 via dyn_justdial_bo, z -0.43, quiet); nifty_metal (rho 0.445 via dyn_justdial_bo, z -0.99, quiet); dyn_karurvysya_ns (rho 0.407 via dyn_justdial_bo, z -1.02, reacted); nifty_midcap_100 (rho 0.398 via dyn_justdial_bo, z 1.25, reacted)
- **India receivers**: midcap_largecap_ratio (rho 0.473, z -0.43); nifty_metal (rho 0.445, z -0.99); dyn_karurvysya_ns (rho 0.407, z -1.02); nifty_midcap_100 (rho 0.398, z 1.25)
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-18 (d=0.19), 2025-06-30 (d=0.52)

### [AMBER 3.54] dyn_lth ↑
- dyn_lth [EQUITIES]: last 48.57, z20 1.54, zc -0.11, resid-z -0.37 [quiet], 1d 0.37%, 1y-pct=100
- **Mechanism**: dyn_lth ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: dyn_ohi (co-move) — not yet - watch; rho 0.582 vs dyn_lth, historically leads by 5d
- Source: Korea Swap Curve Inverts First Time in Two Years on Rate Bets — Mint Markets, 2026-12-01. https://www.livemint.com/market/korea-swap-curve-inverts-first-time-in-two-years-on-rate-bets-11796090026196.html
- Source: NVDA - NVIDIA BOARD NOT PLANNING SWEEPING CHANGES AT THIS TIME -PERSON FAMILIAR WITH BOARD'S THINKING — DeItaone, 2026-11-30. https://t.me/walter_bloomberg/39300
- Source: HEDGE FUNDS RETURN TO BUYING U.S. STOCKS FOR FIRST TIME IN A MONTH Hedge funds turned net buyers of U.S. equities last week, ending four consecutive weeks of selling, according to Goldman Sachs' prime brokerage desk. Buying activity was 0.7 standard deviations above its one-year average, driven prim — DeItaone, 2026-11-30. https://t.me/walter_bloomberg/39274
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-17 (d=0.02), 2025-12-31 (d=0.02)

## Watchlist (below surfacing floor)
usd_inr ↓ (3.53), tips_10y_real ↑ (3.4), dyn_eternal_ns ↑ (3.33), dyn_tgt ↑ (3.33), dyn_coin ↓ (3.32), dyn_atherenerg_ns ↑ (3.14), dyn_idbi_ns ↓ (2.67), bovespa ↑ (2.59), dyn_2545_tw ↓ (2.58), dyn_4417_t ↑ (2.53), usd_cny ↓ (2.45), sofr ↑ (2.39)

## India macro
- nifty_50: 25893.2500 (1d -0.98%, z20 1.05, flag none)
- nifty_midcap_100: 62721.2500 (1d -0.41%, z20 1.25, flag none)
- usd_inr: 92.5000 (1d -0.52%, z20 -1.53, flag amber)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4223 (1d 0.58%, z20 -0.43, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI MPC decision T-3d · RBI Weekly Statistical Supplement T-3d · Kharif sowing data T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 62.1 — "Coal India Share Price Live Updates: Coal India Ltd Dividend Updates"
- INOXINDIA.NS (INOX INDIA LIMITED) score 59.0 — "Coal India Share Price Live Updates: Coal India Ltd Dividend Updates"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 58.9 — "Coal India Share Price Live Updates: Coal India Ltd Dividend Updates"
- INDIANB.NS (INDIAN BANK) score 55.9 — "ECB'S LAGARDE: GOVERNMENTS WOULD BE WELL ADVISED TO APPOINT FEMALE NATIONAL CENTRAL BANK G"
- BAC (Bank of America Corporation) score 44.2 — "ECB'S LAGARDE: GOVERNMENTS WOULD BE WELL ADVISED TO APPOINT FEMALE NATIONAL CENTRAL BANK G"
- HDB (HDFC Bank Limited) score 39.3 — "ECB'S LAGARDE: GOVERNMENTS WOULD BE WELL ADVISED TO APPOINT FEMALE NATIONAL CENTRAL BANK G"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 37.9 — "ECB'S LAGARDE: GOVERNMENTS WOULD BE WELL ADVISED TO APPOINT FEMALE NATIONAL CENTRAL BANK G"
- IDBI.NS (IDBI BANK LIMITED) score 37.9 — "ECB'S LAGARDE: GOVERNMENTS WOULD BE WELL ADVISED TO APPOINT FEMALE NATIONAL CENTRAL BANK G"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 37.9 — "ECB'S LAGARDE: GOVERNMENTS WOULD BE WELL ADVISED TO APPOINT FEMALE NATIONAL CENTRAL BANK G"
- NVDA (NVIDIA Corporation) score 32.1 — "NVDA - *NVIDIA MULLS REPLACING CURRENT BOARD MEMBERS: SEMAFOR"
- TECHM.NS (TECH MAHINDRA LIMITED) score 29.9 — "ASCHENBRENNER WARNS AI COULD DISRUPT TODAY'S BIGGEST WINNERS Leopold Aschenbrenner predict"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 29.1 — "ASCHENBRENNER WARNS AI COULD DISRUPT TODAY'S BIGGEST WINNERS Leopold Aschenbrenner predict"
- TECH (Bio-Techne Corp) score 29.1 — "ASCHENBRENNER WARNS AI COULD DISRUPT TODAY'S BIGGEST WINNERS Leopold Aschenbrenner predict"
- TGT (Target Corporation) score 24.9 — "FED HIKE ODDS HIT 95% AS WALL STREET EYES 2027 RALLY Prediction markets now price a 95% ch"
- 301077.SZ (CHINASTARS) score 23.9 — "U.S. WARNS COMPANIES OF RISING BUSINESS RISKS IN CHINA U.S. government agencies have issue"
- BLLN (BillionToOne, Inc.) score 20.5 — "FRANCE'S LARGEST COMPANIES ARE BORROWING MORE CHEAPLY THAN THE GOVERNMENT Around 38% of ou"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 20.0 — "Tata Group stocks rally up to 13% as Tata Sons moves towards stock market listing"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 20.0 — "Tata Group stocks rally up to 13% as Tata Sons moves towards stock market listing"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 19.9 — "SAUDI ENERGY MINISTER INSISTS THAT OPEC IS NOT BREAKING UP - CNBC INTERVIEW"
- OHI (Omega Healthcare Investors, In) score 18.7 — "AMUNDI URGES PATIENCE AS AI SELLOFF SHAKES GLOBAL MARKETS Amundi warns against overreactin"
- COIN (Coinbase Global, Inc.) score 18.2 — "AMUNDI URGES PATIENCE AS AI SELLOFF SHAKES GLOBAL MARKETS Amundi warns against overreactin"
- TATASTEEL.BO (TATA STEEL LTD.) score 17.7 — "Tata Group stocks rally up to 13% as Tata Sons moves towards stock market listing"
- CHKP (Check Point Software Technolog) score 16.9 — "Why are gold, silver prices falling? Check rates in major cities & key factors to watch"
- LTH (Life Time Group Holdings, Inc.) score 15.9 — "NVDA - NVIDIA BOARD NOT PLANNING SWEEPING CHANGES AT THIS TIME -PERSON FAMILIAR WITH BOARD"
- BOND (PIMCO Active Bond Exchange-Tra) score 14.1 — "FRANCE'S LARGEST COMPANIES ARE BORROWING MORE CHEAPLY THAN THE GOVERNMENT Around 38% of ou"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 13.1 — "NVDA - NVIDIA WEIGHS MAJOR BOARD SHAKEUP Nvidia is considering expanding or replacing boar"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 11.5 — "Health stock close to 52-week high jumps despite stock market crash; what's driving the ra"
- BZ=F (Brent Crude Oil Last Day Finan) score 9.3 — "ANT - ANTHROPIC SURGES 9%, RECLAIMS $100 Anthropic shares climbed to $100.44, on track for"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 8.0 — "Binance widens stock trading in push into traditional finance"
- JUSTDIAL.BO (JUST DIAL LTD.) score 8.0 — "FRANCE'S LARGEST COMPANIES ARE BORROWING MORE CHEAPLY THAN THE GOVERNMENT Around 38% of ou"
- META (Meta) score 7.5 — "Gold price forecast: Jefferies, Goldman Sachs, UBS: What global experts predicting for yel"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.0 — "Best Gautam Adani stock to buy: Adani Green Energy, Adani Power to Adani Ports — which is "
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 5.9 — "Binance widens stock trading in push into traditional finance"
- JIOFIN.BO (Jio Financial Services Limited) score 5.2 — "Best 3 stocks to buy under  ₹200: NCC, Geojit Financial, Patel Engineering shares by Mehul"
- GS (Goldman Sachs Group, Inc. (The) score 4.0 — "Gold price forecast: Jefferies, Goldman Sachs, UBS: What global experts predicting for yel"
- MS (Morgan Stanley) score 4.0 — "Morgan Stanley Sees Asean Stock Opportunity Despite US Chip Curb"
- CRWV (CoreWeave, Inc.) score 3.5 — "AI stocks crash: CoreWeave, SoftBank and SK Hynix plunge up to 69% from peaks"
- ETERNAL.NS (ETERNAL LIMITED) score 2.1 — "Market Trading Guide: Eternal, Airtel among 5 stock recommendations to buy for Tuesday"
- COCHINSHIP.NS (COCHIN SHIPYARD LIMITED) score 0.6 — "BEML, BEL, HAL, Cochin Shipyard, Bharat Dynamics shares: Defence stocks rise up to 14%; he"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.3 — "Tech Query: ICICI Bank, Gujarat Energy, Kaynes Technology Limited, Cochin Shipyard — What "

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