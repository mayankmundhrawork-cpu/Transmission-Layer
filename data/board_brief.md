# Transmission Layer — board brief · 2026-12-18 00:51Z

data as of **2026-12-18** · 97 series · 5 red / 30 amber · 8 events surfaced (22 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.667, 7d in regime; vol-pct None, breadth-off 0.667, Markov P(high-vol) 0.999)
- [INVERTED] **safe_haven_gold** — corr20 -0.4, corr60 -0.25, last shift 2026-10-28. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-01-29. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.51, corr60 0.21, last shift 2026-09-21. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.16, corr60 -0.04, last shift 2026-10-22. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.91, corr60 -0.88, last shift 2026-10-23. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.12, corr60 0.01, last shift 2026-10-15. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.08, corr60 0.01, last shift 2026-08-17. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.5, corr60 0.43, last shift 2026-10-28. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 0.00017683457040162942)
- **SETUP** dow_jones → asx_200: leads 1d (ccf 0.609, β 0.5, p 0.0); driver zc 1.86 → expected 1.112%. Type hit-rate 0.821 (n=1789).
- **SETUP** sp500 → asx_200: leads 1d (ccf 0.569, β 0.4341, p 0.0); driver zc 2.45 → expected 1.394%. Type hit-rate 0.821 (n=1789).
- **SETUP** nasdaq_100 → nikkei_225: leads 1d (ccf 0.567, β 0.6599, p 0.0); driver zc 2.39 → expected 2.912%. Type hit-rate 0.821 (n=1789).
- **SETUP** sp500 → nikkei_225: leads 1d (ccf 0.559, β 0.8879, p 0.0); driver zc 2.45 → expected 2.851%. Type hit-rate 0.821 (n=1789).
- **SETUP** sp500 → usd_mxn: leads 1d (ccf -0.473, β -0.2658, p 0.0); driver zc 2.45 → expected -0.853%. Type hit-rate 0.821 (n=1789).
- **SETUP** nasdaq_100 → usd_mxn: leads 1d (ccf -0.442, β -0.1812, p 0.0); driver zc 2.39 → expected -0.8%. Type hit-rate 0.821 (n=1789).
- **SETUP** nasdaq_100 → kospi: leads 1d (ccf 0.425, β 0.7497, p 0.0); driver zc 2.39 → expected 3.308%. Type hit-rate 0.821 (n=1789).
- **SETUP** dyn_nvda → nikkei_225: leads 1d (ccf 0.416, β 0.2431, p 0.0); driver zc 2.88 → expected 2.897%. Type hit-rate 0.821 (n=1789).
- **SETUP** russell_2000 → kospi: leads 1d (ccf 0.386, β 0.7502, p 0.0); driver zc 1.79 → expected 1.768%. Type hit-rate 0.821 (n=1789).
- **SETUP** vix → kospi: leads 1d (ccf -0.379, β -0.1077, p 0.0); driver zc -1.55 → expected 1.532%. Type hit-rate 0.821 (n=1789).
- **SETUP** sp500 → kospi: leads 1d (ccf 0.375, β 0.8996, p 0.0); driver zc 2.45 → expected 2.889%. Type hit-rate 0.821 (n=1789).
- **SETUP** sp500 → india_vix: leads 1d (ccf -0.363, β -2.286, p 0.00698); driver zc 2.45 → expected -7.341%. Type hit-rate 0.821 (n=1789).
- **SETUP** russell_2000 → nifty_metal: leads 1d (ccf 0.317, β 0.3575, p 3e-05); driver zc 1.79 → expected 0.842%. Type hit-rate 0.821 (n=1789).
- **SETUP** russell_2000 → hang_seng: leads 1d (ccf 0.284, β 0.269, p 0.0); driver zc 1.79 → expected 0.634%. Type hit-rate 0.821 (n=1789).
- **SETUP** dow_jones → hang_seng: leads 1d (ccf 0.278, β 0.3614, p 0.0); driver zc 1.86 → expected 0.804%. Type hit-rate 0.821 (n=1789).
- **SETUP** sp500 → nifty_midcap_100: leads 1d (ccf 0.273, β 0.3127, p 1e-05); driver zc 2.45 → expected 1.004%. Type hit-rate 0.821 (n=1789).
- **SETUP** nasdaq_100 → nifty_midcap_100: leads 1d (ccf 0.258, β 0.212, p 2e-05); driver zc 2.39 → expected 0.936%. Type hit-rate 0.821 (n=1789).
- Track record · residual_reversion: hit-rate **0.506** (n=1193) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.821** (n=1789) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.556** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 6.28] dyn_inoxindia_ns ↑
- dyn_inoxindia_ns [EQUITIES]: last 2686.40, z20 4.28, zc 4.52, resid-z 3.75 [unexplained], 1d 12.67%, |z20|=4.28; 1y-pct=100
- **Mechanism**: dyn_inoxindia_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.388 via dyn_inoxindia_ns, z 1.03, reacted)
- **India receivers**: midcap_largecap_ratio (rho 0.388, z 1.03)
- Source: Multibagger stock INOX India share price jumps 13%, hits 52-week high; will rally continue after 140% gains in 2026? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/multibagger-stock-inox-india-share-price-jumps-13-hits-52-week-high-will-rally-continue-after-140-gains-in-2026-11797490728570.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-18 (d=0.04), 2025-06-30 (d=0.07)

