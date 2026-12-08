# Transmission Layer — board brief · 2026-12-08 07:12Z

data as of **2026-12-08** · 97 series · 4 red / 33 amber · 8 events surfaced (23 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.572, 1d in regime; vol-pct 0.518, breadth-off 0.625, Markov P(high-vol) 0.121)
- [WEAK] **safe_haven_gold** — corr20 -0.14, corr60 -0.25, last shift 2026-10-19. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.51, corr60 0.22, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.14, corr60 0.07, last shift 2026-10-20. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.01, corr60 0.09, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.15, corr60 0.03, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.39, corr60 0.39, last shift 2026-10-19. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **2 of 88** scanned series survive multiplicity control (effective p ≤ 5.577685288127299e-05)
- **SETUP** vix → nikkei_225: leads 1d (ccf -0.497, β -0.0867, p 0.0); driver zc 1.75 → expected -1.508%. Type hit-rate 0.817 (n=1672).
- **SETUP** vix → asx_200: leads 1d (ccf -0.484, β -0.0413, p 0.0); driver zc 1.75 → expected -0.719%. Type hit-rate 0.817 (n=1672).
- **SETUP** vix → aud_usd: leads 1d (ccf -0.459, β -0.0286, p 0.0); driver zc 1.75 → expected -0.497%. Type hit-rate 0.817 (n=1672).
- **SETUP** vix → usd_mxn: leads 1d (ccf 0.436, β 0.0271, p 0.0); driver zc 1.75 → expected 0.471%. Type hit-rate 0.817 (n=1672).
- **SETUP** vix → taiwan_weighted: leads 1d (ccf -0.417, β -0.0761, p 0.0); driver zc 1.75 → expected -1.324%. Type hit-rate 0.817 (n=1672).
- **SETUP** dyn_nvda → nikkei_225: leads 1d (ccf 0.408, β 0.242, p 0.0); driver zc -1.71 → expected -1.89%. Type hit-rate 0.817 (n=1672).
- **SETUP** dyn_nvda → taiwan_weighted: leads 1d (ccf 0.403, β 0.2602, p 0.0); driver zc -1.71 → expected -2.032%. Type hit-rate 0.817 (n=1672).
- **SETUP** dyn_nvda → aud_usd: leads 1d (ccf 0.361, β 0.0768, p 0.0); driver zc -1.71 → expected -0.6%. Type hit-rate 0.817 (n=1672).
- **SETUP** vix → kospi: leads 1d (ccf -0.36, β -0.0958, p 0.0); driver zc 1.75 → expected -1.666%. Type hit-rate 0.817 (n=1672).
- **SETUP** vix → india_vix: leads 1d (ccf 0.36, β 0.2236, p 0.00497); driver zc 1.75 → expected 3.889%. Type hit-rate 0.817 (n=1672).
- **SETUP** vix → nifty_midcap_100: leads 1d (ccf -0.252, β -0.0284, p 0.00036); driver zc 1.75 → expected -0.493%. Type hit-rate 0.817 (n=1672).
- Track record · residual_reversion: hit-rate **0.509** (n=1165) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.817** (n=1672) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [AMBER 5.75] cross-asset · 4 series ↑
- nifty_midcap_100 [INDICES]: last 62905.20, z20 2.08, zc 1.30, resid-z 0.02 [quiet], 1d 1.06%, |z20|=2.08
- dyn_eternal_ns [EQUITIES]: last 380.00, z20 1.86, zc 0.15, resid-z -0.54 [quiet], 1d 0.26%, 1y-pct=99
- nifty_50 [INDICES]: last 26034.60, z20 1.60, zc 0.49, resid-z -0.85 [quiet], 1d 0.44%, |z20|=1.60
- nifty_fmcg [INDICES]: last 50042.15, z20 1.50, zc 0.78, resid-z 1.15 [quiet], 1d 0.84%, |z20|=1.50
- **Mechanism**: cross-asset · 4 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-07-14 (z-distance 0.75).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho 0.819 via nifty_midcap_100, z -1.62, reacted); nifty_metal (rho 0.769 via nifty_midcap_100, z -0.43, quiet); dyn_muthootfin_ns (rho 0.698 via nifty_midcap_100, z -0.29, quiet); dyn_bajfinance_ns (rho 0.633 via nifty_50, z -0.09, quiet); dyn_tatatech_ns (rho 0.626 via nifty_midcap_100, z 0.82, quiet)
- Watch next: nifty_metal (co-move) — not yet - watch; rho 0.769 vs nifty_midcap_100, historically leads by 5d
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.698 vs nifty_midcap_100, historically leads by 4d
- Watch next: dyn_havells_ns (co-move) — not yet - watch; rho 0.504 vs nifty_50, historically leads by 1d
- Watch next: dyn_bajfinance_ns (co-move) — not yet - watch; rho 0.5 vs nifty_midcap_100, historically leads by 4d
- Watch next: dyn_tatatech_ns (co-move) — not yet - watch; rho 0.626 vs nifty_midcap_100
- **India receivers**: dyn_jiofin_bo (rho 0.819, z -1.62); nifty_metal (rho 0.769, z -0.43); dyn_muthootfin_ns (rho 0.698, z -0.29); dyn_bajfinance_ns (rho 0.633, z -0.09)
- Source: Sensex today | Stock Market Live: Sensex off day's high, up 350 pts, Nifty holds 26,000; Data Patterns stock up 11% — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-8-december-2026/article71787635.ece
- Source: ​Nomura, Goldman Sachs, JPMorgan set Nifty targets for 2027. How much upside do they see? — ET Markets, 2026-12-08. https://economictimes.indiatimes.com/markets/stocks/news/nomura-goldman-sachs-jpmorgan-set-nifty-targets-for-2027-how-much-upside-do-they-see/slideshow/136549030.cms
- Source: Sensex today | Stock Market Live: Sensex rises 500 pts, Nifty crosses 26,000; Asian Paints, Titan lead gainers — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-8-december-2026/article71787635.ece
- Historical analogues: 2025-07-14 (d=0.75), 2025-07-21 (d=0.83), 2025-08-04 (d=1.41)

