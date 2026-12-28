# Transmission Layer — board brief · 2026-12-28 12:59Z

data as of **2026-12-28** · 97 series · 9 red / 36 amber · 8 events surfaced (27 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.507, 2d in regime; vol-pct 0.414, breadth-off 0.6, Markov P(high-vol) 0.113)
- [INVERTED] **safe_haven_gold** — corr20 -0.41, corr60 -0.24, last shift 2026-10-29. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-01-30. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.57, corr60 0.23, last shift 2026-09-22. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.09, corr60 -0.04, last shift 2026-10-23. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.89, last shift 2026-10-26. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.09, corr60 0.02, last shift 2026-10-16. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.35, corr60 0.07, last shift 2026-08-11. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.58, corr60 0.43, last shift 2026-10-29. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 0.00010883535326744465)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.509** (n=1204) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.816** (n=1855) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 9.09] natgas ↓
- natgas [COMMODITIES]: last 2.90, z20 -4.09, zc -0.69, resid-z -0.67 [quiet], 1d -15.77%, 1-session move -15.77% ≥ 5.0%; |z20|=4.09
- **Mechanism**: natgas ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Russian LNG tankers rushe to make it to EU before looming ban — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/markets/commodities/russian-lng-tankers-rushe-to-make-it-to-eu-before-looming-ban/article71863848.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [RED 8.29] dyn_yesbank_ns ↑
- dyn_yesbank_ns [EQUITIES]: last 21.20, z20 6.29, zc 3.37, resid-z 2.39 [unexplained], 1d 7.67%, |z20|=6.29
- **Mechanism**: dyn_yesbank_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-01-23 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.424 via dyn_yesbank_ns, z -1.58, reacted); dyn_muthootfin_ns (rho 0.408 via dyn_yesbank_ns, z -1.17, reacted); dyn_jiofin_bo (rho 0.387 via dyn_yesbank_ns, z -1.51, reacted); dyn_indusindbk_bo (rho 0.384 via dyn_yesbank_ns, z 1.47, reacted); dyn_indianb_ns (rho 0.364 via dyn_yesbank_ns, z -2.01, reacted)
- **India receivers**: dyn_techm_ns (rho -0.424, z -1.58); dyn_muthootfin_ns (rho 0.408, z -1.17); dyn_jiofin_bo (rho 0.387, z -1.51); dyn_indusindbk_bo (rho 0.384, z 1.47)
- Source: Japan's SMFG plans to raise stake in Yes Bank; open offer, fresh equity issue likely: Report. Shares up 18% in December — Mint Markets, 2026-12-28. https://www.livemint.com/market/stock-market-news/japans-smfg-plans-to-raise-stake-in-yes-bank-open-offer-fresh-equity-issue-likely-report-shares-up-18-in-december-11798452941983.html
- Source: Yes Bank rises as Japan's SMFG aims to increase stake — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/money-and-banking/yes-bank-rises-as-japans-smfg-aims-to-increase-stake/article71864027.ece
- Historical analogues: 2026-01-23 (d=0.0), 2025-08-04 (d=0.09), 2025-12-18 (d=0.15)

