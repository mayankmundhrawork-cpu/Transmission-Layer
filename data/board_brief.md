# Transmission Layer — board brief · 2026-12-05 00:55Z

data as of **2026-12-05** · 97 series · 8 red / 33 amber · 8 events surfaced (29 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.68, 1d in regime; vol-pct 0.831, breadth-off 0.529, Markov P(high-vol) 0.121)
- [WEAK] **safe_haven_gold** — corr20 -0.12, corr60 -0.23, last shift 2026-09-14. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.89, last shift 2026-01-30. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.51, corr60 0.22, last shift 2026-09-22. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.09, corr60 0.04, last shift 2026-09-01. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-23. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.13, corr60 0.07, last shift 2026-10-16. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.17, corr60 0.04, last shift 2026-08-11. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.38, corr60 0.37, last shift 2026-10-15. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 0.0005401753879268334)
- **SETUP** vix → asx_200: leads 1d (ccf -0.484, β -0.0413, p 0.0); driver zc 2.23 → expected -0.713%. Type hit-rate 0.825 (n=1571).
- **SETUP** vix → india_vix: leads 1d (ccf 0.358, β 0.2221, p 0.0051); driver zc 2.23 → expected 3.838%. Type hit-rate 0.825 (n=1571).
- **SETUP** vix → nifty_midcap_100: leads 1d (ccf -0.251, β -0.0283, p 0.00035); driver zc 2.23 → expected -0.489%. Type hit-rate 0.825 (n=1571).
- Track record · residual_reversion: hit-rate **0.508** (n=1160) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.825** (n=1571) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.04] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 44384.94, z20 -3.72, zc -3.04, resid-z -0.68 [priced], 1d -12.48%, |z20|=3.72; 1y-pct=0
- eth_usd [CRYPTO]: last 1401.85, z20 -2.94, zc -2.60, resid-z -0.21 [priced], 1d -9.93%, |z20|=2.94; 1y-pct=0
- dyn_coin [EQUITIES]: last 91.31, z20 -1.89, zc -1.28, resid-z -2.23 [unexplained], 1d -6.23%, 1y-pct=0
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-04-08 (z-distance 0.8).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.591 vs eth_usd, historically leads by 5d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.553 vs eth_usd, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.632 vs eth_usd
- Watch next: dyn_gs (co-move) — not yet - watch; rho 0.576 vs eth_usd
- Watch next: vix (inverse) — not yet - watch; rho -0.549 vs eth_usd
- Source: Bitcoin’s Rout Rattles Crypto’s Pioneers and Wall Street Buyers — Mint Markets, 2026-12-04. https://www.livemint.com/market/bitcoins-rout-rattles-crypto-s-pioneers-and-wall-street-buyers-11796415795592.html
- Source: AI breakthrough rattles Bitcoin: Why are fears over post-quantum cryptography triggering a sell-off? — Mint Markets, 2026-12-04. https://www.livemint.com/market/stock-market-news/ai-breakthrough-rattles-bitcoin-why-are-fears-over-post-quantum-cryptography-triggering-a-selloff-11796398396627.html
- Source: Bitcoin falls below $52,000 as crypto market value slips under $2 trillion: Quantum fears explained — Mint Markets, 2026-12-04. https://www.livemint.com/market/cryptocurrency/bitcoin-falls-below-52-000-as-crypto-market-value-slips-under-2-trillion-quantum-fears-explained-11796401958967.html
- Historical analogues: 2025-04-08 (d=0.8), 2026-05-22 (d=1.17), 2025-10-17 (d=1.42)

