# Transmission Layer — board brief · 2026-12-17 01:52Z

data as of **2026-12-17** · 97 series · 10 red / 35 amber · 8 events surfaced (25 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.833, 6d in regime; vol-pct None, breadth-off 0.833, Markov P(high-vol) 0.344)
- [INVERTED] **safe_haven_gold** — corr20 -0.39, corr60 -0.24, last shift 2026-10-27. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.9, last shift 2026-02-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.5, corr60 0.24, last shift 2026-09-25. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.12, corr60 0.0, last shift 2026-10-21. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.9, last shift 2026-10-22. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.08, corr60 0.04, last shift 2026-10-14. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.1, corr60 -0.0, last shift 2026-08-21. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.49, corr60 0.42, last shift 2026-10-27. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 0.00013345167405942604)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.509** (n=1182) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.815** (n=1832) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.556** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.25] cross-asset · 7 series ↓
- ig_oas [RATES]: last 1.03, z20 2.92, zc 1.22, resid-z 0.13 [quiet], 1d 1.98%, |z20|=2.92; 1y-pct=100
- hy_oas [RATES]: last 3.91, z20 2.24, zc 0.72, resid-z -0.71 [quiet], 1d 1.56%, |z20|=2.24; 1y-pct=100
- dow_jones [INDICES]: last 47899.12, z20 -2.04, zc 0.30, resid-z 0.34 [quiet], 1d 0.39%, |z20|=2.04
- dyn_bac [EQUITIES]: last 44.76, z20 -1.64, zc 0.86, resid-z 0.33 [quiet], 1d 1.24%, 1y-pct=1
- sp500 [INDICES]: last 6969.90, z20 -1.58, zc 0.83, resid-z -2.21 [unexplained], 1d 1.11%, |z20|=1.58
- russell_2000 [INDICES]: last 2606.90, z20 -1.55, zc 0.62, resid-z 0.61 [quiet], 1d 0.83%, |z20|=1.55
- dyn_nvda [EQUITIES]: last 123.06, z20 -1.41, zc 0.76, resid-z 0.59 [quiet], 1d 3.22%, 1y-pct=0
- **Mechanism**: cross-asset · 7 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-21 (z-distance 0.73).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho -0.518 via ig_oas, z 0.0, quiet)
- Watch next: dyn_tsla (inverse) — not yet - watch; rho -0.657 vs hy_oas, historically leads by 2d
- Watch next: vix (co-move) — not yet - watch; rho 0.504 vs ig_oas, historically leads by 5d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.586 vs ig_oas
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.526 vs dyn_nvda
- Watch next: midcap_largecap_ratio (inverse) — not yet - watch; rho -0.518 vs ig_oas
- **India receivers**: midcap_largecap_ratio (rho -0.518, z 0.0)
- Source: Nvidia’s stock edges higher, but the company’s challenges are mounting — MarketWatch Top, 2026-12-16. https://www.marketwatch.com/story/nvidias-stock-rallies-but-the-companys-challenges-are-mounting-872c87f7?mod=mw_rss_topstories
- Source: Micron’s earnings report is expected to show major growth — but Wall Street is jittery — MarketWatch Top, 2026-12-16. https://www.marketwatch.com/story/microns-earnings-report-is-expected-to-show-major-growth-but-wall-street-is-jittery-beea1707?mod=mw_rss_topstories
- Source: For the first time since 1941, the S&P 500 is on pace to book losses in each of the final four months of a year — MarketWatch Top, 2026-12-16. https://www.marketwatch.com/story/for-the-first-time-since-1941-the-s-p-500-is-on-pace-to-book-losses-in-each-of-the-final-four-months-of-a-year-55e93c38?mod=mw_rss_topstories
- Historical analogues: 2025-10-21 (d=0.73), 2025-08-28 (d=1.21), 2025-04-30 (d=1.23)