### [AMBER 5.84] cross-asset · 2 series ↑
- comex_gold [COMMODITIES]: last 3707.50, z20 0.27, zc -0.00, resid-z -1.01 [quiet], 1d -0.00%, 1y-pct=5
- gold_silver_ratio [DERIVED]: last 85.39, z20 -0.01, zc n/a, resid-z n/a [quiet], 1d -0.04%, GSR>85 (extreme high); 1y-pct=96
- **Mechanism**: cross-asset · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.565 via comex_gold, z -1.36, reacted); nifty_metal (rho 0.422 via comex_gold, z -1.34, reacted)
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.917 vs comex_gold
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.614 vs comex_gold, historically leads by 1d
- Watch next: cac_40 (co-move) — not yet - watch; rho 0.565 vs comex_gold, historically leads by 4d
- Watch next: dax (co-move) — not yet - watch; rho 0.608 vs comex_gold
- Watch next: stoxx_50 (co-move) — not yet - watch; rho 0.604 vs comex_gold
- **India receivers**: dyn_muthootfin_ns (rho 0.565, z -1.36); nifty_metal (rho 0.422, z -1.34)
- Source: Gold rises from two-week low as dollar eases, Fed outlook caps gains — Mint Markets, 2026-12-17. https://www.livemint.com/market/gold-rises-from-two-week-low-as-dollar-eases-fed-outlook-caps-gains-11797534571719.html
- Source: Gold, silver outlook December 2026: Bullion rebounds as dollar rally stalls - Can precious metals end the year in green? — Mint Markets, 2026-12-17. https://www.livemint.com/market/commodities/gold-silver-outlook-december-2026-bullion-rebounds-as-dollar-rally-stalls-can-precious-metals-end-the-year-in-green-11797506736258.html
- Source: Gold ETF inflows in India: November flows hit $1 billion, highest since January; should you invest in yellow metal now? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/gold-etf-inflows-in-india-november-flows-hit-1-billion-highest-since-january-should-you-invest-in-yellow-metal-now-11797504670574.html
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.23), 2025-08-19 (d=0.34)

