# Transmission Layer — board brief · 2026-12-23 00:27Z

data as of **2026-12-23** · 97 series · 6 red / 32 amber · 8 events surfaced (23 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_ON** (score 0.0, 1d in regime; vol-pct None, breadth-off 0.0, Markov P(high-vol) 0.513)
- [INVERTED] **safe_haven_gold** — corr20 -0.38, corr60 -0.23, last shift 2026-10-26. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.56, corr60 0.22, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.2, corr60 0.02, last shift 2026-10-27. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.91, corr60 -0.89, last shift 2026-10-28. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.15, corr60 0.05, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.2, corr60 0.04, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.52, corr60 0.42, last shift 2026-10-26. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 0.0002242540519645786)
- **SETUP** btc_usd → aud_usd: leads 1d (ccf 0.34, β 0.0727, p 0.0); driver zc 2.13 → expected 0.398%. Type hit-rate 0.812 (n=1867).
- **SETUP** btc_usd → usd_mxn: leads 1d (ccf -0.316, β -0.073, p 0.0); driver zc 2.13 → expected -0.399%. Type hit-rate 0.812 (n=1867).
- Track record · residual_reversion: hit-rate **0.504** (n=1194) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.812** (n=1867) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 6.99] cross-asset · 3 series ↓
- comex_gold [COMMODITIES]: last 3618.70, z20 -1.08, zc 0.02, resid-z -0.80 [quiet], 1d 0.03%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 41.74, z20 -0.99, zc 0.02, resid-z 0.43 [quiet], 1d 0.07%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 86.71, z20 0.67, zc n/a, resid-z n/a [quiet], 1d -0.04%, GSR>85 (extreme high); 1y-pct=97
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.551 via comex_gold, z -2.0, reacted); nifty_metal (rho 0.466 via comex_gold, z -2.29, reacted)
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.621 vs comex_gold, historically leads by 1d
- Watch next: cac_40 (co-move) — not yet - watch; rho 0.531 vs comex_gold, historically leads by 2d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.53 vs comex_silver, historically leads by 5d
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.528 vs comex_silver, historically leads by 5d
- Watch next: stoxx_50 (co-move) — not yet - watch; rho 0.582 vs comex_gold
- **India receivers**: dyn_muthootfin_ns (rho 0.551, z -2.0); nifty_metal (rho 0.466, z -2.29)
- Source: BIS clarifies it has not approved GoldSense Karatometer for gold purity testingy — BusinessLine Mkts, 2026-12-22. https://www.thehindubusinessline.com/markets/gold/bis-clarifies-it-has-not-approved-goldsense-karatometer-for-gold-purity-testingy/article71846823.ece
- Source: Lloyds Metals signs agreement to redevelop copper-gold mine in Papua New Guinea — BusinessLine Mkts, 2026-12-22. https://www.thehindubusinessline.com/markets/commodities/lloyds-metals-signs-agreement-to-redevelop-copper-gold-mine-in-papua-new-guinea/article71846822.ece
- Source: Gold Drop Extends as Traders Weigh Energy-Driven Inflation Risks — Mint Markets, 2026-12-22. https://www.livemint.com/market/gold-drop-extends-as-traders-weigh-energy-driven-inflation-risks-11797977297084.html
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [RED 6.28] cross-asset · 4 series ↓
- dyn_jiofin_bo [EQUITIES]: last 201.85, z20 -2.62, zc -1.04, resid-z -0.49 [quiet], 1d -1.39%, |z20|=2.62; 1y-pct=0
- nifty_midcap_100 [INDICES]: last 61154.55, z20 -2.48, zc -1.09, resid-z -0.44 [quiet], 1d -0.78%, |z20|=2.48
- nifty_metal [INDICES]: last 11414.55, z20 -2.29, zc -0.28, resid-z 0.23 [quiet], 1d -0.31%, |z20|=2.29
- dyn_muthootfin_ns [EQUITIES]: last 2427.00, z20 -2.00, zc -0.79, resid-z -0.34 [quiet], 1d -1.49%, |z20|=2.00; 1y-pct=2
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-23 (z-distance 0.53).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_50 (rho 0.634 via dyn_jiofin_bo, z -1.89, reacted); dyn_adanient_bo (rho 0.623 via dyn_jiofin_bo, z -2.46, reacted); dyn_tatatech_ns (rho 0.604 via nifty_midcap_100, z -3.15, reacted); nifty_fmcg (rho 0.599 via nifty_midcap_100, z -2.01, reacted); dyn_bajfinance_ns (rho 0.543 via dyn_jiofin_bo, z -1.42, reacted)
- Watch next: hang_seng (co-move) — not yet - watch; rho 0.533 vs dyn_muthootfin_ns
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.523 vs dyn_muthootfin_ns
- **India receivers**: nifty_50 (rho 0.634, z -1.89); dyn_adanient_bo (rho 0.623, z -2.46); dyn_tatatech_ns (rho 0.604, z -3.15); nifty_fmcg (rho 0.599, z -2.01)
- Source: FPIs buy Financial Services shares worth  ₹1.06 lakh crore since November 2026; will this inflow sustain? — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/fpis-buy-financial-services-shares-worth-rs-1-06-lakh-crore-since-november-2026-will-this-inflow-sustain-11797927569393.html
- Source: GIC-backed Bandhan Financial Services explores 2027 IPO after shelving stake sale — BusinessLine Mkts, 2026-12-21. https://www.thehindubusinessline.com/markets/gic-backed-bandhan-financial-services-explores-2027-ipo-after-shelving-stake-sale/article71842048.ece
- Historical analogues: 2025-12-23 (d=0.53), 2025-12-31 (d=0.69), 2025-07-02 (d=0.77)