### [AMBER 5.09] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 47501.94, z20 -1.77, zc 0.03, resid-z -5.03 [unexplained], 1d 0.21%, |z20|=1.77; 1y-pct=1
- eth_usd [CRYPTO]: last 1444.80, z20 -1.67, zc 0.04, resid-z -4.03 [unexplained], 1d 0.19%, |z20|=1.67; 1y-pct=1
- dyn_coin [EQUITIES]: last 98.51, z20 -1.16, zc -1.28, resid-z -0.55 [quiet], 1d 7.87%, 1y-pct=1
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-22 (z-distance 0.35).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.626 vs dyn_coin, historically leads by 1d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.505 vs btc_usd, historically leads by 5d
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.599 vs eth_usd
- Watch next: vix (inverse) — not yet - watch; rho -0.556 vs eth_usd
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.53 vs eth_usd
- Source: Crude oil price today: Brent futures fall on signs of improving global supplies — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/commodities/crude-oil-price-today-brent-futures-fall-on-signs-of-improving-global-supplies/article71789984.ece
- Source: Amid fears of new-age tech, Bitcoin recovers from 3-year low — ET Markets, 2026-12-08. https://economictimes.indiatimes.com/markets/cryptocurrency/crypto-news/amid-fears-of-new-age-tech-bitcoin-recovers-from-3-year-low/articleshow/136546192.cms
- Source: Global Market Today: Asian stocks drop on AI trade woes, oil declines — ET Markets, 2026-12-08. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-drop-on-ai-trade-woes-oil-declines/articleshow/136545039.cms
- Historical analogues: 2025-10-22 (d=0.35), 2025-03-31 (d=0.47), 2026-05-22 (d=0.52)

