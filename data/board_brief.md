# Transmission Layer — board brief · 2026-12-17 17:55Z

data as of **2026-12-17** · 97 series · 9 red / 29 amber · 8 events surfaced (26 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.817, 6d in regime; vol-pct 0.752, breadth-off 0.882, Markov P(high-vol) 0.996)
- [INVERTED] **safe_haven_gold** — corr20 -0.4, corr60 -0.25, last shift 2026-10-27. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.95, corr60 0.91, last shift 2026-02-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.51, corr60 0.22, last shift 2026-09-25. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.16, corr60 -0.03, last shift 2026-10-28. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.91, corr60 -0.89, last shift 2026-10-22. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.15, corr60 0.0, last shift 2026-10-14. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.1, corr60 -0.0, last shift 2026-08-21. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.5, corr60 0.43, last shift 2026-10-27. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 0.0002726380408915041)
- **SETUP** dow_jones → asx_200: leads 1d (ccf 0.614, β 0.5051, p 0.0); driver zc 1.72 → expected 1.026%. Type hit-rate 0.814 (n=1831).
- **SETUP** russell_2000 → asx_200: leads 1d (ccf 0.582, β 0.3534, p 0.0); driver zc 1.69 → expected 0.777%. Type hit-rate 0.814 (n=1831).
- **SETUP** sp500 → asx_200: leads 1d (ccf 0.576, β 0.4417, p 0.0); driver zc 2.21 → expected 1.269%. Type hit-rate 0.814 (n=1831).
- **SETUP** sp500 → aud_usd: leads 1d (ccf 0.509, β 0.2889, p 0.0); driver zc 2.21 → expected 0.83%. Type hit-rate 0.814 (n=1831).
- **SETUP** sp500 → usd_mxn: leads 1d (ccf -0.48, β -0.2706, p 0.0); driver zc 2.21 → expected -0.777%. Type hit-rate 0.814 (n=1831).
- **SETUP** dyn_bac → asx_200: leads 1d (ccf 0.48, β 0.2472, p 0.0); driver zc 1.8 → expected 0.652%. Type hit-rate 0.814 (n=1831).
- **SETUP** nasdaq_100 → aud_usd: leads 1d (ccf 0.474, β 0.1964, p 0.0); driver zc 2.13 → expected 0.769%. Type hit-rate 0.814 (n=1831).
- **SETUP** dow_jones → aud_usd: leads 1d (ccf 0.463, β 0.285, p 0.0); driver zc 1.72 → expected 0.579%. Type hit-rate 0.814 (n=1831).
- **SETUP** russell_2000 → aud_usd: leads 1d (ccf 0.455, β 0.2054, p 0.0); driver zc 1.69 → expected 0.452%. Type hit-rate 0.814 (n=1831).
- **SETUP** nasdaq_100 → usd_mxn: leads 1d (ccf -0.449, β -0.1851, p 0.0); driver zc 2.13 → expected -0.724%. Type hit-rate 0.814 (n=1831).
- **SETUP** dow_jones → usd_mxn: leads 1d (ccf -0.442, β -0.2698, p 0.0); driver zc 1.72 → expected -0.548%. Type hit-rate 0.814 (n=1831).
- **SETUP** russell_2000 → usd_mxn: leads 1d (ccf -0.429, β -0.1915, p 0.0); driver zc 1.69 → expected -0.421%. Type hit-rate 0.814 (n=1831).
- **SETUP** dyn_nvda → usd_mxn: leads 1d (ccf -0.378, β -0.0803, p 0.0); driver zc 2.52 → expected -0.832%. Type hit-rate 0.814 (n=1831).
- **SETUP** comex_copper → aud_usd: leads 1d (ccf 0.376, β 0.1073, p 0.00057); driver zc 2.29 → expected 0.528%. Type hit-rate 0.814 (n=1831).
- **SETUP** dyn_nvda → aud_usd: leads 1d (ccf 0.368, β 0.0783, p 0.0); driver zc 2.52 → expected 0.811%. Type hit-rate 0.814 (n=1831).
- **SETUP** sp500 → india_vix: leads 1d (ccf -0.36, β -2.2388, p 0.00718); driver zc 2.21 → expected -6.431%. Type hit-rate 0.814 (n=1831).
- **SETUP** btc_usd → aud_usd: leads 1d (ccf 0.349, β 0.0753, p 0.0); driver zc 2.01 → expected 0.375%. Type hit-rate 0.814 (n=1831).
- **SETUP** btc_usd → usd_mxn: leads 1d (ccf -0.326, β -0.0754, p 0.0); driver zc 2.01 → expected -0.376%. Type hit-rate 0.814 (n=1831).
- **SETUP** russell_2000 → nifty_metal: leads 1d (ccf 0.319, β 0.354, p 2e-05); driver zc 1.69 → expected 0.778%. Type hit-rate 0.814 (n=1831).
- **SETUP** comex_copper → usd_mxn: leads 1d (ccf -0.304, β -0.086, p 0.00084); driver zc 2.29 → expected -0.423%. Type hit-rate 0.814 (n=1831).
- **SETUP** eth_usd → aud_usd: leads 1d (ccf 0.297, β 0.0434, p 0.0); driver zc 2.58 → expected 0.421%. Type hit-rate 0.814 (n=1831).
- **SETUP** eth_usd → usd_mxn: leads 1d (ccf -0.285, β -0.0439, p 0.0); driver zc 2.58 → expected -0.426%. Type hit-rate 0.814 (n=1831).
- **SETUP** russell_2000 → hang_seng: leads 1d (ccf 0.284, β 0.2653, p 0.0); driver zc 1.69 → expected 0.583%. Type hit-rate 0.814 (n=1831).
- **SETUP** stoxx_50 → asx_200: leads 1d (ccf 0.281, β 0.2166, p 0.00412); driver zc 1.72 → expected 0.37%. Type hit-rate 0.814 (n=1831).
- **SETUP** dow_jones → hang_seng: leads 1d (ccf 0.278, β 0.359, p 0.0); driver zc 1.72 → expected 0.729%. Type hit-rate 0.814 (n=1831).
- **SETUP** sp500 → nifty_midcap_100: leads 1d (ccf 0.272, β 0.3077, p 1e-05); driver zc 2.21 → expected 0.884%. Type hit-rate 0.814 (n=1831).
- **SETUP** dyn_bac → usd_mxn: leads 1d (ccf -0.268, β -0.1024, p 0.00111); driver zc 1.8 → expected -0.27%. Type hit-rate 0.814 (n=1831).
- **SETUP** russell_2000 → gbp_usd: leads 1d (ccf 0.264, β 0.0845, p 3e-05); driver zc 1.69 → expected 0.186%. Type hit-rate 0.814 (n=1831).
- **SETUP** sp500 → hang_seng: leads 1d (ccf 0.26, β 0.3112, p 0.0); driver zc 2.21 → expected 0.894%. Type hit-rate 0.814 (n=1831).
- **SETUP** nasdaq_100 → nifty_midcap_100: leads 1d (ccf 0.258, β 0.2097, p 2e-05); driver zc 2.13 → expected 0.82%. Type hit-rate 0.814 (n=1831).
- Track record · residual_reversion: hit-rate **0.507** (n=1193) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.814** (n=1831) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.556** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 6.28] dyn_inoxindia_ns ↑
- dyn_inoxindia_ns [EQUITIES]: last 2686.40, z20 4.28, zc 4.53, resid-z 3.64 [unexplained], 1d 12.67%, |z20|=4.28; 1y-pct=100
- **Mechanism**: dyn_inoxindia_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.384 via dyn_inoxindia_ns, z 1.03, reacted)
- **India receivers**: midcap_largecap_ratio (rho 0.384, z 1.03)
- Source: Multibagger stock INOX India share price jumps 13%, hits 52-week high; will rally continue after 140% gains in 2026? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/multibagger-stock-inox-india-share-price-jumps-13-hits-52-week-high-will-rally-continue-after-140-gains-in-2026-11797490728570.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-18 (d=0.04), 2025-06-30 (d=0.07)