### [RED 5.15] dyn_tatatech_ns ↓
- dyn_tatatech_ns [EQUITIES]: last 661.00, z20 -3.15, zc -0.22, resid-z 0.15 [quiet], 1d -0.41%, |z20|=3.15
- **Mechanism**: dyn_tatatech_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.604 via dyn_tatatech_ns, z -2.48, reacted); dyn_jiofin_bo (rho 0.524 via dyn_tatatech_ns, z -2.62, reacted); dyn_indusindbk_bo (rho 0.497 via dyn_tatatech_ns, z 1.09, reacted); nifty_metal (rho 0.457 via dyn_tatatech_ns, z -2.29, reacted); dyn_havells_ns (rho 0.447 via dyn_tatatech_ns, z -2.02, reacted)
- **India receivers**: nifty_midcap_100 (rho 0.604, z -2.48); dyn_jiofin_bo (rho 0.524, z -2.62); dyn_indusindbk_bo (rho 0.497, z 1.09); nifty_metal (rho 0.457, z -2.29)
- Source: Broker’s Call: Tata Capital (Neutral) — BusinessLine Mkts, 2026-12-21. https://www.thehindubusinessline.com/markets/brokers-call-tata-capital-neutral/article71841193.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-12-26 (d=0.0), 2025-02-20 (d=0.02)

