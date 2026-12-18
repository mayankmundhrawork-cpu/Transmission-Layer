# Transmission Layer — board brief · 2026-12-18 10:30Z

data as of **2026-12-18** · 97 series · 7 red / 30 amber · 8 events surfaced (22 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.76, 7d in regime; vol-pct 0.77, breadth-off 0.75, Markov P(high-vol) 0.999)
- [INVERTED] **safe_haven_gold** — corr20 -0.41, corr60 -0.25, last shift 2026-10-28. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-01-29. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.58, corr60 0.23, last shift 2026-09-21. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.12, corr60 -0.01, last shift 2026-10-22. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.91, corr60 -0.88, last shift 2026-10-23. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.16, corr60 0.02, last shift 2026-10-15. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.08, corr60 0.01, last shift 2026-08-17. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.5, corr60 0.42, last shift 2026-10-28. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- **SETUP** sp500 → asx_200: leads 1d (ccf 0.57, β 0.435, p 0.0); driver zc 2.45 → expected 1.397%. Type hit-rate 0.822 (n=1673).
- **SETUP** nasdaq_100 → nikkei_225: leads 1d (ccf 0.565, β 0.657, p 0.0); driver zc 2.39 → expected 2.899%. Type hit-rate 0.822 (n=1673).
- **SETUP** sp500 → nikkei_225: leads 1d (ccf 0.557, β 0.8839, p 0.0); driver zc 2.45 → expected 2.839%. Type hit-rate 0.822 (n=1673).
- **SETUP** nasdaq_100 → taiwan_weighted: leads 1d (ccf 0.538, β 0.6517, p 0.0); driver zc 2.39 → expected 2.876%. Type hit-rate 0.822 (n=1673).
- **SETUP** sp500 → taiwan_weighted: leads 1d (ccf 0.511, β 0.8596, p 0.0); driver zc 2.45 → expected 2.76%. Type hit-rate 0.822 (n=1673).
- **SETUP** dow_jones → nikkei_225: leads 1d (ccf 0.478, β 0.8172, p 0.0); driver zc 1.86 → expected 1.817%. Type hit-rate 0.822 (n=1673).
- **SETUP** sp500 → usd_mxn: leads 1d (ccf -0.472, β -0.265, p 0.0); driver zc 2.45 → expected -0.851%. Type hit-rate 0.822 (n=1673).
- **SETUP** russell_2000 → taiwan_weighted: leads 1d (ccf 0.471, β 0.6219, p 0.0); driver zc 1.79 → expected 1.465%. Type hit-rate 0.822 (n=1673).
- **SETUP** nasdaq_100 → usd_mxn: leads 1d (ccf -0.44, β -0.1806, p 0.0); driver zc 2.39 → expected -0.797%. Type hit-rate 0.822 (n=1673).
- **SETUP** dow_jones → usd_mxn: leads 1d (ccf -0.436, β -0.266, p 0.0); driver zc 1.86 → expected -0.592%. Type hit-rate 0.822 (n=1673).
- **SETUP** nasdaq_100 → kospi: leads 1d (ccf 0.422, β 0.7442, p 0.0); driver zc 2.39 → expected 3.284%. Type hit-rate 0.822 (n=1673).
- **SETUP** russell_2000 → usd_mxn: leads 1d (ccf -0.422, β -0.1898, p 0.0); driver zc 1.79 → expected -0.447%. Type hit-rate 0.822 (n=1673).
- **SETUP** dow_jones → taiwan_weighted: leads 1d (ccf 0.416, β 0.7446, p 0.0); driver zc 1.86 → expected 1.656%. Type hit-rate 0.822 (n=1673).
- **SETUP** dyn_nvda → nikkei_225: leads 1d (ccf 0.412, β 0.2411, p 0.0); driver zc 2.88 → expected 2.869%. Type hit-rate 0.822 (n=1673).
- **SETUP** dyn_nvda → taiwan_weighted: leads 1d (ccf 0.4, β 0.256, p 0.0); driver zc 2.88 → expected 3.046%. Type hit-rate 0.822 (n=1673).
- **SETUP** russell_2000 → kospi: leads 1d (ccf 0.384, β 0.7465, p 0.0); driver zc 1.79 → expected 1.759%. Type hit-rate 0.822 (n=1673).
- **SETUP** dyn_nvda → usd_mxn: leads 1d (ccf -0.372, β -0.0774, p 0.0); driver zc 2.88 → expected -0.921%. Type hit-rate 0.822 (n=1673).
- **SETUP** sp500 → kospi: leads 1d (ccf 0.371, β 0.892, p 0.0); driver zc 2.45 → expected 2.865%. Type hit-rate 0.822 (n=1673).
- **SETUP** russell_2000 → nifty_metal: leads 1d (ccf 0.317, β 0.3561, p 3e-05); driver zc 1.79 → expected 0.839%. Type hit-rate 0.822 (n=1673).
- **SETUP** sp500 → nifty_midcap_100: leads 1d (ccf 0.272, β 0.3076, p 1e-05); driver zc 2.45 → expected 0.988%. Type hit-rate 0.822 (n=1673).
- **SETUP** nasdaq_100 → nifty_midcap_100: leads 1d (ccf 0.258, β 0.2088, p 2e-05); driver zc 2.39 → expected 0.922%. Type hit-rate 0.822 (n=1673).
- **SETUP** nasdaq_100 → midcap_largecap_ratio: leads 1d (ccf 0.251, β 0.1198, p 1e-05); driver zc 2.39 → expected 0.529%. Type hit-rate 0.822 (n=1673).
- Track record · residual_reversion: hit-rate **0.503** (n=1188) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.822** (n=1673) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.556** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 6.91] cross-asset · 4 series ↓
- comex_silver [COMMODITIES]: last 42.66, z20 -0.31, zc -0.46, resid-z 1.55 [unexplained], 1d -1.53%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- comex_gold [COMMODITIES]: last 3663.80, z20 -0.26, zc -0.96, resid-z -1.01 [quiet], 1d -1.90%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 85.88, z20 0.25, zc n/a, resid-z n/a [quiet], 1d -0.37%, GSR>85 (extreme high); 1y-pct=96
- comex_copper [COMMODITIES]: last 5.44, z20 -0.10, zc 0.26, resid-z 1.05 [quiet], 1d 0.56%, 1y-pct=4
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.531 via comex_silver, z -1.25, reacted)
- Watch next: dyn_nvda (co-move) — not yet - watch; rho 0.573 vs comex_copper, historically leads by 2d
- Watch next: stoxx_50 (co-move) — not yet - watch; rho 0.62 vs comex_silver
- Watch next: dax (co-move) — not yet - watch; rho 0.6 vs comex_silver
- Watch next: cac_40 (co-move) — not yet - watch; rho 0.519 vs comex_silver
- Watch next: sp500 (co-move) — not yet - watch; rho 0.508 vs comex_copper
- **India receivers**: dyn_muthootfin_ns (rho 0.531, z -1.25)
- Source: Today’s Gold Rate in India December 18: Gold prices down in Delhi, Mumbai, Kolkata, Chennai, Bengaluru — BusinessLine Mkts, 2026-12-18. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-delhi-mumbai-kolkata-chennai-bengaluru-hyderabad-pune-gold-rates-metro-cities-december-18-2026/article71830342.ece
- Source: Today’s Gold Rate in India December 18: Gold prices down in Coimbatore, Nagpur, Visakhapatnam, Surat, Jaipur — BusinessLine Mkts, 2026-12-18. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-coimbatore-nagpur-visakhapatnam-surat-jaipur-lucknow-chandigarh-gold-rates-other-cities-december-18-2026/article71830343.ece
- Source: Gold set for second weekly fall as Fed rate concerns loom — BusinessLine Mkts, 2026-12-18. https://www.thehindubusinessline.com/markets/gold/gold-set-for-second-weekly-fall-as-fed-rate-concerns-loom/article71829908.ece
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.34)