### [AMBER 4.68] commodities · 2 series ↓
- brent [COMMODITIES]: last 89.41, z20 -1.85, zc -0.22, resid-z -1.35 [quiet], 1d -0.53%, |z20|=1.85
- wti [COMMODITIES]: last 81.04, z20 -1.55, zc -0.27, resid-z -1.07 [quiet], 1d -0.67%, |z20|=1.55
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_adanient_bo (rho -0.479 via wti, z -2.68, reacted); dyn_inoxindia_ns (rho -0.431 via brent, z 2.04, reacted); dyn_jiofin_bo (rho -0.41 via brent, z -1.62, reacted); nifty_metal (rho -0.41 via wti, z -0.43, quiet); dyn_muthootfin_ns (rho -0.393 via wti, z -0.29, quiet)
- Watch next: brent_wti_spread (inverse) — not yet - watch; rho -0.337 vs wti, historically leads by 4d
- **India receivers**: dyn_adanient_bo (rho -0.479, z -2.68); dyn_inoxindia_ns (rho -0.431, z 2.04); dyn_jiofin_bo (rho -0.41, z -1.62); nifty_metal (rho -0.41, z -0.43)
- Source: Indian bonds rally alongside Treasuries as oil slips — ET Markets, 2026-12-08. https://economictimes.indiatimes.com/markets/bonds/indian-bonds-rally-alongside-treasuries-as-oil-slips/articleshow/136550128.cms
- Source: Brent Crude Slips Below $90 as Traders Shrug Off Tanker Attacks — OilPrice, 2026-12-08. https://oilprice.com/Latest-Energy-News/World-News/Brent-Crude-Slips-Below-90-as-Traders-Shrug-Off-Tanker-Attacks.html
- Source: Crude oil price today: Brent futures fall on signs of improving global supplies — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/commodities/crude-oil-price-today-brent-futures-fall-on-signs-of-improving-global-supplies/article71789984.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [RED 4.68] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2553.15, z20 -2.68, zc -1.32, resid-z 0.14 [quiet], 1d -2.29%, |z20|=2.68
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.727 via dyn_adanient_bo, z -0.43, quiet); dyn_jiofin_bo (rho 0.552 via dyn_adanient_bo, z -1.62, reacted); nifty_midcap_100 (rho 0.547 via dyn_adanient_bo, z 2.08, reacted); dyn_muthootfin_ns (rho 0.547 via dyn_adanient_bo, z -0.29, quiet); nifty_50 (rho 0.509 via dyn_adanient_bo, z 1.6, reacted)
- Watch next: nifty_metal (co-move) — not yet - watch; rho 0.727 vs dyn_adanient_bo, historically leads by 5d
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.547 vs dyn_adanient_bo, historically leads by 5d
- **India receivers**: nifty_metal (rho 0.727, z -0.43); dyn_jiofin_bo (rho 0.552, z -1.62); nifty_midcap_100 (rho 0.547, z 2.08); dyn_muthootfin_ns (rho 0.547, z -0.29)
- Source: Why Adani Power shares fell 9% in intraday today; buy or avoid? Stock up 33% in 1 year; know reason behind jump & slump — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/why-adani-power-shares-fell-9-in-intraday-today-buy-or-avoid-stock-up-33-in-1-year-know-reason-behind-jump-sl-11796707290408.html
- Source: Adani Enterprises' Rs 1,000 crore NCD issue opens tomorrow, offers up to 9.25% yield — ET Markets, 2026-12-08. https://economictimes.indiatimes.com/markets/stocks/news/adani-enterprises-rs-1000-crore-ncd-issue-opens-tomorrow-offers-up-to-9-25-yield/articleshow/136545704.cms
- Source: Adani Enterprises to raise ₹1,000 cr via NCDs, 75% of proceeds to go towards debt repayment — BusinessLine Mkts, 2026-12-07. https://www.thehindubusinessline.com/companies/adani-enterprises-to-raise-1000-cr-via-ncds-75-of-proceeds-to-go-towards-debt-repayment/article71785704.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (inverse) — not yet - watch; rho -0.508 vs dyn_tech, historically leads by 3d
- Source: Top IT stocks to buy: Nifty IT index up 24% since September 2026 end; Tech Mahindra, Coforge, TCS among 6 shares; list — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/top-it-stocks-to-buy-nifty-it-index-up-24-since-september-2026-end-tech-mahindra-coforge-tcs-among-6-shares-list-11796703530660.html
- Source: Amid fears of new-age tech, Bitcoin recovers from 3-year low — ET Markets, 2026-12-08. https://economictimes.indiatimes.com/markets/cryptocurrency/crypto-news/amid-fears-of-new-age-tech-bitcoin-recovers-from-3-year-low/articleshow/136546192.cms
- Source: Top stocks to watch today: AU Small, Dilip Buildcon, LG Electronics, VA Tech, Tips Films and 5 others in focus on 8 Dec — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/top-stocks-to-watch-today-au-small-dilip-buildcon-lg-electronics-va-tech-tips-films-and-5-others-in-focus-on-8-dec-11796695259355.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.27] dyn_techm_ns ↑
- dyn_techm_ns [EQUITIES]: last 958.20, z20 2.27, zc -0.18, resid-z -0.22 [quiet], 1d -0.50%, |z20|=2.27
- **Mechanism**: dyn_techm_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho 0.404 via dyn_techm_ns, z 2.04, reacted); dyn_havells_ns (rho -0.354 via dyn_techm_ns, z -0.97, quiet)
- **India receivers**: dyn_inoxindia_ns (rho 0.404, z 2.04); dyn_havells_ns (rho -0.354, z -0.97)
- Source: Top IT stocks to buy: Nifty IT index up 24% since September 2026 end; Tech Mahindra, Coforge, TCS among 6 shares; list — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/top-it-stocks-to-buy-nifty-it-index-up-24-since-september-2026-end-tech-mahindra-coforge-tcs-among-6-shares-list-11796703530660.html
- Source: Sensex today | Stock Market Highlights: Sensex rises 681 pts to close at 84,478, Nifty 50 jumps to 25,921; Tech Mahindra, HCL Tech top gainers — BusinessLine Mkts, 2026-12-07. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-highlights-7-december-2026/article71783458.ece
- Source: Nifty IT index jumps 3% today | LTM, Tech Mahindra, TCS among top gainers - Which IT stock to buy? Experts' views — Mint Markets, 2026-12-07. https://www.livemint.com/market/stock-market-news/nifty-it-index-jumps-3-today-ltm-tech-mahindra-tcs-among-top-gainers-which-it-stock-to-buy-experts-views-11796616425855.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-12-11 (d=0.03), 2025-02-10 (d=0.09)