### [AMBER 6.8] commodities · 2 series ↓
- brent [COMMODITIES]: last 91.44, z20 -0.97, zc -0.62, resid-z -1.43 [quiet], 1d -1.61%, 1-session move -1.61% ≥ 1.5%
- wti [COMMODITIES]: last 83.07, z20 -0.83, zc -0.59, resid-z -1.10 [quiet], 1d -1.53%, 1-session move -1.53% ≥ 1.5%
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_adanient_bo (rho -0.503 via wti, z -1.63, reacted); dyn_inoxindia_ns (rho -0.485 via brent, z 1.76, reacted); nifty_metal (rho -0.428 via wti, z -1.18, reacted); dyn_jiofin_bo (rho -0.402 via brent, z -2.24, reacted); dyn_muthootfin_ns (rho -0.392 via wti, z -1.31, reacted)
- **India receivers**: dyn_adanient_bo (rho -0.503, z -1.63); dyn_inoxindia_ns (rho -0.485, z 1.76); nifty_metal (rho -0.428, z -1.18); dyn_jiofin_bo (rho -0.402, z -2.24)
- Source: Oil falls after US employment declines, crude inventories build — Mint Markets, 2026-12-04. https://www.livemint.com/market/oil-falls-after-us-employment-declines-crude-inventories-build-11796412789256.html
- Source: U.S. Oil, Gas Rig Count Still Stuck in the Mud — OilPrice, 2026-12-04. https://oilprice.com/Energy/Crude-Oil/US-Oil-Gas-Rig-Count-Still-Stuck-in-the-Mud.html
- Source: Oil Prices Tumble as Demand Fears Overshadow Hormuz Risks — OilPrice, 2026-12-04. https://oilprice.com/Energy/Crude-Oil/Oil-Prices-Tumble-as-Demand-Fears-Overshadow-Hormuz-Risks.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [RED 4.8] dyn_chkp ↑
- dyn_chkp [EQUITIES]: last 181.86, z20 2.80, zc 1.12, resid-z 3.46 [unexplained], 1d 3.17%, |z20|=2.80
- **Mechanism**: dyn_chkp ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_karurvysya_ns (rho -0.439 via dyn_chkp, z -2.65, reacted); dyn_coalindia_ns (rho -0.389 via dyn_chkp, z -1.0, quiet); nifty_it (rho 0.089 via dyn_chkp, leads 1d, z 0.94, quiet)
- Watch next: ust_30y (inverse) — not yet - watch; rho -0.501 vs dyn_chkp
- Watch next: nifty_it (co-move) — not yet - watch; rho 0.089 vs dyn_chkp, historically leads by 1d
- **India receivers**: dyn_karurvysya_ns (rho -0.439, z -2.65); dyn_coalindia_ns (rho -0.389, z -1.0); nifty_it (rho 0.089, z 0.94)
- Source: Chris Wood's India portfolio gets a shake-up. Check top 10 stocks with highest weightage — ET Markets, 2026-12-04. https://economictimes.indiatimes.com/markets/stocks/news/chris-woods-india-portfolio-gets-a-shake-up-check-top-10-stocks-with-highest-weightage/slideshow/136457223.cms
- Source: Stocks to buy: Hindalco, Axis Bank, Nykaa - Kotak Neo suggests 3 shares for short term; check targets, stop losses — Mint Markets, 2026-12-04. https://www.livemint.com/market/stock-market-news/stocks-to-buy-hindalco-axis-bank-nykaa-kotak-neo-suggests-3-shares-for-short-term-check-targets-stop-losses-11796372096931.html
- Source: RBI MPC meeting: Will Governor Sanjay Malhotra deliver 50 bps rate hike? Check date, time, expectations, where to watch — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/rbi-mpc-meeting-will-governor-sanjay-malhotra-deliver-50-bps-rate-hike-check-date-time-expectations-where-to-watch-11796290544164.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-07 (d=0.01), 2025-05-20 (d=0.04)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (inverse) — not yet - watch; rho -0.534 vs dyn_tech, historically leads by 3d
- Source: Sensex today | Stock Market Highlights: Sensex ends 429 pts higher at 83,796; Nifty closes near 25,700 as RBI hikes repo rate; HCL Tech, Kotak Bank top gainers — BusinessLine Mkts, 2026-12-04. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-highlights-4th-december-2026/article71773937.ece
- Source: RBI repo rate hike: TCS, Wipro, HCL Tech to TechM — IT stocks rise up to 4%; which one to buy? Target prices, stop-loss — Mint Markets, 2026-12-04. https://www.livemint.com/market/stock-market-news/rbi-repo-rate-hike-tcs-wipro-hcl-tech-to-wipro-it-stocks-rise-up-to-4-which-one-to-buy-target-prices-stoploss-11796366666225.html
- Source: Tech Mahindra Share Price Live Updates: Tech Mahindra Bonus Updates — ET Markets, 2026-12-04. https://economictimes.indiatimes.com/markets/stocks/stock-liveblog/tech-mahindra-share-price-live-04-dec-2026/liveblog/136440464.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.47] fx · 2 series ↓
- eur_usd [FX]: last 1.08, z20 -1.64, zc -0.39, resid-z -0.69 [quiet], 1d -0.13%, |z20|=1.64; 1y-pct=0
- gbp_usd [FX]: last 1.30, z20 -1.44, zc -0.61, resid-z -0.92 [quiet], 1d -0.22%, 1y-pct=0
- **Mechanism**: fx · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: usd_cny (inverse) — not yet - watch; rho -0.009 vs eur_usd, historically leads by 1d
- Source: Boris Vujčić: The AI opportunity for the euro area and the ECB — ECB press, 2026-12-04. https://www.ecb.europa.eu//press/key/date/2026/html/ecb.sp261204~b7cc128979.en.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-06 (d=0.12), 2025-08-15 (d=0.3)