### [RED 7.24] dxy ↑
- dxy [FX]: last 106.48, z20 2.24, zc 0.00, resid-z -1.19 [quiet], 1d 0.00%, 20d range extreme; |z20|=2.24; 1y-pct=99
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.423 via dxy, z 0.75, quiet); dyn_tataelxsi_ns (rho -0.381 via dxy, z -1.65, reacted); nifty_it (rho -0.376 via dxy, z -0.09, quiet); dyn_cartrade_ns (rho 0.368 via dxy, z 1.19, reacted); nifty_50 (rho -0.355 via dxy, z -0.42, quiet)
- Watch next: dyn_bond (inverse) — not yet - watch; rho -0.526 vs dxy, historically leads by 1d
- Watch next: dyn_hdb (inverse) — not yet - watch; rho -0.535 vs dxy
- **India receivers**: dyn_techm_ns (rho -0.423, z 0.75); dyn_tataelxsi_ns (rho -0.381, z -1.65); nifty_it (rho -0.376, z -0.09); dyn_cartrade_ns (rho 0.368, z 1.19)
- Source: Rupee trips to 92.09 against US dollar as Fed rate hike bets lift greenback — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/forex/rupee-trips-to-9209-against-us-dollar-as-fed-rate-hike-bets-lift-greenback/article71822098.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [RED 6.84] usd_inr ↓
- usd_inr [FX]: last 92.01, z20 -1.84, zc -0.52, resid-z -0.78 [quiet], 1d -0.19%, 20d range extreme; |z20|=1.84
- **Mechanism**: usd_inr ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.546 via usd_inr, z -0.09, quiet); dyn_tataelxsi_ns (rho -0.476 via usd_inr, z -1.65, reacted); dyn_justdial_bo (rho -0.378 via usd_inr, z 0.6, quiet)
- Watch next: nifty_it (inverse) — not yet - watch; rho -0.546 vs usd_inr
- **India receivers**: nifty_it (rho -0.546, z -0.09); dyn_tataelxsi_ns (rho -0.476, z -1.65); dyn_justdial_bo (rho -0.378, z 0.6)
- Source: Rupee sheds 12 paise to settle at 92.11 against US dollar — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-sheds-12-paise-to-settle-at-92-11-against-us-dollar/articleshow/136788176.cms
- Source: Rupee trips to 92.09 against US dollar as Fed rate hike bets lift greenback — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/forex/rupee-trips-to-9209-against-us-dollar-as-fed-rate-hike-bets-lift-greenback/article71822098.ece
- Source: Rupee falls by 11 paise to 92.10 against US dollar in early trade — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-falls-by-11-paise-to-92-10-against-us-dollar-in-early-trade/articleshow/136778000.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [AMBER 6.81] cross-asset · 3 series ↓
- gold_silver_ratio [DERIVED]: last 86.06, z20 0.50, zc n/a, resid-z n/a [quiet], 1d -0.07%, GSR>85 (extreme high); 1y-pct=97
- comex_copper [COMMODITIES]: last 5.43, z20 -0.40, zc 0.07, resid-z 1.83 [unexplained], 1d 0.15%, 1y-pct=3
- comex_silver [COMMODITIES]: last 42.88, z20 -0.26, zc 0.03, resid-z 1.27 [quiet], 1d 0.09%, 1y-pct=3
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.595 via comex_silver, z -0.77, quiet); nifty_metal (rho 0.488 via comex_silver, z -1.19, reacted)
- Watch next: comex_gold (inverse) — not yet - watch; rho -0.649 vs gold_silver_ratio, historically leads by 4d
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.595 vs comex_silver, historically leads by 4d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.524 vs gold_silver_ratio, historically leads by 5d
- **India receivers**: dyn_muthootfin_ns (rho 0.595, z -0.77); nifty_metal (rho 0.488, z -1.19)
- Source: Gold, silver extend slide: Four developments investors need to watch — Mint Markets, 2026-12-16. https://www.livemint.com/market/commodities/gold-silver-extend-slide-four-developments-investors-need-to-watch-11797445247464.html
- Source: Two battered silver miners are joining forces in a $2.6 billion deal. Here’s what it means for the beaten-down metal. — MarketWatch Top, 2026-12-16. https://www.marketwatch.com/story/two-battered-silver-miners-are-joining-forces-in-a-2-6-billion-deal-heres-what-it-means-for-the-beaten-down-metal-ab6c102d?mod=mw_rss_topstories
- Source: Gold, silver prices tank 30% from all-time peak in 2026, but Indian gold ETFs buck the global trend. Here’s why — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/stocks/news/gold-silver-prices-tank-30-from-all-time-peak-in-2026-but-indian-gold-etfs-buck-the-global-trend-heres-why/slideshow/136791230.cms
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.22), 2025-10-31 (d=0.34)

