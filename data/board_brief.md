# Transmission Layer — board brief · 2026-12-08 18:11Z

data as of **2026-12-08** · 97 series · 3 red / 38 amber · 8 events surfaced (31 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.709, 2d in regime; vol-pct 0.83, breadth-off 0.588, Markov P(high-vol) 0.039)
- [WEAK] **safe_haven_gold** — corr20 -0.15, corr60 -0.24, last shift 2026-10-19. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.5, corr60 0.22, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.12, corr60 0.06, last shift 2026-10-20. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.01, corr60 0.09, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.15, corr60 0.03, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.42, corr60 0.39, last shift 2026-10-19. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.509** (n=1166) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.818** (n=1643) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [AMBER 5.08] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 47582.06, z20 -1.76, zc 0.06, resid-z 0.00 [quiet], 1d 0.38%, |z20|=1.76; 1y-pct=1
- eth_usd [CRYPTO]: last 1442.18, z20 -1.69, zc 0.00, resid-z -0.24 [quiet], 1d 0.01%, |z20|=1.69; 1y-pct=1
- dyn_coin [EQUITIES]: last 98.16, z20 -1.09, zc -0.08, resid-z -0.55 [quiet], 1d -0.39%, 1y-pct=1
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-22 (z-distance 0.35).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.621 vs dyn_coin, historically leads by 1d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.527 vs eth_usd, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.504 vs btc_usd, historically leads by 5d
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.596 vs eth_usd
- Watch next: vix (inverse) — not yet - watch; rho -0.553 vs eth_usd
- Source: China’s subsidies fuel global industrial policy arms race, report finds — SCMP Economy, 2026-12-08. https://www.scmp.com/news/china/article/3377200/chinas-subsidies-fuel-global-industrial-policy-arms-race-report-finds
- Source: Capri Global’s Stressed Assets Fund closes at ₹903 crore — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/capri-globals-stressed-assets-fund-closes-at-903-crore/article71790430.ece
- Source: Crude oil price today: Brent futures fall on signs of improving global supplies — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/commodities/crude-oil-price-today-brent-futures-fall-on-signs-of-improving-global-supplies/article71789984.ece
- Historical analogues: 2025-10-22 (d=0.35), 2025-03-31 (d=0.46), 2026-05-22 (d=0.51)

### [RED 4.56] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2559.15, z20 -2.56, zc -1.28, resid-z -1.19 [quiet], 1d -2.21%, |z20|=2.56
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.734 via dyn_adanient_bo, z -0.52, quiet); dyn_jiofin_bo (rho 0.571 via dyn_adanient_bo, z -2.15, reacted); nifty_midcap_100 (rho 0.558 via dyn_adanient_bo, z 1.78, reacted); dyn_muthootfin_ns (rho 0.536 via dyn_adanient_bo, z -0.18, quiet); nifty_50 (rho 0.52 via dyn_adanient_bo, z 1.27, reacted)
- Watch next: nifty_metal (co-move) — not yet - watch; rho 0.734 vs dyn_adanient_bo, historically leads by 5d
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.536 vs dyn_adanient_bo, historically leads by 5d
- **India receivers**: nifty_metal (rho 0.734, z -0.52); dyn_jiofin_bo (rho 0.571, z -2.15); nifty_midcap_100 (rho 0.558, z 1.78); dyn_muthootfin_ns (rho 0.536, z -0.18)
- Source: GQG is said to sell Adani Power shares worth $1.35 billion — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/gqg-is-said-to-sell-adani-power-shares-worth-135-billion/article71791881.ece
- Source: Broker’s Call: Adani Power (Outperform) — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/brokers-call-adani-power-outperform/article71790829.ece
- Source: Adani Power shares: Up 26% in 2026 | Bernstein remains bullish with ‘outperform’ rating | Here's what it said — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/adani-power-shares-up-26-in-2026-bernstein-remains-bullish-with-outperform-rating-heres-what-it-said-11796735705904.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (inverse) — not yet - watch; rho -0.526 vs dyn_tech, historically leads by 3d
- Source: TMC Transformers & Integris Medtech IPOs see strong subscription, Travelstack Tech booked 96% — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/3-ipos-close-today-tmc-transformers-fully-subscribed-integris-medtech-and-travelstack-tech-see-weak-demand/article71790584.ece
- Source: Tech Mahindra's AI pivot is exciting, but the road isn’t smooth — Mint Markets, 2026-12-08. https://www.livemint.com/market/mark-to-market/tech-mahindra-techm-ai-strategy-growth-margin-targets-share-price-outlook-11796712977336.html
- Source: Top IT stocks to buy: Nifty IT index up 24% since September 2026 end; Tech Mahindra, Coforge, TCS among 6 shares; list — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/top-it-stocks-to-buy-nifty-it-index-up-24-since-september-2026-end-tech-mahindra-coforge-tcs-among-6-shares-list-11796703530660.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.18] dyn_techm_ns ↑
- dyn_techm_ns [EQUITIES]: last 956.05, z20 2.18, zc -0.26, resid-z 0.23 [quiet], 1d -0.73%, |z20|=2.18
- **Mechanism**: dyn_techm_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho 0.408 via dyn_techm_ns, z 1.72, reacted); dyn_havells_ns (rho -0.355 via dyn_techm_ns, z -1.03, reacted)
- **India receivers**: dyn_inoxindia_ns (rho 0.408, z 1.72); dyn_havells_ns (rho -0.355, z -1.03)
- Source: Tech Mahindra's AI pivot is exciting, but the road isn’t smooth — Mint Markets, 2026-12-08. https://www.livemint.com/market/mark-to-market/tech-mahindra-techm-ai-strategy-growth-margin-targets-share-price-outlook-11796712977336.html
- Source: Top IT stocks to buy: Nifty IT index up 24% since September 2026 end; Tech Mahindra, Coforge, TCS among 6 shares; list — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/top-it-stocks-to-buy-nifty-it-index-up-24-since-september-2026-end-tech-mahindra-coforge-tcs-among-6-shares-list-11796703530660.html
- Source: Sensex today | Stock Market Highlights: Sensex rises 681 pts to close at 84,478, Nifty 50 jumps to 25,921; Tech Mahindra, HCL Tech top gainers — BusinessLine Mkts, 2026-12-07. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-highlights-7-december-2026/article71783458.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-12-11 (d=0.03), 2025-02-10 (d=0.09)

