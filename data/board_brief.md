# Transmission Layer — board brief · 2026-12-15 15:32Z

data as of **2026-12-15** · 97 series · 9 red / 39 amber · 8 events surfaced (24 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.861, 4d in regime; vol-pct 0.898, breadth-off 0.824, Markov P(high-vol) 0.151)
- [INVERTED] **safe_haven_gold** — corr20 -0.41, corr60 -0.25, last shift 2026-10-26. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.5, corr60 0.23, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.18, corr60 0.04, last shift 2026-10-20. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.94, corr60 -0.91, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.04, corr60 0.04, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.1, corr60 0.0, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.51, corr60 0.4, last shift 2026-10-26. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 3.788723990094667e-05)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.511** (n=1176) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.816** (n=1780) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.556** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 8.97] commodities · 2 series ↓
- brent [COMMODITIES]: last 82.27, z20 -3.13, zc -1.00, resid-z -1.26 [quiet], 1d -2.96%, 1-session move -2.96% ≥ 1.5%; |z20|=3.13; co-occur[inr_oil] suppressed: channel WEAK
- wti [COMMODITIES]: last 76.45, z20 -2.60, zc -0.49, resid-z -0.54 [quiet], 1d -1.38%, |z20|=2.60
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.437 via brent, z -1.58, reacted); dyn_inoxindia_ns (rho -0.417 via brent, z 1.5, reacted); nifty_fmcg (rho -0.355 via brent, z -0.49, quiet)
- **India receivers**: dyn_jiofin_bo (rho -0.437, z -1.58); dyn_inoxindia_ns (rho -0.417, z 1.5); nifty_fmcg (rho -0.355, z -0.49)
- Source: China’s Sinopec Says Global Oil Demand Could Peak by 2030 — OilPrice, 2026-12-15. https://oilprice.com/Latest-Energy-News/World-News/Chinas-Sinopec-Says-Global-Oil-Demand-Could-Peak-by-2030.html
- Source: India 10-year bond yield at 3-week low on lower oil prices, steady Treasury yields — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/bonds/india-10-year-bond-yield-at-3-week-low-on-lower-oil-prices-steady-treasury-yields/articleshow/136759062.cms
- Source: China Builds Oil Stocks Again as Refining Rates Slide — OilPrice, 2026-12-15. https://oilprice.com/Latest-Energy-News/World-News/China-Builds-Oil-Stocks-Again-as-Refining-Rates-Slide.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [AMBER 7.3] cross-asset · 11 series ↓
- dyn_bac [EQUITIES]: last 43.99, z20 -2.42, zc -0.41, resid-z -0.21 [quiet], 1d -0.62%, |z20|=2.42; 1y-pct=0
- dow_jones [INDICES]: last 48125.24, z20 -2.19, zc -0.62, resid-z -1.03 [quiet], 1d -0.77%, |z20|=2.19
- sp500 [INDICES]: last 6961.11, z20 -1.97, zc -0.25, resid-z -1.16 [quiet], 1d -0.34%, |z20|=1.97
- dyn_coin [EQUITIES]: last 91.00, z20 -1.94, zc -0.81, resid-z -0.75 [quiet], 1d -3.90%, 1y-pct=0
- dyn_nvda [EQUITIES]: last 120.83, z20 -1.81, zc -0.53, resid-z 1.21 [quiet], 1d -2.26%, 1y-pct=0
- dyn_ms [EQUITIES]: last 159.45, z20 -1.80, zc -0.31, resid-z -0.25 [quiet], 1d -0.61%, 1y-pct=4
- russell_2000 [INDICES]: last 2615.88, z20 -1.69, zc -0.13, resid-z 0.12 [quiet], 1d -0.18%, |z20|=1.69
- hy_oas [RATES]: last 3.80, z20 1.52, zc 0.47, resid-z 0.32 [quiet], 1d 1.06%, |z20|=1.52; 1y-pct=100
- eth_usd [CRYPTO]: last 1376.41, z20 -1.48, zc -0.13, resid-z -0.19 [quiet], 1d -0.51%, 1y-pct=0
- ig_oas [RATES]: last 0.99, z20 1.47, zc 1.38, resid-z 1.18 [quiet], 1d 2.06%, 1y-pct=99
- btc_usd [CRYPTO]: last 44781.87, z20 -1.35, zc -0.64, resid-z -0.68 [quiet], 1d -2.00%, 1y-pct=0
- **Mechanism**: cross-asset · 11 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-20 (z-distance 0.95).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho -0.545 via ig_oas, z -0.53, quiet)
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.697 vs sp500, historically leads by 5d
- Watch next: vix (inverse) — not yet - watch; rho -0.643 vs dyn_bac, historically leads by 1d
- Watch next: midcap_largecap_ratio (inverse) — not yet - watch; rho -0.545 vs ig_oas, historically leads by 1d
- Watch next: ust_2y (inverse) — not yet - watch; rho -0.615 vs hy_oas
- Watch next: ftse_100 (co-move) — not yet - watch; rho 0.6 vs dow_jones
- **India receivers**: midcap_largecap_ratio (rho -0.545, z -0.53)
- Source: Nvidia reportedly gives Amazon extra time to pay billions for chips — testing the AI boom — MarketWatch Top, 2026-12-15. https://www.marketwatch.com/story/nvidia-reportedly-gives-amazon-extra-time-to-pay-billions-for-ai-chips-testing-the-ai-boom-0b94a813?mod=mw_rss_topstories
- Source: China’s Sinopec Says Global Oil Demand Could Peak by 2030 — OilPrice, 2026-12-15. https://oilprice.com/Latest-Energy-News/World-News/Chinas-Sinopec-Says-Global-Oil-Demand-Could-Peak-by-2030.html
- Source: US Stock Markets Today: Dow Jones, S&P 500, Nasdaq futures jump over 1% as investors await wholesale inflation data — Mint Markets, 2026-12-15. https://www.livemint.com/market/stock-market-news/us-stock-markets-today-dow-jones-s-p-500-nasdaq-futures-jump-over-1-as-investors-await-wholesale-inflation-data-11797331864219.html
- Historical analogues: 2025-10-20 (d=0.95), 2026-05-21 (d=1.18), 2025-10-31 (d=1.2)