### [AMBER 6.81] commodities · 2 series ↓
- brent [COMMODITIES]: last 87.14, z20 -0.98, zc -0.90, resid-z 1.89 [unexplained], 1d -2.81%, 1-session move -2.81% ≥ 1.5%
- wti [COMMODITIES]: last 80.21, z20 -0.62, zc -0.54, resid-z 1.76 [unexplained], 1d -1.59%, 1-session move -1.59% ≥ 1.5%
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.45 via brent, z -1.52, reacted)
- **India receivers**: dyn_jiofin_bo (rho -0.45, z -1.52)
- Source: IndiGo shares slide on oil spike, Adani airline buzz — BusinessLine Mkts, 2026-12-18. https://www.thehindubusinessline.com/markets/stock-markets/indigo-shares-slide-on-oil-spike-adani-airline-buzz/article71830429.ece
- Source: Goldman Sachs Warns of Prolonged Pain for Oil Shippers — OilPrice, 2026-12-18. https://oilprice.com/Latest-Energy-News/World-News/Goldman-Sachs-Warns-of-Prolonged-Pain-for-Oil-Shippers.html
- Source: Why Oil Prices Could Remain Stubbornly High in 2027 — OilPrice, 2026-12-18. https://oilprice.com/Latest-Energy-News/World-News/Why-Oil-Prices-Could-Remain-Stubbornly-High-in-2027.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [RED 5.06] dyn_mu ↑
- dyn_mu [EQUITIES]: last 862.47, z20 3.06, zc 1.22, resid-z 0.30 [quiet], 1d 7.57%, |z20|=3.06
- **Mechanism**: dyn_mu ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Why Micron’s stock is dropping after earnings — and weighing down the broader AI trade — MarketWatch Top, 2026-12-18. https://www.marketwatch.com/story/why-microns-stock-is-dropping-after-earnings-and-weighing-down-the-broader-ai-trade-02995046?mod=mw_rss_topstories
- Source: Micron Q1 results impact on US chip stocks: Nvidia, AMD, Intel fall up to 3%; what should investors watch ahead? — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/micron-q1-results-impact-on-us-chip-stocks-nvidia-amd-intel-fall-up-to-3-what-should-investors-watch-ahead-11797570844139.html
- Source: US markets today: Micron shares tumble 6% after sales outlook disappoints despite AI boom; what investors need to know — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/us-markets-today-micron-shares-tumble-6-after-sales-outlook-disappoints-despite-ai-boom-what-investors-need-to-know-11797562041556.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-22 (d=0.01), 2025-05-01 (d=0.05)