### [AMBER 4.1] dyn_bac ↓
- dyn_bac [EQUITIES]: last 46.56, z20 -2.10, zc -0.95, resid-z -0.19 [quiet], 1d -0.52%, |z20|=2.10; 1y-pct=0
- **Mechanism**: dyn_bac ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: vix (inverse) — not yet - watch; rho -0.614 vs dyn_bac, historically leads by 1d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.726 vs dyn_bac
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.698 vs dyn_bac
- Watch next: sp500 (co-move) — not yet - watch; rho 0.65 vs dyn_bac
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.527 vs dyn_bac
- Source: Indian refiners likely to continue to procure crude from W Asia, South America in December — BusinessLine Mkts, 2026-12-06. https://www.thehindubusinessline.com/markets/commodities/indian-refiners-likely-to-continue-to-procure-crude-from-w-asia-s-america-in-december/article71784172.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-23 (d=0.03), 2025-03-31 (d=0.12)

### [AMBER 3.95] tips_10y_real ↑
- tips_10y_real [RATES]: last 2.90, z20 0.95, zc -0.86, resid-z -0.31 [quiet], 1d -1.69%, 1d move -5.0bps ≥ 5bps
- **Mechanism**: tips_10y_real ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: ust_10y (co-move) — not yet - watch; rho 0.947 vs tips_10y_real, historically leads by 1d
- Watch next: ust_30y (co-move) — not yet - watch; rho 0.899 vs tips_10y_real, historically leads by 1d
- Watch next: ust_2y (co-move) — not yet - watch; rho 0.847 vs tips_10y_real, historically leads by 1d
- Watch next: dyn_bond (inverse) — not yet - watch; rho -0.865 vs tips_10y_real
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.602 vs tips_10y_real, historically leads by 1d
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-22 (d=0.07), 2025-04-09 (d=0.09)

