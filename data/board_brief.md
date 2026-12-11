# Transmission Layer — board brief · 2026-12-11 01:29Z

data as of **2026-12-11** · 97 series · 8 red / 32 amber · 8 events surfaced (22 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.75, 2d in regime; vol-pct None, breadth-off 0.75, Markov P(high-vol) 0.988)
- [INVERTED] **safe_haven_gold** — corr20 -0.45, corr60 -0.29, last shift 2026-10-21. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.9, last shift 2026-01-29. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.5, corr60 0.22, last shift 2026-09-21. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.3, corr60 0.06, last shift 2026-10-22. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.91, last shift 2026-09-22. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.01, corr60 0.04, last shift 2026-10-15. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.13, corr60 -0.01, last shift 2026-08-17. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.61, corr60 0.42, last shift 2026-10-21. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- **SETUP** ust_10y → usd_jpy: leads 1d (ccf 0.459, β 0.2366, p 0.0); driver zc -1.59 → expected -0.425%. Type hit-rate 0.818 (n=1682).
- **SETUP** vix → india_vix: leads 1d (ccf 0.359, β 0.2231, p 0.00503); driver zc 2.83 → expected 5.94%. Type hit-rate 0.818 (n=1682).
- **SETUP** sp500 → india_vix: leads 1d (ccf -0.358, β -2.2668, p 0.008); driver zc -2.77 → expected 6.63%. Type hit-rate 0.818 (n=1682).
- **SETUP** russell_2000 → india_vix: leads 1d (ccf -0.296, β -1.407, p 0.00092); driver zc -2.58 → expected 4.201%. Type hit-rate 0.818 (n=1682).
- **SETUP** dow_jones → hang_seng: leads 1d (ccf 0.276, β 0.3627, p 0.0); driver zc -3.92 → expected -1.142%. Type hit-rate 0.818 (n=1682).
- **SETUP** aud_usd → usd_cny: leads 1d (ccf -0.27, β -0.081, p 0.0); driver zc -3.3 → expected 0.128%. Type hit-rate 0.818 (n=1682).
- Track record · residual_reversion: hit-rate **0.511** (n=1173) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.818** (n=1682) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.588** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [AMBER 7.95] cross-asset · 7 series ↓
- dyn_bac [EQUITIES]: last 45.29, z20 -2.36, zc -1.71, resid-z -0.08 [priced], 1d -2.47%, |z20|=2.36; 1y-pct=0
- dyn_nvda [EQUITIES]: last 125.51, z20 -1.95, zc -1.24, resid-z 1.87 [unexplained], 1d -5.50%, 1y-pct=0
- sp500 [INDICES]: last 7045.79, z20 -1.75, zc -2.77, resid-z -0.67 [priced], 1d -2.92%, |z20|=1.75
- dow_jones [INDICES]: last 49138.13, z20 -1.53, zc -3.92, resid-z -0.48 [priced], 1d -3.15%, |z20|=1.53
- hy_oas [RATES]: last 3.65, z20 0.69, zc 0.63, resid-z 0.41 [quiet], 1d 1.39%, 1y-pct=98
- vix [INDICES]: last 26.25, z20 0.62, zc 2.83, resid-z n/a [moved], 1d 26.63%, 1-session move +26.63% ≥ 15.0%
- ig_oas [RATES]: last 0.95, z20 0.19, zc 0.00, resid-z -0.29 [quiet], 1d 0.00%, 1y-pct=96
- **Mechanism**: cross-asset · 7 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-21 (z-distance 0.75).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho -0.552 via ig_oas, z 0.07, quiet)
- Watch next: ust_2y (inverse) — not yet - watch; rho -0.659 vs hy_oas
- Watch next: tips_10y_real (inverse) — not yet - watch; rho -0.602 vs hy_oas
- Watch next: dyn_coin (co-move) — not yet - watch; rho 0.593 vs dyn_bac
- Watch next: dax (co-move) — not yet - watch; rho 0.57 vs dow_jones
- Watch next: ftse_100 (co-move) — not yet - watch; rho 0.569 vs dow_jones
- **India receivers**: midcap_largecap_ratio (rho -0.552, z 0.07)
- Source: Nvidia has lost nearly $1 trillion in market cap since Jensen Huang’s return — MarketWatch Top, 2026-12-10. https://www.marketwatch.com/story/nvidia-has-lost-nearly-1-trillion-in-market-cap-since-jensen-huangs-return-61f70ce4?mod=mw_rss_topstories
- Source: Jensen Huang outlines new plan to stop Nvidia chip smuggling as he appears before Congress once more — MarketWatch Top, 2026-12-10. https://www.marketwatch.com/story/jensen-huang-outlines-new-plan-to-stop-nvidia-chip-smuggling-as-he-appears-before-congress-once-more-3dfd17f4?mod=mw_rss_topstories
- Source: Wall Street WhatsApp Retention Rules to Get SEC Overhaul — Mint Markets, 2026-12-10. https://www.livemint.com/market/wall-street-whatsapp-retention-rules-to-get-sec-overhaul-11796930634542.html
- Historical analogues: 2025-10-21 (d=0.75), 2025-10-31 (d=1.15), 2025-08-28 (d=1.21)

