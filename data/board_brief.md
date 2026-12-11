# Transmission Layer — board brief · 2026-12-11 10:59Z

data as of **2026-12-11** · 97 series · 8 red / 32 amber · 8 events surfaced (22 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.838, 2d in regime; vol-pct 0.926, breadth-off 0.75, Markov P(high-vol) 0.988)
- [INVERTED] **safe_haven_gold** — corr20 -0.39, corr60 -0.25, last shift 2026-10-21. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.9, last shift 2026-01-29. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.46, corr60 0.21, last shift 2026-09-21. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.22, corr60 0.06, last shift 2026-10-22. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.91, last shift 2026-09-22. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.01, corr60 0.05, last shift 2026-10-15. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.13, corr60 -0.01, last shift 2026-08-17. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.59, corr60 0.42, last shift 2026-10-21. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- **SETUP** ust_10y → usd_jpy: leads 1d (ccf 0.459, β 0.2366, p 0.0); driver zc -1.59 → expected -0.425%. Type hit-rate 0.822 (n=1728).
- **SETUP** sp500 → india_vix: leads 1d (ccf -0.357, β -2.2306, p 0.0078); driver zc -2.77 → expected 6.524%. Type hit-rate 0.822 (n=1728).
- **SETUP** russell_2000 → india_vix: leads 1d (ccf -0.296, β -1.3975, p 0.00084); driver zc -2.58 → expected 4.172%. Type hit-rate 0.822 (n=1728).
- **SETUP** russell_2000 → nifty_midcap_100: leads 1d (ccf 0.283, β 0.2428, p 0.0); driver zc -2.58 → expected -0.725%. Type hit-rate 0.822 (n=1728).
- **SETUP** sp500 → nifty_midcap_100: leads 1d (ccf 0.268, β 0.3053, p 1e-05); driver zc -2.77 → expected -0.893%. Type hit-rate 0.822 (n=1728).
- **SETUP** nasdaq_100 → nifty_midcap_100: leads 1d (ccf 0.255, β 0.2079, p 2e-05); driver zc -1.83 → expected -0.676%. Type hit-rate 0.822 (n=1728).
- Track record · residual_reversion: hit-rate **0.51** (n=1176) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.822** (n=1728) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.588** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 10.31] commodities · 2 series ↓
- brent [COMMODITIES]: last 83.29, z20 -4.48, zc -3.66, resid-z -1.10 [moved], 1d -7.64%, 1-session move -7.64% ≥ 1.5%; |z20|=4.48
- wti [COMMODITIES]: last 77.19, z20 -3.23, zc -2.68, resid-z -0.95 [moved], 1d -5.76%, 1-session move -5.76% ≥ 1.5%; |z20|=3.23
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho -0.412 via brent, z 1.28, reacted); dyn_jiofin_bo (rho -0.408 via brent, z -1.74, reacted); nifty_fmcg (rho -0.389 via wti, z 0.44, quiet); dyn_adanient_bo (rho -0.364 via wti, z -2.61, reacted); nifty_midcap_100 (rho -0.362 via wti, z 0.75, quiet)
- **India receivers**: dyn_inoxindia_ns (rho -0.412, z 1.28); dyn_jiofin_bo (rho -0.408, z -1.74); nifty_fmcg (rho -0.389, z 0.44); dyn_adanient_bo (rho -0.364, z -2.61)
- Source: Sensex today | Stock Market Highlights: Sensex up 765 pts, Nifty up 202 pts on easing oil — BusinessLine Mkts, 2026-12-11. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-11-december-2026/article71799429.ece
- Source: Goldman Sachs Sees Gulf Oil Exports Rising Despite Attacks — OilPrice, 2026-12-11. https://oilprice.com/Latest-Energy-News/World-News/Goldman-Sachs-Sees-Gulf-Oil-Exports-Rising-Despite-Attacks.html
- Source: Rupee gains on week as oil prices drop, AI worries draw foreign flows — ET Markets, 2026-12-11. https://economictimes.indiatimes.com/markets/forex/rupee-gains-on-week-as-oil-prices-drop-ai-worries-draw-foreign-flows/articleshow/136651307.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [AMBER 6.51] cross-asset · 6 series ↓
- dyn_bac [EQUITIES]: last 45.29, z20 -2.36, zc -1.71, resid-z -0.08 [priced], 1d -2.47%, |z20|=2.36; 1y-pct=0
- dyn_nvda [EQUITIES]: last 125.43, z20 -1.95, zc -1.26, resid-z 1.87 [unexplained], 1d -5.56%, 1y-pct=0
- sp500 [INDICES]: last 7045.79, z20 -1.75, zc -2.77, resid-z -0.67 [priced], 1d -2.92%, |z20|=1.75
- dow_jones [INDICES]: last 49138.13, z20 -1.53, zc -3.92, resid-z -0.38 [priced], 1d -3.15%, |z20|=1.53
- hy_oas [RATES]: last 3.65, z20 0.69, zc 0.63, resid-z 0.41 [quiet], 1d 1.39%, 1y-pct=98
- ig_oas [RATES]: last 0.95, z20 0.19, zc 0.00, resid-z -0.29 [quiet], 1d 0.00%, 1y-pct=96
- **Mechanism**: cross-asset · 6 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-21 (z-distance 0.78).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho -0.555 via ig_oas, z -0.78, quiet)
- Watch next: vix (inverse) — not yet - watch; rho -0.645 vs dyn_bac, historically leads by 1d
- Watch next: ust_2y (inverse) — not yet - watch; rho -0.659 vs hy_oas
- Watch next: tips_10y_real (inverse) — not yet - watch; rho -0.602 vs hy_oas
- Watch next: dyn_coin (co-move) — not yet - watch; rho 0.593 vs dyn_bac
- Watch next: ftse_100 (co-move) — not yet - watch; rho 0.562 vs dow_jones
- **India receivers**: midcap_largecap_ratio (rho -0.555, z -0.78)
- Source: Principal Financial stock tumbles as Wall Street wakes up to cyber incident that is locking thousands of employees from their 401(k) plans — MarketWatch Top, 2026-12-11. https://www.marketwatch.com/story/principal-financial-stock-tumbles-as-wall-street-wakes-up-to-cyber-incident-that-is-locking-thousands-of-employees-from-their-401-k-plans-3fbba9ad?mod=mw_rss_topstories
- Source: Investors hiding out in Walmart, Apple and Costco could be walking into a recession trap, Bank of America warns — MarketWatch Top, 2026-12-11. https://www.marketwatch.com/story/investors-hiding-out-in-walmart-apple-and-costco-could-be-walking-into-a-recession-trap-bank-of-america-warns-d6d80c98?mod=mw_rss_topstories
- Source: Nvidia's big money story: $1 for Jensen Huang, $20 million for Kress — ET Markets, 2026-12-11. https://economictimes.indiatimes.com/markets/stocks/nvidias-big-money-story-1-for-jensen-huang-20-million-for-kress/videoshow/136644793.cms
- Historical analogues: 2025-10-21 (d=0.78), 2025-10-31 (d=1.24), 2025-08-28 (d=1.29)