### [RED 6.0] dyn_4417_t ↓
- dyn_4417_t [EQUITIES]: last 8380.00, z20 -4.00, zc -0.29, resid-z 0.26 [quiet], 1d -0.95%, |z20|=4.00
- **Mechanism**: dyn_4417_t ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_coalindia_ns (rho -0.484 via dyn_4417_t, z -0.39, quiet)
- **India receivers**: dyn_coalindia_ns (rho -0.484, z -0.39)
- Source: PVR Inox shares: Up 81% in 6 months - Can Avengers: Doomsday, Dune: Part Three, King fuel next rally? Experts decode — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/pvr-inox-shares-up-81-in-6-months-can-avengers-doomsday-dune-part-three-king-fuel-next-rally-experts-decode-11797516339276.html
- Source: Nifty prediction for tomorrow, 18 December: Experts eye recovery above 25,800; check support, resistance levels — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/nifty-prediction-for-tomorrow-18-december-experts-eye-recovery-above-25-800-check-support-resistance-levels-11797517098932.html
- Source: Unichem Labs share price jumps 13% as USFDA gives VAI status to Goa plant; experts see further upside | Check key levels — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/unichem-labs-share-price-jumps-13-as-usfda-gives-vai-status-to-goa-plant-experts-see-further-upside-check-key-levels-11797484037580.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [AMBER 5.54] wti ↓
- wti [COMMODITIES]: last 80.51, z20 -0.54, zc 1.00, resid-z 1.29 [quiet], 1d 2.77%, 1-session move +2.77% ≥ 1.5%
- **Mechanism**: wti ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: US Stock Market Live: Brent crude oil price climbs 3% to $89 as Iran attacks on ships threaten supplies — ET Markets, 2026-12-17. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/stock-market-live-updates-dow-jones-nasdaq-sp-500-accenture-micron-nvidia-broadcom-intel-amd-chip-earnings-wall-street-futures-treasury-yield-fed-rate-hike-jobless-claims-housing-data-brent-oil-price-news-17th-december-2026/liveblog/136823094.cms
- Source: China’s Carbon Emissions Set for First Drop in a Decade as Oil Demand Slumps — OilPrice, 2026-12-17. https://oilprice.com/Latest-Energy-News/World-News/Chinas-Carbon-Emissions-Set-for-First-Drop-in-a-Decade-as-Oil-Demand-Slumps.html
- Source: Reliance Industries stock falls 10% in a month; Will Venezuela oil deal revive investor interest? Buy? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/reliance-industries-stock-falls-10-in-a-month-will-venezuela-oil-deal-revive-investor-interest-buy-11797495643465.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-22 (d=0.01), 2025-04-29 (d=0.01)