### [RED 7.18] cross-asset · 3 series ↓
- gold_silver_ratio [DERIVED]: last 85.89, z20 0.86, zc n/a, resid-z n/a [quiet], 1d 0.10%, GSR>85 (extreme high); 1y-pct=98
- comex_silver [COMMODITIES]: last 42.87, z20 -0.56, zc -0.03, resid-z -0.06 [quiet], 1d -0.10%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- comex_gold [COMMODITIES]: last 3681.60, z20 -0.24, zc -0.00, resid-z 0.12 [quiet], 1d -0.01%, 1y-pct=4; co-occur[gold_silver] same-direction (channel VALID)
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.605 via comex_gold, z -0.47, quiet); nifty_metal (rho 0.469 via comex_silver, z -1.06, reacted)
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.585 vs comex_silver, historically leads by 4d
- Watch next: stoxx_50 (inverse) — not yet - watch; rho -0.52 vs gold_silver_ratio, historically leads by 3d
- Watch next: cac_40 (co-move) — not yet - watch; rho 0.513 vs comex_silver, historically leads by 4d
- Watch next: comex_copper (inverse) — not yet - watch; rho -0.671 vs gold_silver_ratio
- Watch next: dax (co-move) — not yet - watch; rho 0.592 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.605, z -0.47); nifty_metal (rho 0.469, z -1.06)
- Source: Gold Holds Decline as Stubborn US Inflation Fuels Rate-Hike Bets — Mint Markets, 2026-12-10. https://www.livemint.com/market/gold-holds-decline-as-stubborn-us-inflation-fuels-rate-hike-bets-11796947129856.html
- Source: Gold delivers worst return in 10 years, down 16% in 11 months of 2026, says World Gold Council — BusinessLine Mkts, 2026-12-10. https://www.thehindubusinessline.com/markets/gold/gold-delivers-worst-return-in-10-years-down-16-in-11-months-of-2026-says-world-gold-council/article71799605.ece
- Source: Gold price forecast: Can bullion rally to  ₹1.36 lakh/10g after US Fed rate hike? FXEmpire identifies 3 upside targets — Mint Markets, 2026-12-10. https://www.livemint.com/market/commodities/gold-price-forecast-can-bullion-rally-to-rs-1-36-lakh-10g-after-us-fed-rate-hike-fxempire-identifies-3-upside-targets-11796899274060.html
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [RED 5.73] dyn_eternal_ns ↑
- dyn_eternal_ns [EQUITIES]: last 406.30, z20 3.73, zc 0.35, resid-z 1.01 [quiet], 1d 0.98%, |z20|=3.73; 1y-pct=100
- **Mechanism**: dyn_eternal_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Swiggy, Eternal rally: is quick commerce finally turning a corner? — Mint Markets, 2026-12-10. https://www.livemint.com/market/mark-to-market/swiggy-eternal-rally-is-quick-commerce-finally-turning-a-corner-11796885734005.html
- Source: Market Trading Guide: Eternal, Aether Industries among 4 stocks to buy on Thursday for healthy returns — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/stocks/news/market-trading-guide-eternal-aether-among-4-stocks-to-buy-on-thursday-for-healthy-returns/slideshow/136598585.cms
- Source: Eternal becomes 22nd largest firm by m-cap, surpassing ITC, Bajaj Auto; shares hit 52-week high  | Buy, sell or hold? — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/eternal-shares-hit-52-week-high-becomes-22nd-largest-firm-by-m-cap-surpassing-itc-bajaj-auto-buy-sell-or-hold-11796812917259.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-28 (d=0.02), 2026-06-30 (d=0.04)