### [AMBER 5.81] cross-asset · 3 series ↓
- dyn_coin [EQUITIES]: last 86.60, z20 -2.49, zc -0.86, resid-z -0.05 [quiet], 1d -4.10%, |z20|=2.49; 1y-pct=0
- eth_usd [CRYPTO]: last 1388.89, z20 -1.08, zc 0.70, resid-z -0.95 [quiet], 1d 2.67%, 1y-pct=2
- btc_usd [CRYPTO]: last 44875.64, z20 -1.06, zc 0.94, resid-z -0.44 [quiet], 1d 2.36%, 1y-pct=1
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-30 (z-distance 0.16).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.596 vs dyn_coin, historically leads by 1d
- Watch next: vix (inverse) — not yet - watch; rho -0.584 vs dyn_coin, historically leads by 2d
- Source: Global Market Today: Asian stocks rise as AI optimism builds, oil gains — ET Markets, 2026-12-17. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-rise-as-ai-optimism-builds-oil-gains/articleshow/136805883.cms
- Source: GOLD GAINS AS BITCOIN CRASHES, BUT CITI QUESTIONS ITS HEDGE VALUE Bitcoin plunged roughly 33% following warnings about quantum-computing risks to blockchain encryption, while gold gained 5%, according to Citi. Strategist Kenny Hu says gold can benefit from crypto-specific selloffs, but the historica — DeItaone, 2026-12-16. https://t.me/walter_bloomberg/39857
- Source: BITCOIN SLIDES AS ODDS OF A DROP BELOW $40K SURGE Bitcoin fell 3.9% to $43,455 amid mounting expectations of further Fed rate hikes and persistent ETF outflows. Prediction market odds of Bitcoin falling below $40,000: 🔸 By December 20 — 34% 🔸 By December 27 — 48% 🔸 By January 3, 2027 — 56% US spot B — DeItaone, 2026-12-16. https://t.me/walter_bloomberg/39844
- Historical analogues: 2025-10-30 (d=0.16), 2025-12-29 (d=0.29), 2025-10-23 (d=0.29)