### [RED 5.0] dyn_tatatech_ns ↓
- dyn_tatatech_ns [EQUITIES]: last 676.25, z20 -3.00, zc -0.71, resid-z -0.67 [quiet], 1d -1.38%, |z20|=3.00
- **Mechanism**: dyn_tatatech_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.583 via dyn_tatatech_ns, z 0.58, quiet); dyn_jiofin_bo (rho 0.538 via dyn_tatatech_ns, z -1.52, reacted); dyn_indusindbk_bo (rho 0.485 via dyn_tatatech_ns, z 1.71, reacted); dyn_tataelxsi_ns (rho 0.464 via dyn_tatatech_ns, z -1.2, reacted); dyn_havells_ns (rho 0.446 via dyn_tatatech_ns, z -1.29, reacted)
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.583 vs dyn_tatatech_ns, historically leads by 3d
- **India receivers**: nifty_midcap_100 (rho 0.583, z 0.58); dyn_jiofin_bo (rho 0.538, z -1.52); dyn_indusindbk_bo (rho 0.485, z 1.71); dyn_tataelxsi_ns (rho 0.464, z -1.2)
- Source: Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Indian stock market's rebound? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/willing-to-pick-a-tata-group-stock-tata-motors-vs-tata-steel-which-stock-to-buy-amid-indian-stock-markets-rebound-11797495418314.html
- Source: Tata Motors PV shares in focus as company to invest  ₹4,000 crore in new plant; stock down 30% in 2026 — Mint Markets, 2026-12-16. https://www.livemint.com/market/tata-motors-pv-shares-in-focus-as-company-to-invest-rs-4-000-crore-in-new-plant-stock-down-30-in-2026-11797416100664.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-12-26 (d=0.0), 2025-02-20 (d=0.02)