### [AMBER 4.3] dyn_lth ↑
- dyn_lth [EQUITIES]: last 49.57, z20 2.30, zc -0.04, resid-z 0.85 [quiet], 1d -0.10%, |z20|=2.30; 1y-pct=99
- **Mechanism**: dyn_lth ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wti (inverse) — not yet - watch; rho -0.509 vs dyn_lth
- Source: RBI MPC meeting: Will Governor Sanjay Malhotra deliver 50 bps rate hike? Check date, time, expectations, where to watch — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/rbi-mpc-meeting-will-governor-sanjay-malhotra-deliver-50-bps-rate-hike-check-date-time-expectations-where-to-watch-11796290544164.html
- Source: 51% rally in a week! Small-cap textile stock skyrockets 20% on huge trading volume | Is it time to book profits? — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/51-rally-in-a-week-small-cap-textile-stock-kitex-garments-skyrockets-20-today-is-it-time-to-book-profits-11796285699990.html
- Source: Time to bet on pharma? Jefferies picks 5 turnaround plays for next 6 months — ET Markets, 2026-12-03. https://economictimes.indiatimes.com/markets/stocks/news/time-to-bet-on-pharma-jefferies-picks-5-turnaround-plays-for-next-6-months/slideshow/136401325.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-17 (d=0.02), 2025-12-31 (d=0.02)

### [AMBER 4.24] dyn_jiofin_bo ↓
- dyn_jiofin_bo [EQUITIES]: last 216.60, z20 -2.24, zc -0.40, resid-z -0.59 [quiet], 1d -0.66%, |z20|=2.24
- **Mechanism**: dyn_jiofin_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.807 via dyn_jiofin_bo, z 0.6, quiet); nifty_metal (rho 0.69 via dyn_jiofin_bo, z -1.18, reacted); nifty_50 (rho 0.679 via dyn_jiofin_bo, z 0.66, quiet); dyn_muthootfin_ns (rho 0.657 via dyn_jiofin_bo, z -1.31, reacted); nifty_fmcg (rho 0.609 via dyn_jiofin_bo, z 0.95, quiet)
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.807 vs dyn_jiofin_bo
- Watch next: nifty_50 (co-move) — not yet - watch; rho 0.679 vs dyn_jiofin_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.609 vs dyn_jiofin_bo
- Watch next: dyn_indianb_ns (co-move) — not yet - watch; rho 0.56 vs dyn_jiofin_bo
- **India receivers**: nifty_midcap_100 (rho 0.807, z 0.6); nifty_metal (rho 0.69, z -1.18); nifty_50 (rho 0.679, z 0.66); dyn_muthootfin_ns (rho 0.657, z -1.31)
- Source: Geojit Financial Services launches digital account opening facility for NRIs — ET Markets, 2026-12-04. https://economictimes.indiatimes.com/markets/stocks/news/geojit-financial-services-launches-digital-account-opening-facility-for-nris/articleshow/136455016.cms
- Source: Jio Financial Services Share Price Live Updates: Jio Financial Services Stock Price History — ET Markets, 2026-12-03. https://economictimes.indiatimes.com/markets/stocks/stock-liveblog/jio-financial-services-share-price-today-live-03-dec-2026/liveblog/136405739.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-08-14 (d=0.01), 2025-08-06 (d=0.03)