### [AMBER 6.29] cross-asset · 2 series ↑
- gold_silver_ratio [DERIVED]: last 85.05, z20 0.46, zc n/a, resid-z n/a [quiet], 1d -0.32%, GSR>85 (extreme high); 1y-pct=97
- comex_silver [COMMODITIES]: last 44.12, z20 -0.02, zc 0.16, resid-z 0.36 [quiet], 1d 0.49%, 1y-pct=4
- **Mechanism**: cross-asset · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.549 via comex_silver, z -1.09, reacted)
- Watch next: comex_gold (inverse) — not yet - watch; rho -0.661 vs gold_silver_ratio, historically leads by 4d
- Watch next: comex_copper (inverse) — not yet - watch; rho -0.678 vs gold_silver_ratio
- **India receivers**: dyn_muthootfin_ns (rho 0.549, z -1.09)
- Source: Silver price crashes 64% from record high! Will 2026 be worst year for white metal since 1981? Experts' views, target — Mint Markets, 2026-12-11. https://www.livemint.com/market/commodities/silver-price-crashes-64-from-record-high-will-2026-be-worst-year-for-white-metal-since-1981-experts-views-target-11796977845895.html
- Source: Gold, silver prices today, 11 Dec 2026: MCX Gold rate down to  ₹1.25 lakh, silver falls 3.5%: Should you buy the dip? — Mint Markets, 2026-12-11. https://www.livemint.com/market/commodities/gold-silver-prices-today-11-dec-2026-mcx-gold-rate-down-to-rs-1-25-lakh-silver-falls-3-5-should-you-buy-the-dip-11796965318857.html
- Source: Titan, Kalyan Jewellers, PC Jeweller to Lalithaa: Jewellery stocks dip up to 5% as gold, silver rate crash; buy or wait? — Mint Markets, 2026-12-11. https://www.livemint.com/market/stock-market-news/titan-kalyan-jewellers-pc-jeweller-to-lalithaa-jewellery-stocks-dip-up-to-5-as-gold-silver-rate-crash-buy-or-wait-11796962402627.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-29 (d=0.06), 2025-08-12 (d=0.14)

