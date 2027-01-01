# Transmission Layer — board brief · 2027-01-01 01:59Z

data as of **2027-01-01** · 97 series · 8 red / 32 amber · 8 events surfaced (29 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.55, 2d in regime; vol-pct 0.485, breadth-off 0.615, Markov P(high-vol) 0.055)
- [INVERTED] **safe_haven_gold** — corr20 -0.13, corr60 -0.23, contra nifty_50 corr20=0.36, last shift 2026-11-10. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.91, last shift 2026-11-06. Channel: monetary metals co-move; ratio extremes are rotations
- [VALID] **metal_copper_channel** — corr20 0.56, corr60 0.3, last shift 2026-09-23. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.05, corr60 -0.04, last shift 2026-10-26. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.89, corr60 -0.89, last shift 2026-11-04. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.05, corr60 0.06, last shift 2026-10-19. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.37, corr60 0.08, last shift 2026-10-30. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.38, corr60 0.38, last shift 2026-10-30. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **2 of 88** scanned series survive multiplicity control (effective p ≤ 8.677503160470224e-13)
- **SETUP** dyn_bond → usd_jpy: leads 1d (ccf -0.391, β -0.6688, p 0.0); driver zc -4.13 → expected 0.938%. Type hit-rate 0.82 (n=1668).
- **SETUP** comex_copper → aud_usd: leads 1d (ccf 0.378, β 0.1034, p 0.0004); driver zc 5.09 → expected 1.129%. Type hit-rate 0.82 (n=1668).
- **SETUP** comex_silver → aud_usd: leads 1d (ccf 0.338, β 0.0687, p 0.0); driver zc 2.17 → expected 0.387%. Type hit-rate 0.82 (n=1668).
- **SETUP** comex_copper → usd_brl: leads 1d (ccf -0.318, β -0.1307, p 8e-05); driver zc 5.09 → expected -1.428%. Type hit-rate 0.82 (n=1668).
- **SETUP** comex_copper → usd_mxn: leads 1d (ccf -0.308, β -0.0855, p 0.00082); driver zc 5.09 → expected -0.934%. Type hit-rate 0.82 (n=1668).
- **SETUP** comex_silver → usd_mxn: leads 1d (ccf -0.285, β -0.0573, p 0.0); driver zc 2.17 → expected -0.323%. Type hit-rate 0.82 (n=1668).
- **SETUP** dyn_bond → usd_inr: leads 1d (ccf -0.25, β -0.3092, p 0.0); driver zc -4.13 → expected 0.434%. Type hit-rate 0.82 (n=1668).
- Track record · residual_reversion: hit-rate **0.512** (n=1206) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.82** (n=1668) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 18.53] dyn_4417_t ↑
- dyn_4417_t [EQUITIES]: last 9090.00, z20 16.53, zc 2.31, resid-z 1.34 [moved], 1d 7.45%, |z20|=16.53; 1y-pct=100
- **Mechanism**: dyn_4417_t ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: US stock market: AMD vs Nvidia - which AI chip stock is a better buy in 2027; comparison, analysis by experts — Mint Markets, 2026-12-31. https://www.livemint.com/market/stock-market-news/us-stock-market-amd-vs-nvidia-which-ai-chip-stock-is-a-better-buy-in-2027-comparison-analysis-by-experts-11798710665950.html
- Source: Hindalco shares rise 5% amid rally in Sensex, Nifty | Experts remain bullish; check target, stop-loss, returns — Mint Markets, 2026-12-31. https://www.livemint.com/market/stock-market-news/hindalco-shares-rise-5-amid-rally-in-sensex-nifty-experts-remain-bullish-check-target-stop-loss-returns-11798689734682.html
- Source: GOOGL - GOOGLE GEMINI CODE THEFT RAISES FEARS OF MAJOR AI SECURITY BREACH Google confirmed that a hacker stole code from its Gemini 4 Hydrogen and Carbon AI models after exploiting an employee credential to access a cloud-testing environment. Cybersecurity experts warn that if the stolen material in — DeItaone, 2026-12-30. https://t.me/walter_bloomberg/40087
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [RED 7.49] usd_inr ↑
- usd_inr [FX]: last 93.68, z20 2.49, zc 0.30, resid-z 0.33 [quiet], 1d 0.12%, 20d range extreme; |z20|=2.49; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: usd_inr ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Rupee falls for ninth year as oil, outflows test RBI defences — ET Markets, 2026-12-31. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-falls-for-ninth-year-as-oil-outflows-test-rbi-defences/articleshow/137197269.cms
- Source: Rupee ends 2026 down 4% against dollar after volatile year, recovers from record low — BusinessLine Mkts, 2026-12-31. https://www.thehindubusinessline.com/markets/forex/rupee-ends-2026-down-4-against-dollar-after-volatile-year-recovers-from-record-low/article71876300.ece
- Source: Rupee falls 14 paise to 93.85 against US dollar in early trade — ET Markets, 2026-12-31. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-falls-14-paise-to-93-85-against-us-dollar-in-early-trade/articleshow/137187895.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [RED 7.45] comex_copper ↑
- comex_copper [COMMODITIES]: last 6.03, z20 5.45, zc 5.09, resid-z 8.38 [unexplained], 1d 10.92%, |z20|=5.45
- **Mechanism**: comex_copper ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.352 via comex_copper, z -1.46, reacted)
- Watch next: gold_silver_ratio (inverse) — not yet - watch; rho -0.768 vs comex_copper
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.73 vs comex_copper
- **India receivers**: nifty_metal (rho 0.352, z -1.46)
- Source: RR Kabel shares rally 5% after Trump’s tariff order- Can copper rally revive the stock after 37% slump in 3 months? — Mint Markets, 2026-12-31. https://www.livemint.com/market/stock-market-news/rr-kabel-shares-rally-5-after-trump-s-tariff-order-can-copper-rally-revive-the-stock-after-37-slump-in-3-months-11798716510615.html
- Source: Polycab ends 8% higher as copper stocks rally on US tariff — BusinessLine Mkts, 2026-12-31. https://www.thehindubusinessline.com/markets/stock-markets/polycab-shares-jump-9-as-us-tariff-lifts-copper-prices/article71875759.ece
- Source: Copper prices are surging. Here are the winners and losers from Trump’s latest tariff action. — MarketWatch Top, 2026-12-31. https://www.marketwatch.com/story/copper-prices-are-surging-here-are-the-winners-and-losers-from-trumps-latest-tariff-action-0bbc7af1?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-15 (d=0.01), 2025-08-28 (d=0.02)