### [AMBER 4.91] cross-asset · 4 series ↓
- dyn_coin [EQUITIES]: last 92.90, z20 -1.25, zc 1.54, resid-z -1.43 [moved], 1d 7.31%, 1y-pct=1
- btc_usd [CRYPTO]: last 44225.97, z20 -1.06, zc -0.51, resid-z -1.51 [unexplained], 1d -1.22%, 1y-pct=1
- eth_usd [CRYPTO]: last 1423.68, z20 -0.74, zc -0.20, resid-z -0.53 [quiet], 1d -0.81%, 1y-pct=2
- dyn_nvda [EQUITIES]: last 137.95, z20 -0.17, zc 2.88, resid-z -0.18 [priced], 1d 11.90%, 1y-pct=4
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-04-02 (z-distance 0.28).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.661 vs dyn_coin, historically leads by 1d
- Watch next: dyn_bac (co-move) — not yet - watch; rho 0.618 vs dyn_coin, historically leads by 2d
- Watch next: vix (inverse) — not yet - watch; rho -0.61 vs dyn_coin, historically leads by 2d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.604 vs dyn_coin, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.672 vs dyn_coin
- Source: Global markets face fresh risks in 2027 as investors underestimate Fed’s hawkish stance — BusinessLine Mkts, 2026-12-18. https://www.thehindubusinessline.com/markets/global-markets-face-fresh-risks-in-2027-as-investors-underestimate-feds-hawkish-stance/article71830050.ece
- Source: Micron Q1 results impact on US chip stocks: Nvidia, AMD, Intel fall up to 3%; what should investors watch ahead? — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/micron-q1-results-impact-on-us-chip-stocks-nvidia-amd-intel-fall-up-to-3-what-should-investors-watch-ahead-11797570844139.html
- Source: Big Short investor Michael Burry buys Nvidia calls after exiting bearish bets: Why he expects a rebound — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/big-short-investor-michael-burry-buys-nvidia-calls-after-exiting-bearish-bets-why-he-expects-a-rebound-11797558616395.html
- Historical analogues: 2026-04-02 (d=0.28), 2025-10-23 (d=0.43), 2025-12-31 (d=0.44)