### [RED 5.69] cross-asset · 2 series ↓
- dyn_2545_tw [EQUITIES]: last 29.10, z20 -2.85, zc -2.71, resid-z 0.81 [moved], 1d -3.96%, |z20|=2.85; 1y-pct=0
- taiwan_weighted [INDICES]: last 36914.60, z20 -1.62, zc -3.57, resid-z 1.14 [moved], 1d -5.06%, |z20|=1.62
- **Mechanism**: cross-asset · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-06-18 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.354 via taiwan_weighted, z -0.78, quiet)
- Watch next: kospi (co-move) — not yet - watch; rho 0.58 vs dyn_2545_tw
- **India receivers**: midcap_largecap_ratio (rho 0.354, z -0.78)
- Source: Nvidia's big money story: $1 for Jensen Huang, $20 million for Kress — ET Markets, 2026-12-11. https://economictimes.indiatimes.com/markets/stocks/nvidias-big-money-story-1-for-jensen-huang-20-million-for-kress/videoshow/136644793.cms
- Source: Nvidia has lost nearly $1 trillion in market cap since Jensen Huang’s return — MarketWatch Top, 2026-12-10. https://www.marketwatch.com/story/nvidia-has-lost-nearly-1-trillion-in-market-cap-since-jensen-huangs-return-61f70ce4?mod=mw_rss_topstories
- Source: Jensen Huang outlines new plan to stop Nvidia chip smuggling as he appears before Congress once more — MarketWatch Top, 2026-12-10. https://www.marketwatch.com/story/jensen-huang-outlines-new-plan-to-stop-nvidia-chip-smuggling-as-he-appears-before-congress-once-more-3dfd17f4?mod=mw_rss_topstories
- Historical analogues: 2026-06-18 (d=0.0), 2025-12-30 (d=0.14), 2026-06-04 (d=0.24)