### [RED 5.31] dxy ↑
- dxy [FX]: last 105.64, z20 2.31, zc 0.01, resid-z 0.23 [quiet], 1d 0.00%, 20d range extreme; |z20|=2.31; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.413 via dxy, z 1.4, reacted); dyn_indusindbk_bo (rho -0.361 via dxy, z 0.92, quiet)
- Watch next: dyn_bond (inverse) — not yet - watch; rho -0.504 vs dxy, historically leads by 1d
- **India receivers**: dyn_techm_ns (rho -0.413, z 1.4); dyn_indusindbk_bo (rho -0.361, z 0.92)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [AMBER 4.71] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 47141.96, z20 -1.39, zc -0.38, resid-z 0.37 [quiet], 1d -1.57%, 1y-pct=1
- eth_usd [CRYPTO]: last 1455.82, z20 -1.20, zc -0.09, resid-z 1.58 [unexplained], 1d -0.37%, 1y-pct=2
- dyn_coin [EQUITIES]: last 100.54, z20 -0.79, zc -1.30, resid-z 2.36 [unexplained], 1d -6.38%, 1y-pct=2
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-22 (z-distance 0.24).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_karurvysya_ns (rho 0.359 via btc_usd, z -1.48, reacted)
- Watch next: vix (inverse) — not yet - watch; rho -0.551 vs eth_usd
- **India receivers**: dyn_karurvysya_ns (rho 0.359, z -1.48)
- Source: Global Market Today: Asian stocks slide as AI jitters sink tech firms — ET Markets, 2026-12-11. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-slide-as-ai-jitters-sink-tech-firms/articleshow/136639469.cms
- Source: Bitcoin’s Rebound Stalls as AI Funding Fears Hit Risk Appetite — Mint Markets, 2026-12-10. https://www.livemint.com/market/bitcoins-rebound-stalls-as-ai-funding-fears-hit-risk-appetite-11796937997743.html
- Source: Rystad Sees Global LNG Output Jumping 66 Million Tonnes in 2027 — OilPrice, 2026-12-10. https://oilprice.com/Latest-Energy-News/World-News/Rystad-Sees-Global-LNG-Output-Jumping-66-Million-Tonnes-in-2027.html
- Historical analogues: 2025-10-22 (d=0.24), 2025-10-30 (d=0.25), 2025-03-31 (d=0.37)

