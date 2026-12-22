# Transmission Layer — board brief · 2026-12-22 11:28Z

data as of **2026-12-22** · 97 series · 6 red / 33 amber · 8 events surfaced (23 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.442, 3d in regime; vol-pct 0.467, breadth-off 0.417, Markov P(high-vol) 0.881)
- [INVERTED] **safe_haven_gold** — corr20 -0.38, corr60 -0.23, last shift 2026-10-26. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.57, corr60 0.23, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.14, corr60 0.0, last shift 2026-10-27. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.91, corr60 -0.89, last shift 2026-10-21. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.15, corr60 0.04, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.2, corr60 0.04, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.52, corr60 0.42, last shift 2026-10-26. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 0.0002242540519645786)
- **SETUP** dyn_tsla → taiwan_weighted: leads 1d (ccf 0.382, β 0.185, p 0.0); driver zc 1.54 → expected 0.851%. Type hit-rate 0.816 (n=1835).
- **SETUP** dyn_tsla → nikkei_225: leads 1d (ccf 0.357, β 0.1745, p 0.0); driver zc 1.54 → expected 0.803%. Type hit-rate 0.816 (n=1835).
- **SETUP** dyn_chkp → nifty_it: leads 1d (ccf 0.327, β 0.2405, p 0.0); driver zc 1.99 → expected 1.343%. Type hit-rate 0.816 (n=1835).
- Track record · residual_reversion: hit-rate **0.502** (n=1193) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.816** (n=1835) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.33] cross-asset · 3 series ↓
- comex_silver [COMMODITIES]: last 41.30, z20 -1.20, zc -0.47, resid-z -0.03 [quiet], 1d -1.49%, 1y-pct=1; co-occur[gold_silver] same-direction (channel VALID)
- comex_gold [COMMODITIES]: last 3607.80, z20 -1.13, zc -0.41, resid-z -0.80 [quiet], 1d -0.77%, 1y-pct=1; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 87.36, z20 1.01, zc n/a, resid-z n/a [quiet], 1d 0.73%, GSR>85 (extreme high); 1y-pct=98
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.547 via comex_gold, z -2.0, reacted); nifty_metal (rho 0.462 via comex_gold, z -2.29, reacted)
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.524 vs comex_silver, historically leads by 5d
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.522 vs comex_silver, historically leads by 5d
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.721 vs comex_silver
- Watch next: cac_40 (co-move) — not yet - watch; rho 0.52 vs comex_gold, historically leads by 2d
- Watch next: stoxx_50 (co-move) — not yet - watch; rho 0.598 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.547, z -2.0); nifty_metal (rho 0.462, z -2.29)
- Source: Nifty 50-gold ratio today is 2! What does it mean for the Indian stock market, gold rate prediction? Experts decode — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/nifty-50-gold-ratio-today-is-2-what-does-it-mean-for-the-indian-stock-market-gold-rate-prediction-experts-decode-11797932943319.html
- Source: Today’s Gold Rate in India December 22: Gold prices down in Coimbatore, Nagpur, Visakhapatnam, Surat, Jaipur — BusinessLine Mkts, 2026-12-22. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-coimbatore-nagpur-visakhapatnam-surat-jaipur-lucknow-chandigarh-gold-rates-other-cities-december-22-2026/article71844267.ece
- Source: Today’s Gold Rate in India December 22: Gold prices down in Delhi, Mumbai, Kolkata, Chennai, Bengaluru — BusinessLine Mkts, 2026-12-22. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-delhi-mumbai-kolkata-chennai-bengaluru-hyderabad-pune-gold-rates-metro-cities-december-22-2026/article71844266.ece
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [RED 6.28] cross-asset · 4 series ↓
- dyn_jiofin_bo [EQUITIES]: last 201.85, z20 -2.62, zc -1.04, resid-z -0.42 [quiet], 1d -1.39%, |z20|=2.62; 1y-pct=0
- nifty_midcap_100 [INDICES]: last 61154.55, z20 -2.48, zc -1.09, resid-z -0.29 [quiet], 1d -0.78%, |z20|=2.48
- nifty_metal [INDICES]: last 11414.55, z20 -2.29, zc -0.28, resid-z 0.40 [quiet], 1d -0.31%, |z20|=2.29
- dyn_muthootfin_ns [EQUITIES]: last 2427.00, z20 -2.00, zc -0.79, resid-z -0.47 [quiet], 1d -1.49%, |z20|=2.00; 1y-pct=2
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-23 (z-distance 0.53).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_50 (rho 0.634 via dyn_jiofin_bo, z -1.89, reacted); dyn_adanient_bo (rho 0.623 via dyn_jiofin_bo, z -2.46, reacted); dyn_tatatech_ns (rho 0.604 via nifty_midcap_100, z -3.15, reacted); nifty_fmcg (rho 0.599 via nifty_midcap_100, z -2.01, reacted); dyn_bajfinance_ns (rho 0.543 via dyn_jiofin_bo, z -1.42, reacted)
- Watch next: hang_seng (co-move) — not yet - watch; rho 0.533 vs dyn_muthootfin_ns
- **India receivers**: nifty_50 (rho 0.634, z -1.89); dyn_adanient_bo (rho 0.623, z -2.46); dyn_tatatech_ns (rho 0.604, z -3.15); nifty_fmcg (rho 0.599, z -2.01)
- Source: FPIs buy Financial Services shares worth  ₹1.06 lakh crore since November 2026; will this inflow sustain? — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/fpis-buy-financial-services-shares-worth-rs-1-06-lakh-crore-since-november-2026-will-this-inflow-sustain-11797927569393.html
- Source: GIC-backed Bandhan Financial Services explores 2027 IPO after shelving stake sale — BusinessLine Mkts, 2026-12-21. https://www.thehindubusinessline.com/markets/gic-backed-bandhan-financial-services-explores-2027-ipo-after-shelving-stake-sale/article71842048.ece
- Historical analogues: 2025-12-23 (d=0.53), 2025-12-31 (d=0.69), 2025-07-02 (d=0.77)