### [RED 4.88] dyn_inoxindia_ns ↑
- dyn_inoxindia_ns [EQUITIES]: last 2668.00, z20 2.88, zc -0.19, resid-z -0.32 [quiet], 1d -0.68%, |z20|=2.88; 1y-pct=99
- **Mechanism**: dyn_inoxindia_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.389 via dyn_inoxindia_ns, z 0.64, quiet)
- **India receivers**: midcap_largecap_ratio (rho 0.389, z 0.64)
- Source: Multibagger stock INOX India share price jumps 13%, hits 52-week high; will rally continue after 140% gains in 2026? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/multibagger-stock-inox-india-share-price-jumps-13-hits-52-week-high-will-rally-continue-after-140-gains-in-2026-11797490728570.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-18 (d=0.04), 2025-06-30 (d=0.07)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Accenture Q1 results impact: How Infosys, TCS, HCL Tech and other IT stocks reacted; here's what investors need to know — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/accenture-q1-results-impact-how-infosys-tcs-hcl-tech-and-other-it-stocks-reacted-heres-what-investors-need-to-know-11797567468948.html
- Source: Stocks to buy today: Pradip Halder bets on VA Tech Wabag, Kwality Wall's, Bluestone Jewellery, KRN Heat Exchanger — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/stocks-to-buy-today-pradip-halder-bets-on-va-tech-wabag-kwality-walls-bluestone-jewellery-krn-heat-exchanger-11797561194137.html
- Source: Stocks surge, Nasdaq jumps nearly 4% as tech rally heats up — Mint Markets, 2026-12-17. https://www.livemint.com/market/stocks-surge-nasdaq-jumps-nearly-4-as-tech-rally-heats-up-11797537541169.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.39] dyn_4417_t ↓
- dyn_4417_t [EQUITIES]: last 8400.00, z20 -2.39, zc 0.04, resid-z -0.43 [quiet], 1d 0.12%, |z20|=2.39
- **Mechanism**: dyn_4417_t ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_coalindia_ns (rho -0.398 via dyn_4417_t, z 0.62, quiet)
- **India receivers**: dyn_coalindia_ns (rho -0.398, z 0.62)
- Source: NSE vs BSE: Which exchange stock to buy after sharp rally, brokerage upgrades and fee changes? Experts decode, target — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/nse-vs-bse-which-exchange-stock-to-buy-after-sharp-rally-brokerage-upgrades-and-fee-changes-experts-decode-target-11797580673602.html
- Source: PVR Inox shares: Up 81% in 6 months - Can Avengers: Doomsday, Dune: Part Three, King fuel next rally? Experts decode — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/pvr-inox-shares-up-81-in-6-months-can-avengers-doomsday-dune-part-three-king-fuel-next-rally-experts-decode-11797516339276.html
- Source: Nifty prediction for tomorrow, 18 December: Experts eye recovery above 25,800; check support, resistance levels — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/nifty-prediction-for-tomorrow-18-december-experts-eye-recovery-above-25-800-check-support-resistance-levels-11797517098932.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

## Watchlist (below surfacing floor)
dyn_lth ↓ (4.14), dyn_acn ↓ (4.0), dyn_eternal_ns ↑ (3.55), fx · 3 series ↓ (3.54), dyn_jiofin_bo ↓ (3.52), rates · 2 series ↑ (3.26), dyn_muthootfin_ns ↓ (3.25), dyn_atherenerg_ns ↑ (2.78), dyn_bac ↓ (2.61), sofr ↑ (2.09), dyn_2545_tw ↓ (2.09), india_vix ↓ (1.96)