### [RED 5.21] dyn_4417_t ↓
- dyn_4417_t [EQUITIES]: last 8400.00, z20 -3.21, zc -0.22, resid-z 0.26 [quiet], 1d -0.71%, |z20|=3.21
- **Mechanism**: dyn_4417_t ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Nifty prediction for tomorrow, December 17: Experts turn cautious as index tests 20-DEMA; 25,500 make-or-break level — Mint Markets, 2026-12-16. https://www.livemint.com/market/stock-market-news/nifty-prediction-for-tomorrow-december-17-experts-turn-cautious-25-500-make-or-break-level-rsi-below-60-11797426441568.html
- Source: Gold, silver, copper prices forecast 2027: Why metals fell in 2026? Likely to remain volatile? Experts' views — Mint Markets, 2026-12-16. https://www.livemint.com/market/commodities/gold-silver-copper-prices-forecast-2027-why-metals-fell-in-2026-likely-to-remain-volatile-experts-views-11797409776719.html
- Source: How PC Jeweller shares jumped 5% after falling 15% in 5 sessions | Technical experts decode what lies ahead | Targets — Mint Markets, 2026-12-16. https://www.livemint.com/market/stock-market-news/how-pc-jeweller-shares-jumped-5-after-falling-15-in-5-sessions-technical-experts-decode-what-lies-ahead-targets-11797397806069.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [AMBER 5.05] equities · 2 series ↓
- dyn_adanient_bo [EQUITIES]: last 2422.85, z20 -2.22, zc -0.42, resid-z 0.26 [quiet], 1d -0.75%, |z20|=2.22
- dyn_jiofin_bo [EQUITIES]: last 211.50, z20 -1.58, zc -0.28, resid-z 0.73 [quiet], 1d -0.40%, 1y-pct=3
- **Mechanism**: equities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.787 via dyn_jiofin_bo, z -0.47, quiet); nifty_metal (rho 0.716 via dyn_adanient_bo, z -1.19, reacted); nifty_50 (rho 0.663 via dyn_jiofin_bo, z -0.42, quiet); nifty_fmcg (rho 0.597 via dyn_adanient_bo, z -0.55, quiet); dyn_muthootfin_ns (rho 0.59 via dyn_jiofin_bo, z -0.77, quiet)
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.587 vs dyn_adanient_bo, historically leads by 5d
- Watch next: nifty_50 (co-move) — not yet - watch; rho 0.542 vs dyn_adanient_bo, historically leads by 3d
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.66 vs dyn_adanient_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.597 vs dyn_adanient_bo
- Watch next: dyn_tatatech_ns (co-move) — not yet - watch; rho 0.536 vs dyn_jiofin_bo
- **India receivers**: nifty_midcap_100 (rho 0.787, z -0.47); nifty_metal (rho 0.716, z -1.19); nifty_50 (rho 0.663, z -0.42); nifty_fmcg (rho 0.597, z -0.55)
- Source: SEBI expands framework for Electronic Gold Receipts and vaulting services — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/sebi-expands-framework-for-electronic-gold-receipts-and-vaulting-services/article71823471.ece
- Source: TSLA - TESLA SEEKS CALIFORNIA APPROVAL FOR DRIVERLESS ROBOTAXI TESTING Tesla has applied for a permit to test fully driverless vehicles in California, Bloomberg reports. The application is under review by the state's DMV and represents a major step toward launching autonomous ride-hailing services i — DeItaone, 2026-12-16. https://t.me/walter_bloomberg/39853
- Source: U.S. S&P GLOBAL DECEMBER FLASH COMPOSITE PMI AT 51.3 (VS 53.7 IN NOVEMBER) U.S. S&P GLOBAL DECEMBER FLASH SERVICES PMI AT 51.7 (FORECAST 54.4) U.S. S&P GLOBAL DECEMBER FLASH MANUFACTURING PMI AT 52.2 (FORECAST 54.0) — DeItaone, 2026-12-16. https://t.me/walter_bloomberg/39842
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.23), 2026-01-05 (d=0.29)

### [AMBER 4.54] rates · 2 series ↓
- ust_10y [RATES]: last 4.84, z20 -1.71, zc -0.37, resid-z 0.38 [quiet], 1d -0.41%, |z20|=1.71
- ust_30y [RATES]: last 5.24, z20 -1.62, zc 0.00, resid-z 0.58 [quiet], 1d 0.00%, |z20|=1.62
- **Mechanism**: rates · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: eur_inr (rho 0.37 via ust_30y, z -1.28, reacted)
- Watch next: dyn_bond (inverse) — not yet - watch; rho -0.928 vs ust_10y
- Watch next: kospi (co-move) — not yet - watch; rho 0.571 vs ust_10y, historically leads by 1d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.528 vs ust_10y
- **India receivers**: eur_inr (rho 0.37, z -1.28)
- Source: India 10-year bond yield at 3-week low on lower oil prices, steady Treasury yields — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/bonds/india-10-year-bond-yield-at-3-week-low-on-lower-oil-prices-steady-treasury-yields/articleshow/136759062.cms
- Source: Rupee reclaims 92 mark, bond yields ease on US trade deal optimism — BusinessLine Mkts, 2026-12-15. https://www.thehindubusinessline.com/markets/forex/rupee-reclaims-92-mark-bond-yields-ease-on-us-trade-deal-optimism/article71816573.ece
- Source: Indian benchmark bond yield drops to 3-week low on easing oil, Treasury yields — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/bonds/indian-benchmark-bond-yield-drops-to-3-week-low-on-easing-oil-treasury-yields/articleshow/136746786.cms
- Historical analogues: 2026-05-22 (d=0.0), 2026-03-30 (d=0.11), 2025-05-16 (d=0.19)