### [RED 4.89] natgas ↑
- natgas [COMMODITIES]: last 4.04, z20 2.89, zc 0.32, resid-z 2.71 [unexplained], 1d 1.69%, |z20|=2.89; 1y-pct=95
- **Mechanism**: natgas ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: gold_silver_ratio (co-move) — not yet - watch; rho 0.005 vs natgas, historically leads by 4d
- Watch next: comex_gold (inverse) — not yet - watch; rho -0.001 vs natgas, historically leads by 4d
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.001 vs natgas, historically leads by 4d
- Source: Russia’s Largest LNG Producer Turns to China Ahead of EU Import Ban — OilPrice, 2026-12-11. https://oilprice.com/Latest-Energy-News/World-News/Russias-Largest-LNG-Producer-Turns-to-China-Ahead-of-EU-Import-Ban.html
- Source: Higher Costs Could Derail The Next U.S. LNG Expansion Wave — OilPrice, 2026-12-10. https://oilprice.com/Energy/Crude-Oil/Higher-Costs-Could-Derail-The-Next-US-LNG-Expansion-Wave.html
- Source: Rystad Sees Global LNG Output Jumping 66 Million Tonnes in 2027 — OilPrice, 2026-12-10. https://oilprice.com/Latest-Energy-News/World-News/Rystad-Sees-Global-LNG-Output-Jumping-66-Million-Tonnes-in-2027.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [RED 4.85] dyn_eternal_ns ↑
- dyn_eternal_ns [EQUITIES]: last 407.20, z20 2.85, zc 0.05, resid-z -0.58 [quiet], 1d 0.14%, |z20|=2.85; 1y-pct=100
- **Mechanism**: dyn_eternal_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Swiggy, Eternal rally: is quick commerce finally turning a corner? — Mint Markets, 2026-12-10. https://www.livemint.com/market/mark-to-market/swiggy-eternal-rally-is-quick-commerce-finally-turning-a-corner-11796885734005.html
- Source: Market Trading Guide: Eternal, Aether Industries among 4 stocks to buy on Thursday for healthy returns — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/stocks/news/market-trading-guide-eternal-aether-among-4-stocks-to-buy-on-thursday-for-healthy-returns/slideshow/136598585.cms
- Source: Eternal becomes 22nd largest firm by m-cap, surpassing ITC, Bajaj Auto; shares hit 52-week high  | Buy, sell or hold? — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/eternal-shares-hit-52-week-high-becomes-22nd-largest-firm-by-m-cap-surpassing-itc-bajaj-auto-buy-sell-or-hold-11796812917259.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-28 (d=0.02), 2026-06-30 (d=0.04)

### [AMBER 4.73] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 46821.76, z20 -1.42, zc -0.02, resid-z -0.30 [quiet], 1d -0.12%, 1y-pct=1
- eth_usd [CRYPTO]: last 1459.62, z20 -1.16, zc 0.19, resid-z 1.29 [quiet], 1d 0.80%, 1y-pct=2
- dyn_coin [EQUITIES]: last 100.54, z20 -0.79, zc -1.30, resid-z 2.36 [unexplained], 1d -6.38%, 1y-pct=2
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-22 (z-distance 0.26).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: vix (inverse) — not yet - watch; rho -0.554 vs eth_usd
- Source: Bitcoin price today fails to hold rebound, slips to $46,000 levels amid AI fears — Here's what experts say on outlook — Mint Markets, 2026-12-11. https://www.livemint.com/market/cryptocurrency/bitcoin-price-today-fails-to-hold-rebound-slips-to-46-000-levels-amid-fears-over-ai-heres-what-experts-say-on-outlook-11796960320506.html
- Source: Global credit markets brace for record debt supply in 2027 — ET Markets, 2026-12-11. https://economictimes.indiatimes.com/markets/us-stocks/news/global-credit-markets-brace-for-record-debt-supply-in-2027/articleshow/136641651.cms
- Source: Global Market Today: Asian stocks slide as AI jitters sink tech firms — ET Markets, 2026-12-11. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-slide-as-ai-jitters-sink-tech-firms/articleshow/136639469.cms
- Historical analogues: 2025-10-22 (d=0.26), 2025-10-30 (d=0.26), 2026-04-02 (d=0.37)