### [AMBER 5.19] natgas ↑
- natgas [COMMODITIES]: last 3.63, z20 0.19, zc -1.62, resid-z -1.42 [moved], 1d -6.90%, 1-session move -6.90% ≥ 5.0%
- **Mechanism**: natgas ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: gold_silver_ratio (co-move) — not yet - watch; rho 0.104 vs natgas, historically leads by 4d
- Watch next: comex_silver (inverse) — not yet - watch; rho -0.101 vs natgas, historically leads by 4d
- Watch next: comex_gold (inverse) — not yet - watch; rho -0.085 vs natgas, historically leads by 4d
- Source: Soaring LNG Prices Push Global Coal Demand Toward Another Record High — OilPrice, 2026-12-17. https://oilprice.com/Latest-Energy-News/World-News/Soaring-LNG-Prices-Push-Global-Coal-Demand-Toward-Another-Record-High.html
- Source: U.S. LNG Attracts Another Japanese Energy Giant — OilPrice, 2026-12-17. https://oilprice.com/Latest-Energy-News/World-News/US-LNG-Attracts-Another-Japanese-Energy-Giant.html
- Source: High LNG Prices Keep Asia Hooked on Coal — OilPrice, 2026-12-16. https://oilprice.com/Latest-Energy-News/World-News/High-LNG-Prices-Keeps-Asia-Hooked-on-Coal.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [AMBER 5.0] equities · 2 series ↓
- dyn_adanient_bo [EQUITIES]: last 2403.00, z20 -2.17, zc -0.44, resid-z -0.28 [quiet], 1d -0.76%, |z20|=2.17
- dyn_jiofin_bo [EQUITIES]: last 210.70, z20 -1.59, zc -0.02, resid-z 0.28 [quiet], 1d -0.02%, 1y-pct=2
- **Mechanism**: equities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.79 via dyn_jiofin_bo, z 0.08, quiet); nifty_metal (rho 0.715 via dyn_adanient_bo, z -1.34, reacted); nifty_50 (rho 0.669 via dyn_jiofin_bo, z -0.46, quiet); nifty_fmcg (rho 0.594 via dyn_adanient_bo, z -0.31, quiet); dyn_muthootfin_ns (rho 0.589 via dyn_adanient_bo, z -1.36, reacted)
- Watch next: nifty_50 (co-move) — not yet - watch; rho 0.544 vs dyn_adanient_bo, historically leads by 3d
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.657 vs dyn_adanient_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.594 vs dyn_adanient_bo
- **India receivers**: nifty_midcap_100 (rho 0.79, z 0.08); nifty_metal (rho 0.715, z -1.34); nifty_50 (rho 0.669, z -0.46); nifty_fmcg (rho 0.594, z -0.31)
- Source: HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock picks for 2027; check full list — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/hdfc-bank-airtel-eternal-groww-adani-energy-and-more-jefferies-reveals-top-10-stock-picks-for-2027-check-full-list-11797486230319.html
- Source: Rs 1.17 lakh crore wipeout! TCS, Adani Green, among top 10 biggest wealth eroders in 5 years — ET Markets, 2026-12-17. https://economictimes.indiatimes.com/markets/stocks/news/rs-1-17-lakh-crore-wipeout-tcs-adani-green-among-top-10-biggest-wealth-eroders-in-5-years/slideshow/136809731.cms
- Source: SEBI expands framework for Electronic Gold Receipts and vaulting services — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/sebi-expands-framework-for-electronic-gold-receipts-and-vaulting-services/article71823471.ece
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.23), 2026-01-05 (d=0.29)