### [RED 4.7] natgas ↑
- natgas [COMMODITIES]: last 4.02, z20 2.70, zc 0.00, resid-z 3.15 [unexplained], 1d 0.00%, |z20|=2.70
- **Mechanism**: natgas ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: comex_gold (inverse) — not yet - watch; rho -0.068 vs natgas, historically leads by 4d
- Watch next: comex_silver (inverse) — not yet - watch; rho -0.052 vs natgas, historically leads by 4d
- Watch next: gold_silver_ratio (co-move) — not yet - watch; rho 0.036 vs natgas, historically leads by 4d
- Source: Higher Costs Could Derail The Next U.S. LNG Expansion Wave — OilPrice, 2026-12-10. https://oilprice.com/Energy/Crude-Oil/Higher-Costs-Could-Derail-The-Next-US-LNG-Expansion-Wave.html
- Source: Rystad Sees Global LNG Output Jumping 66 Million Tonnes in 2027 — OilPrice, 2026-12-10. https://oilprice.com/Latest-Energy-News/World-News/Rystad-Sees-Global-LNG-Output-Jumping-66-Million-Tonnes-in-2027.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (inverse) — not yet - watch; rho -0.542 vs dyn_tech, historically leads by 3d
- Source: Global Market Today: Asian stocks slide as AI jitters sink tech firms — ET Markets, 2026-12-11. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-slide-as-ai-jitters-sink-tech-firms/articleshow/136639469.cms
- Source: Stocks to watch, Dec 10: HFCL, Coal India, SAIL, Zydus, Mphasis, Aditya Infotech, Dynamatic Tech, NTPC Green, JSW Infa — BusinessLine Mkts, 2026-12-10. https://www.thehindubusinessline.com/markets/stocks-to-watch-dec-10-hfcl-coal-india-sail-zydus-mphasis-aditya-infotech-dynamatic-tech-ntpc-green-jsw-infa/article71798162.ece
- Source: US market climbs higher after tech recovery; Fed meeting in focus: Fed Rate Meeting Live Updates — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/stock-market-live-updates-dow-jones-nasdaq-sp-500-nvidia-microsoft-amazon-apple-tesla-fed-rate-decision-treasury-yield-news-9th-december-2026/liveblog/136578902.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.49] usd_jpy ↑
- usd_jpy [FX]: last 161.56, z20 2.49, zc 0.65, resid-z 0.36 [quiet], 1d 0.29%, |z20|=2.49
- **Mechanism**: usd_jpy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.577 via usd_jpy, z 0.07, quiet); dyn_aplapollo_ns (rho 0.414 via usd_jpy, z -0.69, quiet); nifty_midcap_100 (rho 0.357 via usd_jpy, z 0.56, quiet)
- Watch next: midcap_largecap_ratio (co-move) — not yet - watch; rho 0.577 vs usd_jpy
- **India receivers**: midcap_largecap_ratio (rho 0.577, z 0.07); dyn_aplapollo_ns (rho 0.414, z -0.69); nifty_midcap_100 (rho 0.357, z 0.56)
- Source: US dollar jumps against yen after Fed delivers hawkish rate hike — ET Markets, 2026-12-10. https://economictimes.indiatimes.com/markets/forex/forex-news/us-dollar-jumps-against-yen-after-fed-delivers-hawkish-rate-hike/articleshow/136608890.cms
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-12 (d=0.0), 2025-07-30 (d=0.01)

## Watchlist (below surfacing floor)
dyn_adanient_bo ↓ (4.25), dyn_lth ↓ (4.0), dyn_2545_tw ↓ (3.91), brent ↓ (3.59), tips_10y_real ↓ (3.44), fx · 2 series ↓ (3.1), dyn_coalindia_ns ↓ (3.02), ust_2s10s ↓ (2.95), dyn_aplapollo_ns ↓ (2.69), aud_usd ↓ (2.65), dyn_4417_t ↑ (2.46), dyn_atherenerg_ns ↑ (2.05)