## India macro
- nifty_50: 25808.0996 (1d 0.58%, z20 0.14, flag none)
- nifty_midcap_100: 62391.1016 (1d 0.41%, z20 0.58, flag none)
- usd_inr: 92.3100 (1d 0.23%, z20 -0.78, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4175 (1d -0.16%, z20 0.64, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-0d · Kharif sowing data T-0d · IMD weekly rainfall T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 96.8 — "Indian Oil dividend 2026: IOC board meeting date announced; check yield & history"
- INOXINDIA.NS (INOX INDIA LIMITED) score 92.1 — "Indian Oil dividend 2026: IOC board meeting date announced; check yield & history"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 91.1 — "Indian Oil dividend 2026: IOC board meeting date announced; check yield & history"
- INDIANB.NS (INDIAN BANK) score 62.4 — "Stocks to Watch: BSE, E2E networks, ICICI Bank, Shalimar Paints, KEC International"
- BAC (Bank of America Corporation) score 53.4 — "Stocks to Watch: BSE, E2E networks, ICICI Bank, Shalimar Paints, KEC International"
- HDB (HDFC Bank Limited) score 49.8 — "Stocks to Watch: BSE, E2E networks, ICICI Bank, Shalimar Paints, KEC International"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 48.1 — "Stocks to Watch: BSE, E2E networks, ICICI Bank, Shalimar Paints, KEC International"
- IDBI.NS (IDBI BANK LIMITED) score 47.3 — "Stocks to Watch: BSE, E2E networks, ICICI Bank, Shalimar Paints, KEC International"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 47.3 — "Stocks to Watch: BSE, E2E networks, ICICI Bank, Shalimar Paints, KEC International"
- TGT (Target Corporation) score 38.5 — "BSE shares rally 6%; MOFSL says transaction fee hike boosts outlook, tags 'Buy' rating | C"
- TECHM.NS (TECH MAHINDRA LIMITED) score 38.5 — "Stocks to buy today: Pradip Halder bets on VA Tech Wabag, Kwality Wall's, Bluestone Jewell"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 37.7 — "Stocks to buy today: Pradip Halder bets on VA Tech Wabag, Kwality Wall's, Bluestone Jewell"
- TECH (Bio-Techne Corp) score 37.7 — "Stocks to buy today: Pradip Halder bets on VA Tech Wabag, Kwality Wall's, Bluestone Jewell"
- CHKP (Check Point Software Technolog) score 36.6 — "Indian Oil dividend 2026: IOC board meeting date announced; check yield & history"
- OHI (Omega Healthcare Investors, In) score 35.3 — "NDR InvIT Trust garners ₹337.5 cr from anchor investors ahead of public issue"
- BLLN (BillionToOne, Inc.) score 28.8 — "South Korea Approves Another $7.6 Billion for Massive Texas Gas Power Plant"
- 301077.SZ (CHINASTARS) score 27.2 — "Jacky Liang murder case, G20 deals, Nvidia probe: 7 US-China relations reads"
- NVDA (NVIDIA Corporation) score 25.5 — "Big Short investor Michael Burry buys Nvidia calls after exiting bearish bets: Why he expe"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 23.6 — "Adani Green, Adani Energy, Adani Enterprises shares: Group stocks soar up to 3.6% despite "
- LTH (Life Time Group Holdings, Inc.) score 19.9 — "Sillverton Industries IPO subscribed 4 times, Svatantra Microfin issue crosses 1x on final"
- COIN (Coinbase Global, Inc.) score 18.9 — "Global Market Today: Asian stocks gain on AI trade bounce, bonds drop"
- BOND (PIMCO Active Bond Exchange-Tra) score 18.8 — "Global Market Today: Asian stocks gain on AI trade bounce, bonds drop"
- JIOFIN.BO (Jio Financial Services Limited) score 14.7 — "Stocks to Watch, Dec 17: Hindalco, Nippon Life, Jio Financial"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 12.3 — "Piramal Finance bond: Get 9.15% fixed return every year; check maturity date, minimum inve"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 10.9 — "JENSEN HUANG EXIT ODDS COLLAPSE AS NVIDIA SURGES 12% Following Howard Lutnick's hearing, p"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.1 — "NSE vs BSE: Which exchange stock to buy after sharp rally, brokerage upgrades and fee chan"
- MU (Micron Technology, Inc.) score 9.9 — "US markets today: Micron shares tumble 6% after sales outlook disappoints despite AI boom;"
- TATASTEEL.BO (TATA STEEL LTD.) score 9.8 — "Small-cap stock under  ₹100 Jai Balaji shares gain 31% in 2 days on  ₹10,000 cr Maharashtr"
- GLO.PA (GL Events) score 9.8 — "Accenture reports $19.44 billion quarterly revenue, beats estimates on consulting demand"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 9.3 — "Adani Green, Adani Energy, Adani Enterprises shares: Group stocks soar up to 3.6% despite "
- JUSTDIAL.BO (JUST DIAL LTD.) score 9.2 — "Chip stocks just entered a new bull market. Here’s what history says could happen next."
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 8.2 — "Piramal Finance bond: Get 9.15% fixed return every year; check maturity date, minimum inve"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 7.2 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 7.2 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- TSLA (Tesla, Inc.) score 5.2 — "TESLA SEEKS DRIVERLESS VEHICLE TESTING PERMIT IN CALIFORNIA"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.1 — "Multibagger Voltamp Transformers shares to be in focus after  ₹341 crore order win; stock "
- ACN (Accenture plc) score 4.4 — "Accenture Q1 results impact: How Infosys, TCS, HCL Tech and other IT stocks reacted; here'"
- INDIGOPNTS.NS (INDIGO PAINTS LIMITED) score 4.0 — "Sensex, Nifty slip after higher open; IndiGo falls 3.26%"
- ETERNAL.NS (ETERNAL LIMITED) score 2.5 — "HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock p"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.1 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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