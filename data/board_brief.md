# Transmission Layer — board brief · 2026-12-03 21:03Z

data as of **2026-12-03** · 97 series · 9 red / 34 amber · 8 events surfaced (31 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.547, 3d in regime; vol-pct 0.623, breadth-off 0.471, Markov P(high-vol) 0.017)
- [WEAK] **safe_haven_gold** — corr20 -0.18, corr60 -0.27, last shift 2026-09-10. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.95, corr60 0.9, last shift 2026-02-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.5, corr60 0.22, last shift 2026-09-25. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.04, corr60 -0.0, last shift 2026-08-27. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-29. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.13, corr60 0.07, last shift 2026-10-14. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.15, corr60 -0.03, last shift 2026-08-14. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.39, corr60 0.38, last shift 2026-10-13. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **4 of 88** scanned series survive multiplicity control (effective p ≤ 0.003614287561612972)
- **SETUP** ust_2y → usd_jpy: leads 1d (ccf 0.487, β 0.2082, p 0.0); driver zc 1.55 → expected 0.439%. Type hit-rate 0.825 (n=1562).
- **SETUP** ust_10y → usd_jpy: leads 1d (ccf 0.462, β 0.2391, p 0.0); driver zc 2.36 → expected 0.63%. Type hit-rate 0.825 (n=1562).
- **SETUP** btc_usd → aud_usd: leads 1d (ccf 0.331, β 0.076, p 0.0); driver zc -5.63 → expected -0.845%. Type hit-rate 0.825 (n=1562).
- **SETUP** btc_usd → usd_mxn: leads 1d (ccf -0.321, β -0.0768, p 0.0); driver zc -5.63 → expected 0.854%. Type hit-rate 0.825 (n=1562).
- **SETUP** dyn_coin → aud_usd: leads 1d (ccf 0.32, β 0.0412, p 0.0); driver zc -2.13 → expected -0.407%. Type hit-rate 0.825 (n=1562).
- **SETUP** btc_usd → asx_200: leads 1d (ccf 0.314, β 0.0975, p 0.0); driver zc -5.63 → expected -1.084%. Type hit-rate 0.825 (n=1562).
- Track record · residual_reversion: hit-rate **0.508** (n=1161) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.825** (n=1562) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 6.57] brent ↓
- brent [COMMODITIES]: last 90.06, z20 -1.57, zc -2.11, resid-z -2.29 [unexplained], 1d -5.53%, 1-session move -5.53% ≥ 1.5%; |z20|=1.57
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho -0.435 via brent, z 1.53, reacted); dyn_adanient_bo (rho -0.401 via brent, z -1.93, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.632 vs brent, historically leads by 5d
- **India receivers**: dyn_inoxindia_ns (rho -0.435, z 1.53); dyn_adanient_bo (rho -0.401, z -1.93)
- Source: Oil Falls More Than 2% as U.S. Stockpiles Grow — OilPrice, 2026-12-03. https://oilprice.com/Latest-Energy-News/World-News/Oil-Falls-More-Than-2-as-US-Stockpiles-Grow.html
- Source: Oil Prices Edge Lower Despite Mounting Middle East Supply Risks — OilPrice, 2026-12-03. https://oilprice.com/Latest-Energy-News/World-News/Oil-Prices-Edge-Lower-Despite-Mounting-Middle-East-Supply-Risks.html
- Source: Crude oil price today: Brent futures trade flat amid continued attacks in West Asia — BusinessLine Mkts, 2026-12-03. https://www.thehindubusinessline.com/markets/commodities/crude-oil-futures-trade-flat-amid-continued-attacks-in-west-asia/article71771827.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 5.59] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 52320.92, z20 -2.27, zc -5.63, resid-z -6.37 [unexplained], 1d -11.12%, |z20|=2.27; 1y-pct=0
- dyn_coin [EQUITIES]: last 97.43, z20 -1.50, zc -2.13, resid-z 0.89 [priced], 1d -9.87%, 1y-pct=0
- eth_usd [CRYPTO]: last 1613.85, z20 -1.12, zc -0.52, resid-z -1.10 [quiet], 1d -1.89%, 1y-pct=2
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-04-02 (z-distance 0.55).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_kaynes_ns (rho -0.421 via btc_usd, z -0.27, quiet)
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.622 vs dyn_coin, historically leads by 1d
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.615 vs dyn_coin, historically leads by 5d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.548 vs btc_usd, historically leads by 5d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.545 vs dyn_coin
- Watch next: dyn_meta (co-move) — not yet - watch; rho 0.531 vs dyn_coin
- **India receivers**: dyn_kaynes_ns (rho -0.421, z -0.27)
- Source: Big Tech’s encryption warning is rattling crypto markets. Here’s what needs to happen before bitcoin gets back to $60,000. — MarketWatch Top, 2026-12-03. https://www.marketwatch.com/story/why-big-techs-encryption-warning-sent-bitcoin-down-over-10-77ba7697?mod=mw_rss_topstories
- Source: Coinbase shares plunge 12% as Bitcoin hits 2-year low; how are insider selling and AI fears hurting sentiment? — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/coinbase-shares-plunge-12-as-bitcoin-hits-2-year-low-how-are-insider-selling-and-ai-fears-hurting-sentiment-11796316382705.html
- Source: Redemptions, global sell-off prompt MFs to reopen overseas funds — BusinessLine Mkts, 2026-12-03. https://www.thehindubusinessline.com/markets/redemptions-global-sell-off-prompt-mfs-to-reopen-overseas-funds/article71773677.ece
- Historical analogues: 2026-04-02 (d=0.55), 2025-10-22 (d=0.62), 2025-10-30 (d=0.72)

### [AMBER 5.46] wti ↓
- wti [COMMODITIES]: last 84.20, z20 -0.46, zc -1.26, resid-z -1.17 [quiet], 1d -3.21%, 1-session move -3.21% ≥ 1.5%
- **Mechanism**: wti ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_adanient_bo (rho -0.494 via wti, z -1.93, reacted); nifty_metal (rho -0.46 via wti, z -1.21, reacted); dyn_muthootfin_ns (rho -0.407 via wti, z -1.07, reacted); nifty_fmcg (rho -0.38 via wti, z 0.69, quiet); dyn_aplapollo_ns (rho -0.375 via wti, z -1.29, reacted)
- **India receivers**: dyn_adanient_bo (rho -0.494, z -1.93); nifty_metal (rho -0.46, z -1.21); dyn_muthootfin_ns (rho -0.407, z -1.07); nifty_fmcg (rho -0.38, z 0.69)
- Source: Oil Falls More Than 2% as U.S. Stockpiles Grow — OilPrice, 2026-12-03. https://oilprice.com/Latest-Energy-News/World-News/Oil-Falls-More-Than-2-as-US-Stockpiles-Grow.html
- Source: Oil Prices Edge Lower Despite Mounting Middle East Supply Risks — OilPrice, 2026-12-03. https://oilprice.com/Latest-Energy-News/World-News/Oil-Prices-Edge-Lower-Despite-Mounting-Middle-East-Supply-Risks.html
- Source: Crude oil price today: Brent futures trade flat amid continued attacks in West Asia — BusinessLine Mkts, 2026-12-03. https://www.thehindubusinessline.com/markets/commodities/crude-oil-futures-trade-flat-amid-continued-attacks-in-west-asia/article71771827.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-22 (d=0.01), 2025-04-29 (d=0.01)

### [AMBER 4.96] rates · 2 series ↑
- ust_2y [RATES]: last 4.84, z20 1.42, zc 1.55, resid-z 0.79 [priced], 1d 2.11%, 1y-pct=96
- tips_10y_real [RATES]: last 2.88, z20 1.13, zc 1.85, resid-z 1.23 [moved], 1d 3.60%, 1d move +10.0bps ≥ 5bps
- **Mechanism**: rates · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.57 vs ust_2y, historically leads by 2d
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.509 vs ust_2y, historically leads by 2d
- Watch next: dyn_meta (co-move) — not yet - watch; rho 0.552 vs tips_10y_real
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-07 (d=0.25), 2026-05-14 (d=0.45)

### [RED 4.95] dyn_lth ↑
- dyn_lth [EQUITIES]: last 49.63, z20 2.95, zc 0.88, resid-z -1.68 [unexplained], 1d 2.31%, |z20|=2.95; 1y-pct=100
- **Mechanism**: dyn_lth ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_kaynes_ns (rho 0.405 via dyn_lth, z -0.27, quiet)
- Watch next: dyn_ohi (co-move) — not yet - watch; rho 0.627 vs dyn_lth, historically leads by 5d
- **India receivers**: dyn_kaynes_ns (rho 0.405, z -0.27)
- Source: RBI MPC meeting: Will Governor Sanjay Malhotra deliver 50 bps rate hike? Check date, time, expectations, where to watch — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/rbi-mpc-meeting-will-governor-sanjay-malhotra-deliver-50-bps-rate-hike-check-date-time-expectations-where-to-watch-11796290544164.html
- Source: 51% rally in a week! Small-cap textile stock skyrockets 20% on huge trading volume | Is it time to book profits? — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/51-rally-in-a-week-small-cap-textile-stock-kitex-garments-skyrockets-20-today-is-it-time-to-book-profits-11796285699990.html
- Source: Time to bet on pharma? Jefferies picks 5 turnaround plays for next 6 months — ET Markets, 2026-12-03. https://economictimes.indiatimes.com/markets/stocks/news/time-to-bet-on-pharma-jefferies-picks-5-turnaround-plays-for-next-6-months/slideshow/136401325.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-17 (d=0.02), 2025-12-31 (d=0.02)

### [RED 4.77] dxy ↑
- dxy [FX]: last 105.07, z20 1.77, zc 0.66, resid-z -0.11 [quiet], 1d 0.22%, 20d range extreme; |z20|=1.77; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.419 via dxy, z -0.42, quiet)
- Watch next: usd_brl (co-move) — not yet - watch; rho 0.171 vs dxy, historically leads by 1d
- **India receivers**: dyn_techm_ns (rho -0.419, z -0.42)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [RED 4.73] dyn_4417_t ↑
- dyn_4417_t [EQUITIES]: last 8500.00, z20 2.73, zc 0.03, resid-z -0.12 [quiet], 1d 0.12%, |z20|=2.73; 1y-pct=100
- **Mechanism**: dyn_4417_t ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Gold, silver price prediction: 25 bps or 50 bps — what US Fed rate hike means for rates movement |Experts share strategy — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/gold-silver-price-prediction-25-bps-or-50-bps-what-us-fed-rate-hike-means-for-rates-movement-experts-share-strategy-11796270052319.html
- Source: RBI MPC meeting: Market expects up to 50 bps rate hike — experts unveil this investment strategy; 15 stocks to buy — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/rbi-mpc-meeting-market-expects-up-to-50-bps-rate-hike-experts-unveil-this-investment-strategy-15-stocks-to-buy-11796281662539.html
- Source: Bitcoin price today: Trapped in pattern of steady decline? What experts say on crypto outlook as token hovers below $60K — Mint Markets, 2026-12-03. https://www.livemint.com/market/cryptocurrency/bitcoin-price-today-below-60000-trapped-steady-decline-what-experts-crypto-outlook-loss-risk-ai-tech-investments-economy-11796267565618.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [AMBER 4.71] fx · 2 series ↓
- eur_usd [FX]: last 1.08, z20 -1.88, zc -1.11, resid-z -1.52 [unexplained], 1d -0.40%, |z20|=1.88; 1y-pct=0
- gbp_usd [FX]: last 1.30, z20 -1.67, zc -1.02, resid-z -1.38 [quiet], 1d -0.38%, |z20|=1.67; 1y-pct=0
- **Mechanism**: fx · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Philip R. Lane: The euro yield curve: 2026 versus 2019 — ECB press, 2026-12-02. https://www.ecb.europa.eu//press/key/date/2026/html/ecb.sp261202_1~29936d0754.en.html
- Source: ECB publishes new digital euro progress report — ECB press, 2026-12-02. https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261202~8d3afd2a05.en.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-06 (d=0.12), 2025-08-15 (d=0.3)