### [AMBER 4.15] dyn_jiofin_bo ↓
- dyn_jiofin_bo [EQUITIES]: last 214.75, z20 -2.15, zc -0.67, resid-z -0.85 [quiet], 1d -1.08%, |z20|=2.15
- **Mechanism**: dyn_jiofin_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.802 via dyn_jiofin_bo, z 1.78, reacted); nifty_metal (rho 0.688 via dyn_jiofin_bo, z -0.52, quiet); nifty_50 (rho 0.685 via dyn_jiofin_bo, z 1.27, reacted); dyn_muthootfin_ns (rho 0.615 via dyn_jiofin_bo, z -0.18, quiet); nifty_fmcg (rho 0.605 via dyn_jiofin_bo, z 1.18, reacted)
- Watch next: nifty_metal (co-move) — not yet - watch; rho 0.688 vs dyn_jiofin_bo
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.615 vs dyn_jiofin_bo
- Watch next: dyn_indianb_ns (co-move) — not yet - watch; rho 0.56 vs dyn_jiofin_bo
- Watch next: dyn_tatatech_ns (co-move) — not yet - watch; rho 0.534 vs dyn_jiofin_bo
- **India receivers**: nifty_midcap_100 (rho 0.802, z 1.78); nifty_metal (rho 0.688, z -0.52); nifty_50 (rho 0.685, z 1.27); dyn_muthootfin_ns (rho 0.615, z -0.18)
- Source: India's IT services firms sniff Y2K redux amid cybersecurity worries — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/india-it-stocks-ai-bubble-cybersecurity-quantum-computing-cryptography-11796633137436.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-08-14 (d=0.01), 2025-08-06 (d=0.03)

### [AMBER 4.14] dyn_chkp ↑
- dyn_chkp [EQUITIES]: last 183.11, z20 2.14, zc 1.04, resid-z 0.78 [quiet], 1d 2.96%, |z20|=2.14
- **Mechanism**: dyn_chkp ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho 0.091 via dyn_chkp, leads 1d, z 2.73, reacted)
- **India receivers**: nifty_it (rho 0.091, z 2.73)
- Source: Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key details, should you participate? — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/tata-steels-16-756-crore-open-offer-for-apl-apollo-check-dates-price-and-other-key-details-should-you-participate-11796725657691.html
- Source: Jio Platforms shares up 25% from IPO price; HDFC Securities sees further 20% returns with buy rating; check target price — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/jio-platforms-shares-up-25-from-ipo-price-hdfc-securities-sees-further-20-returns-with-buy-rating-check-target-price-11796723254903.html
- Source: HAL, BEL, Mazagon Dock among world's top 100 arms producers: Check stocks' outlook and price targets — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/hal-bel-mazagon-dock-among-worlds-top-100-arms-producers-check-stocks-outlook-and-price-targets-11796715404184.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-07 (d=0.01), 2025-05-20 (d=0.04)