### [AMBER 4.71] fx · 3 series ↓
- gbp_usd [FX]: last 1.28, z20 -1.40, zc 0.30, resid-z 0.20 [quiet], 1d 0.12%, 1y-pct=2
- eur_usd [FX]: last 1.07, z20 -1.32, zc -0.05, resid-z 1.04 [quiet], 1d -0.02%, 1y-pct=1
- aud_usd [FX]: last 0.65, z20 -0.56, zc 0.33, resid-z 1.27 [quiet], 1d 0.20%, 1y-pct=3
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_havells_ns (rho -0.36 via aud_usd, z -2.02, reacted)
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.52 vs aud_usd
- **India receivers**: dyn_havells_ns (rho -0.36, z -2.02)
- Source: No. 1 Stock Market in 2026 Gets Surprise Lift From Euro Adoption — Mint Markets, 2026-12-21. https://www.livemint.com/market/no-1-stock-market-in-2026-gets-surprise-lift-from-euro-adoption-11797834489245.html
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Big Tech Emissions Soar on Growing AI Demand — OilPrice, 2026-12-22. https://oilprice.com/Latest-Energy-News/World-News/Big-Tech-Emissions-Soar-on-Growing-AI-Demand.html
- Source: Azad Engineering vs MTAR Tech vs PTC Industries vs Raymond: Best defence stock to buy? Experts' views, target price — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/azad-engineering-vs-mtar-tech-vs-ptc-industries-vs-raymond-best-defence-stock-to-buy-experts-views-target-price-11797921787831.html
- Source: HCL Tech Q3 results, dividend 2026 announcement news: Check earnings schedule, share price history, yield for IT major — Mint Markets, 2026-12-22. https://www.livemint.com/market/hcl-tech-q3-results-dividend-2026-announcement-news-check-earnings-schedule-share-price-history-yield-for-it-major-11797925723015.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.46] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2264.50, z20 -2.46, zc -0.07, resid-z 0.28 [quiet], 1d -0.11%, |z20|=2.46
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho 0.623 via dyn_adanient_bo, z -2.62, reacted); nifty_metal (rho 0.594 via dyn_adanient_bo, z -2.29, reacted); nifty_midcap_100 (rho 0.551 via dyn_adanient_bo, z -2.48, reacted); dyn_muthootfin_ns (rho 0.549 via dyn_adanient_bo, z -2.0, reacted); nifty_fmcg (rho 0.515 via dyn_adanient_bo, z -2.01, reacted)
- **India receivers**: dyn_jiofin_bo (rho 0.623, z -2.62); nifty_metal (rho 0.594, z -2.29); nifty_midcap_100 (rho 0.551, z -2.48); dyn_muthootfin_ns (rho 0.549, z -2.0)
- Source: Why Adani Enterprises stock fell 24% in 3 months; Can it bounce back? Buy, sell or hold? Here's what analysts say — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/why-adani-enterprises-stock-fell-24-in-3-months-can-it-bounce-back-buy-sell-or-hold-here-what-analysts-say-11797931623440.html
- Source: Adani says no ‘material engagement’ with Gangwal on airline — BusinessLine Mkts, 2026-12-22. https://www.thehindubusinessline.com/markets/stock-markets/adani-says-no-material-engagement-with-gangwal-on-airline/article71844410.ece
- Source: Top stocks to watch today: HCL Tech, Adani Enterprises, Nazara Tech shares in focus on Tuesday, Dec 22 | Full list here — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/top-stocks-to-watch-today-hcl-tech-adani-ent-nazara-tech-shares-in-focus-on-tuesday-dec-22-full-list-here-11797903283415.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

### [AMBER 4.19] dyn_indianb_ns ↓
- dyn_indianb_ns [EQUITIES]: last 882.40, z20 -2.19, zc 0.47, resid-z 0.90 [quiet], 1d 0.97%, |z20|=2.19
- **Mechanism**: dyn_indianb_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_tataelxsi_ns (rho 0.5 via dyn_indianb_ns, z -0.71, quiet); nifty_it (rho 0.498 via dyn_indianb_ns, z -0.7, quiet); dyn_bajfinance_ns (rho 0.49 via dyn_indianb_ns, z -1.42, reacted); nifty_midcap_100 (rho 0.488 via dyn_indianb_ns, z -2.48, reacted); nifty_50 (rho 0.475 via dyn_indianb_ns, z -1.89, reacted)
- Watch next: dyn_tataelxsi_ns (co-move) — not yet - watch; rho 0.5 vs dyn_indianb_ns, historically leads by 4d
- **India receivers**: dyn_tataelxsi_ns (rho 0.5, z -0.71); nifty_it (rho 0.498, z -0.7); dyn_bajfinance_ns (rho 0.49, z -1.42); nifty_midcap_100 (rho 0.488, z -2.48)
- Source: South Indian Bank share price crash: Bank stock down 5% - Buying opportunity or value trap? Check technical targets — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/south-indian-bank-share-price-crash-bank-stock-down-5-buying-opportunity-or-value-trap-check-technical-targets-11797926894898.html
- Source: Indian Bank is the best all-round PSU lender, says expert; how it compares with SBI and Bank of Maharashtra — Mint Markets, 2026-12-21. https://www.livemint.com/market/stock-market-news/indian-bank-is-the-best-all-round-psu-lender-says-expert-how-it-compares-with-sbi-and-bank-of-maharashtra-11797844862140.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-02-06 (d=0.0), 2026-01-23 (d=0.02)