### [AMBER 7.18] cross-asset · 3 series ↓
- comex_copper [COMMODITIES]: last 5.33, z20 -1.30, zc 0.85, resid-z 1.59 [unexplained], 1d 1.83%, 1y-pct=0
- gold_silver_ratio [DERIVED]: last 86.37, z20 0.86, zc n/a, resid-z n/a [quiet], 1d -2.31%, GSR>85 (extreme high); 1y-pct=98
- comex_silver [COMMODITIES]: last 42.99, z20 -0.34, zc 1.04, resid-z 1.82 [unexplained], 1d 3.02%, 1y-pct=3
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.59 via comex_silver, z -0.98, quiet); nifty_metal (rho 0.491 via comex_silver, z -1.09, reacted)
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.59 vs comex_silver, historically leads by 4d
- Watch next: comex_gold (co-move) — not yet - watch; rho 0.616 vs comex_copper
- **India receivers**: dyn_muthootfin_ns (rho 0.59, z -0.98); nifty_metal (rho 0.491, z -1.09)
- Source: Silver price forecast: White metal tanks 42% in 2026 YTD, worst annual fall since 1981; can silver rate recover in 2027? — Mint Markets, 2026-12-15. https://www.livemint.com/market/commodities/silver-price-forecast-white-metal-tanks-42-in-2026-ytd-worst-annual-fall-since-1981-can-silver-rate-recover-in-2027-11797322082214.html
- Source: Dr. Copper Is Flashing a Global Recession Warning — OilPrice, 2026-12-14. https://oilprice.com/Metals/Commodities/Dr-Copper-Is-Flashing-a-Global-Recession-Warning.html
- Source: Gold, silver price forecast: Will US inflation data trigger a recovery or deepen market losses this week? — Mint Markets, 2026-12-14. https://www.livemint.com/market/commodities/gold-silver-price-forecast-will-us-inflation-data-trigger-a-recovery-or-deepen-market-losses-this-week-11797243275228.html
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.22), 2025-10-31 (d=0.34)