### [RED 4.61] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2481.35, z20 -2.61, zc -0.74, resid-z -1.89 [unexplained], 1d -1.38%, |z20|=2.61
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.734 via dyn_adanient_bo, z -1.24, reacted); nifty_midcap_100 (rho 0.671 via dyn_adanient_bo, z 0.75, quiet); dyn_jiofin_bo (rho 0.639 via dyn_adanient_bo, z -1.74, reacted); nifty_fmcg (rho 0.615 via dyn_adanient_bo, z 0.44, quiet); dyn_muthootfin_ns (rho 0.599 via dyn_adanient_bo, z -1.09, reacted)
- Watch next: dyn_indianb_ns (co-move) — not yet - watch; rho 0.501 vs dyn_adanient_bo, historically leads by 3d
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.671 vs dyn_adanient_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.615 vs dyn_adanient_bo
- **India receivers**: nifty_metal (rho 0.734, z -1.24); nifty_midcap_100 (rho 0.671, z 0.75); dyn_jiofin_bo (rho 0.639, z -1.74); nifty_fmcg (rho 0.615, z 0.44)
- Source: Top 4 stocks to buy for up to 34% return: Jindal Stainless, Adani Energy Solutions, Astral, PNB Housing Finance — Mint Markets, 2026-12-11. https://www.livemint.com/market/stock-market-news/top-4-stocks-to-buy-for-up-to-34-return-jindal-stainless-adani-energy-solutions-astral-pnb-housing-finance-11796975155846.html
- Source: Top stocks to watch today: Adani Green, Aditya Birla Capital, AU Small Finance Bank, Meesho, and 10 others in focus — Mint Markets, 2026-12-11. https://www.livemint.com/market/stock-market-news/top-stocks-to-watch-today-adani-green-aditya-birla-capital-au-small-finance-bank-meesho-and-10-others-in-focus-11796954939274.html
- Source: Investors pile into Adani’s latest retail bond sale on first day — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/stocks/news/investors-pile-into-adanis-latest-retail-bond-sale-on-first-day/articleshow/136590737.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

## Watchlist (below surfacing floor)
dyn_tech ↑ (4.5), dyn_lth ↓ (4.0), usd_jpy ↑ (3.94), tips_10y_real ↓ (3.44), ust_2s10s ↓ (2.95), dyn_4417_t ↑ (2.46), fx · 2 series ↓ (2.45), comex_gold ↑ (2.39), usd_cny ↑ (2.28), aud_usd ↓ (1.88), brent_wti_spread ↓ (1.63), dyn_atherenerg_ns ↑ (1.59)