### [RED 6.83] cross-asset · 2 series ↑
- dyn_bond [EQUITIES]: last 86.82, z20 -3.99, zc -4.13, resid-z -0.14 [priced], 1d -1.40%, |z20|=3.99; 1y-pct=2
- ust_30y [RATES]: last 5.47, z20 1.55, zc 0.22, resid-z 0.31 [quiet], 1d 0.18%, |z20|=1.55
- **Mechanism**: cross-asset · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: tips_10y_real (inverse) — not yet - watch; rho -0.798 vs dyn_bond, historically leads by 2d
- Watch next: ust_2y (inverse) — not yet - watch; rho -0.749 vs dyn_bond, historically leads by 3d
- Watch next: kospi (co-move) — not yet - watch; rho 0.535 vs ust_30y, historically leads by 1d
- Watch next: hy_oas (co-move) — not yet - watch; rho 0.552 vs dyn_bond
- Source: The bond market is flashing a 5% warning for stocks and the economy ahead of 2027 — MarketWatch Top, 2026-12-31. https://www.marketwatch.com/story/the-bond-market-is-flashing-a-5-warning-for-stocks-and-the-economy-ahead-of-2027-5c24b740?mod=mw_rss_topstories
- Source: HSBC MF bets on earnings, bond income in 2027 — BusinessLine Mkts, 2026-12-31. https://www.thehindubusinessline.com/markets/hsbc-mf-bets-on-earnings-bond-income-in-2027/article71875946.ece
- Source: India's 10-year bond posts best day in a week as oil retreats — ET Markets, 2026-12-30. https://economictimes.indiatimes.com/markets/bonds/indias-10-year-bond-posts-best-day-in-a-week-as-oil-retreats/articleshow/137170774.cms
- Historical analogues: 2026-05-22 (d=0.0), 2026-04-01 (d=0.06), 2025-04-16 (d=0.08)

