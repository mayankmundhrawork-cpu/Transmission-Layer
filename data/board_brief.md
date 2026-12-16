# Transmission Layer — board brief · 2026-12-16 15:20Z

data as of **2026-12-16** · 97 series · 11 red / 37 amber · 8 events surfaced (21 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.887, 5d in regime; vol-pct 0.891, breadth-off 0.882, Markov P(high-vol) 0.173)
- [INVERTED] **safe_haven_gold** — corr20 -0.39, corr60 -0.24, last shift 2026-10-26. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.9, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.54, corr60 0.24, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.13, corr60 0.01, last shift 2026-10-27. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.07, corr60 0.05, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.1, corr60 0.0, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.48, corr60 0.41, last shift 2026-10-26. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 0.000356981227809694)
- **SETUP** dxy → usd_jpy: leads 1d (ccf 0.645, β 0.8892, p 0.0); driver zc 1.74 → expected 0.54%. Type hit-rate 0.816 (n=1809).
- **SETUP** dxy → usd_brl: leads 1d (ccf 0.312, β 0.6853, p 0.0); driver zc 1.74 → expected 0.416%. Type hit-rate 0.816 (n=1809).
- Track record · residual_reversion: hit-rate **0.511** (n=1179) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.816** (n=1809) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.556** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.68] cross-asset · 4 series ↓
- comex_copper [COMMODITIES]: last 5.33, z20 -1.34, zc 0.73, resid-z 0.92 [quiet], 1d 1.57%, 1y-pct=1
- gold_silver_ratio [DERIVED]: last 86.86, z20 1.02, zc n/a, resid-z n/a [quiet], 1d -0.23%, GSR>85 (extreme high); 1y-pct=98
- comex_silver [COMMODITIES]: last 42.06, z20 -0.82, zc -0.70, resid-z 1.24 [quiet], 1d -2.04%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- comex_gold [COMMODITIES]: last 3653.20, z20 -0.42, zc -1.68, resid-z -0.22 [moved], 1d -2.27%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.582 via comex_silver, z -0.77, quiet); nifty_metal (rho 0.482 via comex_silver, z -1.19, reacted); dyn_aplapollo_ns (rho 0.391 via comex_copper, z -0.46, quiet)
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.582 vs comex_silver, historically leads by 4d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.507 vs gold_silver_ratio, historically leads by 5d
- **India receivers**: dyn_muthootfin_ns (rho 0.582, z -0.77); nifty_metal (rho 0.482, z -1.19); dyn_aplapollo_ns (rho 0.391, z -0.46)
- Source: Two battered silver miners are joining forces in a $2.6 billion deal. Here’s what it means for the beaten-down metal. — MarketWatch Top, 2026-12-16. https://www.marketwatch.com/story/two-battered-silver-miners-are-joining-forces-in-a-2-6-billion-deal-heres-what-it-means-for-the-beaten-down-metal-ab6c102d?mod=mw_rss_topstories
- Source: Gold, silver prices tank 30% from all-time peak in 2026, but Indian gold ETFs buck the global trend. Here’s why — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/stocks/news/gold-silver-prices-tank-30-from-all-time-peak-in-2026-but-indian-gold-etfs-buck-the-global-trend-heres-why/slideshow/136791230.cms
- Source: Gold, silver prices today: MCX gold rate in India at  ₹1.26 lakh, silver near  ₹1.49 lakh | Is it a right time to buy? — Mint Markets, 2026-12-16. https://www.livemint.com/market/commodities/gold-silver-prices-today-mcx-gold-rate-in-india-at-rs-1-26-lakh-silver-near-rs-1-49-lakh-is-it-a-right-time-to-buy-11797392152058.html
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.34)