## India macro
- nifty_50: 25942.5508 (1d 0.87%, z20 1.07, flag none)
- nifty_midcap_100: 62379.5508 (1d 0.20%, z20 0.75, flag none)
- usd_inr: 92.4200 (1d -0.08%, z20 -0.93, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4045 (1d -0.66%, z20 -0.78, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-0d · Kharif sowing data T-0d · India CPI T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 74.8 — "FRENCH PRESIDENT MACRON: WE WILL HOLD A MEETING OF ANTI-BALLISTIC COALITION IN PARIS ON DE"
- INOXINDIA.NS (INOX INDIA LIMITED) score 71.1 — "Laurus Labs, Bank of India shares: Top 2 stocks to buy on 11 Dec; check expected returns, "
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 70.2 — "Laurus Labs, Bank of India shares: Top 2 stocks to buy on 11 Dec; check expected returns, "
- INDIANB.NS (INDIAN BANK) score 52.0 — "Laurus Labs, Bank of India shares: Top 2 stocks to buy on 11 Dec; check expected returns, "
- BAC (Bank of America Corporation) score 38.9 — "U.S. AIR FORCE RESTRICTS SOFTWARE PLATFORM AFTER CHINESE CODE DISCOVERY The U.S. Air Force"
- HDB (HDFC Bank Limited) score 36.3 — "Laurus Labs, Bank of India shares: Top 2 stocks to buy on 11 Dec; check expected returns, "
- IDBI.NS (IDBI BANK LIMITED) score 34.3 — "Laurus Labs, Bank of India shares: Top 2 stocks to buy on 11 Dec; check expected returns, "
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 34.3 — "Laurus Labs, Bank of India shares: Top 2 stocks to buy on 11 Dec; check expected returns, "
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 34.3 — "Laurus Labs, Bank of India shares: Top 2 stocks to buy on 11 Dec; check expected returns, "
- OHI (Omega Healthcare Investors, In) score 32.4 — "SAIL OFS for retail investors opens today, should you subscribe? Experts answer"
- NVDA (NVIDIA Corporation) score 31.4 — "NVDA - JENSEN HUANG ACKNOWLEDGES SECURITY FAILURES IN HOUSE INTELLIGENCE TESTIMONY Nvidia "
- TECHM.NS (TECH MAHINDRA LIMITED) score 31.2 — "Atomberg Technologies raises ₹596 cr in anchor round"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 30.8 — "Atomberg Technologies raises ₹596 cr in anchor round"
- TECH (Bio-Techne Corp) score 30.8 — "Atomberg Technologies raises ₹596 cr in anchor round"
- 301077.SZ (CHINASTARS) score 30.0 — "NVDA - NVIDIA OVERHAULS OVERSEAS CHIP SALES AMID SECURITY AND DIVERSION SCRUTINY Nvidia is"
- TGT (Target Corporation) score 29.9 — "HACKERS RECENTLY ACCESSED TWO US CYBER COMMAND NETWORKS AND HAVE ATTEMPTED TO TARGET SOFTW"
- CHKP (Check Point Software Technolog) score 25.9 — "Laurus Labs, Bank of India shares: Top 2 stocks to buy on 11 Dec; check expected returns, "
- BLLN (BillionToOne, Inc.) score 20.0 — "DeepSeek weighs $250 billion IPO valuation, filing by early February"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 18.5 — "Over 100,000 in northern China left in the cold by hasty energy switch"
- BOND (PIMCO Active Bond Exchange-Tra) score 16.6 — "The bond market is on the brink of sending a scary economic signal"
- TATASTEEL.BO (TATA STEEL LTD.) score 16.5 — "Sensex Today | Nifty 50 | Stock Market Highlights: Sensex tumbles 694 pts, Nifty ends belo"
- LTH (Life Time Group Holdings, Inc.) score 15.4 — "TRUMP: IRAN WANTS TO MAKE A DEAL, ONLY WILL MAKE ONE THAT WORKS *TRUMP ON IRAN: I'D LIKE T"
- COIN (Coinbase Global, Inc.) score 15.2 — "Global credit markets brace for record debt supply in 2027"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 15.0 — "NVDA - JENSEN HUANG ACKNOWLEDGES SECURITY FAILURES IN HOUSE INTELLIGENCE TESTIMONY Nvidia "
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 13.5 — "SAIL OFS for retail investors opens today, should you subscribe? Experts answer"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 12.8 — "Simpliwork rents 3.5 lakh sq ft office space from Tata Realty"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 12.8 — "Simpliwork rents 3.5 lakh sq ft office space from Tata Realty"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 11.8 — "Top stocks to watch today: Adani Green, Aditya Birla Capital, AU Small Finance Bank, Meesh"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 11.1 — "Top stocks to watch today: Adani Green, Aditya Birla Capital, AU Small Finance Bank, Meesh"
- GLO.PA (GL Events) score 10.9 — "Ashiana Housing inks pact to build senior living homes with Rs 1k cr revenue potential in "
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 10.4 — "Top stocks to watch today: Adani Green, Aditya Birla Capital, AU Small Finance Bank, Meesh"
- JUSTDIAL.BO (JUST DIAL LTD.) score 9.9 — "Upcoming dividend, split, bonus record dates in December: Just 3 stocks have record dates "
- BZ=F (Brent Crude Oil Last Day Finan) score 7.9 — "S&P 500, NASDAQ EXTEND FALL, LAST DOWN 2% EACH"
- MS (Morgan Stanley) score 7.3 — "K-shaped recovery continues; urban-rural consumption gap may widen: Upasana Chachra of Mor"
- JIOFIN.BO (Jio Financial Services Limited) score 5.5 — "Principal Financial stock tumbles as Wall Street wakes up to cyber incident that is lockin"
- TSLA (Tesla, Inc.) score 5.4 — "Tesla’s stock could fall another 26% now that a SpaceX merger is off the table, analyst sa"
- ETERNAL.NS (ETERNAL LIMITED) score 5.0 — "Swiggy, Eternal rally: is quick commerce finally turning a corner?"
- SPICEJET.BO (SPICEJET LTD.) score 4.3 — "IndiGo shares close to 52-week high despite SpiceJet crisis; is airbus expansion behind th"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.6 — "APL Apollo shares trades below Tata Steel’s ₹2,301 open offer price"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.7 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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