### [RED 5.29] dxy ↑
- dxy [FX]: last 107.45, z20 2.29, zc 1.13, resid-z 0.19 [quiet], 1d 0.42%, 20d range extreme; |z20|=2.29; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_tataelxsi_ns (rho -0.457 via dxy, z -1.03, reacted); dyn_inoxindia_ns (rho -0.388 via dxy, z 0.83, quiet); dyn_cartrade_ns (rho 0.383 via dxy, z -1.58, reacted)
- **India receivers**: dyn_tataelxsi_ns (rho -0.457, z -1.03); dyn_inoxindia_ns (rho -0.388, z 0.83); dyn_cartrade_ns (rho 0.383, z -1.58)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [AMBER 5.23] brent ↑
- brent [COMMODITIES]: last 90.26, z20 0.23, zc 1.41, resid-z 1.40 [quiet], 1d 3.71%, 1-session move +3.71% ≥ 1.5%; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: brent ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wti (co-move) — not yet - watch; rho 0.816 vs brent, historically leads by 5d
- Watch next: brent_wti_spread (co-move) — not yet - watch; rho 0.515 vs brent, historically leads by 4d
- Source: Libya’s Oil Revival Faces a Crisis of Confidence — OilPrice, 2027-01-01. https://oilprice.com/Energy/Crude-Oil/Libyas-Oil-Revival-Faces-a-Crisis-of-Confidence.html
- Source: TRUMP SAYS NO DECISION MADE ON NEW IRAN STRIKES AS OIL PRICES SURGE President Trump told Axios he has not decided whether to launch another major military campaign against Iran. “We haven't made a decision. No decisions yet,” Trump said following Wednesday's national security meeting. U.S. officials — DeItaone, 2026-12-31. https://t.me/walter_bloomberg/40108
- Source: Indian bonds suffer worst year since 2022 on oil shock, rate hikes — ET Markets, 2026-12-31. https://economictimes.indiatimes.com/markets/bonds/indian-bonds-suffer-worst-year-since-2022-on-oil-shock-rate-hikes/articleshow/137201377.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 5.09] wti ↓
- wti [COMMODITIES]: last 80.64, z20 -0.09, zc 2.06, resid-z 2.03 [unexplained], 1d 5.61%, 1-session move +5.61% ≥ 1.5%
- **Mechanism**: wti ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: brent (co-move) — not yet - watch; rho 0.816 vs wti
- Watch next: brent_wti_spread (inverse) — not yet - watch; rho -0.054 vs wti, historically leads by 4d
- Source: Libya’s Oil Revival Faces a Crisis of Confidence — OilPrice, 2027-01-01. https://oilprice.com/Energy/Crude-Oil/Libyas-Oil-Revival-Faces-a-Crisis-of-Confidence.html
- Source: TRUMP SAYS NO DECISION MADE ON NEW IRAN STRIKES AS OIL PRICES SURGE President Trump told Axios he has not decided whether to launch another major military campaign against Iran. “We haven't made a decision. No decisions yet,” Trump said following Wednesday's national security meeting. U.S. officials — DeItaone, 2026-12-31. https://t.me/walter_bloomberg/40108
- Source: Indian bonds suffer worst year since 2022 on oil shock, rate hikes — ET Markets, 2026-12-31. https://economictimes.indiatimes.com/markets/bonds/indian-bonds-suffer-worst-year-since-2022-on-oil-shock-rate-hikes/articleshow/137201377.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-22 (d=0.01), 2025-04-29 (d=0.01)