### [RED 7.55] dxy ↑
- dxy [FX]: last 106.36, z20 2.55, zc 1.74, resid-z -0.34 [priced], 1d 0.61%, 20d range extreme; |z20|=2.55; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.424 via dxy, z 0.75, quiet); dyn_tataelxsi_ns (rho -0.371 via dxy, z -1.65, reacted); nifty_it (rho -0.363 via dxy, z -0.09, quiet); dyn_cartrade_ns (rho 0.361 via dxy, z 1.19, reacted)
- Watch next: ust_2y (co-move) — not yet - watch; rho 0.504 vs dxy, historically leads by 1d
- Watch next: dyn_hdb (inverse) — not yet - watch; rho -0.528 vs dxy
- **India receivers**: dyn_techm_ns (rho -0.424, z 0.75); dyn_tataelxsi_ns (rho -0.371, z -1.65); nifty_it (rho -0.363, z -0.09); dyn_cartrade_ns (rho 0.361, z 1.19)
- Source: Rupee trips to 92.09 against US dollar as Fed rate hike bets lift greenback — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/forex/rupee-trips-to-9209-against-us-dollar-as-fed-rate-hike-bets-lift-greenback/article71822098.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [RED 7.46] commodities · 2 series ↓
- brent [COMMODITIES]: last 83.90, z20 -2.07, zc 0.31, resid-z 0.31 [quiet], 1d 0.88%, |z20|=2.07; co-occur[inr_oil] suppressed: channel WEAK
- wti [COMMODITIES]: last 77.85, z20 -1.63, zc 0.85, resid-z 0.89 [quiet], 1d 2.33%, 1-session move +2.33% ≥ 1.5%; |z20|=1.63
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.442 via brent, z -1.58, reacted); dyn_inoxindia_ns (rho -0.417 via brent, z 1.4, reacted); nifty_fmcg (rho -0.361 via brent, z -0.55, quiet); nifty_midcap_100 (rho -0.359 via wti, z -0.47, quiet)
- **India receivers**: dyn_jiofin_bo (rho -0.442, z -1.58); dyn_inoxindia_ns (rho -0.417, z 1.4); nifty_fmcg (rho -0.361, z -0.55); nifty_midcap_100 (rho -0.359, z -0.47)
- Source: Rebounding Gulf Exports Keep Oil Prices Near 4-Month Low — OilPrice, 2026-12-16. https://oilprice.com/Latest-Energy-News/World-News/Rebounding-Gulf-Exports-Keep-Oil-Prices-Near-4-Month-Low.html
- Source: Indian bonds fall, hit by higher oil prices, US yields — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/bonds/indian-bonds-fall-hit-by-higher-oil-prices-us-yields/articleshow/136791620.cms
- Source: India-US trade deal may boost LPG, LNG flows, but crude sourcing to hinge on economics — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/commodities/india-us-trade-deal-may-boost-lpg-lng-flows-but-crude-sourcing-to-hinge-on-economics/article71821520.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [AMBER 7.43] cross-asset · 13 series ↓
- dyn_coin [EQUITIES]: last 87.50, z20 -2.35, zc -0.65, resid-z -0.75 [quiet], 1d -3.10%, |z20|=2.35; 1y-pct=0
- ig_oas [RATES]: last 1.01, z20 2.23, zc 1.38, resid-z 1.18 [quiet], 1d 2.02%, |z20|=2.23; 1y-pct=100
- dow_jones [INDICES]: last 47697.67, z20 -2.23, zc -0.03, resid-z 0.25 [quiet], 1d -0.03%, |z20|=2.23
- russell_2000 [INDICES]: last 2580.08, z20 -2.00, zc -0.16, resid-z -0.33 [quiet], 1d -0.21%, |z20|=2.00
- dyn_bac [EQUITIES]: last 44.21, z20 -2.00, zc -0.01, resid-z -0.21 [quiet], 1d -0.01%, 1y-pct=0
- hy_oas [RATES]: last 3.85, z20 1.88, zc 0.47, resid-z 0.32 [quiet], 1d 1.32%, |z20|=1.88; 1y-pct=100
- sp500 [INDICES]: last 6927.46, z20 -1.86, zc 0.37, resid-z -1.16 [quiet], 1d 0.49%, |z20|=1.86
- dax [INDICES]: last 24826.69, z20 -1.80, zc -1.22, resid-z -1.71 [unexplained], 1d -1.25%, |z20|=1.80
- eth_usd [CRYPTO]: last 1324.83, z20 -1.73, zc -1.04, resid-z -1.58 [unexplained], 1d -3.97%, |z20|=1.73; 1y-pct=0
- dyn_ms [EQUITIES]: last 159.47, z20 -1.66, zc 0.40, resid-z -0.25 [quiet], 1d 0.78%, 1y-pct=4
- stoxx_50 [INDICES]: last 5956.99, z20 -1.59, zc -0.86, resid-z -1.41 [quiet], 1d -0.85%, |z20|=1.59
- dyn_nvda [EQUITIES]: last 121.36, z20 -1.54, zc 0.43, resid-z 1.21 [quiet], 1d 1.79%, 1y-pct=0
- btc_usd [CRYPTO]: last 43094.28, z20 -1.46, zc -0.86, resid-z -0.93 [quiet], 1d -2.58%, 1y-pct=0
- **Mechanism**: cross-asset · 13 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-20 (z-distance 1.04).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_aplapollo_ns (rho 0.593 via dax, z -0.46, quiet); midcap_largecap_ratio (rho -0.55 via ig_oas, z 0.0, quiet); nifty_metal (rho 0.535 via dax, z -1.19, reacted); dyn_muthootfin_ns (rho 0.533 via dax, z -0.77, quiet)
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.611 vs dyn_coin, historically leads by 1d
- Watch next: vix (inverse) — not yet - watch; rho -0.594 vs dyn_coin, historically leads by 2d
- Watch next: dyn_aplapollo_ns (co-move) — not yet - watch; rho 0.593 vs dax, historically leads by 1d
- Watch next: comex_gold (co-move) — not yet - watch; rho 0.587 vs dax, historically leads by 1d
- Watch next: nikkei_225 (co-move) — not yet - watch; rho 0.551 vs dax, historically leads by 1d
- **India receivers**: dyn_aplapollo_ns (rho 0.593, z -0.46); midcap_largecap_ratio (rho -0.55, z 0.0); nifty_metal (rho 0.535, z -1.19); dyn_muthootfin_ns (rho 0.533, z -0.77)
- Source: Dow Jones Live Updates: Nasdaq rebounds 1% at open as markets assess flat retail sales data — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/dow-jones-today-live-updates-us-stock-market-nasdaq-sp-500-nvidia-oracle-anthropic-meta-microsoft-chip-ai-golman-sachs-inflation-gold-brent-crude-oil-prices-december-16-2026/liveblog/136792000.cms
- Source: Gold, silver prices tank 30% from all-time peak in 2026, but Indian gold ETFs buck the global trend. Here’s why — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/stocks/news/gold-silver-prices-tank-30-from-all-time-peak-in-2026-but-indian-gold-etfs-buck-the-global-trend-heres-why/slideshow/136791230.cms
- Source: US Stock Markets Today: Nasdaq futures rise as Nvidia, Anthropic, chip stocks rally ahead of retail sales, PMI data — Mint Markets, 2026-12-16. https://www.livemint.com/market/stock-market-news/us-stock-markets-today-nasdaq-futures-rise-as-nvidia-anthropic-chip-stocks-rally-ahead-of-retail-sales-pmi-data-11797422744813.html
- Historical analogues: 2025-10-20 (d=1.04), 2025-10-31 (d=1.26), 2026-04-02 (d=1.4)