### [AMBER 4.98] cross-asset · 4 series ↓
- dyn_coin [EQUITIES]: last 92.42, z20 -1.32, zc 1.43, resid-z -0.05 [quiet], 1d 6.75%, 1y-pct=1
- btc_usd [CRYPTO]: last 46182.48, z20 -0.87, zc 2.01, resid-z -0.08 [priced], 1d 4.99%, 1y-pct=2
- dyn_nvda [EQUITIES]: last 136.05, z20 -0.31, zc 2.52, resid-z 0.59 [priced], 1d 10.36%, 1y-pct=4
- eth_usd [CRYPTO]: last 1490.84, z20 -0.28, zc 2.58, resid-z 1.35 [moved], 1d 9.71%, 1y-pct=4
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-04-02 (z-distance 0.39).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.656 vs dyn_coin, historically leads by 1d
- Watch next: dyn_bac (co-move) — not yet - watch; rho 0.611 vs dyn_coin, historically leads by 2d
- Watch next: vix (inverse) — not yet - watch; rho -0.601 vs dyn_coin, historically leads by 2d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.597 vs dyn_coin, historically leads by 2d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.676 vs dyn_nvda
- Source: Lutnick hit with bipartisan backlash as he defends his handling of Nvidia’s advanced chips at Senate hearing — MarketWatch Top, 2026-12-17. https://www.marketwatch.com/story/lutnick-defends-his-handling-of-nvidias-advanced-chips-at-senate-hearing-touting-his-much-much-stronger-rules-dfeff4d5?mod=mw_rss_topstories
- Source: US Markets Today: Nasdaq rises 3%, Nvidia soars 10% as AI stocks extend Wall Street rally for 2nd day; Accenture Q1 out — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/us-markets-today-nasdaq-rises-3-nvidia-soars-10-as-ai-stocks-extend-wall-street-rally-for-2nd-day-accenture-q1-out-11797520843030.html
- Source: Nvidia’s stock heads for its biggest gain since the day of Jensen Huang’s return — MarketWatch Top, 2026-12-17. https://www.marketwatch.com/story/nvidias-stock-is-on-track-for-its-biggest-gain-since-the-day-of-jensen-huangs-return-759828c6?mod=mw_rss_topstories
- Historical analogues: 2026-04-02 (d=0.39), 2025-12-31 (d=0.42), 2025-10-23 (d=0.55)