### [RED 5.15] dyn_tatatech_ns ↓
- dyn_tatatech_ns [EQUITIES]: last 661.00, z20 -3.15, zc -0.22, resid-z 0.27 [quiet], 1d -0.41%, |z20|=3.15
- **Mechanism**: dyn_tatatech_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.604 via dyn_tatatech_ns, z -2.48, reacted); dyn_jiofin_bo (rho 0.524 via dyn_tatatech_ns, z -2.62, reacted); dyn_indusindbk_bo (rho 0.497 via dyn_tatatech_ns, z 1.09, reacted); nifty_metal (rho 0.457 via dyn_tatatech_ns, z -2.29, reacted); dyn_havells_ns (rho 0.447 via dyn_tatatech_ns, z -2.02, reacted)
- **India receivers**: nifty_midcap_100 (rho 0.604, z -2.48); dyn_jiofin_bo (rho 0.524, z -2.62); dyn_indusindbk_bo (rho 0.497, z 1.09); nifty_metal (rho 0.457, z -2.29)
- Source: Broker’s Call: Tata Capital (Neutral) — BusinessLine Mkts, 2026-12-21. https://www.thehindubusinessline.com/markets/brokers-call-tata-capital-neutral/article71841193.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-12-26 (d=0.0), 2025-02-20 (d=0.02)

