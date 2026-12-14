# Transmission Layer — board brief · 2026-12-14 20:45Z

data as of **2026-12-14** · 97 series · 12 red / 34 amber · 8 events surfaced (22 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.819, 3d in regime; vol-pct 0.874, breadth-off 0.765, Markov P(high-vol) 0.449)
- [INVERTED] **safe_haven_gold** — corr20 -0.39, corr60 -0.25, last shift 2026-10-19. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.9, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.51, corr60 0.23, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.12, corr60 0.02, last shift 2026-10-20. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.91, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.03, corr60 0.03, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.14, corr60 0.0, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.52, corr60 0.41, last shift 2026-10-19. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **4 of 88** scanned series survive multiplicity control (effective p ≤ 0.0031777392947298644)
- **SETUP** dyn_hdb → usd_inr: leads 1d (ccf -0.366, β -0.0938, p 0.0); driver zc 1.73 → expected -0.287%. Type hit-rate 0.819 (n=1694).
- **SETUP** aud_usd → usd_cny: leads 1d (ccf -0.269, β -0.0806, p 0.0); driver zc -3.48 → expected 0.132%. Type hit-rate 0.819 (n=1694).
- **SETUP** dyn_hdb → asx_200: leads 1d (ccf 0.254, β 0.1327, p 1e-05); driver zc 1.73 → expected 0.407%. Type hit-rate 0.819 (n=1694).
- Track record · residual_reversion: hit-rate **0.511** (n=1175) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.819** (n=1694) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.611** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 13.76] dyn_4417_t ↓
- dyn_4417_t [EQUITIES]: last 8390.00, z20 -11.76, zc 0.04, resid-z -0.55 [quiet], 1d -1.29%, |z20|=11.76
- **Mechanism**: dyn_4417_t ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: MSEDCL IPO may usher in new phase for state-owned power utilities in capital markets: Experts — ET Markets, 2026-12-13. https://economictimes.indiatimes.com/markets/ipos/fpos/msedcl-ipo-may-usher-in-new-phase-for-state-owned-power-utilities-in-capital-markets-experts/articleshow/136695207.cms
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [RED 8.49] cross-asset · 4 series ↓
- gold_silver_ratio [DERIVED]: last 87.62, z20 1.82, zc n/a, resid-z n/a [quiet], 1d 1.32%, GSR>85 (extreme high); |z20|=1.82; 1y-pct=99
- comex_copper [COMMODITIES]: last 5.31, z20 -1.53, zc -0.73, resid-z -0.87 [quiet], 1d -1.50%, |z20|=1.53; 1y-pct=0
- comex_silver [COMMODITIES]: last 42.08, z20 -0.94, zc -0.45, resid-z -1.30 [quiet], 1d -2.79%, 1y-pct=1; co-occur[gold_silver] same-direction (channel VALID)
- comex_gold [COMMODITIES]: last 3687.40, z20 -0.16, zc -0.04, resid-z 0.54 [quiet], 1d -1.50%, 1y-pct=4; co-occur[gold_silver] same-direction (channel VALID)
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.59 via comex_gold, z -1.28, reacted); nifty_metal (rho 0.506 via comex_silver, z -1.16, reacted)
- Watch next: stoxx_50 (inverse) — not yet - watch; rho -0.541 vs gold_silver_ratio, historically leads by 3d
- Watch next: dax (co-move) — not yet - watch; rho 0.558 vs comex_copper
- Watch next: cac_40 (co-move) — not yet - watch; rho 0.548 vs comex_silver
- Watch next: ftse_100 (co-move) — not yet - watch; rho 0.508 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.59, z -1.28); nifty_metal (rho 0.506, z -1.16)
- Source: Gold falls on dollar strength, higher energy prices stir hawkish Fed bets — Mint Markets, 2026-12-14. https://www.livemint.com/market/gold-falls-on-dollar-strength-higher-energy-prices-stir-hawkish-fed-bets-11797276006963.html
- Source: Dr. Copper Is Flashing a Global Recession Warning — OilPrice, 2026-12-14. https://oilprice.com/Metals/Commodities/Dr-Copper-Is-Flashing-a-Global-Recession-Warning.html
- Source: MCX gold prices in India fall for third day, down  ₹2,000 per 10 grams. Is  ₹1.23 lakh the next crucial support? — Mint Markets, 2026-12-14. https://www.livemint.com/market/commodities/mcx-gold-prices-in-india-fall-for-third-day-down-rs-2-000-per-10-grams-is-rs-1-23-lakh-the-next-crucial-support-11797265282980.html
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.34)

