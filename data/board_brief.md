# Transmission Layer — board brief · 2026-12-21 11:44Z

data as of **2026-12-21** · 97 series · 7 red / 33 amber · 8 events surfaced (24 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.404, 2d in regime; vol-pct 0.474, breadth-off 0.333, Markov P(high-vol) 0.886)
- [INVERTED] **safe_haven_gold** — corr20 -0.35, corr60 -0.23, last shift 2026-10-26. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.56, corr60 0.22, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.19, corr60 0.01, last shift 2026-10-27. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.91, corr60 -0.89, last shift 2026-10-21. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.13, corr60 0.03, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.19, corr60 0.04, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.48, corr60 0.42, last shift 2026-10-26. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 6.891526823005201e-05)
- **SETUP** ust_2y → usd_jpy: leads 1d (ccf 0.492, β 0.2059, p 0.0); driver zc 1.62 → expected 0.437%. Type hit-rate 0.824 (n=1769).
- **SETUP** ust_10y → usd_jpy: leads 1d (ccf 0.444, β 0.227, p 0.0); driver zc 1.63 → expected 0.417%. Type hit-rate 0.824 (n=1769).
- **SETUP** dyn_tsla → taiwan_weighted: leads 1d (ccf 0.382, β 0.185, p 0.0); driver zc 1.55 → expected 0.856%. Type hit-rate 0.824 (n=1769).
- **SETUP** ust_30y → usd_jpy: leads 1d (ccf 0.357, β 0.2197, p 0.0); driver zc 1.69 → expected 0.332%. Type hit-rate 0.824 (n=1769).
- **SETUP** btc_usd → aud_usd: leads 1d (ccf 0.343, β 0.0736, p 0.0); driver zc -1.56 → expected -0.305%. Type hit-rate 0.824 (n=1769).
- **SETUP** btc_usd → usd_mxn: leads 1d (ccf -0.322, β -0.0745, p 0.0); driver zc -1.56 → expected 0.309%. Type hit-rate 0.824 (n=1769).
- Track record · residual_reversion: hit-rate **0.503** (n=1190) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.824** (n=1769) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [AMBER 5.69] brent ↓
- brent [COMMODITIES]: last 88.07, z20 -0.69, zc 0.13, resid-z 0.41 [quiet], 1d -2.17%, 1-session move -2.17% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.424 via brent, z -2.34, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.74 vs brent, historically leads by 5d
- **India receivers**: dyn_jiofin_bo (rho -0.424, z -2.34)
- Source: Goldman Sachs Sees Upside Risk for Oil After $30 Price Crash — OilPrice, 2026-12-21. https://oilprice.com/Latest-Energy-News/World-News/Goldman-Sachs-Sees-Upside-Risk-for-Oil-After-30-Price-Crash.html
- Source: Canada Says New Oil Pipeline Is Critical to National Security — OilPrice, 2026-12-21. https://oilprice.com/Latest-Energy-News/World-News/Canada-Says-New-Oil-Pipeline-Is-Critical-to-National-Security.html
- Source: Vedanta Oil and Gas shares: Anil Agarwal-owned stock crashes 6%; opportunity to buy or wait for more dip? Experts' views — Mint Markets, 2026-12-21. https://www.livemint.com/market/stock-market-news/vedanta-oil-and-gas-shares-anil-agarwal-owned-stock-crashes-6-opportunity-to-buy-or-wait-for-more-dip-experts-views-11797837250402.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 5.65] cross-asset · 3 series ↓
- dyn_jiofin_bo [EQUITIES]: last 205.30, z20 -2.34, zc -0.03, resid-z -0.03 [quiet], 1d -2.42%, |z20|=2.34; 1y-pct=1
- nifty_metal [INDICES]: last 11449.45, z20 -2.09, zc 0.36, resid-z 0.07 [quiet], 1d -1.62%, |z20|=2.09
- dyn_muthootfin_ns [EQUITIES]: last 2467.80, z20 -1.31, zc 0.01, resid-z -0.20 [quiet], 1d 0.11%, 1y-pct=3
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-23 (z-distance 0.61).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.774 via dyn_jiofin_bo, z -1.42, reacted); dyn_adanient_bo (rho 0.641 via dyn_jiofin_bo, z -2.98, reacted); nifty_50 (rho 0.64 via dyn_jiofin_bo, z -1.41, reacted); dyn_tatatech_ns (rho 0.547 via dyn_jiofin_bo, z -3.55, reacted); dyn_bajfinance_ns (rho 0.526 via dyn_jiofin_bo, z -0.42, quiet)
- Watch next: hang_seng (co-move) — not yet - watch; rho 0.562 vs dyn_muthootfin_ns
- Watch next: comex_gold (co-move) — not yet - watch; rho 0.56 vs dyn_muthootfin_ns
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.537 vs dyn_muthootfin_ns
- Watch next: dyn_bajfinance_ns (co-move) — not yet - watch; rho 0.526 vs dyn_jiofin_bo
- **India receivers**: nifty_midcap_100 (rho 0.774, z -1.42); dyn_adanient_bo (rho 0.641, z -2.98); nifty_50 (rho 0.64, z -1.41); dyn_tatatech_ns (rho 0.547, z -3.55)
- Source: Tech Query: Suzlon Energy, Aarti Drugs, Popular Vehicles and Services Limited (PVSL), Ellenbarrie Industrial Gases — What is the outlook? Where are these stocks headed? — BusinessLine Mkts, 2026-12-19. https://www.thehindubusinessline.com/portfolio/technical-analysis/tech-query-suzlon-energy-aarti-drugs-popular-vehicles-and-services-limited-pvsl-ellenbarrie-industrial-gases-what-is-the-outlook-where-are-these-stocks-headed/article71831239.ece
- Historical analogues: 2025-12-23 (d=0.61), 2025-12-31 (d=0.8), 2025-07-02 (d=0.84)