### [AMBER 5.0] fx · 3 series ↓
- gbp_usd [FX]: last 1.28, z20 -1.68, zc -0.01, resid-z 0.20 [quiet], 1d -0.00%, |z20|=1.68; 1y-pct=0
- eur_usd [FX]: last 1.07, z20 -1.55, zc 0.32, resid-z 0.70 [quiet], 1d 0.16%, |z20|=1.55; 1y-pct=1
- aud_usd [FX]: last 0.65, z20 -0.71, zc 0.79, resid-z 1.55 [unexplained], 1d 0.58%, 1y-pct=2
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_havells_ns (rho -0.358 via aud_usd, z -2.02, reacted)
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.51 vs aud_usd
- **India receivers**: dyn_havells_ns (rho -0.358, z -2.02)
- Source: No. 1 Stock Market in 2026 Gets Surprise Lift From Euro Adoption — Mint Markets, 2026-12-21. https://www.livemint.com/market/no-1-stock-market-in-2026-gets-surprise-lift-from-euro-adoption-11797834489245.html
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [AMBER 4.64] cross-asset · 2 series ↑
- nasdaq_100 [INDICES]: last 27895.60, z20 1.81, zc 0.64, resid-z -0.82 [quiet], 1d 0.25%, |z20|=1.81
- dyn_nvda [EQUITIES]: last 141.48, z20 0.16, zc 0.47, resid-z -0.34 [quiet], 1d 0.18%, 1y-pct=5
- **Mechanism**: cross-asset · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: sp500 (co-move) — not yet - watch; rho 0.949 vs nasdaq_100, historically leads by 2d
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.85 vs nasdaq_100, historically leads by 1d
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.783 vs nasdaq_100, historically leads by 2d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.748 vs nasdaq_100, historically leads by 2d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.67 vs nasdaq_100, historically leads by 1d
- Source: Nvidia and ASML stock fall after Congress passes the Match Act. Why Beijing may hold its fire. — MarketWatch Top, 2026-12-22. https://www.marketwatch.com/story/nvidia-and-asml-stock-fall-after-congress-passes-the-match-act-why-beijing-may-hold-its-fire-e17ea024?mod=mw_rss_topstories
- Source: US Markets Today: Nasdaq futures fall 1% as chip stocks slide on China curbs, crude oil fuels inflation worries — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/us-markets-today-nasdaq-futures-fall-1-as-chip-stocks-slide-on-china-curbs-crude-oil-fuels-inflation-worries-11797936098448.html
- Source: US markets today: Why did Anthropic stock plunge 4% while Nvidia, Broadcom and other AI stocks rallied? Explained — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/us-markets-today-why-did-anthropic-stock-plunge-4-while-nvidia-broadcom-and-other-ai-stocks-rallied-explained-11797905366888.html
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-04 (d=0.11), 2025-08-28 (d=0.2)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Azad Engineering vs MTAR Tech vs PTC Industries vs Raymond: Best defence stock to buy? Experts' views, target price — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/azad-engineering-vs-mtar-tech-vs-ptc-industries-vs-raymond-best-defence-stock-to-buy-experts-views-target-price-11797921787831.html
- Source: HCL Tech Q3 results, dividend 2026 announcement news: Check earnings schedule, share price history, yield for IT major — Mint Markets, 2026-12-22. https://www.livemint.com/market/hcl-tech-q3-results-dividend-2026-announcement-news-check-earnings-schedule-share-price-history-yield-for-it-major-11797925723015.html
- Source: Top stocks to watch today: HCL Tech, Adani Enterprises, Nazara Tech shares in focus on Tuesday, Dec 22 | Full list here — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/top-stocks-to-watch-today-hcl-tech-adani-ent-nazara-tech-shares-in-focus-on-tuesday-dec-22-full-list-here-11797903283415.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.46] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2264.50, z20 -2.46, zc -0.07, resid-z 0.13 [quiet], 1d -0.11%, |z20|=2.46
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho 0.623 via dyn_adanient_bo, z -2.62, reacted); nifty_metal (rho 0.594 via dyn_adanient_bo, z -2.29, reacted); nifty_midcap_100 (rho 0.551 via dyn_adanient_bo, z -2.48, reacted); dyn_muthootfin_ns (rho 0.549 via dyn_adanient_bo, z -2.0, reacted); nifty_fmcg (rho 0.515 via dyn_adanient_bo, z -2.01, reacted)
- **India receivers**: dyn_jiofin_bo (rho 0.623, z -2.62); nifty_metal (rho 0.594, z -2.29); nifty_midcap_100 (rho 0.551, z -2.48); dyn_muthootfin_ns (rho 0.549, z -2.0)
- Source: Why Adani Enterprises stock fell 24% in 3 months; Can it bounce back? Buy, sell or hold? Here's what analysts say — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/why-adani-enterprises-stock-fell-24-in-3-months-can-it-bounce-back-buy-sell-or-hold-here-what-analysts-say-11797931623440.html
- Source: Adani says no ‘material engagement’ with Gangwal on airline — BusinessLine Mkts, 2026-12-22. https://www.thehindubusinessline.com/markets/stock-markets/adani-says-no-material-engagement-with-gangwal-on-airline/article71844410.ece
- Source: Top stocks to watch today: HCL Tech, Adani Enterprises, Nazara Tech shares in focus on Tuesday, Dec 22 | Full list here — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/top-stocks-to-watch-today-hcl-tech-adani-ent-nazara-tech-shares-in-focus-on-tuesday-dec-22-full-list-here-11797903283415.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