### [AMBER 7.34] cross-asset · 11 series ↓
- dyn_bac [EQUITIES]: last 44.37, z20 -2.46, zc 0.01, resid-z 1.22 [quiet], 1d -2.13%, |z20|=2.46; 1y-pct=0
- dow_jones [INDICES]: last 48622.61, z20 -1.82, zc -0.23, resid-z -1.74 [unexplained], 1d -0.76%, |z20|=1.82
- sp500 [INDICES]: last 7010.88, z20 -1.77, zc 0.19, resid-z -1.42 [quiet], 1d -0.78%, |z20|=1.77
- dyn_nvda [EQUITIES]: last 124.96, z20 -1.67, zc 0.34, resid-z 0.63 [quiet], 1d -2.02%, 1y-pct=0
- dyn_ms [EQUITIES]: last 160.69, z20 -1.65, zc -0.06, resid-z 1.21 [quiet], 1d -0.91%, 1y-pct=5
- russell_2000 [INDICES]: last 2629.38, z20 -1.62, zc -0.18, resid-z -1.66 [unexplained], 1d -0.63%, |z20|=1.62
- hy_oas [RATES]: last 3.80, z20 1.52, zc 0.47, resid-z 0.32 [quiet], 1d 1.06%, |z20|=1.52; 1y-pct=100
- ig_oas [RATES]: last 0.99, z20 1.47, zc 1.38, resid-z 1.18 [quiet], 1d 2.06%, 1y-pct=99
- dyn_coin [EQUITIES]: last 95.70, z20 -1.25, zc -0.62, resid-z 1.06 [quiet], 1d -1.88%, 1y-pct=0
- btc_usd [CRYPTO]: last 46563.03, z20 -1.21, zc -0.78, resid-z -0.50 [quiet], 1d -2.18%, 1y-pct=1
- eth_usd [CRYPTO]: last 1434.43, z20 -1.16, zc -0.43, resid-z -0.66 [quiet], 1d -1.60%, 1y-pct=1
- **Mechanism**: cross-asset · 11 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-20 (z-distance 0.94).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho -0.541 via ig_oas, z -0.78, quiet)
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.709 vs sp500, historically leads by 5d
- Watch next: vix (inverse) — not yet - watch; rho -0.645 vs dyn_bac, historically leads by 1d
- Watch next: stoxx_50 (inverse) — not yet - watch; rho -0.639 vs hy_oas
- Watch next: ust_2y (inverse) — not yet - watch; rho -0.639 vs hy_oas
- Watch next: ftse_100 (co-move) — not yet - watch; rho 0.603 vs dow_jones
- **India receivers**: midcap_largecap_ratio (rho -0.541, z -0.78)
- Source: Senators push for an immediate halt of Nvidia AI chip sales to China and Southeast Asia — MarketWatch Top, 2026-12-14. https://www.marketwatch.com/story/senators-push-for-an-immediate-halt-of-nvidia-ai-chip-sales-to-china-and-southeast-asia-66c2ec36?mod=mw_rss_topstories
- Source: Dr. Copper Is Flashing a Global Recession Warning — OilPrice, 2026-12-14. https://oilprice.com/Metals/Commodities/Dr-Copper-Is-Flashing-a-Global-Recession-Warning.html
- Source: Why value investor Bill Nygren says the S&P 500 should not be your only investment — MarketWatch Top, 2026-12-14. https://www.marketwatch.com/story/why-bill-nygren-says-the-s-p-500-should-not-be-your-only-stock-holding-5da57ab2?mod=mw_rss_topstories
- Historical analogues: 2025-10-20 (d=0.94), 2026-05-21 (d=1.19), 2025-10-31 (d=1.19)