### [RED 5.06] dyn_mu ↑
- dyn_mu [EQUITIES]: last 862.47, z20 3.06, zc 1.22, resid-z 0.30 [quiet], 1d 7.57%, |z20|=3.06
- **Mechanism**: dyn_mu ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Micron’s days of blowout earnings forecasts may be in the past, and its stock is feeling the pressure — MarketWatch Top, 2026-12-18. https://www.marketwatch.com/story/microns-days-of-blowout-earnings-forecasts-may-be-in-the-past-and-its-stock-is-feeling-the-pressure-b0bd523f?mod=mw_rss_topstories
- Source: Why AMD and Broadcom are among Wells Fargo’s top chip stocks for next year — but Micron isn’t — MarketWatch Top, 2026-12-17. https://www.marketwatch.com/story/why-amd-and-broadcom-are-among-wells-fargos-top-chip-stocks-for-next-year-but-micron-isnt-d9cadfe7?mod=mw_rss_topstories
- Source: US Stock Market Today: Nasdaq futures jump 2% as AI rally lifts sentiment; Nvidia gains 5%, Micron results in focus — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/us-stock-market-today-nasdaq-futures-jump-2-as-ai-rally-lifts-sentiment-nvidia-gains-5-micron-results-in-focus-11797501637645.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-22 (d=0.01), 2025-05-01 (d=0.05)

### [AMBER 5.0] equities · 2 series ↓
- dyn_adanient_bo [EQUITIES]: last 2403.00, z20 -2.17, zc -0.44, resid-z -0.22 [quiet], 1d -0.76%, |z20|=2.17
- dyn_jiofin_bo [EQUITIES]: last 210.70, z20 -1.59, zc -0.02, resid-z 0.22 [quiet], 1d -0.02%, 1y-pct=2
- **Mechanism**: equities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.786 via dyn_jiofin_bo, z 0.08, quiet); nifty_metal (rho 0.72 via dyn_adanient_bo, z -1.34, reacted); nifty_50 (rho 0.665 via dyn_jiofin_bo, z -0.46, quiet); dyn_muthootfin_ns (rho 0.635 via dyn_jiofin_bo, z -1.36, reacted); nifty_fmcg (rho 0.603 via dyn_adanient_bo, z -0.31, quiet)
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.665 vs dyn_adanient_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.603 vs dyn_adanient_bo
- Watch next: nifty_50 (co-move) — not yet - watch; rho 0.548 vs dyn_adanient_bo
- **India receivers**: nifty_midcap_100 (rho 0.786, z 0.08); nifty_metal (rho 0.72, z -1.34); nifty_50 (rho 0.665, z -0.46); dyn_muthootfin_ns (rho 0.635, z -1.36)
- Source: HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock picks for 2027; check full list — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/hdfc-bank-airtel-eternal-groww-adani-energy-and-more-jefferies-reveals-top-10-stock-picks-for-2027-check-full-list-11797486230319.html
- Source: Rs 1.17 lakh crore wipeout! TCS, Adani Green, among top 10 biggest wealth eroders in 5 years — ET Markets, 2026-12-17. https://economictimes.indiatimes.com/markets/stocks/news/rs-1-17-lakh-crore-wipeout-tcs-adani-green-among-top-10-biggest-wealth-eroders-in-5-years/slideshow/136809731.cms
- Source: SEBI expands framework for Electronic Gold Receipts and vaulting services — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/sebi-expands-framework-for-electronic-gold-receipts-and-vaulting-services/article71823471.ece
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.23), 2026-01-05 (d=0.29)