### [AMBER 4.19] dyn_indianb_ns ↓
- dyn_indianb_ns [EQUITIES]: last 882.40, z20 -2.19, zc 0.47, resid-z 0.91 [quiet], 1d 0.97%, |z20|=2.19
- **Mechanism**: dyn_indianb_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_tataelxsi_ns (rho 0.5 via dyn_indianb_ns, z -0.71, quiet); nifty_it (rho 0.498 via dyn_indianb_ns, z -0.7, quiet); dyn_bajfinance_ns (rho 0.49 via dyn_indianb_ns, z -1.42, reacted); nifty_midcap_100 (rho 0.488 via dyn_indianb_ns, z -2.48, reacted); nifty_50 (rho 0.475 via dyn_indianb_ns, z -1.89, reacted)
- Watch next: dyn_tataelxsi_ns (co-move) — not yet - watch; rho 0.5 vs dyn_indianb_ns, historically leads by 4d
- **India receivers**: dyn_tataelxsi_ns (rho 0.5, z -0.71); nifty_it (rho 0.498, z -0.7); dyn_bajfinance_ns (rho 0.49, z -1.42); nifty_midcap_100 (rho 0.488, z -2.48)
- Source: South Indian Bank share price crash: Bank stock down 5% - Buying opportunity or value trap? Check technical targets — Mint Markets, 2026-12-22. https://www.livemint.com/market/stock-market-news/south-indian-bank-share-price-crash-bank-stock-down-5-buying-opportunity-or-value-trap-check-technical-targets-11797926894898.html
- Source: Indian Bank is the best all-round PSU lender, says expert; how it compares with SBI and Bank of Maharashtra — Mint Markets, 2026-12-21. https://www.livemint.com/market/stock-market-news/indian-bank-is-the-best-all-round-psu-lender-says-expert-how-it-compares-with-sbi-and-bank-of-maharashtra-11797844862140.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-02-06 (d=0.0), 2026-01-23 (d=0.02)

## Watchlist (below surfacing floor)
cross-asset · 3 series ↓ (3.96), nifty_50 ↓ (3.89), dyn_idbi_ns ↓ (2.7), dyn_2545_tw ↓ (2.46), soybeans ↑ (2.28), dyn_inoxindia_ns ↑ (2.2), dyn_havells_ns ↓ (2.02), nifty_fmcg ↓ (2.01), dyn_atherenerg_ns ↑ (1.63), india_vix ↓ (1.61), sofr ↑ (1.6), dyn_kaynes_ns ↓ (1.56)