### [AMBER 3.74] dyn_tgt ↑
- dyn_tgt [EQUITIES]: last 176.87, z20 1.74, zc 0.24, resid-z -0.04 [quiet], 1d 0.52%, 1y-pct=100
- **Mechanism**: dyn_tgt ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_cartrade_ns (rho -0.357 via dyn_tgt, z -0.54, quiet)
- **India receivers**: dyn_cartrade_ns (rho -0.357, z -0.54)
- Source: RBI repo rate hike: TCS, Wipro, HCL Tech to TechM — IT stocks rise up to 4%; which one to buy? Target prices, stop-loss — Mint Markets, 2026-12-04. https://www.livemint.com/market/stock-market-news/rbi-repo-rate-hike-tcs-wipro-hcl-tech-to-wipro-it-stocks-rise-up-to-4-which-one-to-buy-target-prices-stoploss-11796366666225.html
- Source: Morgan Stanley raises NSE target price by 20% to Rs 2,785; raises FY27-FY29 EPS estimates — ET Markets, 2026-12-03. https://economictimes.indiatimes.com/markets/stocks/news/morgan-stanley-raises-nse-target-price-by-20-to-rs-2785-raises-fy27-fy29-eps-estimates/articleshow/136421834.cms
- Source: Tesla-SpaceX merger: StoneX maintains 'Buy' rating, sets $475 target as deal talks gather momentum: Report — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/teslaspacex-merger-stonex-maintains-buy-rating-sets-475-target-as-deal-talks-gather-momentum-report-11796289094621.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-14 (d=0.01), 2025-09-30 (d=0.01)

## Watchlist (below surfacing floor)
dyn_nvda ↓ (3.49), vix ↓ (3.38), corn ↑ (3.3), dyn_2545_tw ↓ (3.22), dyn_aplapollo_ns ↓ (3.14), commodities · 2 series ↑ (3.11), dyn_4417_t ↑ (3.1), dyn_karurvysya_ns ↓ (2.65), dyn_eternal_ns ↑ (2.63), rates · 2 series ↑ (2.42), dyn_bac ↓ (2.28), usd_jpy ↑ (1.85)