### [RED 6.42] fx · 3 series ↓
- aud_usd [FX]: last 0.65, z20 -3.10, zc -3.48, resid-z -3.47 [unexplained], 1d -0.54%, |z20|=3.10; 1y-pct=0
- gbp_usd [FX]: last 1.28, z20 -2.80, zc -3.28, resid-z -2.98 [unexplained], 1d -0.47%, |z20|=2.80; 1y-pct=0
- eur_usd [FX]: last 1.07, z20 -2.38, zc -3.50, resid-z -3.50 [unexplained], 1d -0.15%, |z20|=2.38; 1y-pct=0
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: ECB selects design for new euro banknotes — ECB press, 2026-12-14. https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261214~b573aaf2f2.en.html
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [AMBER 6.34] usd_inr ↓
- usd_inr [FX]: last 92.18, z20 -1.34, zc 0.72, resid-z 0.89 [quiet], 1d -0.61%, 20d range extreme; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: usd_inr ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.582 via usd_inr, z 0.86, quiet); dyn_tataelxsi_ns (rho -0.498 via usd_inr, z -0.51, quiet); dyn_justdial_bo (rho -0.389 via usd_inr, z 1.56, reacted)
- Watch next: nifty_it (inverse) — not yet - watch; rho -0.582 vs usd_inr
- **India receivers**: nifty_it (rho -0.582, z 0.86); dyn_tataelxsi_ns (rho -0.498, z -0.51); dyn_justdial_bo (rho -0.389, z 1.56)
- Source: Rupee hits two-week high as inflows blunt upbeat dollar — BusinessLine Mkts, 2026-12-14. https://www.thehindubusinessline.com/markets/forex/rupee-hits-two-week-high-as-inflows-blunt-upbeat-dollar/article71813634.ece
- Source: India rupee hits two-week high as inflows blunt upbeat dollar — ET Markets, 2026-12-14. https://economictimes.indiatimes.com/markets/forex/forex-news/india-rupee-hits-two-week-high-as-inflows-blunt-upbeat-dollar/articleshow/136724407.cms
- Source: Rupee steady; Goldman sees appeal as hedge against global growth worries — ET Markets, 2026-12-14. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-steady-goldman-sees-appeal-as-hedge-against-global-growth-worries/articleshow/136720899.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [RED 5.63] commodities · 2 series ↓
- brent [COMMODITIES]: last 84.89, z20 -2.80, zc -2.88, resid-z -2.08 [unexplained], 1d 0.14%, |z20|=2.80; co-occur[inr_oil] suppressed: channel WEAK
- wti [COMMODITIES]: last 77.61, z20 -2.55, zc -2.67, resid-z -1.90 [unexplained], 1d 0.53%, |z20|=2.55
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.454 via brent, z -1.82, reacted); dyn_inoxindia_ns (rho -0.418 via brent, z 1.48, reacted); nifty_fmcg (rho -0.381 via brent, z -0.18, quiet); dyn_adanient_bo (rho -0.351 via wti, z -2.42, reacted)
- Watch next: brent_wti_spread (inverse) — not yet - watch; rho -0.266 vs wti, historically leads by 4d
- **India receivers**: dyn_jiofin_bo (rho -0.454, z -1.82); dyn_inoxindia_ns (rho -0.418, z 1.48); nifty_fmcg (rho -0.381, z -0.18); dyn_adanient_bo (rho -0.351, z -2.42)
- Source: Trump Wants China to Refine American Oil — OilPrice, 2026-12-14. https://oilprice.com/Latest-Energy-News/World-News/Trump-Wants-China-to-Refine-American-Oil.html
- Source: Has the U.S. Really Stopped Iranian Oil, Or Is It Just Repeating 2018? — OilPrice, 2026-12-14. https://oilprice.com/Energy/Energy-General/Has-the-US-Really-Stopped-Iranian-Oil-Or-Is-It-Just-Repeating-2018.html
- Source: Gold vs oil vs Dollar in 2026: How Iran war upended forecasts and reshaped global markets for investors worldwide — Mint Markets, 2026-12-14. https://www.livemint.com/market/commodities/oil-gold-vs-dollar-in-2026-how-the-iran-war-upended-forecasts-and-reshaped-global-markets-for-investors-worldwide-11797259886027.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [RED 5.47] dxy ↑
- dxy [FX]: last 105.91, z20 2.47, zc -0.42, resid-z 2.68 [unexplained], 1d 0.38%, 20d range extreme; |z20|=2.47; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.435 via dxy, z 1.1, reacted)
- Watch next: usd_mxn (inverse) — not yet - watch; rho -0.246 vs dxy, historically leads by 1d
- **India receivers**: dyn_techm_ns (rho -0.435, z 1.1)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [RED 4.98] usd_cny ↑
- usd_cny [FX]: last 6.69, z20 4.98, zc 0.50, resid-z 0.57 [quiet], 1d 0.25%, |z20|=4.98
- **Mechanism**: usd_cny ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-09-25 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.384 via usd_cny, z 1.1, reacted); nifty_midcap_100 (rho 0.053 via usd_cny, leads 4d, z 0.38, quiet)
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.053 vs usd_cny, historically leads by 4d
- **India receivers**: dyn_techm_ns (rho -0.384, z 1.1); nifty_midcap_100 (rho 0.053, z 0.38)
- Historical analogues: 2026-09-25 (d=0.0), 2025-08-22 (d=0.01), 2026-05-05 (d=0.01)