### [RED 6.93] fx · 3 series ↓
- aud_usd [FX]: last 0.64, z20 -3.62, zc -0.89, resid-z -1.67 [unexplained], 1d -0.90%, |z20|=3.62; 1y-pct=0
- gbp_usd [FX]: last 1.28, z20 -3.27, zc -1.74, resid-z -1.78 [unexplained], 1d -0.68%, |z20|=3.27; 1y-pct=0
- eur_usd [FX]: last 1.07, z20 -2.57, zc -1.00, resid-z -1.16 [quiet], 1d -0.45%, |z20|=2.57; 1y-pct=0
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.532 vs aud_usd
- Source: ECB selects design for new euro banknotes — ECB press, 2026-12-14. https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261214~b573aaf2f2.en.html
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [RED 6.66] usd_inr ↓
- usd_inr [FX]: last 92.08, z20 -1.66, zc -0.31, resid-z -0.38 [quiet], 1d -0.11%, 20d range extreme; |z20|=1.66; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: usd_inr ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.555 via usd_inr, z -0.09, quiet); dyn_tataelxsi_ns (rho -0.483 via usd_inr, z -1.65, reacted); dyn_justdial_bo (rho -0.383 via usd_inr, z 0.6, quiet)
- Watch next: nifty_it (inverse) — not yet - watch; rho -0.555 vs usd_inr
- **India receivers**: nifty_it (rho -0.555, z -0.09); dyn_tataelxsi_ns (rho -0.483, z -1.65); dyn_justdial_bo (rho -0.383, z 0.6)
- Source: Rupee sheds 12 paise to settle at 92.11 against US dollar — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-sheds-12-paise-to-settle-at-92-11-against-us-dollar/articleshow/136788176.cms
- Source: Rupee trips to 92.09 against US dollar as Fed rate hike bets lift greenback — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/forex/rupee-trips-to-9209-against-us-dollar-as-fed-rate-hike-bets-lift-greenback/article71822098.ece
- Source: Rupee falls by 11 paise to 92.10 against US dollar in early trade — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-falls-by-11-paise-to-92-10-against-us-dollar-in-early-trade/articleshow/136778000.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [RED 4.79] usd_cny ↑
- usd_cny [FX]: last 6.70, z20 4.79, zc 2.75, resid-z 3.57 [unexplained], 1d 0.32%, |z20|=4.79
- **Mechanism**: usd_cny ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-09-25 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho -0.032 via usd_cny, leads 4d, z -0.47, quiet)
- Watch next: nifty_midcap_100 (inverse) — not yet - watch; rho -0.032 vs usd_cny, historically leads by 4d
- **India receivers**: nifty_midcap_100 (rho -0.032, z -0.47)
- Historical analogues: 2026-09-25 (d=0.0), 2025-08-22 (d=0.01), 2026-05-05 (d=0.01)