### [RED 6.84] usd_inr ↓
- usd_inr [FX]: last 91.98, z20 -1.84, zc -1.18, resid-z -0.77 [quiet], 1d -0.43%, 20d range extreme; |z20|=1.84; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: usd_inr ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.574 via usd_inr, z 0.85, quiet); dyn_tataelxsi_ns (rho -0.495 via usd_inr, z -0.4, quiet); dyn_justdial_bo (rho -0.379 via usd_inr, z 1.24, reacted)
- Watch next: nifty_it (inverse) — not yet - watch; rho -0.574 vs usd_inr
- **India receivers**: nifty_it (rho -0.574, z 0.85); dyn_tataelxsi_ns (rho -0.495, z -0.4); dyn_justdial_bo (rho -0.379, z 1.24)
- Source: Rupee appreciates 19 paise on US interim trade deal injects optimism — BusinessLine Mkts, 2026-12-15. https://www.thehindubusinessline.com/markets/forex/rupee-appreciates-19-paise-on-us-interim-trade-deal-injects-optimism/article71818660.ece
- Source: Rupee ticks up as inflows, US trade deal solidify appreciation tilt — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-ticks-up-as-inflows-us-trade-deal-solidify-appreciation-tilt/articleshow/136755626.cms
- Source: Rupee reclaims 92 mark, bond yields ease on US trade deal optimism — BusinessLine Mkts, 2026-12-15. https://www.thehindubusinessline.com/markets/forex/rupee-reclaims-92-mark-bond-yields-ease-on-us-trade-deal-optimism/article71816573.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [RED 6.64] fx · 3 series ↓
- aud_usd [FX]: last 0.64, z20 -3.32, zc -1.11, resid-z -2.32 [unexplained], 1d -1.28%, |z20|=3.32; 1y-pct=0
- gbp_usd [FX]: last 1.28, z20 -2.78, zc -1.70, resid-z -1.48 [moved], 1d -0.62%, |z20|=2.78; 1y-pct=0
- eur_usd [FX]: last 1.08, z20 -2.13, zc -0.71, resid-z -0.65 [quiet], 1d -0.32%, |z20|=2.13; 1y-pct=0
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.501 vs aud_usd
- Source: ECB selects design for new euro banknotes — ECB press, 2026-12-14. https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261214~b573aaf2f2.en.html
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [RED 5.15] dxy ↑
- dxy [FX]: last 105.95, z20 2.15, zc 0.08, resid-z -0.34 [quiet], 1d 0.03%, 20d range extreme; |z20|=2.15; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.436 via dxy, z 1.47, reacted)
- Watch next: ust_2y (co-move) — not yet - watch; rho 0.518 vs dxy, historically leads by 1d
- **India receivers**: dyn_techm_ns (rho -0.436, z 1.47)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [AMBER 4.52] rates · 2 series ↓
- ust_30y [RATES]: last 5.26, z20 -1.68, zc -0.84, resid-z -0.68 [quiet], 1d -0.75%, |z20|=1.68
- ust_10y [RATES]: last 4.88, z20 -1.51, zc -0.89, resid-z -0.77 [quiet], 1d -1.01%, |z20|=1.51
- **Mechanism**: rates · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: ust_2y (co-move) — not yet - watch; rho 0.729 vs ust_30y, historically leads by 3d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.527 vs ust_10y
- Source: India 10-year bond yield at 3-week low on lower oil prices, steady Treasury yields — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/bonds/india-10-year-bond-yield-at-3-week-low-on-lower-oil-prices-steady-treasury-yields/articleshow/136759062.cms
- Source: Rupee reclaims 92 mark, bond yields ease on US trade deal optimism — BusinessLine Mkts, 2026-12-15. https://www.thehindubusinessline.com/markets/forex/rupee-reclaims-92-mark-bond-yields-ease-on-us-trade-deal-optimism/article71816573.ece
- Source: Indian benchmark bond yield drops to 3-week low on easing oil, Treasury yields — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/bonds/indian-benchmark-bond-yield-drops-to-3-week-low-on-easing-oil-treasury-yields/articleshow/136746786.cms
- Historical analogues: 2026-05-22 (d=0.0), 2026-03-30 (d=0.11), 2025-05-16 (d=0.19)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Energy and Tech Deals Drive Eurasian Investment Push at Miami G20 — OilPrice, 2026-12-15. https://oilprice.com/Energy/Energy-General/Energy-and-Tech-Deals-Drive-Eurasian-Investment-Push-at-Miami-G20.html
- Source: Tech Mahindra shares hit 52-week high as stock extends rally — BusinessLine Mkts, 2026-12-15. https://www.thehindubusinessline.com/markets/stock-markets/tech-mahindra-hits-52-week-high-as-stock-extends-rally/article71816878.ece
- Source: 15% rally in one month! Penny stock Kellton Tech Solutions jumps despite choppy trends on Dalal Street; do you own? — Mint Markets, 2026-12-15. https://www.livemint.com/market/stock-market-news/15-rally-in-one-month-penny-stock-kellton-tech-solutions-jumps-despite-choppy-trends-on-dalal-street-do-you-own-11797319368903.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