### [RED 4.6] dyn_mu ↑
- dyn_mu [EQUITIES]: last 838.35, z20 2.60, zc 0.73, resid-z 0.98 [quiet], 1d 4.56%, |z20|=2.60
- **Mechanism**: dyn_mu ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Why AMD and Broadcom are among Wells Fargo’s top chip stocks for next year — but Micron isn’t — MarketWatch Top, 2026-12-17. https://www.marketwatch.com/story/why-amd-and-broadcom-are-among-wells-fargos-top-chip-stocks-for-next-year-but-micron-isnt-d9cadfe7?mod=mw_rss_topstories
- Source: US Stock Market Today: Nasdaq futures jump 2% as AI rally lifts sentiment; Nvidia gains 5%, Micron results in focus — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/us-stock-market-today-nasdaq-futures-jump-2-as-ai-rally-lifts-sentiment-nvidia-gains-5-micron-results-in-focus-11797501637645.html
- Source: Micron stock surges on expanded Apple deal ahead of earnings — ET Markets, 2026-12-17. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/micron-stock-surges-on-expanded-apple-deal-ahead-of-earnings/slideshow/136809862.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-22 (d=0.01), 2025-05-01 (d=0.05)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Sensex, Nifty open lower despite global tech rebound — BusinessLine Mkts, 2026-12-17. https://www.thehindubusinessline.com/markets/sensex-nifty-open-lower-despite-global-tech-rebound/article71825585.ece
- Source: India tech stocks’ lead over Asian peers faces Accenture earnings test — ET Markets, 2026-12-17. https://economictimes.indiatimes.com/markets/stocks/news/india-tech-stocks-lead-over-asian-peers-faces-accenture-earnings-test/articleshow/136807592.cms
- Source: India Tech’s Widest Lead in Asia Since 2000 Faces Accenture Test — Mint Markets, 2026-12-17. https://www.livemint.com/market/india-tech-s-widest-lead-in-asia-since-2000-faces-accenture-test-11797470869798.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

## Watchlist (below surfacing floor)
dyn_acn ↓ (4.1), dyn_2545_tw ↓ (4.02), dxy ↑ (3.81), dyn_eternal_ns ↑ (3.81), fx · 2 series ↓ (3.7), dyn_muthootfin_ns ↓ (3.36), dyn_atherenerg_ns ↑ (3.3), commodities · 2 series ↑ (3.28), rates · 2 series ↑ (3.26), gold_silver_ratio ↑ (3.06), usd_cny ↑ (2.79), dyn_bac ↓ (2.73)