### [AMBER 4.91] cross-asset · 4 series ↓
- dyn_coin [EQUITIES]: last 92.90, z20 -1.25, zc 1.54, resid-z -1.43 [moved], 1d 7.31%, 1y-pct=1
- btc_usd [CRYPTO]: last 45099.81, z20 -0.95, zc -0.57, resid-z -0.61 [quiet], 1d -1.79%, 1y-pct=1
- eth_usd [CRYPTO]: last 1445.92, z20 -0.59, zc -0.60, resid-z 0.90 [quiet], 1d -2.88%, 1y-pct=3
- dyn_nvda [EQUITIES]: last 137.97, z20 -0.17, zc 2.88, resid-z -0.18 [priced], 1d 11.92%, 1y-pct=4
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-04-02 (z-distance 0.32).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.661 vs dyn_coin, historically leads by 1d
- Watch next: dyn_bac (co-move) — not yet - watch; rho 0.618 vs dyn_coin, historically leads by 2d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.604 vs dyn_coin, historically leads by 2d
- Watch next: vix (inverse) — not yet - watch; rho -0.603 vs dyn_coin, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.672 vs dyn_coin
- Source: Jacky Liang murder case, G20 deals, Nvidia probe: 7 US-China relations reads — SCMP Economy, 2026-12-17. https://www.scmp.com/news/china/diplomacy/article/3378535/jacky-liang-murder-case-g20-deals-nvidia-probe-7-us-china-relations-reads
- Source: Nvidia’s stock books its biggest gain since the day of Jensen Huang’s return as CEO — MarketWatch Top, 2026-12-17. https://www.marketwatch.com/story/nvidias-stock-is-on-track-for-its-biggest-gain-since-the-day-of-jensen-huangs-return-759828c6?mod=mw_rss_topstories
- Source: JENSEN HUANG EXIT ODDS COLLAPSE AS NVIDIA SURGES 12% Following Howard Lutnick's hearing, prediction market odds of Jensen Huang leaving as Nvidia CEO before 2028 have plunged from 55% yesterday to 41%. Meanwhile, Nvidia shares are soaring 12% on the day, as leadership concerns appear to ease. — DeItaone, 2026-12-17. https://t.me/walter_bloomberg/39925
- Historical analogues: 2026-04-02 (d=0.32), 2025-12-31 (d=0.41), 2025-10-23 (d=0.45)

### [RED 4.7] dyn_4417_t ↓
- dyn_4417_t [EQUITIES]: last 8390.00, z20 -2.70, zc 0.00, resid-z -0.43 [quiet], 1d 0.00%, |z20|=2.70
- **Mechanism**: dyn_4417_t ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: PVR Inox shares: Up 81% in 6 months - Can Avengers: Doomsday, Dune: Part Three, King fuel next rally? Experts decode — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/pvr-inox-shares-up-81-in-6-months-can-avengers-doomsday-dune-part-three-king-fuel-next-rally-experts-decode-11797516339276.html
- Source: Nifty prediction for tomorrow, 18 December: Experts eye recovery above 25,800; check support, resistance levels — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/nifty-prediction-for-tomorrow-18-december-experts-eye-recovery-above-25-800-check-support-resistance-levels-11797517098932.html
- Source: Unichem Labs share price jumps 13% as USFDA gives VAI status to Goa plant; experts see further upside | Check key levels — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/unichem-labs-share-price-jumps-13-as-usfda-gives-vai-status-to-goa-plant-experts-see-further-upside-check-key-levels-11797484037580.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Stocks surge, Nasdaq jumps nearly 4% as tech rally heats up — Mint Markets, 2026-12-17. https://www.livemint.com/market/stocks-surge-nasdaq-jumps-nearly-4-as-tech-rally-heats-up-11797537541169.html
- Source: US Stock Market Highlights: Nasdaq rockets 4%, S&P 3% as tech leads market rebound — ET Markets, 2026-12-17. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/stock-market-live-updates-dow-jones-nasdaq-sp-500-accenture-micron-nvidia-broadcom-intel-amd-chip-earnings-wall-street-futures-treasury-yield-fed-rate-hike-jobless-claims-housing-data-brent-oil-price-news-17th-december-2026/liveblog/136823094.cms
- Source: Sensex, Nifty open lower despite global tech rebound — BusinessLine Mkts, 2026-12-17. https://www.thehindubusinessline.com/markets/sensex-nifty-open-lower-despite-global-tech-rebound/article71825585.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.14] dyn_lth ↓
- dyn_lth [EQUITIES]: last 42.91, z20 -2.14, zc -0.34, resid-z -0.16 [quiet], 1d -0.74%, |z20|=2.14
- **Mechanism**: dyn_lth ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_adanient_bo (rho 0.426 via dyn_lth, z -2.17, reacted)
- Watch next: dyn_ohi (co-move) — not yet - watch; rho 0.655 vs dyn_lth, historically leads by 3d
- **India receivers**: dyn_adanient_bo (rho 0.426, z -2.17)
- Source: For the first time since the 1930s, more people left the U.S. than moved here. Here’s what it means for Social Security. — MarketWatch Top, 2026-12-17. https://www.marketwatch.com/story/census-data-flashes-a-warning-for-social-security-and-healthcare-ac8d193e?mod=mw_rss_topstories
- Source: Groww, Motilal Oswal and Angel One shares: 360 ONE Capital sees up to 23% returns in broking stocks. Right time to buy? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/groww-motilal-oswal-and-angel-one-shares-360-one-capital-sees-up-to-23-returns-in-broking-stocks-right-time-to-buy-11797503829195.html
- Source: For the first time since 1941, the S&P 500 is on pace to book losses in each of the final four months of a year — MarketWatch Top, 2026-12-16. https://www.marketwatch.com/story/for-the-first-time-since-1941-the-s-p-500-is-on-pace-to-book-losses-in-each-of-the-final-four-months-of-a-year-55e93c38?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-17 (d=0.02), 2025-12-31 (d=0.02)