### [AMBER 5.01] cross-asset · 3 series ↓
- dyn_jiofin_bo [EQUITIES]: last 199.45, z20 -1.69, zc 0.95, resid-z 1.00 [quiet], 1d 1.35%, 1y-pct=0
- nifty_midcap_100 [INDICES]: last 60786.85, z20 -1.63, zc 0.66, resid-z 0.01 [quiet], 1d 0.45%, |z20|=1.63
- nifty_50 [INDICES]: last 25258.85, z20 -1.58, zc 1.02, resid-z 1.28 [quiet], 1d 0.72%, |z20|=1.58
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-07-17 (z-distance 0.69).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.718 via dyn_jiofin_bo, z -1.46, reacted); dyn_muthootfin_ns (rho 0.641 via nifty_midcap_100, z -1.04, reacted); dyn_idbi_ns (rho 0.641 via nifty_midcap_100, z -2.03, reacted); nifty_fmcg (rho 0.637 via nifty_50, z -2.01, reacted); dyn_havells_ns (rho 0.587 via nifty_50, z -1.19, reacted)
- Watch next: nifty_it (co-move) — not yet - watch; rho 0.545 vs nifty_50, historically leads by 5d
- Watch next: dyn_bajfinance_ns (co-move) — not yet - watch; rho 0.572 vs nifty_50
- Watch next: kospi (inverse) — not yet - watch; rho -0.528 vs nifty_50
- **India receivers**: nifty_metal (rho 0.718, z -1.46); dyn_muthootfin_ns (rho 0.641, z -1.04); dyn_idbi_ns (rho 0.641, z -2.03); nifty_fmcg (rho 0.637, z -2.01)
- Source: Stock market outlook today, Jan 1: Sensex, Nifty prediction-DJIA, S&P, NASDAQ, GIFT Nifty cues — Mint Markets, 2027-01-01. https://www.livemint.com/market/stock-market-news/stock-market-outlook-today-jan-1-sensex-nifty-prediction-djia-s-p-nasdaq-gift-nifty-cues-11798764324078.html
- Source: Sensex today | Stock Market Live Updates: Stock to buy today: Vijaya Diagnostic Centre (₹1,593) – BUY — BusinessLine Mkts, 2027-01-01. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-1st-january-2027/article71877680.ece
- Source: Sensex, Nifty snap 10-year winning run — BusinessLine Mkts, 2026-12-31. https://www.thehindubusinessline.com/markets/sensex-nifty-snap-10-year-winning-run/article71876374.ece
- Historical analogues: 2025-07-17 (d=0.69), 2025-08-13 (d=1.26), 2025-12-19 (d=1.27)

## Watchlist (below surfacing floor)
natgas ↓ (4.77), dyn_cupid_ns ↓ (4.51), cross-asset · 2 series ↑ (4.5), dyn_tech ↑ (4.5), dyn_chkp ↑ (3.82), fx · 3 series ↓ (3.37), comex_gold ↓ (3.27), dyn_motilalofs_bo ↑ (3.01), indices · 2 series ↑ (2.93), dyn_coin ↓ (2.51), dyn_bac ↑ (2.09), dyn_nvda ↓ (2.09)