### [RED 5.3] dyn_indianb_ns ↓
- dyn_indianb_ns [EQUITIES]: last 875.00, z20 -3.30, zc 2.05, resid-z 2.77 [unexplained], 1d -5.65%, |z20|=3.30
- **Mechanism**: dyn_indianb_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.539 via dyn_indianb_ns, z -1.42, reacted); dyn_tataelxsi_ns (rho 0.535 via dyn_indianb_ns, z -0.47, quiet); nifty_it (rho 0.532 via dyn_indianb_ns, z -0.56, quiet); dyn_karurvysya_ns (rho 0.518 via dyn_indianb_ns, z -1.47, reacted); nifty_50 (rho 0.512 via dyn_indianb_ns, z -1.41, reacted)
- Watch next: dyn_tataelxsi_ns (co-move) — not yet - watch; rho 0.535 vs dyn_indianb_ns, historically leads by 4d
- Watch next: nifty_it (co-move) — not yet - watch; rho 0.532 vs dyn_indianb_ns
- **India receivers**: nifty_midcap_100 (rho 0.539, z -1.42); dyn_tataelxsi_ns (rho 0.535, z -0.47); nifty_it (rho 0.532, z -0.56); dyn_karurvysya_ns (rho 0.518, z -1.47)
- Source: Indian Bank is the best all-round PSU lender, says expert; how it compares with SBI and Bank of Maharashtra — Mint Markets, 2026-12-21. https://www.livemint.com/market/stock-market-news/indian-bank-is-the-best-all-round-psu-lender-says-expert-how-it-compares-with-sbi-and-bank-of-maharashtra-11797844862140.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-02-06 (d=0.0), 2026-01-23 (d=0.02)

### [AMBER 5.28] cross-asset · 3 series ↑
- nasdaq_100 [INDICES]: last 27829.19, z20 1.97, zc 0.65, resid-z -0.32 [quiet], 1d 1.54%, |z20|=1.97
- vix [INDICES]: last 17.71, z20 -1.69, zc -1.37, resid-z n/a [quiet], 1d 1.84%, |z20|=1.69
- dyn_nvda [EQUITIES]: last 141.23, z20 0.12, zc 0.47, resid-z 2.30 [unexplained], 1d 2.51%, 1y-pct=4
- **Mechanism**: cross-asset · 3 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-04 (z-distance 0.1).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: sp500 (co-move) — not yet - watch; rho 0.949 vs nasdaq_100, historically leads by 2d
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.784 vs nasdaq_100, historically leads by 2d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.749 vs nasdaq_100, historically leads by 2d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.654 vs nasdaq_100, historically leads by 1d
- Watch next: eth_usd (co-move) — not yet - watch; rho 0.651 vs nasdaq_100, historically leads by 5d
- Source: US markets today: NVIDIA stock jumps 12.50% after reinstatement of Jensen Huang as company CEO; will rally continue? — Mint Markets, 2026-12-21. https://www.livemint.com/market/stock-market-news/nvidia-share-price-ai-stock-jumps-12-50-after-reinstatement-of-jensen-huang-as-company-ceo-will-rally-continue-11797824580822.html
- Source: US markets today: Nvidia, AMD in focus as US Senate clears AI chip export control bills — What it means for AI stocks? — Mint Markets, 2026-12-21. https://www.livemint.com/market/stock-market-news/us-markets-today-nvidia-amd-in-focus-as-us-senate-clears-ai-chip-export-control-bills-what-it-means-for-ai-stocks-11797819183259.html
- Historical analogues: 2026-05-04 (d=0.1), 2025-04-24 (d=0.27), 2025-08-28 (d=0.32)