## India macro
- nifty_50: 25722.4492 (1d -0.93%, z20 0.34, flag none)
- nifty_midcap_100: 62254.0000 (1d -0.76%, z20 0.56, flag none)
- usd_inr: 92.6570 (1d 0.17%, z20 -0.52, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4202 (1d 0.17%, z20 0.07, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-0d · Kharif sowing data T-0d · India CPI T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 72.1 — "Indian bonds inch lower ahead of new 10-year note supply"
- INOXINDIA.NS (INOX INDIA LIMITED) score 69.1 — "Inox Wind among 6 stocks hitting 52-week low; slipped up to 24% in a month"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 68.1 — "Indian bonds inch lower ahead of new 10-year note supply"
- INDIANB.NS (INDIAN BANK) score 48.3 — "Indian bonds inch lower ahead of new 10-year note supply"
- BAC (Bank of America Corporation) score 33.8 — "SAT rejects former IndusInd Bank CEO Khurana's plea for wider document access"
- HDB (HDFC Bank Limited) score 32.1 — "SAT rejects former IndusInd Bank CEO Khurana's plea for wider document access"
- OHI (Omega Healthcare Investors, In) score 31.1 — "KEC International shares rise 8% despite 57% fall in 2026 so far | What should investors d"
- IDBI.NS (IDBI BANK LIMITED) score 29.9 — "SAT rejects former IndusInd Bank CEO Khurana's plea for wider document access"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 29.9 — "SAT rejects former IndusInd Bank CEO Khurana's plea for wider document access"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 29.9 — "SAT rejects former IndusInd Bank CEO Khurana's plea for wider document access"
- NVDA (NVIDIA Corporation) score 28.9 — "Jensen Huang outlines new plan to stop Nvidia chip smuggling as he appears before Congress"
- TECHM.NS (TECH MAHINDRA LIMITED) score 27.6 — "Broker’s Call: CMR Green Technologies (Buy)"
- 301077.SZ (CHINASTARS) score 27.4 — "Can Macron's Nuclear Push Keep France Ahead of China?"
- TGT (Target Corporation) score 27.3 — "KEC International shares rise 8% despite 57% fall in 2026 so far | What should investors d"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 27.2 — "Broker’s Call: CMR Green Technologies (Buy)"
- TECH (Bio-Techne Corp) score 27.2 — "Broker’s Call: CMR Green Technologies (Buy)"
- CHKP (Check Point Software Technolog) score 24.0 — "Mphasis shares fall 3% on Blackstone stake sale reports | Check details, stock returns"
- BLLN (BillionToOne, Inc.) score 19.8 — "DeepSeek weighs $250 billion IPO valuation, filing by early February, people say"
- TATASTEEL.BO (TATA STEEL LTD.) score 18.1 — "Sensex Today | Nifty 50 | Stock Market Highlights: Sensex tumbles 694 pts, Nifty ends belo"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 16.9 — "Iran Shuts Down Public Institutions as Energy Crisis Deepens"
- COIN (Coinbase Global, Inc.) score 15.6 — "SEBI proposes easing ESG rating norms, entry of global players"
- LTH (Life Time Group Holdings, Inc.) score 14.7 — "Time Person of the Year Fake Cover Sparks Mamdani-Betting Mania"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 14.0 — "Simpliwork rents 3.5 lakh sq ft office space from Tata Realty"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 14.0 — "Simpliwork rents 3.5 lakh sq ft office space from Tata Realty"
- BOND (PIMCO Active Bond Exchange-Tra) score 13.8 — "Eurozone bond yields edge lower after US Treasury yields decline"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 13.1 — "Jensen Huang outlines new plan to stop Nvidia chip smuggling as he appears before Congress"
- GLO.PA (GL Events) score 12.0 — "Ashiana Housing inks pact to build senior living homes with Rs 1k cr revenue potential in "
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 11.5 — "Nifty prediction for tomorrow: Experts warn of more profit-booking; RSI below 60. Check su"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 10.7 — "Stock Market Highlights: Sensex rises 105 pts, Nifty ends above 25,950; HCLTech jumps 3%, "
- JUSTDIAL.BO (JUST DIAL LTD.) score 9.8 — "Did the Fed just go too far in hiking rates? Cracks in AI debt and riskier credit say so."
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 8.9 — "AU Small Finance Bk raises Rs 6,000 cr via QIP"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 8.1 — "AU Small Finance Bk raises Rs 6,000 cr via QIP"
- TSLA (Tesla, Inc.) score 5.9 — "Tesla’s stock could fall another 26% now that a SpaceX merger is off the table, analyst sa"
- MS (Morgan Stanley) score 5.8 — "JPMorgan Sees Bigger AI Opportunity in Power Than Data Centers"
- ETERNAL.NS (ETERNAL LIMITED) score 5.5 — "Swiggy, Eternal rally: is quick commerce finally turning a corner?"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.4 — "240% and 140% multibagger returns! Jojo, Avenique set for stock split and 6:1 bonus issue:"
- JIOFIN.BO (Jio Financial Services Limited) score 4.9 — "Planning to pay off debt and save more in 2027? Why Wednesday’s Fed decision is critical f"
- META (Meta) score 3.4 — "SEBI, Meta launch WhatsApp scam alerts to flag suspicious investment messages"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.8 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.8 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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