## Watchlist (below surfacing floor)
dyn_lth ↓ (4.25), dyn_adanient_bo ↓ (4.23), dyn_eternal_ns ↑ (4.15), natgas ↑ (3.65), dyn_jiofin_bo ↓ (3.58), usd_cny ↑ (3.51), cross-asset · 2 series ↓ (2.68), sofr ↑ (2.55), dyn_aplapollo_ns ↓ (2.49), usd_jpy ↑ (2.28), comex_gold ↑ (2.19), ust_2s10s ↓ (2.11)

## India macro
- nifty_50: 25939.5508 (1d 0.03%, z20 0.90, flag none)
- nifty_midcap_100: 62416.3984 (1d 0.32%, z20 0.75, flag none)
- usd_inr: 91.9800 (1d -0.43%, z20 -1.84, flag red)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4062 (1d 0.29%, z20 -0.53, flag none)
- Next India prints: NSDL FPI flows T-0d · India trade / CAD data T-0d · RBI Weekly Statistical Supplement T-3d · Kharif sowing data T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 78.5 — "Indian bonds may gain as inflation undershoots, oil eases"
- INOXINDIA.NS (INOX INDIA LIMITED) score 76.2 — "Indian bonds may gain as inflation undershoots, oil eases"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 75.8 — "Indian bonds may gain as inflation undershoots, oil eases"
- INDIANB.NS (INDIAN BANK) score 45.9 — "DEUTSCHE BANK WARNS AI STOCK SELLOFF COULD TRIGGER A SHARP U.S. DOLLAR DECLINE Deutsche Ba"
- BAC (Bank of America Corporation) score 37.5 — "DEUTSCHE BANK WARNS AI STOCK SELLOFF COULD TRIGGER A SHARP U.S. DOLLAR DECLINE Deutsche Ba"
- HDB (HDFC Bank Limited) score 35.0 — "DEUTSCHE BANK WARNS AI STOCK SELLOFF COULD TRIGGER A SHARP U.S. DOLLAR DECLINE Deutsche Ba"
- IDBI.NS (IDBI BANK LIMITED) score 33.2 — "DEUTSCHE BANK WARNS AI STOCK SELLOFF COULD TRIGGER A SHARP U.S. DOLLAR DECLINE Deutsche Ba"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 33.2 — "DEUTSCHE BANK WARNS AI STOCK SELLOFF COULD TRIGGER A SHARP U.S. DOLLAR DECLINE Deutsche Ba"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 33.2 — "DEUTSCHE BANK WARNS AI STOCK SELLOFF COULD TRIGGER A SHARP U.S. DOLLAR DECLINE Deutsche Ba"
- CHKP (Check Point Software Technolog) score 28.5 — "OYO IPO Day 3 Live Updates: OYO IPO subscribed 1.74 times as retail investors show strong "
- TECHM.NS (TECH MAHINDRA LIMITED) score 28.3 — "CHINESE PRESIDENT XI AT G20: WE NEED TO PREVENT AND DIFFUSE RISKS IN THE FINANCIAL SECTOR "
- CARTRADE.NS (CARTRADE TECH LIMITED) score 28.2 — "CHINESE PRESIDENT XI AT G20: WE NEED TO PREVENT AND DIFFUSE RISKS IN THE FINANCIAL SECTOR "
- TECH (Bio-Techne Corp) score 28.2 — "CHINESE PRESIDENT XI AT G20: WE NEED TO PREVENT AND DIFFUSE RISKS IN THE FINANCIAL SECTOR "
- TGT (Target Corporation) score 26.7 — "MCX stock: Massive 80% rally in 2026; JM Financial initiates buy coverage - check target p"
- OHI (Omega Healthcare Investors, In) score 25.3 — "OYO IPO Day 3 Live Updates: OYO IPO subscribed 1.74 times as retail investors show strong "
- 301077.SZ (CHINASTARS) score 24.5 — "TRUMP: WE'RE GOING TO BE HOPEFULLY MAKING A DEAL WITH PRESIDENT XI, WHERE WE SEND OIL TO C"
- BOND (PIMCO Active Bond Exchange-Tra) score 19.6 — "Global Market Today: Asian stocks edge lower on AI jitters, bonds climb"
- LTH (Life Time Group Holdings, Inc.) score 19.5 — "OYO IPO Day 3 Live Updates: OYO IPO subscribed 1.74 times as retail investors show strong "
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 19.3 — "5 Energy Stocks to Watch as Holiday Trading Thins and Gulf Risks Linger"
- NVDA (NVIDIA Corporation) score 16.9 — "Nvidia reportedly gives Amazon extra time to pay billions for chips — testing the AI boom"
- COIN (Coinbase Global, Inc.) score 16.3 — "Global Market Today: Asian stocks edge lower on AI jitters, bonds climb"
- BLLN (BillionToOne, Inc.) score 16.3 — "India-US trade deal impact: $500 billion opportunity by 2030! Over two dozen stocks stand "
- TATASTEEL.BO (TATA STEEL LTD.) score 12.1 — "Tata Communications among 4 stocks showing RSI trending up"
- GLO.PA (GL Events) score 10.5 — "CHINESE PRESIDENT XI AT G20: WE NEED TO PREVENT AND DIFFUSE RISKS IN THE FINANCIAL SECTOR "
- TATAELXSI.NS (TATA ELXSI LIMITED) score 9.7 — "Tata Communications among 4 stocks showing RSI trending up"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 9.7 — "Tata Communications among 4 stocks showing RSI trending up"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.0 — "India-US trade deal: 30 stocks in focus as 15 sectors eye export gains from lower tariffs;"
- JIOFIN.BO (Jio Financial Services Limited) score 8.8 — "CHINESE PRESIDENT XI AT G20: WE NEED TO PREVENT AND DIFFUSE RISKS IN THE FINANCIAL SECTOR "
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 7.4 — "Stocks to buy for short term: Bajaj Broking expert picks HDFC Bank, Tata Steel, LIC Housin"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 7.1 — "Adani Ports, BEL among Motilal Oswal’s top 10 least attractive stocks. Do you own any?"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 6.6 — "REP. WATERS ASKS SEC TO PROBE JENSEN HUANG'S REINSTATEMENT: WSJ"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.4 — "CRYPTO FEAR INDEX PLUNGES TO 5/100 AS BITCOIN RALLY FADES Cryptocurrency market sentiment "
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 6.1 — "Bajaj Finance invests $1 million in Vaani AI to advance speech technology"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.7 — "STOCKS OF CRUDE OIL IN THE US STRATEGIC PETROLEUM RESERVE FELL TO 263.1 MLN BARRELS LAST W"
- SPICEJET.BO (SPICEJET LTD.) score 4.9 — "SpiceJet's BSE trading trouble: SAT refuses to overturn BSE’s suspension of share trading;"
- TSLA (Tesla, Inc.) score 4.9 — "TSLA - TESLA INCREASES PRICE OF MODEL Y L PREMIUM TO $63,990 IN THE US - WEBSITE"
- ETERNAL.NS (ETERNAL LIMITED) score 3.2 — "Bharat Forge, Eternal among the latest stock holdings of Government of Singapore. Check th"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.8 — "Stocks to Watch, Dec 15: L&T, Apollo Hospital, Happiest Minds, Fedbank, Ultratech"
- MS (Morgan Stanley) score 2.8 — "K-shaped recovery continues; urban-rural consumption gap may widen: Upasana Chachra of Mor"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.3 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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