### [AMBER 5.27] fx · 3 series ↓
- gbp_usd [FX]: last 1.28, z20 -1.95, zc 0.62, resid-z 1.15 [quiet], 1d -0.10%, |z20|=1.95; 1y-pct=0
- eur_usd [FX]: last 1.07, z20 -1.65, zc 1.15, resid-z 2.14 [unexplained], 1d -0.21%, |z20|=1.65; 1y-pct=0
- aud_usd [FX]: last 0.65, z20 -1.05, zc 1.29, resid-z 2.31 [unexplained], 1d 0.60%, 1y-pct=2
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.515 vs aud_usd
- Source: No. 1 Stock Market in 2026 Gets Surprise Lift From Euro Adoption — Mint Markets, 2026-12-21. https://www.livemint.com/market/no-1-stock-market-in-2026-gets-surprise-lift-from-euro-adoption-11797834489245.html
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [RED 4.98] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2268.00, z20 -2.98, zc -0.41, resid-z -0.33 [quiet], 1d -4.97%, |z20|=2.98
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho 0.641 via dyn_adanient_bo, z -2.34, reacted); nifty_metal (rho 0.606 via dyn_adanient_bo, z -2.09, reacted); nifty_midcap_100 (rho 0.575 via dyn_adanient_bo, z -1.42, reacted); dyn_muthootfin_ns (rho 0.565 via dyn_adanient_bo, z -1.31, reacted); nifty_fmcg (rho 0.536 via dyn_adanient_bo, z -1.25, reacted)
- **India receivers**: dyn_jiofin_bo (rho 0.641, z -2.34); nifty_metal (rho 0.606, z -2.09); nifty_midcap_100 (rho 0.575, z -1.42); dyn_muthootfin_ns (rho 0.565, z -1.31)
- Source: Adani Enterprises slides after large block deal — BusinessLine Mkts, 2026-12-21. https://www.thehindubusinessline.com/markets/stock-markets/adani-enterprises-slides-after-large-block-deal/article71840475.ece
- Source: Adani Enterprises bond: Earn fixed return of 8.80% annually; check interest income on  ₹1 lakh, 2 lakh investments — Mint Markets, 2026-12-21. https://www.livemint.com/market/stock-market-news/adani-enterprises-bond-earn-fixed-return-of-8-80-annually-check-interest-income-on-rs-1-lakh-2-lakh-investments-11797833471200.html
- Source: Adani Enterprises shares tanks up to 9% after large block deal; did GQG Partners pare stake? Buy, sell or hold? Advice — Mint Markets, 2026-12-21. https://www.livemint.com/market/stock-market-news/adani-enterprises-shares-tanks-up-to-9-after-large-block-deal-did-gqg-partners-pare-stake-buy-sell-or-hold-advice-11797827798742.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Stocks to watch, Dec 21: Bank of Maharashtra, Kotak Bank, IndusInd Bank, Aurobindo Phama, Dr Reddy’s Lab, Tech Mahindra, Bondada, Zen Tech, Zetwerk, Refex Ind, Diamond Power, Lupin — BusinessLine Mkts, 2026-12-21. https://www.thehindubusinessline.com/markets/stocks-to-watch-dec-21-bank-of-maharashtra-kotak-bank-indusind-bank-aurobindo-phama-dr-reddys-lab-tech-mahindra-bondada-zen-tech-zetwerk-refex-ind-diamond-power-lupin/article71839951.ece
- Source: Tech Query: Suzlon Energy, Aarti Drugs, Popular Vehicles and Services Limited (PVSL), Ellenbarrie Industrial Gases — What is the outlook? Where are these stocks headed? — BusinessLine Mkts, 2026-12-19. https://www.thehindubusinessline.com/portfolio/technical-analysis/tech-query-suzlon-energy-aarti-drugs-popular-vehicles-and-services-limited-pvsl-ellenbarrie-industrial-gases-what-is-the-outlook-where-are-these-stocks-headed/article71831239.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.34] cross-asset · 3 series ↓
- dyn_coin [EQUITIES]: last 93.68, z20 -1.02, zc 0.18, resid-z -0.51 [quiet], 1d 0.87%, 1y-pct=2
- btc_usd [CRYPTO]: last 45095.21, z20 -0.80, zc -1.56, resid-z 0.48 [priced], 1d -4.15%, 1y-pct=2
- eth_usd [CRYPTO]: last 1493.22, z20 -0.06, zc -1.11, resid-z 1.66 [unexplained], 1d -4.49%, 1y-pct=4
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-03-31 (z-distance 0.18).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.664 vs dyn_coin, historically leads by 1d
- Watch next: dyn_bac (co-move) — not yet - watch; rho 0.624 vs dyn_coin, historically leads by 2d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.608 vs dyn_coin, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.675 vs dyn_coin
- Watch next: dyn_nvda (co-move) — not yet - watch; rho 0.602 vs dyn_coin
- Source: Bitcoin price above $45,000 today: Is there confirmed recovery in crypto markets? Here's what experts say… — Mint Markets, 2026-12-21. https://www.livemint.com/market/cryptocurrency/bitcoin-price-above-45-000-level-today-is-there-confirmed-recovery-in-crypto-markets-heres-what-experts-say-11797845104881.html
- Source: Global markets brace for volatile 2027: 5 key themes investors should watch — ET Markets, 2026-12-21. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/global-markets-brace-for-volatile-2027-5-key-themes-investors-should-watch/slideshow/136911827.cms
- Source: Global Market Today: Asian stocks open higher following Wall Street gains — ET Markets, 2026-12-21. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-open-higher-following-wall-street-gains/articleshow/136907602.cms
- Historical analogues: 2026-03-31 (d=0.18), 2025-12-31 (d=0.32), 2025-08-06 (d=0.64)