## India macro
- nifty_50: 25698.9004 (1d 0.20%, z20 0.66, flag none)
- nifty_midcap_100: 62029.3516 (1d -0.03%, z20 0.60, flag none)
- usd_inr: 92.9600 (1d -0.03%, z20 -0.52, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4137 (1d -0.23%, z20 -0.54, flag none)
- Next India prints: NSDL FPI flows T-2d · IMD weekly rainfall T-2d · AMFI SIP / MF flows T-3d · RBI Weekly Statistical Supplement T-6d

## News-tracked universe (why each is watched)
- INDIANB.NS (INDIAN BANK) score 66.7 — "BANK OF ENGLAND URGES LENDERS TO MIGRATE AS SOON AS POSSIBLE TO POST-QUANTUM SECURITY, SOU"
- COALINDIA.NS (COAL INDIA LTD) score 64.9 — "India bonds steady, shrug off outsized RBI rate hike"
- INOXINDIA.NS (INOX INDIA LIMITED) score 62.2 — "India bonds steady, shrug off outsized RBI rate hike"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 62.2 — "India bonds steady, shrug off outsized RBI rate hike"
- BAC (Bank of America Corporation) score 53.1 — "BANK OF ENGLAND URGES LENDERS TO MIGRATE AS SOON AS POSSIBLE TO POST-QUANTUM SECURITY, SOU"
- NVDA (NVIDIA Corporation) score 50.6 — "US market records sharp drop as Nvidia sparks fresh AI worries: Stock Market Highlights"
- HDB (HDFC Bank Limited) score 49.9 — "BANK OF ENGLAND URGES LENDERS TO MIGRATE AS SOON AS POSSIBLE TO POST-QUANTUM SECURITY, SOU"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 47.7 — "BANK OF ENGLAND URGES LENDERS TO MIGRATE AS SOON AS POSSIBLE TO POST-QUANTUM SECURITY, SOU"
- IDBI.NS (IDBI BANK LIMITED) score 47.7 — "BANK OF ENGLAND URGES LENDERS TO MIGRATE AS SOON AS POSSIBLE TO POST-QUANTUM SECURITY, SOU"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 47.7 — "BANK OF ENGLAND URGES LENDERS TO MIGRATE AS SOON AS POSSIBLE TO POST-QUANTUM SECURITY, SOU"
- TECHM.NS (TECH MAHINDRA LIMITED) score 30.9 — "NVDA - NVIDIA ALLEGEDLY IGNORED WARNINGS OF AI CHIP SMUGGLING TO CHINA Nvidia repeatedly o"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 29.1 — "NVDA - NVIDIA ALLEGEDLY IGNORED WARNINGS OF AI CHIP SMUGGLING TO CHINA Nvidia repeatedly o"
- TECH (Bio-Techne Corp) score 29.1 — "NVDA - NVIDIA ALLEGEDLY IGNORED WARNINGS OF AI CHIP SMUGGLING TO CHINA Nvidia repeatedly o"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 28.3 — "Jensen Huang said ‘I do not recall’ more than 100 times in House testimony — and other new"
- 301077.SZ (CHINASTARS) score 27.8 — "TRUMP ASKED ABOUT CHINA, NORTH KOREAN LEADERS SUMMIT: WE'LL BE MEETING"
- OHI (Omega Healthcare Investors, In) score 22.8 — "Tax dept issues uniform, clear procedures for foreign investors to claim tax treaty benefi"
- TGT (Target Corporation) score 21.9 — "Europe Targets Fuel Supply to Russia in Meeting on Shadow Fleet Deterrence"
- TATASTEEL.BO (TATA STEEL LTD.) score 20.2 — "Tata Consumer Share Price Highlights: Tata Consumer Stock Price History"
- BLLN (BillionToOne, Inc.) score 19.5 — "CHINA'S MILITARY EQUIPMENT SPENDING REPORTEDLY SURPASSES U.S. China spent an estimated $15"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 19.4 — "Tata Consumer Share Price Highlights: Tata Consumer Stock Price History"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 19.4 — "Tata Consumer Share Price Highlights: Tata Consumer Stock Price History"
- BOND (PIMCO Active Bond Exchange-Tra) score 17.8 — "YIELD ON ORACLE'S 2031 MATURITY DOLLAR BOND RISES TO RECORD HIGH OF 8.47% - TRADEWEB"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 17.1 — "The S&P 500 is shaking up its ranks, adding these stocks from the energy and healthcare se"
- COIN (Coinbase Global, Inc.) score 16.9 — "Macquarie Sees 3 Million Bpd Global Oil Surplus in 2027"
- LTH (Life Time Group Holdings, Inc.) score 15.9 — "U.S. CONSUMER SENTIMENT BEATS EXPECTATIONS IN DECEMBER University of Michigan consumer sen"
- CHKP (Check Point Software Technolog) score 14.9 — "Chris Wood's India portfolio gets a shake-up. Check top 10 stocks with highest weightage"
- META (Meta) score 9.2 — "Escaping mold, humidity and toxic metals: 6 celebrities  talk about moving to save their h"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 8.6 — "Rupee jumps against dollar after RBI’s surprise 50 bps repo rate hike. What are experts sa"
- GLO.PA (GL Events) score 7.7 — "Sattva Group aims Rs 900 cr revenue from luxury housing project in Hyderabad"
- BZ=F (Brent Crude Oil Last Day Finan) score 7.6 — "U.S. S&P 500 E-MINI FUTURES, NASDAQ 100 FUTURES EXTEND LOSSES AS NVIDIA STOCK FALLS AFTER "
- JIOFIN.BO (Jio Financial Services Limited) score 7.6 — "Geojit Financial Services launches digital account opening facility for NRIs"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 7.5 — "Veritas Finance IPO to open on December 9, price band set at ₹333–351"
- JUSTDIAL.BO (JUST DIAL LTD.) score 5.8 — "‘I’m appalled’: Why were people so mean to this 66-year-old nurse with just $500 to her na"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 5.3 — "Veritas Finance IPO to open on December 9, price band set at ₹333–351"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 5.2 — "Adani Ent Share Price Highlights: Adani Ent. Stock Price History"
- GS (Goldman Sachs Group, Inc. (The) score 4.6 — "Goldman Sachs, JPMorgan and other Wall Street banks see more upside in Jio Platforms after"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 4.3 — "Tata Steel says leverage to stay below 2.5x after revised APL Apollo deal; shares slip"
- MS (Morgan Stanley) score 3.9 — "Goldman Sachs, JPMorgan and other Wall Street banks see more upside in Jio Platforms after"
- ETERNAL.NS (ETERNAL LIMITED) score 2.5 — "Eternal swaps Adonmo stake for ₹156 crore worth of shares in Mygate"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.7 — "Kaynes Technology among 5 stocks hitting 52-week low; shares slipped up to 16% in a month"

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