### [AMBER 4.62] rates · 2 series ↓
- ust_30y [RATES]: last 5.24, z20 -1.79, zc -0.84, resid-z -0.68 [quiet], 1d -0.38%, |z20|=1.79
- ust_10y [RATES]: last 4.86, z20 -1.59, zc -0.89, resid-z -0.77 [quiet], 1d -0.41%, |z20|=1.59
- **Mechanism**: rates · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: ust_2y (co-move) — not yet - watch; rho 0.729 vs ust_30y, historically leads by 3d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.537 vs ust_10y
- Source: India 10-year bond yield at 3-week low on lower oil prices, steady Treasury yields — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/bonds/india-10-year-bond-yield-at-3-week-low-on-lower-oil-prices-steady-treasury-yields/articleshow/136759062.cms
- Source: Rupee reclaims 92 mark, bond yields ease on US trade deal optimism — BusinessLine Mkts, 2026-12-15. https://www.thehindubusinessline.com/markets/forex/rupee-reclaims-92-mark-bond-yields-ease-on-us-trade-deal-optimism/article71816573.ece
- Source: Indian benchmark bond yield drops to 3-week low on easing oil, Treasury yields — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/bonds/indian-benchmark-bond-yield-drops-to-3-week-low-on-easing-oil-treasury-yields/articleshow/136746786.cms
- Historical analogues: 2026-05-22 (d=0.0), 2026-03-30 (d=0.11), 2025-05-16 (d=0.19)

## Watchlist (below surfacing floor)
dyn_tech ↑ (4.5), dyn_lth ↓ (4.29), dyn_adanient_bo ↓ (4.22), dyn_2545_tw ↓ (3.98), natgas ↑ (3.61), dyn_jiofin_bo ↓ (3.58), sofr ↑ (2.87), dyn_aplapollo_ns ↓ (2.46), dyn_indianb_ns ↓ (2.38), usd_jpy ↑ (2.08), dyn_coalindia_ns ↓ (2.0), ust_2s10s ↓ (1.82)