### [RED 8.13] usd_inr ↑
- usd_inr [FX]: last 93.50, z20 3.13, zc 0.24, resid-z 0.32 [quiet], 1d 0.61%, 20d range extreme; |z20|=3.13
- **Mechanism**: usd_inr ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.472 via usd_inr, z -1.61, reacted)
- **India receivers**: nifty_it (rho -0.472, z -1.61)
- Source: Upbeat dollar drags rupee to one-month low, forward premiums slide — ET Markets, 2026-12-28. https://economictimes.indiatimes.com/markets/forex/forex-news/upbeat-dollar-drags-rupee-to-one-month-low-forward-premiums-slide/articleshow/137107008.cms
- Source: Upbeat dollar drags rupee to one-month low of 93.49 — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/markets/forex/upbeat-dollar-drags-rupee-to-one-month-low-of-9349/article71864715.ece
- Source: Rupee falls 9 paise to 93.10 against US dollar in early trade — ET Markets, 2026-12-28. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-falls-9-paise-to-93-10-against-us-dollar-in-early-trade/articleshow/137097127.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [AMBER 7.39] cross-asset · 3 series ↑
- nasdaq_100 [INDICES]: last 28011.60, z20 1.62, zc 0.26, resid-z -1.32 [quiet], 1d 0.53%, |z20|=1.62
- ust_2y [RATES]: last 4.85, z20 1.18, zc -0.16, resid-z 0.10 [quiet], 1d -0.21%, 1y-pct=96
- vix [INDICES]: last 17.26, z20 -1.08, zc -0.58, resid-z n/a [quiet], 1d 16.46%, 1-session move +16.46% ≥ 15.0%
- **Mechanism**: cross-asset · 3 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-18 (z-distance 0.18).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.791 vs nasdaq_100, historically leads by 2d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.684 vs nasdaq_100, historically leads by 2d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.683 vs nasdaq_100, historically leads by 1d
- Watch next: dyn_nvda (co-move) — not yet - watch; rho 0.88 vs nasdaq_100
- Watch next: ust_10y (co-move) — not yet - watch; rho 0.873 vs ust_2y
- Source: US Markets today: Nasdaq Futures down 1%; Nvidia, Anthropic, Micron fall up to 4%; can Cuba tensions spoil Santa Rally? — Mint Markets, 2026-12-28. https://www.livemint.com/market/stock-market-news/us-markets-today-nasdaq-futures-down-1-nvidia-anthropic-micron-fall-up-to-4-can-cuba-tensions-spoil-santa-rally-11798453202283.html
- Historical analogues: 2026-05-18 (d=0.18), 2026-05-05 (d=0.34), 2025-05-21 (d=0.4)