## Watchlist (below surfacing floor)
dyn_tech ↑ (4.5), dyn_adanient_bo ↓ (4.42), dyn_eternal_ns ↑ (4.14), natgas ↑ (3.86), dyn_jiofin_bo ↓ (3.82), cross-asset · 2 series ↓ (3.06), sofr ↑ (3.04), dyn_aplapollo_ns ↓ (2.57), usd_jpy ↑ (2.43), ust_2s10s ↓ (2.22), dyn_karurvysya_ns ↓ (2.01), eur_inr ↓ (1.82)

## India macro
- nifty_50: 25885.8496 (1d -0.14%, z20 0.77, flag none)
- nifty_midcap_100: 62217.8008 (1d -0.26%, z20 0.38, flag none)
- usd_inr: 92.1800 (1d -0.61%, z20 -1.34, flag amber)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4035 (1d -0.12%, z20 -0.78, flag none)
- Next India prints: India CPI T-0d · India WPI T-0d · NSDL FPI flows T-0d · IMD weekly rainfall T-0d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 67.8 — "India's 10-year G-sec yield may ease to 7.1% by December-end, 6.75-7% by March 2027: SBI"
- INOXINDIA.NS (INOX INDIA LIMITED) score 66.1 — "India's 10-year G-sec yield may ease to 7.1% by December-end, 6.75-7% by March 2027: SBI"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 65.7 — "India's 10-year G-sec yield may ease to 7.1% by December-end, 6.75-7% by March 2027: SBI"
- INDIANB.NS (INDIAN BANK) score 39.4 — "Global Market Today: Asian stocks bounce, eyes on central banks and Nvidia"
- BAC (Bank of America Corporation) score 33.0 — "From ‘Sell America’ fears to a dollar rally: What has changed?"
- HDB (HDFC Bank Limited) score 28.8 — "Global Market Today: Asian stocks bounce, eyes on central banks and Nvidia"
- IDBI.NS (IDBI BANK LIMITED) score 27.8 — "Global Market Today: Asian stocks bounce, eyes on central banks and Nvidia"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 27.8 — "Global Market Today: Asian stocks bounce, eyes on central banks and Nvidia"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 27.8 — "Global Market Today: Asian stocks bounce, eyes on central banks and Nvidia"
- CHKP (Check Point Software Technolog) score 26.9 — "Crude Check: Breakdown favours bears"
- OHI (Omega Healthcare Investors, In) score 25.5 — "Stock markets to track inflation data, oil prices, trading activity of foreign investors: "
- TECHM.NS (TECH MAHINDRA LIMITED) score 23.2 — "Tech Query: Godrej Agrovet, Kansai Nerolac Paints, R R Kabel, Persistent Systems - What is"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 23.0 — "Tech Query: Godrej Agrovet, Kansai Nerolac Paints, R R Kabel, Persistent Systems - What is"
- TECH (Bio-Techne Corp) score 23.0 — "Tech Query: Godrej Agrovet, Kansai Nerolac Paints, R R Kabel, Persistent Systems - What is"
- TGT (Target Corporation) score 21.3 — "Crude oil prices rise as reports of attacks on Saudi energy targets emerge"
- 301077.SZ (CHINASTARS) score 19.7 — "Goodbye age limits? Signs of a shift in promotion rules for China’s Communist Party"
- NVDA (NVIDIA Corporation) score 19.0 — "Global Market Today: Asian stocks bounce, eyes on central banks and Nvidia"
- COIN (Coinbase Global, Inc.) score 17.2 — "‘Globalism is over’, Vance says as vice-president sets tone for US hosting G20"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 16.0 — "JSW Energy among 5 stocks closing above VWAP"
- BOND (PIMCO Active Bond Exchange-Tra) score 15.1 — "Wall Street banks see more gains ahead for emerging-market bonds"
- BLLN (BillionToOne, Inc.) score 14.7 — "ExxonMobil Eyes $45 Billion Expansion in Bid to Become a Global LNG Giant"
- LTH (Life Time Group Holdings, Inc.) score 12.6 — "Gold rate today: US Fed rate hike buzz fuels fresh sell-off in India; Is it the right time"
- TATASTEEL.BO (TATA STEEL LTD.) score 9.7 — "Best 3 stocks to buy under  ₹200: Mehul Kothari of Anand Rathi recommends IGL, Bank of Mah"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 7.9 — "REP. WATERS ASKS SEC TO PROBE JENSEN HUANG'S REINSTATEMENT: WSJ"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 7.6 — "Bajaj Finance invests $1 million in Vaani AI to advance speech technology"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 7.4 — "Adani Power, Oil India among 10 fastest midcap wealth creators over 5 years"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 7.3 — "Bajaj Finance invests $1 million in Vaani AI to advance speech technology"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 7.1 — "MSEDCL IPO may usher in new phase for state-owned power utilities in capital markets: Expe"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 6.9 — "Best 3 stocks to buy under  ₹200: Mehul Kothari of Anand Rathi recommends IGL, Bank of Mah"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 6.9 — "Best 3 stocks to buy under  ₹200: Mehul Kothari of Anand Rathi recommends IGL, Bank of Mah"
- GLO.PA (GL Events) score 6.5 — "Lalbaba Engineering’s  ₹967-cr IPO has its allotment on Dec 15 - check listing date, FY26 "
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.5 — "Has the U.S. Really Stopped Iranian Oil, Or Is It Just Repeating 2018?"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.6 — "Last-minute revelation in Lisa Cook hearing: There’s no DOJ case against her"
- JIOFIN.BO (Jio Financial Services Limited) score 4.6 — "Retirement-services company Athene is latest victim of sweeping cyberattacks compromising "
- ETERNAL.NS (ETERNAL LIMITED) score 3.8 — "Bharat Forge, Eternal among the latest stock holdings of Government of Singapore. Check th"
- SPICEJET.BO (SPICEJET LTD.) score 3.5 — "SEBI to investigate resignation ‌of ‌auditors ⁠at ⁠SpiceJet; not to challenge ⁠court order"
- TSLA (Tesla, Inc.) score 3.5 — "Tesla shares surge 6% after last week's sharp sell-off; two key factors lift investor opti"
- MS (Morgan Stanley) score 3.3 — "K-shaped recovery continues; urban-rural consumption gap may widen: Upasana Chachra of Mor"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.2 — "Apollo Tyres among 4 stocks showing White Marubozu Pattern"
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