## India macro
- nifty_50: 25446.1504 (1d -0.46%, z20 -1.89, flag amber)
- nifty_midcap_100: 61154.5508 (1d -0.78%, z20 -2.48, flag amber)
- usd_inr: 92.7900 (1d 0.53%, z20 0.92, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4033 (1d -0.33%, z20 -0.76, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-3d · Kharif sowing data T-3d · IMD weekly rainfall T-6d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 69.3 — "TRUMP IMPOSES 100% TARIFF ON U.S. ANTHRACITE COAL IMPORTS President Trump has signed a pro"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 65.4 — "Amazon-backed Indian insurer Acko seeks $135 million in IPO issue"
- INOXINDIA.NS (INOX INDIA LIMITED) score 65.4 — "Amazon-backed Indian insurer Acko seeks $135 million in IPO issue"
- INDIANB.NS (INDIAN BANK) score 53.9 — "Amazon-backed Indian insurer Acko seeks $135 million in IPO issue"
- BAC (Bank of America Corporation) score 45.8 — "Bank of India among 3 Nifty 500 stocks that closed below VWAP"
- HDB (HDFC Bank Limited) score 43.5 — "Bank of India among 3 Nifty 500 stocks that closed below VWAP"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 42.0 — "Bank of India among 3 Nifty 500 stocks that closed below VWAP"
- IDBI.NS (IDBI BANK LIMITED) score 41.7 — "Bank of India among 3 Nifty 500 stocks that closed below VWAP"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 41.7 — "Bank of India among 3 Nifty 500 stocks that closed below VWAP"
- TGT (Target Corporation) score 32.7 — "NVDA $ASML - U.S. CONGRESS PASSES SWEEPING AI CHIP EXPORT RESTRICTIONS TARGETING CHINA The"
- CHKP (Check Point Software Technolog) score 29.9 — "IT stocks mayhem! Infosys, Wipro, LTM tumble up to 31% in 2026. Check full list before yea"
- TECHM.NS (TECH MAHINDRA LIMITED) score 27.5 — "HCL Tech Q3 results, dividend 2026 announcement news: Check earnings schedule, share price"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 26.0 — "HCL Tech Q3 results, dividend 2026 announcement news: Check earnings schedule, share price"
- TECH (Bio-Techne Corp) score 26.0 — "HCL Tech Q3 results, dividend 2026 announcement news: Check earnings schedule, share price"
- 301077.SZ (CHINASTARS) score 24.6 — "NVDA $ASML - U.S. CONGRESS PASSES SWEEPING AI CHIP EXPORT RESTRICTIONS TARGETING CHINA The"
- OHI (Omega Healthcare Investors, In) score 24.1 — "Nearly 6 in 10 new stock market investors are under 30; is Gen Z taking over the Dalal Str"
- NVDA (NVIDIA Corporation) score 20.8 — "Nvidia troubles spur shareholder push for board accountability and lobbying"
- LTH (Life Time Group Holdings, Inc.) score 19.8 — "Acme Solar, Premier Energies, Waaree Energies to Vikram: Solar stocks dip up to 3%! Time f"
- BOND (PIMCO Active Bond Exchange-Tra) score 16.5 — "Bond traders look beyond holidays and expect testing January"
- BLLN (BillionToOne, Inc.) score 14.4 — "Korean $10 Billion Pension to Boost Alternative Asset Investment"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 13.3 — "Tech Query: Suzlon Energy, Aarti Drugs, Popular Vehicles and Services Limited (PVSL), Elle"
- COIN (Coinbase Global, Inc.) score 12.7 — "Capri Global Capital shares plunge 15% in 2 sessions: Gold loan jitters overshadow  ₹3,500"
- JIOFIN.BO (Jio Financial Services Limited) score 10.7 — "Gold, silver price prediction: Forecast 2027 by financial firm ING; gold rate at  ₹1.34 lk"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.6 — "Azad Engineering vs MTAR Tech vs PTC Industries vs Raymond: Best defence stock to buy? Exp"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 9.9 — "Adani says no ‘material engagement’ with Gangwal on airline"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 7.8 — "Shriram Finance enters Sensex club"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 7.3 — "NVIDIA’S JENSEN HUANG TELLS EMPLOYEES ‘I LET YOU DOWN’ - NYT"
- JUSTDIAL.BO (JUST DIAL LTD.) score 7.2 — "AST SpaceMobile’s stock just got a huge boost from America’s biggest wireless carriers"
- GLO.PA (GL Events) score 6.8 — "Carlsberg India's  ₹3,672-crore IPO has its allotment on 22 Dec — listing date, FY26 reven"
- MU (Micron Technology, Inc.) score 6.5 — "Dow Jones Highlights: US stocks extend rally for third day as Micron drags on chipmakers"
- TATASTEEL.BO (TATA STEEL LTD.) score 5.7 — "TRUMP IMPOSES 100% TARIFF ON U.S. ANTHRACITE COAL IMPORTS President Trump has signed a pro"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.7 — "Dividend, distribution record date: Last chance to buy Bambino, Digital Fibre, Intelligent"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 5.3 — "Shriram Finance enters Sensex club"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 3.7 — "Broker’s Call: Tata Capital (Neutral)"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 3.7 — "Broker’s Call: Tata Capital (Neutral)"
- JEF (Jefferies Financial Group Inc.) score 3.3 — "Nvidia GPU rental rates fall 7.4% in December; Blackwell prices could decline another 48% "
- TSLA (Tesla, Inc.) score 2.1 — "TESLA SEEKS DRIVERLESS VEHICLE TESTING PERMIT IN CALIFORNIA"
- ACN (Accenture plc) score 1.7 — "Accenture Q1 results impact: How Infosys, TCS, HCL Tech and other IT stocks reacted; here'"
- ETERNAL.NS (ETERNAL LIMITED) score 1.0 — "HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock p"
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