## Watchlist (below surfacing floor)
dyn_tech ↑ (4.5), dyn_lth ↓ (4.32), fx · 3 series ↓ (4.27), dyn_mu ↑ (4.18), usd_cny ↑ (4.17), dyn_2545_tw ↓ (3.74), sofr ↑ (2.87), indices · 2 series ↓ (2.72), dyn_aplapollo_ns ↓ (2.46), dyn_indianb_ns ↓ (2.38), hang_seng ↓ (2.36), comex_gold ↑ (2.05)

## India macro
- nifty_50: 25651.2500 (1d -0.96%, z20 -0.42, flag none)
- nifty_midcap_100: 61860.0508 (1d -0.89%, z20 -0.47, flag none)
- usd_inr: 92.0100 (1d -0.19%, z20 -1.84, flag red)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4116 (1d 0.07%, z20 0.00, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-1d · Kharif sowing data T-1d · IMD weekly rainfall T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 83.9 — "Stock recommendations for 17 December from MarketSmith India"
- INOXINDIA.NS (INOX INDIA LIMITED) score 78.7 — "Stock recommendations for 17 December from MarketSmith India"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 78.4 — "Stock recommendations for 17 December from MarketSmith India"
- INDIANB.NS (INDIAN BANK) score 55.7 — "OPENAI FACES BANK RESISTANCE AS IT SEEKS MORE CREDIT AHEAD OF IPO OpenAI is facing pushbac"
- BAC (Bank of America Corporation) score 48.0 — "OPENAI FACES BANK RESISTANCE AS IT SEEKS MORE CREDIT AHEAD OF IPO OpenAI is facing pushbac"
- HDB (HDFC Bank Limited) score 43.5 — "OPENAI FACES BANK RESISTANCE AS IT SEEKS MORE CREDIT AHEAD OF IPO OpenAI is facing pushbac"
- IDBI.NS (IDBI BANK LIMITED) score 42.2 — "OPENAI FACES BANK RESISTANCE AS IT SEEKS MORE CREDIT AHEAD OF IPO OpenAI is facing pushbac"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 42.2 — "OPENAI FACES BANK RESISTANCE AS IT SEEKS MORE CREDIT AHEAD OF IPO OpenAI is facing pushbac"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 42.2 — "OPENAI FACES BANK RESISTANCE AS IT SEEKS MORE CREDIT AHEAD OF IPO OpenAI is facing pushbac"
- TGT (Target Corporation) score 35.7 — "U.S. JUSTICE DEPARTMENT TARGETED IN MASSIVE AI-POWERED CYBERATTACK Hackers reportedly comp"
- OHI (Omega Healthcare Investors, In) score 33.6 — "India's 2027 IPO queue: Five big names investors will be watching"
- TECHM.NS (TECH MAHINDRA LIMITED) score 32.8 — "India Tech’s Widest Lead in Asia Since 2000 Faces Accenture Test"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 31.8 — "India Tech’s Widest Lead in Asia Since 2000 Faces Accenture Test"
- TECH (Bio-Techne Corp) score 31.8 — "India Tech’s Widest Lead in Asia Since 2000 Faces Accenture Test"
- CHKP (Check Point Software Technolog) score 31.0 — "China’s food safety under fire after diseased pork reportedly clears checks"
- 301077.SZ (CHINASTARS) score 29.0 — "Why China’s $4bn Push Into the World’s Largest Gas Field Isn’t Paying Off"
- BLLN (BillionToOne, Inc.) score 26.5 — "OPENAI FACES BANK RESISTANCE AS IT SEEKS MORE CREDIT AHEAD OF IPO OpenAI is facing pushbac"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 24.0 — "FED'S BOWMAN: IMPORTANT TO WATCH CONDITIONS BEFORE HIKING AGAIN *BOWMAN: IMPORTANT TO GIVE"
- NVDA (NVIDIA Corporation) score 21.6 — "SENATOR WARREN: NVIDIA CHIPS POTENTIALLY WENT TO CHINESE MILITARY"
- LTH (Life Time Group Holdings, Inc.) score 21.2 — "U.S. BUSINESS ACTIVITY SLUMPS AS FACTORY OUTPUT CONTRACTS AND INFLATION PRESSURES RISE U.S"
- COIN (Coinbase Global, Inc.) score 19.8 — "Global Market Today: Asian stocks rise as AI optimism builds, oil gains"
- BOND (PIMCO Active Bond Exchange-Tra) score 19.5 — "What, me worry? Sovereign gold bond buyers sit pretty as gold cools"
- JIOFIN.BO (Jio Financial Services Limited) score 19.0 — "TSLA - TESLA SEEKS CALIFORNIA APPROVAL FOR DRIVERLESS ROBOTAXI TESTING Tesla has applied f"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 13.2 — "Auto stocks: Buy, hold or sell? Kotak revises targets for TVS Motor, Hero MotoCorp and Baj"
- TATASTEEL.BO (TATA STEEL LTD.) score 11.3 — "Tata Motors PV shares in focus as company to invest  ₹4,000 crore in new plant; stock down"
- JUSTDIAL.BO (JUST DIAL LTD.) score 10.2 — "U.S. JUSTICE DEPARTMENT TARGETED IN MASSIVE AI-POWERED CYBERATTACK Hackers reportedly comp"
- GLO.PA (GL Events) score 10.0 — "Zen Technologies shares: Why Elara Capital sees 36% more upside in multibagger stock even "
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.0 — "Nifty prediction for tomorrow, December 17: Experts turn cautious as index tests 20-DEMA; "
- TATAELXSI.NS (TATA ELXSI LIMITED) score 8.8 — "Tata Motors PV shares in focus as company to invest  ₹4,000 crore in new plant; stock down"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 8.8 — "Tata Motors PV shares in focus as company to invest  ₹4,000 crore in new plant; stock down"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 8.8 — "InCred Holdings end with 8.5% listing gain, Veritas Finance falls 11%"
- TSLA (Tesla, Inc.) score 7.1 — "TESLA SEEKS DRIVERLESS VEHICLE TESTING PERMIT IN CALIFORNIA"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 6.4 — "Nvidia shares down 45% since affair row! How Jensen Huang's new revelations, China chip ha"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.8 — "FED'S BOWMAN: SUPPORTED LAST WEEK'S RATE HIKE"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 5.1 — "Adani Ports, BEL among Motilal Oswal’s top 10 least attractive stocks. Do you own any?"
- MU (Micron Technology, Inc.) score 4.8 — "AAPL $MU - APPLE AND MICRON ANNOUNCE $8.5 BILLION U.S. MEMORY CHIP PARTNERSHIP Apple and M"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 3.0 — "GOLDMAN, APOLLO WEIGH $17 BILLION CHIP DEBT DEAL FOR ANTHROPIC"
- MS (Morgan Stanley) score 2.8 — "JP Morgan, Jefferies cut S&P 500 targets as AI risks and Fed uncertainty cloud outlook"
- ETERNAL.NS (ETERNAL LIMITED) score 2.3 — "Bharat Forge, Eternal among the latest stock holdings of Government of Singapore. Check th"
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