### [AMBER 3.95] tips_10y_real ↑
- tips_10y_real [RATES]: last 2.90, z20 0.95, zc -0.86, resid-z -0.31 [quiet], 1d -1.69%, 1d move -5.0bps ≥ 5bps
- **Mechanism**: tips_10y_real ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: ust_10y (co-move) — not yet - watch; rho 0.947 vs tips_10y_real, historically leads by 1d
- Watch next: ust_30y (co-move) — not yet - watch; rho 0.899 vs tips_10y_real, historically leads by 1d
- Watch next: ust_2y (co-move) — not yet - watch; rho 0.847 vs tips_10y_real, historically leads by 1d
- Watch next: dyn_bond (inverse) — not yet - watch; rho -0.875 vs tips_10y_real
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.602 vs tips_10y_real, historically leads by 1d
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-22 (d=0.07), 2025-04-09 (d=0.09)

### [AMBER 3.85] dyn_2545_tw ↓
- dyn_2545_tw [EQUITIES]: last 30.10, z20 -1.85, zc -0.20, resid-z -0.40 [quiet], 1d -0.33%, 1y-pct=0
- **Mechanism**: dyn_2545_tw ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-06-18 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: taiwan_weighted (co-move) — not yet - watch; rho 0.745 vs dyn_2545_tw
- Watch next: kospi (co-move) — not yet - watch; rho 0.574 vs dyn_2545_tw
- Source: NVDA - NYT REVEALS JENSEN HUANG'S $26 BILLION ESTATE-TAX STRATEGY Nvidia CEO Jensen Huang transferred approximately $26B in shares into six LLCs starting in 2025, according to The New York Times. The shares were subsequently placed into trusts designed to reduce estate taxes. 🔸 Previously estimated  — DeItaone, 2026-12-07. https://t.me/walter_bloomberg/39585
- Source: Nvidia stock plunges 9% as SEC filing delay, scrutiny over Huang mount: What should investors watch now? — Mint Markets, 2026-12-07. https://www.livemint.com/market/stock-market-news/nvidia-stock-plunges-9-as-sec-filing-delay-scrutiny-over-huang-mount-what-should-investors-watch-now-11796654663989.html
- Historical analogues: 2026-06-18 (d=0.0), 2025-12-30 (d=0.02), 2025-12-19 (d=0.03)

## Watchlist (below surfacing floor)
dyn_nvda ↓ (3.81), natgas ↑ (3.6), dyn_tgt ↑ (3.45), dyn_aplapollo_ns ↓ (2.99), dyn_4417_t ↑ (2.78), dyn_kaynes_ns ↓ (2.75), nifty_it ↑ (2.73), dyn_atherenerg_ns ↑ (2.46), corn ↑ (2.21), india_vix ↓ (2.11), dyn_lth ↑ (2.1), comex_silver ↑ (2.04)