## India macro
- nifty_50: 25258.8496 (1d 0.72%, z20 -1.58, flag amber)
- nifty_midcap_100: 60786.8516 (1d 0.45%, z20 -1.63, flag amber)
- usd_inr: 93.6813 (1d 0.12%, z20 2.49, flag red)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4066 (1d -0.27%, z20 -0.61, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-0d · Kharif sowing data T-0d · IMD weekly rainfall T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 64.7 — "South India tea output set for a sharper decline in Q1 2027 amid dry spell"
- INOXINDIA.NS (INOX INDIA LIMITED) score 64.4 — "South India tea output set for a sharper decline in Q1 2027 amid dry spell"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 63.4 — "South India tea output set for a sharper decline in Q1 2027 amid dry spell"
- INDIANB.NS (INDIAN BANK) score 42.3 — "Top stocks to watch today: Cupid, Axis Bank, RVNL, Adani Energy shares in focus on Friday,"
- CHKP (Check Point Software Technolog) score 31.4 — "Stock Market 2026 Returns: Sensex, Nifty fall over 3% each; check top 10 gainers and loser"
- BAC (Bank of America Corporation) score 30.3 — "Top stocks to watch today: Cupid, Axis Bank, RVNL, Adani Energy shares in focus on Friday,"
- HDB (HDFC Bank Limited) score 27.6 — "Top stocks to watch today: Cupid, Axis Bank, RVNL, Adani Energy shares in focus on Friday,"
- TGT (Target Corporation) score 27.3 — "TRUMP CONFIRMS ISRAELI INTELLIGENCE WARNING OF POSSIBLE DRONE ATTACK ON MAR-A-LAGO Preside"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 26.7 — "Top stocks to watch today: Cupid, Axis Bank, RVNL, Adani Energy shares in focus on Friday,"
- IDBI.NS (IDBI BANK LIMITED) score 26.7 — "Top stocks to watch today: Cupid, Axis Bank, RVNL, Adani Energy shares in focus on Friday,"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 26.7 — "Top stocks to watch today: Cupid, Axis Bank, RVNL, Adani Energy shares in focus on Friday,"
- TECHM.NS (TECH MAHINDRA LIMITED) score 26.5 — "From a Kospi boom to K-pop AI: How the technology reshaped South Korea in 2026"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 26.3 — "From a Kospi boom to K-pop AI: How the technology reshaped South Korea in 2026"
- TECH (Bio-Techne Corp) score 26.3 — "From a Kospi boom to K-pop AI: How the technology reshaped South Korea in 2026"
- OHI (Omega Healthcare Investors, In) score 24.4 — "Sebi notifies sweeping IPO reforms: Rs 1 lakh entry for SME investors, new listing rules"
- 301077.SZ (CHINASTARS) score 18.6 — "In New Year’s speech, Xi focuses China on key Communist Party congress"
- BOND (PIMCO Active Bond Exchange-Tra) score 17.1 — "Indian bonds suffer worst year since 2022 on oil shock, rate hikes"
- YESBANK.NS (YES BANK LIMITED) score 16.7 — "Top stocks to watch today: Cupid, Axis Bank, RVNL, Adani Energy shares in focus on Friday,"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 16.0 — "Top stocks to watch today: Cupid, Axis Bank, RVNL, Adani Energy shares in focus on Friday,"
- COIN (Coinbase Global, Inc.) score 13.8 — "Central Asia Courts Global Investors as Its Energy Crisis Deepens"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 13.6 — "Hindalco shares rise 5% amid rally in Sensex, Nifty | Experts remain bullish; check target"
- BZ=F (Brent Crude Oil Last Day Finan) score 13.3 — "U.S. JOBLESS CLAIMS HOLD NEAR HISTORIC LOWS AT 188,000 Initial jobless claims rose by 6,00"
- BLLN (BillionToOne, Inc.) score 13.1 — "Crypto hacks got 80% smaller in 2026 — but Binance heist pushed losses to a record $9 bill"
- TATASTEEL.BO (TATA STEEL LTD.) score 11.9 — "SAIL vs Vedanta Iron & Steel vs JSW Steel vs Tata Steel vs Jindal Steel: Best steel stock "
- NVDA (NVIDIA Corporation) score 10.2 — "Nvidia’s stock just had its worst year since 2022. Why analysts are betting on a big 2027 "
- LTH (Life Time Group Holdings, Inc.) score 10.1 — "Last dividend stock record date of 2026: IRCON, RVNL - Check amount, payout timeline"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 10.0 — "SAIL vs Vedanta Iron & Steel vs JSW Steel vs Tata Steel vs Jindal Steel: Best steel stock "
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 10.0 — "SAIL vs Vedanta Iron & Steel vs JSW Steel vs Tata Steel vs Jindal Steel: Best steel stock "
- JIOFIN.BO (Jio Financial Services Limited) score 9.2 — "FRANCE SHUTS DOWN NATIONAL ID DOCUMENT WEBSITE AFTER CYBERATTACK France has suspended its "
- GLO.PA (GL Events) score 8.6 — "Why Elon Musk’s $1 trillion target for SpaceX revenue in 2027 isn’t as ‘outlandish’ as it "
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 7.7 — "Top stocks to watch today: Cupid, Axis Bank, RVNL, Adani Energy shares in focus on Friday,"
- JUSTDIAL.BO (JUST DIAL LTD.) score 7.4 — "CARNEY: TARIFF ACTIONS ARE ENTIRELY UNJUSTIFIED AND DIRECTLY VIOLATE U.S. OBLIGATIONS UNDE"
- MOTILALOFS.BO (MOTILAL OSWAL FINANCIAL SERVIC) score 6.9 — "Oswal Cables, Shriram Food, Transline IPOs get good response"
- CUPID.NS (CUPID LIMITED) score 6.3 — "Top stocks to watch today: Cupid, Axis Bank, RVNL, Adani Energy shares in focus on Friday,"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.0 — "Stocks to Watch, Dec 31: Zydus Life, Bajaj Steel, IndoStar, Uravi Defence"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 5.0 — "Sensex today | Stock Market Highlights: Sensex ends 635 pts down at 81,546, Nifty closes a"
- THRC (Havana Roasters Coffee Compani) score 2.6 — "ARMED MILITARY VEHICLES SEEN AT HAVANA'S PLAZA DE LA REVOLUCION, WESTERN SUBURBS OF HAVANA"
- RC (Ready Capital Corporation) score 2.0 — "Want to work less but not ready to retire? Here’s how to make the shift."
- ETERNAL.NS (ETERNAL LIMITED) score 1.5 — "Tech picks: Eternal among 4 stocks to buy for healthy returns in short term"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 1.1 — "Nvidia to overhaul compliance, says CEO Jensen Huang"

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