### [AMBER 3.89] nifty_50 ↓
- nifty_50 [INDICES]: last 25446.15, z20 -1.89, zc -0.62, resid-z -0.48 [quiet], 1d -0.46%, |z20|=1.89
- **Mechanism**: nifty_50 ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-01-14 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_bajfinance_ns (rho 0.681 via nifty_50, z -1.42, reacted); dyn_jiofin_bo (rho 0.634 via nifty_50, z -2.62, reacted); nifty_midcap_100 (rho 0.622 via nifty_50, z -2.48, reacted); nifty_it (rho 0.581 via nifty_50, z -0.7, quiet); dyn_havells_ns (rho 0.514 via nifty_50, z -2.02, reacted)
- Watch next: nifty_it (co-move) — not yet - watch; rho 0.581 vs nifty_50, historically leads by 4d
- Watch next: kospi (inverse) — not yet - watch; rho -0.599 vs nifty_50
- **India receivers**: dyn_bajfinance_ns (rho 0.681, z -1.42); dyn_jiofin_bo (rho 0.634, z -2.62); nifty_midcap_100 (rho 0.622, z -2.48); nifty_it (rho 0.581, z -0.7)
- Source: Metal company stocks outperform broader Nifty index — BusinessLine Mkts, 2026-12-22. https://www.thehindubusinessline.com/markets/stock-markets/metal-company-stocks-outperform-broader-nifty-index/article71844772.ece
- Source: Top 5 Nifty 50 worst-performing stocks of 2026: What went wrong? — BusinessLine Mkts, 2026-12-22. https://www.thehindubusinessline.com/markets/top-5-nifty-50-worst-performing-stocks-of-2026-what-went-wrong/article71840332.ece
- Source: Bank Nifty closed shop after forming a Doji candlestick pattern on daily chart; what it means, what's next for investors — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/bank-nifty-closed-shop-after-forming-a-doji-candlestick-pattern-on-daily-chart-what-it-means-whats-next-for-investors-11797937672861.html
- Historical analogues: 2026-01-14 (d=0.0), 2025-07-18 (d=0.05), 2025-01-27 (d=0.11)

## Watchlist (below surfacing floor)
dyn_idbi_ns ↓ (2.7), dyn_2545_tw ↓ (2.46), dyn_nvda ↓ (2.41), dyn_coin ↓ (2.37), dyn_bac ↓ (2.22), dyn_inoxindia_ns ↑ (2.2), dyn_havells_ns ↓ (2.02), nifty_fmcg ↓ (2.01), usd_cny ↑ (1.83), dyn_atherenerg_ns ↑ (1.63), india_vix ↓ (1.61), vix ↓ (1.58)