### [RED 6.66] cross-asset · 3 series ↓
- comex_gold [COMMODITIES]: last 3605.80, z20 -1.49, zc 0.50, resid-z -0.43 [quiet], 1d -1.12%, 1y-pct=1; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 41.85, z20 -1.00, zc 0.81, resid-z 1.07 [quiet], 1d -1.34%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 86.15, z20 0.34, zc n/a, resid-z n/a [quiet], 1d 0.22%, GSR>85 (extreme high); 1y-pct=96
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.543 via comex_gold, z -1.17, reacted); nifty_metal (rho 0.461 via comex_gold, z -1.85, reacted)
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.532 vs comex_silver, historically leads by 4d
- Watch next: hy_oas (co-move) — not yet - watch; rho 0.522 vs gold_silver_ratio, historically leads by 4d
- Watch next: dyn_nvda (inverse) — not yet - watch; rho -0.503 vs gold_silver_ratio, historically leads by 4d
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.664 vs comex_gold
- **India receivers**: dyn_muthootfin_ns (rho 0.543, z -1.17); nifty_metal (rho 0.461, z -1.85)
- Source: Gold, Silver prices forecast 2027: Dollar strength, Fed rate hike bets cloud recovery prospects | Experts shares rates — Mint Markets, 2026-12-28. https://www.livemint.com/market/gold-silver-prices-forecast-2027-dollar-strength-fed-rate-hike-bets-cloud-recovery-prospects-experts-shares-rates-11798457493852.html
- Source: Gold may rebound next year after sharp correction in 2026, say experts — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/markets/commodities/gold-may-rebound-40-to-5000-in-2027-after-sharp-correction-says-experts/article71861389.ece
- Source: Today’s Gold Rate in India December 28: Gold prices down in Delhi, Mumbai, Kolkata, Chennai, Bengaluru — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-delhi-mumbai-kolkata-chennai-bengaluru-hyderabad-pune-gold-rates-metro-cities-december-28-2026/article71864440.ece
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [AMBER 6.09] cross-asset · 5 series ↓
- nifty_midcap_100 [INDICES]: last 60961.30, z20 -2.16, zc -0.88, resid-z 0.20 [quiet], 1d 0.08%, |z20|=2.16
- nifty_50 [INDICES]: last 25351.90, z20 -1.93, zc -1.42, resid-z -1.13 [quiet], 1d 0.28%, |z20|=1.93
- nifty_metal [INDICES]: last 11364.50, z20 -1.85, zc -0.18, resid-z 0.57 [quiet], 1d -0.41%, |z20|=1.85
- dyn_jiofin_bo [EQUITIES]: last 203.80, z20 -1.51, zc -0.38, resid-z 0.53 [quiet], 1d 0.30%, 1y-pct=1
- dyn_muthootfin_ns [EQUITIES]: last 2446.00, z20 -1.17, zc 0.48, resid-z 1.04 [quiet], 1d -1.05%, 1y-pct=3
- **Mechanism**: cross-asset · 5 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-26 (z-distance 1.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_bajfinance_ns (rho 0.675 via nifty_50, z -0.03, quiet); dyn_idbi_ns (rho 0.647 via nifty_midcap_100, z -1.79, reacted); nifty_fmcg (rho 0.623 via nifty_50, z -2.73, reacted); dyn_adanient_bo (rho 0.597 via dyn_muthootfin_ns, z -1.63, reacted); dyn_havells_ns (rho 0.586 via nifty_50, z -1.94, reacted)
- Watch next: dyn_bajfinance_ns (co-move) — not yet - watch; rho 0.544 vs nifty_midcap_100
- Watch next: kospi (inverse) — not yet - watch; rho -0.524 vs nifty_50
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.52 vs dyn_muthootfin_ns
- **India receivers**: dyn_bajfinance_ns (rho 0.675, z -0.03); dyn_idbi_ns (rho 0.647, z -1.79); nifty_fmcg (rho 0.623, z -2.73); dyn_adanient_bo (rho 0.597, z -1.63)
- Source: Nifty 50 prediction for tomorrow, Tuesday, December 29: Can Nifty reclaim 25,500 on F&O expiry? Check expert view — Mint Markets, 2026-12-28. https://www.livemint.com/market/stock-market-news/nifty-50-prediction-for-tomorrow-tuesday-december-29-can-nifty-50-reclaim-25500-on-f-and-o-expiry-check-expert-view-11798458342568.html
- Source: Sensex today | Stock Market Highlights: Sensex rises 340 pts, Nifty ends at 25,390 in choppy year-end trade — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-28-december-2026/article71861759.ece
- Source: Small-cap stock under  ₹50 with 1:10 stock split history jumps 10% following Sensex, Nifty rebound; do you own? — Mint Markets, 2026-12-28. https://www.livemint.com/market/stock-market-news/smallcap-stock-under-rs-50-with-1-10-stock-split-history-jumps-10-following-sensex-nifty-rebound-do-you-own-11798445844385.html
- Historical analogues: 2025-12-26 (d=1.13), 2025-07-21 (d=1.18), 2025-05-30 (d=1.39)

### [AMBER 5.62] brent ↓
- brent [COMMODITIES]: last 88.33, z20 -0.62, zc 0.05, resid-z 0.10 [quiet], 1d -2.72%, 1-session move -2.72% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.473 via brent, z -1.51, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.776 vs brent, historically leads by 5d
- **India receivers**: dyn_jiofin_bo (rho -0.473, z -1.51)
- Source: Trump Attacks Cuba After Nearly a Year of Oil Blockade — OilPrice, 2026-12-28. https://oilprice.com/Latest-Energy-News/World-News/Trump-Attacks-Cuba-After-Nearly-a-Year-of-Oil-Blockade.html
- Source: $80 Oil Could Be the New Normal in 2027 — OilPrice, 2026-12-28. https://oilprice.com/Latest-Energy-News/World-News/80-Oil-Could-Be-the-New-Normal-in-2027.html
- Source: Iraq Shifts the Risks of Hormuz Oil Shipments to Buyers — OilPrice, 2026-12-28. https://oilprice.com/Latest-Energy-News/World-News/Iraq-Shifts-the-Risks-of-Hormuz-Oil-Shipments-to-Buyers.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 4.62] fx · 3 series ↓
- eur_usd [FX]: last 1.07, z20 -1.30, zc 0.63, resid-z -0.06 [quiet], 1d -0.22%, 1y-pct=1
- gbp_usd [FX]: last 1.28, z20 -1.15, zc 0.97, resid-z -0.41 [quiet], 1d -0.13%, 1y-pct=1
- aud_usd [FX]: last 0.65, z20 -0.45, zc 0.77, resid-z 0.36 [quiet], 1d -0.38%, 1y-pct=3
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_havells_ns (rho -0.434 via aud_usd, z -1.94, reacted)
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.547 vs aud_usd
- Watch next: usd_cny (inverse) — not yet - watch; rho -0.14 vs eur_usd, historically leads by 1d
- **India receivers**: dyn_havells_ns (rho -0.434, z -1.94)
- Source: Euro set for worst year since 2015; yen on intervention watch — ET Markets, 2026-12-28. https://economictimes.indiatimes.com/markets/forex/euro-set-for-worst-year-since-2015-yen-on-intervention-watch/articleshow/137094842.cms
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

## Watchlist (below surfacing floor)
dyn_tech ↑ (4.5), dyn_tatatech_ns ↓ (4.23), usd_jpy ↑ (4.07), dyn_chkp ↑ (4.02), dyn_cartrade_ns ↓ (3.95), indices · 3 series ↑ (3.56), dyn_eternal_ns ↑ (3.06), nifty_fmcg ↓ (2.73), dyn_motilalofs_bo ↑ (2.63), shanghai_comp ↓ (2.5), dyn_301077_sz ↓ (2.44), dyn_indianb_ns ↓ (2.01)

## India macro
- nifty_50: 25351.9004 (1d 0.28%, z20 -1.93, flag amber)
- nifty_midcap_100: 60961.3008 (1d 0.08%, z20 -2.16, flag amber)
- usd_inr: 93.4950 (1d 0.61%, z20 3.13, flag red)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4046 (1d -0.21%, z20 -1.03, flag none)
- Next India prints: NSDL FPI flows T-0d · IMD weekly rainfall T-0d · RBI Weekly Statistical Supplement T-4d · Kharif sowing data T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 56.3 — "India's retail sector is chasing 10% growth in 2027, but shoppers may have other plans"
- INOXINDIA.NS (INOX INDIA LIMITED) score 55.5 — "India's retail sector is chasing 10% growth in 2027, but shoppers may have other plans"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 54.5 — "India's retail sector is chasing 10% growth in 2027, but shoppers may have other plans"
- INDIANB.NS (INDIAN BANK) score 36.0 — "Worst Nifty losers of 2026: Infosys, HDFC Bank, 8 others that dragged the benchmark lower."
- TECHM.NS (TECH MAHINDRA LIMITED) score 30.6 — "Tech Query: Tata Steel, Bharat Petroleum Corporation Limited (BPCL), Jaiprakash Power Vent"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 30.2 — "Tech Query: Tata Steel, Bharat Petroleum Corporation Limited (BPCL), Jaiprakash Power Vent"
- TECH (Bio-Techne Corp) score 30.2 — "Tech Query: Tata Steel, Bharat Petroleum Corporation Limited (BPCL), Jaiprakash Power Vent"
- CHKP (Check Point Software Technolog) score 27.6 — "TCS and Infosys among 5 stocks with highest dividend yield. Check these income generators"
- BAC (Bank of America Corporation) score 27.1 — "Worst Nifty losers of 2026: Infosys, HDFC Bank, 8 others that dragged the benchmark lower."
- HDB (HDFC Bank Limited) score 25.9 — "Worst Nifty losers of 2026: Infosys, HDFC Bank, 8 others that dragged the benchmark lower."
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 25.5 — "Worst Nifty losers of 2026: Infosys, HDFC Bank, 8 others that dragged the benchmark lower."
- IDBI.NS (IDBI BANK LIMITED) score 25.5 — "Worst Nifty losers of 2026: Infosys, HDFC Bank, 8 others that dragged the benchmark lower."
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 25.5 — "Worst Nifty losers of 2026: Infosys, HDFC Bank, 8 others that dragged the benchmark lower."
- 301077.SZ (CHINASTARS) score 21.2 — "EM stocks, currencies gain as US-China trade truce extended"
- OHI (Omega Healthcare Investors, In) score 19.1 — "Oil prices, trading activity of foreign investors, IIP data to drive markets this week: An"
- TGT (Target Corporation) score 17.2 — "AJAX Engineering Share Price: Stock gains 37% in 6 months; What is fuelling the rally? Che"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 11.8 — "7 Commodities That Could Choke the Clean Energy Boom"
- NVDA (NVIDIA Corporation) score 11.7 — "US Markets today: Nasdaq Futures down 1%; Nvidia, Anthropic, Micron fall up to 4%; can Cub"
- COIN (Coinbase Global, Inc.) score 11.4 — "AI pushes global 2026 venture capital mega rounds to record $410 billion: S&P Global"
- BOND (PIMCO Active Bond Exchange-Tra) score 10.6 — "Rupee, bonds eye quiet end to tumultuous year; oil in focus"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.2 — "Small-cap stock rises 9% today despite Sensex, Nifty 50 fall | Should you add in your port"
- LTH (Life Time Group Holdings, Inc.) score 9.7 — "Gold Declines With Equities as Chip Concerns Dampen Sentiment"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 8.1 — "Adani Group steals the Dalal Street show, leaves Tata and Reliance behind in 2026"
- BLLN (BillionToOne, Inc.) score 8.0 — "AI pushes global 2026 venture capital mega rounds to record $410 billion: S&P Global"
- TATASTEEL.BO (TATA STEEL LTD.) score 6.6 — "Adani Group steals the Dalal Street show, leaves Tata and Reliance behind in 2026"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 5.7 — "Adani Group steals the Dalal Street show, leaves Tata and Reliance behind in 2026"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 5.7 — "Adani Group steals the Dalal Street show, leaves Tata and Reliance behind in 2026"
- GLO.PA (GL Events) score 5.7 — "Cyient DLM shares tumble 20%; hit lower circuit limit on Q3 FY27 revenue growth guidance c"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 5.4 — "Tech Query: Tata Steel, Bharat Petroleum Corporation Limited (BPCL), Jaiprakash Power Vent"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 5.2 — "Tech Query: Tata Steel, Bharat Petroleum Corporation Limited (BPCL), Jaiprakash Power Vent"
- JIOFIN.BO (Jio Financial Services Limited) score 4.6 — "Global investors return to Indian financial stocks, favour banks over NBFCs: Nuvama"
- ETERNAL.NS (ETERNAL LIMITED) score 3.4 — "Tech picks: Eternal among 4 stocks to buy for healthy returns in short term"
- JUSTDIAL.BO (JUST DIAL LTD.) score 3.4 — "Google just pulled off a surprising AI comeback. Here’s how."
- YESBANK.NS (YES BANK LIMITED) score 2.9 — "Yes Bank rises as Japan's SMFG aims to increase stake"
- BZ=F (Brent Crude Oil Last Day Finan) score 2.9 — "Last dividend shares of 2026: RVNL vs IRCON - Which railway PSU stock to buy before record"
- MOTILALOFS.BO (MOTILAL OSWAL FINANCIAL SERVIC) score 2.8 — "Top 10 stocks to buy in 2027: Motilal Oswal sees up to 37% upside in these shares; check t"
- MU (Micron Technology, Inc.) score 2.6 — "US Markets today: Nasdaq Futures down 1%; Nvidia, Anthropic, Micron fall up to 4%; can Cub"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 2.4 — "Nvidia to overhaul compliance, says CEO Jensen Huang"
- BOSCHLTD.NS (BOSCH LIMITED) score 2.0 — "Bosch among 4 stocks close crossing below VWAP. Do you own any?"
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