## Watchlist (below surfacing floor)
dyn_tatatech_ns ↓ (3.55), commodities · 2 series ↓ (3.21), gold_silver_ratio ↓ (3.08), soybeans ↑ (2.68), dyn_inoxindia_ns ↑ (2.39), dyn_bac ↓ (2.27), dyn_2545_tw ↑ (2.25), dyn_atherenerg_ns ↑ (2.24), dyn_idbi_ns ↓ (2.04), nikkei_225 ↑ (1.73), sofr ↑ (1.7), india_vix ↓ (1.52)

## India macro
- nifty_50: 25553.6992 (1d -0.68%, z20 -1.41, flag none)
- nifty_midcap_100: 61635.1016 (1d -1.21%, z20 -1.42, flag none)
- usd_inr: 92.3600 (1d 0.07%, z20 -0.55, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4120 (1d -0.54%, z20 0.07, flag none)
- Next India prints: NSDL FPI flows T-0d · IMD weekly rainfall T-0d · RBI Weekly Statistical Supplement T-4d · Kharif sowing data T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 66.5 — "Lower gold prices set to unlock a volume revival for India’s jewellery industry"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 64.2 — "Lower gold prices set to unlock a volume revival for India’s jewellery industry"
- INOXINDIA.NS (INOX INDIA LIMITED) score 64.2 — "Lower gold prices set to unlock a volume revival for India’s jewellery industry"
- INDIANB.NS (INDIAN BANK) score 49.6 — "Pernod Ricard's Indian subsidiary confidentially files for IPO: Reports"
- BAC (Bank of America Corporation) score 43.1 — "The AI Boom Is Fueling a New Copper Rush in Latin America"
- HDB (HDFC Bank Limited) score 41.3 — "Stocks to buy for long term: BSE, BPCL, Mahindra Lifespaces among top 5 picks by HDFC Secu"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 39.5 — "Yes Bank among 5 stocks showing RSI trending up. Do you own any?"
- IDBI.NS (IDBI BANK LIMITED) score 39.1 — "Yes Bank among 5 stocks showing RSI trending up. Do you own any?"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 39.1 — "Yes Bank among 5 stocks showing RSI trending up. Do you own any?"
- CHKP (Check Point Software Technolog) score 29.1 — "Today’s Gold Rate, Aug 26: Check gold rates in Delhi, Mumbai, Chennai"
- TGT (Target Corporation) score 27.7 — "3 stocks to buy under  ₹50: Pradip Halder picks PC Jeweller, OYO, Kwality Wall's; check pr"
- TECHM.NS (TECH MAHINDRA LIMITED) score 26.2 — "Tech Query: Suzlon Energy, Aarti Drugs, Popular Vehicles and Services Limited (PVSL), Elle"
- OHI (Omega Healthcare Investors, In) score 25.5 — "Wall Street Week Ahead: Inflation data headlines holiday-shortened week as investors hope "
- CARTRADE.NS (CARTRADE TECH LIMITED) score 24.3 — "Tech Query: Suzlon Energy, Aarti Drugs, Popular Vehicles and Services Limited (PVSL), Elle"
- TECH (Bio-Techne Corp) score 24.3 — "Tech Query: Suzlon Energy, Aarti Drugs, Popular Vehicles and Services Limited (PVSL), Elle"
- 301077.SZ (CHINASTARS) score 20.2 — "Sunlight Recycling Trick Could Dent China's Metals Grip"
- NVDA (NVIDIA Corporation) score 17.9 — "US markets today: Nvidia, AMD in focus as US Senate clears AI chip export control bills — "
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 16.8 — "Tech Query: Suzlon Energy, Aarti Drugs, Popular Vehicles and Services Limited (PVSL), Elle"
- LTH (Life Time Group Holdings, Inc.) score 16.5 — "Govt extends deepwater oil block bidding deadline for ninth time"
- BLLN (BillionToOne, Inc.) score 15.7 — "Rajiv Jain’s GQG faces test of conviction after $41 billion exodus"
- BOND (PIMCO Active Bond Exchange-Tra) score 14.8 — "Bitcoin’s world of peril deepens as safe bonds offer nearly 5%"
- COIN (Coinbase Global, Inc.) score 11.4 — "Global Market Today: Asian stocks open higher following Wall Street gains"
- JIOFIN.BO (Jio Financial Services Limited) score 9.9 — "Tech Query: Suzlon Energy, Aarti Drugs, Popular Vehicles and Services Limited (PVSL), Elle"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.5 — "HAL vs BEL vs BDL vs Mazagon Dock Shipbuilders: Best defence stock to buy? Know experts' v"
- MU (Micron Technology, Inc.) score 8.1 — "Dow Jones Highlights: US stocks extend rally for third day as Micron drags on chipmakers"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 8.0 — "US markets today: NVIDIA stock jumps 12.50% after reinstatement of Jensen Huang as company"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 7.6 — "Adani Enterprises shares tanks up to 9% after large block deal; did GQG Partners pare stak"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 7.6 — "IIFL Finance share price crashes 13% to 6-month low on  ₹9,292 crore tax penalty threat; k"
- GLO.PA (GL Events) score 7.5 — "Rising jewellery revenues and falling gold volumes: Decoding India’s changing gold consump"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 5.6 — "IIFL Finance share price crashes 13% to 6-month low on  ₹9,292 crore tax penalty threat; k"
- JUSTDIAL.BO (JUST DIAL LTD.) score 5.5 — "Is the AI slump over? Citadel Securities just turned bullish for the first time since summ"
- TATASTEEL.BO (TATA STEEL LTD.) score 4.9 — "Small-cap stock under  ₹100 Jai Balaji shares gain 31% in 2 days on  ₹10,000 cr Maharashtr"
- BZ=F (Brent Crude Oil Last Day Finan) score 4.6 — "5 penny stocks plunge up to 66% in the last 1 year"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 3.6 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 3.6 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- JEF (Jefferies Financial Group Inc.) score 3.0 — "HAL shares skyrocket 7%; Jefferies sees 25% more returns, says Tejas Mk1A IAF induction ke"
- TSLA (Tesla, Inc.) score 2.6 — "TESLA SEEKS DRIVERLESS VEHICLE TESTING PERMIT IN CALIFORNIA"
- ACN (Accenture plc) score 2.2 — "Accenture Q1 results impact: How Infosys, TCS, HCL Tech and other IT stocks reacted; here'"
- ETERNAL.NS (ETERNAL LIMITED) score 1.2 — "HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock p"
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