## India macro
- nifty_50: 25446.1504 (1d -0.46%, z20 -1.89, flag amber)
- nifty_midcap_100: 61154.5508 (1d -0.78%, z20 -2.48, flag amber)
- usd_inr: 92.3764 (1d 0.08%, z20 -0.43, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4033 (1d -0.33%, z20 -0.76, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-2d · Kharif sowing data T-2d · IMD weekly rainfall T-5d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 63.0 — "India’s petroleum excise revenue rises 14% in FY26 despite falling crude oil prices"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 59.7 — "India’s petroleum excise revenue rises 14% in FY26 despite falling crude oil prices"
- INOXINDIA.NS (INOX INDIA LIMITED) score 59.6 — "India’s petroleum excise revenue rises 14% in FY26 despite falling crude oil prices"
- INDIANB.NS (INDIAN BANK) score 50.4 — "Bank Nifty closed shop after forming a Doji candlestick pattern on daily chart; what it me"
- BAC (Bank of America Corporation) score 43.3 — "Bank Nifty closed shop after forming a Doji candlestick pattern on daily chart; what it me"
- HDB (HDFC Bank Limited) score 40.3 — "Bank Nifty closed shop after forming a Doji candlestick pattern on daily chart; what it me"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 39.0 — "Bank Nifty closed shop after forming a Doji candlestick pattern on daily chart; what it me"
- IDBI.NS (IDBI BANK LIMITED) score 38.7 — "Bank Nifty closed shop after forming a Doji candlestick pattern on daily chart; what it me"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 38.7 — "Bank Nifty closed shop after forming a Doji candlestick pattern on daily chart; what it me"
- TGT (Target Corporation) score 29.8 — "Quick Heal shares hit lower circuit after bulk deal, cybersecurity stock up 88% in month- "
- TECHM.NS (TECH MAHINDRA LIMITED) score 28.1 — "Anjali Labtech IPO Day 3 Updates: Subscriptions cross 103x on the final day"
- CHKP (Check Point Software Technolog) score 27.4 — "BSE, NSE trading holidays 2027: Markets to be shut on 10 weekdays; check full list"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 26.8 — "Anjali Labtech IPO Day 3 Updates: Subscriptions cross 103x on the final day"
- TECH (Bio-Techne Corp) score 26.8 — "Anjali Labtech IPO Day 3 Updates: Subscriptions cross 103x on the final day"
- OHI (Omega Healthcare Investors, In) score 26.0 — "Bank Nifty closed shop after forming a Doji candlestick pattern on daily chart; what it me"
- 301077.SZ (CHINASTARS) score 22.7 — "Nvidia and other chip stocks slide after the Match Act passes. China’s next move is the bi"
- NVDA (NVIDIA Corporation) score 22.2 — "US Stock Market Highlights: Nasdaq falls over 1% on chip-export curbs, Nvidia downgrade"
- LTH (Life Time Group Holdings, Inc.) score 18.4 — "Religare's 10 stock picks for 2027: M&M, HAL, PNB among stocks with up to 31% upside. Righ"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 15.7 — "OIL SURGES 3% AS MIDDLE EAST ATTACKS THREATEN ENERGY SUPPLIES Oil prices jumped nearly 3% "
- BOND (PIMCO Active Bond Exchange-Tra) score 14.6 — "Bond traders look beyond holidays and expect testing January"
- BLLN (BillionToOne, Inc.) score 13.7 — "Nigeria Bets $2.5 Billion on Turning Wasted Gas Into Exports"
- COIN (Coinbase Global, Inc.) score 12.2 — "Rubio Suggests the Iran War Is Becoming the New Normal for Global Oil Markets"
- JIOFIN.BO (Jio Financial Services Limited) score 9.5 — "Gold, silver price prediction: Forecast 2027 by financial firm ING; gold rate at  ₹1.34 lk"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.3 — "Azad Engineering vs MTAR Tech vs PTC Industries vs Raymond: Best defence stock to buy? Exp"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 8.7 — "Adani says no ‘material engagement’ with Gangwal on airline"
- GLO.PA (GL Events) score 7.9 — "India’s petroleum excise revenue rises 14% in FY26 despite falling crude oil prices"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 7.4 — "What happens if Jensen Huang gets ‘hit by a bus’? Nvidia now has a partial answer on succe"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.9 — "Shriram Finance enters Sensex club"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.3 — "AST SpaceMobile’s stock just got a huge boost from America’s biggest wireless carriers"
- BZ=F (Brent Crude Oil Last Day Finan) score 6.0 — "U.S. Intelligence Links Russia to Deadly Blasts at Major European TNT Plant"
- MU (Micron Technology, Inc.) score 5.7 — "Dow Jones Highlights: US stocks extend rally for third day as Micron drags on chipmakers"
- TATASTEEL.BO (TATA STEEL LTD.) score 5.1 — "TRUMP IMPOSES 100% TARIFF ON U.S. ANTHRACITE COAL IMPORTS President Trump has signed a pro"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 4.7 — "Shriram Finance enters Sensex club"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 3.3 — "Broker’s Call: Tata Capital (Neutral)"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 3.3 — "Broker’s Call: Tata Capital (Neutral)"
- JEF (Jefferies Financial Group Inc.) score 2.9 — "Nvidia GPU rental rates fall 7.4% in December; Blackwell prices could decline another 48% "
- TSLA (Tesla, Inc.) score 1.8 — "TESLA SEEKS DRIVERLESS VEHICLE TESTING PERMIT IN CALIFORNIA"
- ACN (Accenture plc) score 1.5 — "Accenture Q1 results impact: How Infosys, TCS, HCL Tech and other IT stocks reacted; here'"
- ETERNAL.NS (ETERNAL LIMITED) score 0.9 — "HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock p"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.0 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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