## Watchlist (below surfacing floor)
dyn_chkp ↑ (4.7), dyn_tech ↑ (4.5), corn ↑ (4.47), usd_jpy ↑ (4.31), natgas ↑ (4.18), dyn_tgt ↑ (3.8), dyn_bac ↓ (3.71), dyn_eternal_ns ↑ (3.3), dyn_aplapollo_ns ↓ (3.29), dyn_nvda ↓ (2.69), dyn_idbi_ns ↓ (2.67), dyn_karurvysya_ns ↓ (2.59)

## India macro
- nifty_50: 25613.6504 (1d -0.22%, z20 0.56, flag none)
- nifty_midcap_100: 62048.1992 (1d -0.04%, z20 0.66, flag none)
- usd_inr: 92.8740 (1d 0.38%, z20 -0.72, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4225 (1d 0.18%, z20 -0.26, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI MPC decision T-1d · RBI Weekly Statistical Supplement T-1d · Kharif sowing data T-1d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 63.4 — "Nestle India Share Price Live Updates: Nestle India Stock Price History"
- INOXINDIA.NS (INOX INDIA LIMITED) score 59.9 — "Nestle India Share Price Live Updates: Nestle India Stock Price History"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 59.8 — "Nestle India Share Price Live Updates: Nestle India Stock Price History"
- INDIANB.NS (INDIAN BANK) score 57.7 — "NVDA - CLOSED-DOOR LUTNICK BRIEFING SPARKS BIPARTISAN BACKLASH Commerce Secretary Howard L"
- BAC (Bank of America Corporation) score 47.7 — "NVDA - CLOSED-DOOR LUTNICK BRIEFING SPARKS BIPARTISAN BACKLASH Commerce Secretary Howard L"
- HDB (HDFC Bank Limited) score 42.4 — "NVDA - CLOSED-DOOR LUTNICK BRIEFING SPARKS BIPARTISAN BACKLASH Commerce Secretary Howard L"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 40.6 — "NVDA - CLOSED-DOOR LUTNICK BRIEFING SPARKS BIPARTISAN BACKLASH Commerce Secretary Howard L"
- IDBI.NS (IDBI BANK LIMITED) score 40.6 — "NVDA - CLOSED-DOOR LUTNICK BRIEFING SPARKS BIPARTISAN BACKLASH Commerce Secretary Howard L"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 40.6 — "NVDA - CLOSED-DOOR LUTNICK BRIEFING SPARKS BIPARTISAN BACKLASH Commerce Secretary Howard L"
- NVDA (NVIDIA Corporation) score 34.3 — "NVDA - DAN IVES MAINTAINS $250 PRICE TARGET DESPITE CONGRESSIONAL SCRUTINY Yorkville's Dan"
- 301077.SZ (CHINASTARS) score 27.7 — "CHINA'S OIL IMPORTS REBOUND TO PREWAR LEVELS AS GLOBAL SUPPLY RECOVERS China's seaborne cr"
- TECHM.NS (TECH MAHINDRA LIMITED) score 27.7 — "Tech Mahindra Share Price Live Updates: Tech Mahindra Stock Price History"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 26.5 — "Tech Mahindra Share Price Live Updates: Tech Mahindra Stock Price History"
- TECH (Bio-Techne Corp) score 26.5 — "Tech Mahindra Share Price Live Updates: Tech Mahindra Stock Price History"
- OHI (Omega Healthcare Investors, In) score 25.3 — "Max Healthcare shares jump 4%; Investors weigh H1 growth, expansion plans"
- TGT (Target Corporation) score 24.0 — "NVDA - DAN IVES MAINTAINS $250 PRICE TARGET DESPITE CONGRESSIONAL SCRUTINY Yorkville's Dan"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 23.6 — "TRUMP, HUANG APPEARANCE PLANS HAVE NOT BEEN FINALIZED: MS NOW"
- TATASTEEL.BO (TATA STEEL LTD.) score 21.8 — "Tata Consumer Share Price Live Updates: Tata Consumer Stock Price History"
- BLLN (BillionToOne, Inc.) score 20.8 — "META NEARS MULTIBILLION-DOLLAR DEAL TO LEASE CHIPS FROM CRUX AI"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 20.7 — "Tata Consumer Share Price Live Updates: Tata Consumer Stock Price History"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 20.7 — "Tata Consumer Share Price Live Updates: Tata Consumer Stock Price History"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 18.9 — "Tesla-SpaceX merger: StoneX maintains 'Buy' rating, sets $475 target as deal talks gather "
- COIN (Coinbase Global, Inc.) score 18.6 — "CHINA'S OIL IMPORTS REBOUND TO PREWAR LEVELS AS GLOBAL SUPPLY RECOVERS China's seaborne cr"
- CHKP (Check Point Software Technolog) score 17.2 — "RBI MPC meeting: Will Governor Sanjay Malhotra deliver 50 bps rate hike? Check date, time,"
- LTH (Life Time Group Holdings, Inc.) score 15.7 — "51% rally in a week! Small-cap textile stock skyrockets 20% on huge trading volume | Is it"
- BOND (PIMCO Active Bond Exchange-Tra) score 13.6 — "India bonds steady before RBI policy verdict"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.2 — "RBI MPC meeting: Market expects up to 50 bps rate hike — experts unveil this investment st"
- META (Meta) score 8.7 — "META NEARS MULTIBILLION-DOLLAR DEAL TO LEASE CHIPS FROM CRUX AI"
- BZ=F (Brent Crude Oil Last Day Finan) score 8.7 — "EISENKOT SAYS HE MET WITH NETANYAHU LAST NIGHT, SAYS NETANYAHU DOES NOT WANT UNITY EISENKO"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.9 — "Adani Ent Share Price Highlights: Adani Ent. Stock Price History"
- JIOFIN.BO (Jio Financial Services Limited) score 6.4 — "Jio Financial Services Share Price Live Updates: Jio Financial Services Stock Price Histor"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.2 — "Bajaj Auto Share Price Highlights: Bajaj Auto Stock Price History"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 5.6 — "Tata Steel says leverage to stay below 2.5x after revised APL Apollo deal; shares slip"
- JUSTDIAL.BO (JUST DIAL LTD.) score 5.4 — "Should I move up my wedding just to get on my fiancé’s health insurance, or will that make"
- GS (Goldman Sachs Group, Inc. (The) score 4.9 — "Mapping the Market: Goldman shares ready to rebound"
- GLO.PA (GL Events) score 4.2 — "XOM - EXXON INSPECTS MAJOR VENEZUELAN OIL PROJECT IN POTENTIAL RETURN ExxonMobil inspected"
- MS (Morgan Stanley) score 4.1 — "Morgan Stanley raises NSE target price by 20% to Rs 2,785; raises FY27-FY29 EPS estimates"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 3.4 — "Binance widens stock trading in push into traditional finance"
- ETERNAL.NS (ETERNAL LIMITED) score 2.1 — "Eternal shares close to record high after receipt of ‘buy’ rating from Jefferies India des"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 1.0 — "Kaynes Technology among 5 stocks hitting 52-week low; shares slipped up to 16% in a month"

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