## Watchlist (below surfacing floor)
dyn_nvda ↓ (3.95), dyn_tgt ↑ (3.87), dyn_2545_tw ↓ (3.85), dyn_lth ↑ (3.83), dyn_aplapollo_ns ↓ (3.02), nifty_it ↑ (3.01), corn ↑ (2.97), dyn_4417_t ↑ (2.78), dyn_atherenerg_ns ↑ (2.22), india_vix ↓ (2.04), dyn_inoxindia_ns ↑ (2.04), fx · 2 series ↓ (2.01)

## India macro
- nifty_50: 26034.5996 (1d 0.44%, z20 1.60, flag amber)
- nifty_midcap_100: 62905.1992 (1d 1.06%, z20 2.08, flag amber)
- usd_inr: 92.6125 (1d -0.39%, z20 -0.85, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4162 (1d 0.62%, z20 -0.21, flag none)
- Next India prints: AMFI SIP / MF flows T-0d · NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-3d · Kharif sowing data T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 63.4 — "Indian bonds rally alongside Treasuries as oil slips"
- INOXINDIA.NS (INOX INDIA LIMITED) score 60.3 — "Indian bonds rally alongside Treasuries as oil slips"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 60.3 — "Indian bonds rally alongside Treasuries as oil slips"
- INDIANB.NS (INDIAN BANK) score 51.3 — "1.8 TRILLION APARTMENT-DEBT CRISIS CLAIMS FIRST BANKING VICTIM United Fidelity Bank collap"
- BAC (Bank of America Corporation) score 38.6 — "1.8 TRILLION APARTMENT-DEBT CRISIS CLAIMS FIRST BANKING VICTIM United Fidelity Bank collap"
- HDB (HDFC Bank Limited) score 36.1 — "1.8 TRILLION APARTMENT-DEBT CRISIS CLAIMS FIRST BANKING VICTIM United Fidelity Bank collap"
- IDBI.NS (IDBI BANK LIMITED) score 34.2 — "1.8 TRILLION APARTMENT-DEBT CRISIS CLAIMS FIRST BANKING VICTIM United Fidelity Bank collap"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 34.2 — "1.8 TRILLION APARTMENT-DEBT CRISIS CLAIMS FIRST BANKING VICTIM United Fidelity Bank collap"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 34.2 — "1.8 TRILLION APARTMENT-DEBT CRISIS CLAIMS FIRST BANKING VICTIM United Fidelity Bank collap"
- NVDA (NVIDIA Corporation) score 33.2 — "NVDA - NYT REVEALS JENSEN HUANG'S $26 BILLION ESTATE-TAX STRATEGY Nvidia CEO Jensen Huang "
- TECHM.NS (TECH MAHINDRA LIMITED) score 30.2 — "AI MODELS REPORTEDLY DISCOVER WEAKNESS IN BITCOIN-RELATED CRYPTOGRAPHY Anthropic and OpenA"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 29.4 — "AI MODELS REPORTEDLY DISCOVER WEAKNESS IN BITCOIN-RELATED CRYPTOGRAPHY Anthropic and OpenA"
- TECH (Bio-Techne Corp) score 29.4 — "AI MODELS REPORTEDLY DISCOVER WEAKNESS IN BITCOIN-RELATED CRYPTOGRAPHY Anthropic and OpenA"
- TGT (Target Corporation) score 24.9 — "HIGGSFIELD CEO SEES $10 BILLION RUN RATE BY END OF 2027 Higgsfield CEO Alex Mashrabov said"
- OHI (Omega Healthcare Investors, In) score 24.3 — "EMERGING MARKETS SEE $22.8 BILLION IN FOREIGN OUTFLOWS IN NOVEMBER Foreign investors withd"
- 301077.SZ (CHINASTARS) score 21.8 — "NVDA - BAIRD CUTS NVIDIA PRICE TARGET BY 23% TO $154 Baird's Tristan Gerra lowered Nvidia'"
- COIN (Coinbase Global, Inc.) score 17.1 — "ANT - ANTHROPIC SHARES FALL 5.4% AS CEO BACKS GLOBAL AI PAUSE Anthropic shares fell 5.4% t"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 16.8 — "SPACEX FACES CONGRESSIONAL SCRUTINY OVER AI DATA CENTERS Rep. Jamie Raskin, incoming House"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 16.6 — "NVDA - NYT REVEALS JENSEN HUANG'S $26 BILLION ESTATE-TAX STRATEGY Nvidia CEO Jensen Huang "
- BLLN (BillionToOne, Inc.) score 16.0 — "EMERGING MARKETS SEE $22.8 BILLION IN FOREIGN OUTFLOWS IN NOVEMBER Foreign investors withd"
- TATASTEEL.BO (TATA STEEL LTD.) score 13.0 — "Stock Market Highlights: Sensex ends 468 pts higher, Nifty above 25,800; TCS jumps 4%, JSW"
- LTH (Life Time Group Holdings, Inc.) score 12.9 — "NVDA - NYT REVEALS JENSEN HUANG'S $26 BILLION ESTATE-TAX STRATEGY Nvidia CEO Jensen Huang "
- BOND (PIMCO Active Bond Exchange-Tra) score 12.8 — "Indian bonds rally alongside Treasuries as oil slips"
- CHKP (Check Point Software Technolog) score 12.5 — "Monomark Engineering IPO Allotment Status: Check allotment online on Bigshare, BSE and NSE"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 11.7 — "Tata Motors among 5 stocks showing White Marubozu pattern"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 11.7 — "Tata Motors among 5 stocks showing White Marubozu pattern"
- GLO.PA (GL Events) score 9.0 — "HIGGSFIELD CEO SEES $10 BILLION RUN RATE BY END OF 2027 Higgsfield CEO Alex Mashrabov said"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 8.6 — "Why Apcotex Industries shares jumped 15% in a week? What's driving the stock rally and sho"
- BZ=F (Brent Crude Oil Last Day Finan) score 7.5 — "STOCKS OF CRUDE OIL IN THE US STRATEGIC PETROLEUM RESERVE FELL TO 267.1 MLN BARRELS LAST W"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 7.3 — "EMERGING MARKETS SEE $22.8 BILLION IN FOREIGN OUTFLOWS IN NOVEMBER Foreign investors withd"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 7.2 — "EMERGING MARKETS SEE $22.8 BILLION IN FOREIGN OUTFLOWS IN NOVEMBER Foreign investors withd"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 7.0 — "Why Adani Power shares fell 9% in intraday today; buy or avoid? Stock up 33% in 1 year; kn"
- TSLA (Tesla, Inc.) score 6.6 — "Tesla-SpaceX merger talks collapse: $168 billion wiped out in record stock rout; what's ne"
- JIOFIN.BO (Jio Financial Services Limited) score 5.5 — "‘We live on a pension and Social Security’: My wife and I are financially secure, but we’r"
- META (Meta) score 5.3 — "Why Meta’s stock is bucking the tech sector’s weakness and charming investors"
- MS (Morgan Stanley) score 5.2 — "​Nomura, Goldman Sachs, JPMorgan set Nifty targets for 2027. How much upside do they see?"
- JUSTDIAL.BO (JUST DIAL LTD.) score 4.7 — "Bitcoin’s doomsday clock is ticking again. Is the AI encryption scare just a blip, or some"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.9 — "Multibagger defence stock Apollo Micro Systems retraces 8% from record high; opportunity t"
- ETERNAL.NS (ETERNAL LIMITED) score 2.0 — "Bharti Airtel, Eternal among 8 largecap stocks Axis Securities sees rising up to 23%"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.3 — "Kaynes Technology among 5 stocks hitting 52-week low; shares slipped up to 16% in a month"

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