## Watchlist (below surfacing floor)
dyn_2545_tw ↓ (4.02), dyn_acn ↓ (4.0), dyn_eternal_ns ↑ (3.81), dxy ↑ (3.62), fx · 3 series ↓ (3.45), dyn_muthootfin_ns ↓ (3.36), dyn_atherenerg_ns ↑ (3.3), rates · 2 series ↑ (3.26), dyn_bac ↓ (2.61), usd_cny ↑ (2.5), sofr ↑ (2.09), hang_seng ↓ (2.07)

## India macro
- nifty_50: 25662.5508 (1d -0.02%, z20 -0.46, flag none)
- nifty_midcap_100: 62135.6484 (1d 0.45%, z20 0.08, flag none)
- usd_inr: 92.0952 (1d 0.09%, z20 -1.48, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4213 (1d 0.46%, z20 1.03, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-0d · Kharif sowing data T-0d · IMD weekly rainfall T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 95.2 — "Stock recommendations for 18 December from MarketSmith India"
- INOXINDIA.NS (INOX INDIA LIMITED) score 90.1 — "Stock recommendations for 18 December from MarketSmith India"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 89.0 — "Stock recommendations for 18 December from MarketSmith India"
- INDIANB.NS (INDIAN BANK) score 61.9 — "Federal Reserve Board invites comment on proposal to update more than 20 fixed-dollar thre"
- BAC (Bank of America Corporation) score 54.2 — "Move over, Wegovy. Americans will have a new weight-loss shot to choose from."
- HDB (HDFC Bank Limited) score 50.3 — "Federal Reserve Board invites comment on proposal to update more than 20 fixed-dollar thre"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 48.4 — "Federal Reserve Board invites comment on proposal to update more than 20 fixed-dollar thre"
- IDBI.NS (IDBI BANK LIMITED) score 47.5 — "Federal Reserve Board invites comment on proposal to update more than 20 fixed-dollar thre"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 47.5 — "Federal Reserve Board invites comment on proposal to update more than 20 fixed-dollar thre"
- TGT (Target Corporation) score 35.7 — "This smallcap textile stock rallies 75% in 2026 so far, PL Capital sees 23% upside - Shoul"
- CHKP (Check Point Software Technolog) score 34.7 — "Bitcoin and memecoins among 5 asset categories investors choose as their first investment."
- TECHM.NS (TECH MAHINDRA LIMITED) score 34.5 — "US Stock Market Highlights: Nasdaq rockets 4%, S&P 3% as tech leads market rebound"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 33.7 — "US Stock Market Highlights: Nasdaq rockets 4%, S&P 3% as tech leads market rebound"
- TECH (Bio-Techne Corp) score 33.7 — "US Stock Market Highlights: Nasdaq rockets 4%, S&P 3% as tech leads market rebound"
- OHI (Omega Healthcare Investors, In) score 33.3 — "Paytm shares in focus: Allahabad HC stays  ₹704 crore GST demand against subsidiary; here'"
- BLLN (BillionToOne, Inc.) score 30.5 — "Britain Reverses Course on Carbon Capture, Redirects $26 Billion to Housing"
- 301077.SZ (CHINASTARS) score 29.9 — "Jacky Liang murder case, G20 deals, Nvidia probe: 7 US-China relations reads"
- NVDA (NVIDIA Corporation) score 25.8 — "JENSEN HUANG EXIT ODDS COLLAPSE AS NVIDIA SURGES 12% Following Howard Lutnick's hearing, p"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 24.8 — "Britain’s Five-Day Gas Buffer Leaves It Exposed to a Winter Energy Shock"
- LTH (Life Time Group Holdings, Inc.) score 20.7 — "For the first time since the 1930s, more people left the U.S. than moved here. Here’s what"
- COIN (Coinbase Global, Inc.) score 18.6 — "Global seaborne diesel exports recovered in October"
- BOND (PIMCO Active Bond Exchange-Tra) score 17.4 — "India bonds slip as Brent surges 5.5% in two sessions, fans inflation worries"
- JIOFIN.BO (Jio Financial Services Limited) score 16.1 — "Stocks to Watch, Dec 17: Hindalco, Nippon Life, Jio Financial"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 12.4 — "Gold rates fluctuations impact: IIFL Finance vs Muthoot vs Manappuram shares - JPMorgan wa"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 11.9 — "JENSEN HUANG EXIT ODDS COLLAPSE AS NVIDIA SURGES 12% Following Howard Lutnick's hearing, p"
- TATASTEEL.BO (TATA STEEL LTD.) score 10.8 — "Small-cap stock under  ₹100 Jai Balaji shares gain 31% in 2 days on  ₹10,000 cr Maharashtr"
- GLO.PA (GL Events) score 10.7 — "Accenture reports $19.44 billion quarterly revenue, beats estimates on consulting demand"
- JUSTDIAL.BO (JUST DIAL LTD.) score 10.1 — "Chip stocks just entered a new bull market. Here’s what history says could happen next."
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.0 — "Nifty prediction for tomorrow, 18 December: Experts eye recovery above 25,800; check suppo"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 7.9 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 7.9 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 7.9 — "Gold rates fluctuations impact: IIFL Finance vs Muthoot vs Manappuram shares - JPMorgan wa"
- MU (Micron Technology, Inc.) score 7.5 — "Micron’s days of blowout earnings forecasts may be in the past, and its stock is feeling t"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 5.9 — "Rs 1.17 lakh crore wipeout! TCS, Adani Green, among top 10 biggest wealth eroders in 5 yea"
- TSLA (Tesla, Inc.) score 5.7 — "TESLA SEEKS DRIVERLESS VEHICLE TESTING PERMIT IN CALIFORNIA"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.6 — "Multibagger Voltamp Transformers shares to be in focus after  ₹341 crore order win; stock "
- MS (Morgan Stanley) score 4.1 — "Microsoft is one of the best software stocks to own heading into next year, Morgan Stanley"
- ACN (Accenture plc) score 3.7 — "Accenture reports $19.44 billion quarterly revenue, beats estimates on consulting demand"
- ETERNAL.NS (ETERNAL LIMITED) score 2.7 — "HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock p"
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