## India macro
- nifty_50: 25932.2500 (1d 0.04%, z20 1.27, flag none)
- nifty_midcap_100: 62742.7500 (1d 0.80%, z20 1.78, flag amber)
- usd_inr: 92.5250 (1d -0.48%, z20 -0.99, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4195 (1d 0.76%, z20 -0.03, flag none)
- Next India prints: AMFI SIP / MF flows T-0d · NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-3d · Kharif sowing data T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 64.0 — "Today’s Gold Rate in India December 8: Gold prices up in Coimbatore, Nagpur, Visakhapatnam"
- INOXINDIA.NS (INOX INDIA LIMITED) score 60.2 — "Today’s Gold Rate in India December 8: Gold prices up in Coimbatore, Nagpur, Visakhapatnam"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 60.2 — "Today’s Gold Rate in India December 8: Gold prices up in Coimbatore, Nagpur, Visakhapatnam"
- INDIANB.NS (INDIAN BANK) score 51.1 — "IDFC First Bank shares oscillate around preferential issue price; what's next for banking "
- BAC (Bank of America Corporation) score 38.7 — "IDFC First Bank shares oscillate around preferential issue price; what's next for banking "
- HDB (HDFC Bank Limited) score 37.5 — "IDFC First Bank shares oscillate around preferential issue price; what's next for banking "
- IDBI.NS (IDBI BANK LIMITED) score 34.8 — "IDFC First Bank shares oscillate around preferential issue price; what's next for banking "
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 34.8 — "IDFC First Bank shares oscillate around preferential issue price; what's next for banking "
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 34.8 — "IDFC First Bank shares oscillate around preferential issue price; what's next for banking "
- NVDA (NVIDIA Corporation) score 31.8 — "Can Nvidia overcome mounting challenges to its AI growth story?"
- TECHM.NS (TECH MAHINDRA LIMITED) score 31.2 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "
- CARTRADE.NS (CARTRADE TECH LIMITED) score 30.5 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "
- TECH (Bio-Techne Corp) score 30.5 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "
- OHI (Omega Healthcare Investors, In) score 28.9 — "US markets seesaw as investors await Fed rate decision: Stock Market Live Updates"
- TGT (Target Corporation) score 27.4 — "IDFC First Bank shares oscillate around preferential issue price; what's next for banking "
- 301077.SZ (CHINASTARS) score 23.6 — "China’s Oil Imports Surge Above Pre-War Levels"
- BLLN (BillionToOne, Inc.) score 18.4 — "GQG Partners likely offloads Adani Power shares worth $1.35 billion: Report"
- COIN (Coinbase Global, Inc.) score 17.4 — "Capri Global’s Stressed Assets Fund closes at ₹903 crore"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 17.1 — "Broker’s Call: Websol Energy System (Buy)"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 15.0 — "NVDA - NYT REVEALS JENSEN HUANG'S $26 BILLION ESTATE-TAX STRATEGY Nvidia CEO Jensen Huang "
- CHKP (Check Point Software Technolog) score 14.3 — "HAL, BEL, Mazagon Dock among world's top 100 arms producers: Check stocks' outlook and pri"
- TATASTEEL.BO (TATA STEEL LTD.) score 13.7 — "JSW Steel’s November output rises 16% to 24.40 lakh tonnes"
- LTH (Life Time Group Holdings, Inc.) score 13.6 — "Small-cap IT stock hits 20% upper circuit following Sensex, Nifty rally | Is it time to bo"
- BOND (PIMCO Active Bond Exchange-Tra) score 12.5 — "US Fed meeting: Bets are high for a 25-bps rate hike! What does it mean for the US stock m"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 12.3 — "Adani Ports looks to acquisitions as growth pace moderates"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 11.5 — "Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key de"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 11.5 — "Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key de"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.8 — "IDFC First Bank shares oscillate around preferential issue price; what's next for banking "
- GLO.PA (GL Events) score 10.1 — "NIIF IFL raises ₹500 crore via first listed NCRPS issue in seven years"
- TSLA (Tesla, Inc.) score 9.0 — "Tesla-SpaceX mega-merger falls through after months of talks. What went wrong?"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 8.6 — "Veritas Finance IPO: Can loan growth deliver stronger returns?"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 8.5 — "Veritas Finance IPO: Can loan growth deliver stronger returns?"
- BZ=F (Brent Crude Oil Last Day Finan) score 7.8 — "Peterson: Why this could be the last boring Fed meeting"
- JIOFIN.BO (Jio Financial Services Limited) score 6.0 — "Why AT&T’s stock is falling in the wake of new financial projections"
- META (Meta) score 5.8 — "SEBI, Meta launch WhatsApp scam alerts to flag suspicious investment messages"
- JUSTDIAL.BO (JUST DIAL LTD.) score 5.2 — "Cupid CMD, St Xavier's alumnus Aditya Kumar Halwasiya's  ₹159 crore becomes  ₹20,000 crore"
- MS (Morgan Stanley) score 4.7 — "​Nomura, Goldman Sachs, JPMorgan set Nifty targets for 2027. How much upside do they see?"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 3.6 — "Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key de"
- ETERNAL.NS (ETERNAL LIMITED) score 1.8 — "Bharti Airtel, Eternal among 8 largecap stocks Axis Securities sees rising up to 23%"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 1.3 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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