## India macro
- nifty_50: 25662.5508 (1d -0.02%, z20 -0.46, flag none)
- nifty_midcap_100: 62135.6484 (1d 0.45%, z20 0.08, flag none)
- usd_inr: 92.2830 (1d 0.30%, z20 -0.97, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4213 (1d 0.46%, z20 1.03, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-1d · Kharif sowing data T-1d · IMD weekly rainfall T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 99.7 — "IPO Subscription Highlights: APPL Containers, Silverton subscribed; Carlsberg India NII po"
- INOXINDIA.NS (INOX INDIA LIMITED) score 95.3 — "IPO Subscription Highlights: APPL Containers, Silverton subscribed; Carlsberg India NII po"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 94.0 — "IPO Subscription Highlights: APPL Containers, Silverton subscribed; Carlsberg India NII po"
- INDIANB.NS (INDIAN BANK) score 65.2 — "Sensex today | Stock Market Highlights: Sensex, Nifty end flat after trimming losses on ba"
- BAC (Bank of America Corporation) score 54.8 — "Sensex today | Stock Market Highlights: Sensex, Nifty end flat after trimming losses on ba"
- HDB (HDFC Bank Limited) score 52.7 — "Sensex today | Stock Market Highlights: Sensex, Nifty end flat after trimming losses on ba"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 50.7 — "Sensex today | Stock Market Highlights: Sensex, Nifty end flat after trimming losses on ba"
- IDBI.NS (IDBI BANK LIMITED) score 49.8 — "Sensex today | Stock Market Highlights: Sensex, Nifty end flat after trimming losses on ba"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 49.8 — "Sensex today | Stock Market Highlights: Sensex, Nifty end flat after trimming losses on ba"
- TGT (Target Corporation) score 38.2 — "This smallcap textile stock rallies 75% in 2026 so far, PL Capital sees 23% upside - Shoul"
- CHKP (Check Point Software Technolog) score 37.1 — "Bitcoin and memecoins among 5 asset categories investors choose as their first investment."
- OHI (Omega Healthcare Investors, In) score 33.5 — "Bitcoin and memecoins among 5 asset categories investors choose as their first investment."
- TECHM.NS (TECH MAHINDRA LIMITED) score 32.8 — "India tech stocks’ lead over Asian peers faces Accenture earnings test"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 31.9 — "India tech stocks’ lead over Asian peers faces Accenture earnings test"
- TECH (Bio-Techne Corp) score 31.9 — "India tech stocks’ lead over Asian peers faces Accenture earnings test"
- BLLN (BillionToOne, Inc.) score 30.5 — "Gold ETF inflows in India: November flows hit $1 billion, highest since January; should yo"
- 301077.SZ (CHINASTARS) score 28.8 — "China’s Carbon Emissions Set for First Drop in a Decade as Oil Demand Slumps"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 23.4 — "Bank of England keeps main interest rate at 4% after a sharp retreat in energy prices"
- NVDA (NVIDIA Corporation) score 23.4 — "Nvidia’s stock heads for its biggest gain since the day of Jensen Huang’s return"
- LTH (Life Time Group Holdings, Inc.) score 21.1 — "Groww, Motilal Oswal and Angel One shares: 360 ONE Capital sees up to 23% returns in broki"
- COIN (Coinbase Global, Inc.) score 19.9 — "Global seaborne diesel exports recovered in October"
- BOND (PIMCO Active Bond Exchange-Tra) score 18.6 — "India bonds slip as Brent surges 5.5% in two sessions, fans inflation worries"
- JIOFIN.BO (Jio Financial Services Limited) score 17.2 — "Stocks to Watch, Dec 17: Hindalco, Nippon Life, Jio Financial"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 13.2 — "Gold rates fluctuations impact: IIFL Finance vs Muthoot vs Manappuram shares - JPMorgan wa"
- TATASTEEL.BO (TATA STEEL LTD.) score 11.5 — "Small-cap stock under  ₹100 Jai Balaji shares gain 31% in 2 days on  ₹10,000 cr Maharashtr"
- GLO.PA (GL Events) score 11.5 — "Accenture reports $19.44 billion quarterly revenue, beats estimates on consulting demand"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.7 — "Nifty prediction for tomorrow, 18 December: Experts eye recovery above 25,800; check suppo"
- JUSTDIAL.BO (JUST DIAL LTD.) score 9.7 — "Why the E.U. just fined TikTok $2 billion for acting like a ‘slot machine’ — and ordered i"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 8.4 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 8.4 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 8.4 — "Gold rates fluctuations impact: IIFL Finance vs Muthoot vs Manappuram shares - JPMorgan wa"
- MU (Micron Technology, Inc.) score 7.0 — "Why AMD and Broadcom are among Wells Fargo’s top chip stocks for next year — but Micron is"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 6.5 — "Nvidia’s stock heads for its biggest gain since the day of Jensen Huang’s return"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.3 — "Rs 1.17 lakh crore wipeout! TCS, Adani Green, among top 10 biggest wealth eroders in 5 yea"
- TSLA (Tesla, Inc.) score 6.1 — "TESLA SEEKS DRIVERLESS VEHICLE TESTING PERMIT IN CALIFORNIA"
- BZ=F (Brent Crude Oil Last Day Finan) score 6.0 — "Multibagger Voltamp Transformers shares to be in focus after  ₹341 crore order win; stock "
- ACN (Accenture plc) score 4.0 — "Accenture reports $19.44 billion quarterly revenue, beats estimates on consulting demand"
- MS (Morgan Stanley) score 3.3 — "Gold rates fluctuations impact: IIFL Finance vs Muthoot vs Manappuram shares - JPMorgan wa"
- ETERNAL.NS (ETERNAL LIMITED) score 2.9 — "HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock p"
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