## India macro
- nifty_50: 25651.2500 (1d -0.96%, z20 -0.42, flag none)
- nifty_midcap_100: 61860.0508 (1d -0.89%, z20 -0.47, flag none)
- usd_inr: 92.0800 (1d -0.11%, z20 -1.66, flag red)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4116 (1d 0.07%, z20 0.00, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-2d · Kharif sowing data T-2d · IMD weekly rainfall T-5d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 86.3 — "India-US BTA: Keralam jewellery sector seeks export package to tap US market opportunities"
- INOXINDIA.NS (INOX INDIA LIMITED) score 80.5 — "India-US BTA: Keralam jewellery sector seeks export package to tap US market opportunities"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 80.3 — "India-US BTA: Keralam jewellery sector seeks export package to tap US market opportunities"
- INDIANB.NS (INDIAN BANK) score 58.4 — "Stock Market Highlights: Sensex tanks 922 pts post CAS, Nifty below 25,700; bank, auto sto"
- BAC (Bank of America Corporation) score 47.7 — "Stock Market Highlights: Sensex tanks 922 pts post CAS, Nifty below 25,700; bank, auto sto"
- HDB (HDFC Bank Limited) score 44.8 — "Stock Market Highlights: Sensex tanks 922 pts post CAS, Nifty below 25,700; bank, auto sto"
- IDBI.NS (IDBI BANK LIMITED) score 43.4 — "Stock Market Highlights: Sensex tanks 922 pts post CAS, Nifty below 25,700; bank, auto sto"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 43.4 — "Stock Market Highlights: Sensex tanks 922 pts post CAS, Nifty below 25,700; bank, auto sto"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 43.4 — "Stock Market Highlights: Sensex tanks 922 pts post CAS, Nifty below 25,700; bank, auto sto"
- TGT (Target Corporation) score 37.3 — "Auto stocks: Buy, hold or sell? Kotak revises targets for TVS Motor, Hero MotoCorp and Baj"
- CHKP (Check Point Software Technolog) score 34.3 — "China’s food safety under fire after diseased pork reportedly clears checks"
- TECHM.NS (TECH MAHINDRA LIMITED) score 31.9 — "Zen Technologies shares: Why Elara Capital sees 36% more upside in multibagger stock even "
- CARTRADE.NS (CARTRADE TECH LIMITED) score 30.8 — "Zen Technologies shares: Why Elara Capital sees 36% more upside in multibagger stock even "
- TECH (Bio-Techne Corp) score 30.8 — "Zen Technologies shares: Why Elara Capital sees 36% more upside in multibagger stock even "
- 301077.SZ (CHINASTARS) score 29.9 — "China’s food safety under fire after diseased pork reportedly clears checks"
- OHI (Omega Healthcare Investors, In) score 28.5 — "How Sebi is rewriting market rules to attract foreign investors"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 25.4 — "Goldman Sachs Predicts Global Energy Investment Boom After Hormuz Crisis"
- NVDA (NVIDIA Corporation) score 21.7 — "Nvidia shares down 45% since affair row! How Jensen Huang's new revelations, China chip ha"
- LTH (Life Time Group Holdings, Inc.) score 21.3 — "Gold, silver prices today: MCX gold rate in India at  ₹1.26 lakh, silver near  ₹1.49 lakh "
- BLLN (BillionToOne, Inc.) score 20.6 — "HSBC takes $8.5 billion equity hit in change to how it values BoCom stake"
- BOND (PIMCO Active Bond Exchange-Tra) score 20.5 — "Indian bonds fall, hit by higher oil prices, US yields"
- COIN (Coinbase Global, Inc.) score 18.7 — "Goldman Sachs Predicts Global Energy Investment Boom After Hormuz Crisis"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 14.7 — "Auto stocks: Buy, hold or sell? Kotak revises targets for TVS Motor, Hero MotoCorp and Baj"
- JIOFIN.BO (Jio Financial Services Limited) score 14.5 — "Sensex today | Stock Market Highlights: Sensex tanks 922 pts, Nifty slips to 25,666 led by"
- TATASTEEL.BO (TATA STEEL LTD.) score 12.5 — "Tata Motors PV shares in focus as company to invest  ₹4,000 crore in new plant; stock down"
- GLO.PA (GL Events) score 11.0 — "Zen Technologies shares: Why Elara Capital sees 36% more upside in multibagger stock even "
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.0 — "Nifty prediction for tomorrow, December 17: Experts turn cautious as index tests 20-DEMA; "
- TATAELXSI.NS (TATA ELXSI LIMITED) score 9.7 — "Tata Motors PV shares in focus as company to invest  ₹4,000 crore in new plant; stock down"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 9.7 — "Tata Motors PV shares in focus as company to invest  ₹4,000 crore in new plant; stock down"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 9.7 — "InCred Holdings end with 8.5% listing gain, Veritas Finance falls 11%"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 7.1 — "Nvidia shares down 45% since affair row! How Jensen Huang's new revelations, China chip ha"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.9 — "Did New York Fed President John Williams just tip the central bank’s hand? Goldman Sachs t"
- TSLA (Tesla, Inc.) score 5.7 — "MUSK: THANK YOU TO THE EUROPEAN UNION MEMBER COUNTRIES WHO VOTED OVERWHELMINGLY TO APPROVE"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 5.7 — "Adani Ports, BEL among Motilal Oswal’s top 10 least attractive stocks. Do you own any?"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.4 — "SPOT GOLD PARES GAINS AFTER US PPI DATA, LAST UP 1% AT $3,701.15/OZ"
- SPICEJET.BO (SPICEJET LTD.) score 3.9 — "SpiceJet's BSE trading trouble: SAT refuses to overturn BSE’s suspension of share trading;"
- MS (Morgan Stanley) score 3.1 — "JP Morgan, Jefferies cut S&P 500 targets as AI risks and Fed uncertainty cloud outlook"
- ETERNAL.NS (ETERNAL LIMITED) score 2.5 — "Bharat Forge, Eternal among the latest stock holdings of Government of Singapore. Check th"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.2 — "Stocks to Watch, Dec 15: L&T, Apollo Hospital, Happiest Minds, Fedbank, Ultratech"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.2 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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