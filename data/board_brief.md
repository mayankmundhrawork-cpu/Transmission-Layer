# Transmission Layer — board brief · 2026-12-09 03:42Z

data as of **2026-12-09** · 97 series · 3 red / 36 amber · 8 events surfaced (29 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.833, 3d in regime; vol-pct None, breadth-off 0.833, Markov P(high-vol) 0.042)
- [WEAK] **safe_haven_gold** — corr20 -0.14, corr60 -0.24, last shift 2026-10-19. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.49, corr60 0.22, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.28, corr60 0.07, last shift 2026-10-20. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.02, corr60 0.05, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.15, corr60 0.03, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.42, corr60 0.39, last shift 2026-10-19. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.509** (n=1167) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.82** (n=1621) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [AMBER 5.04] cross-asset · 3 series ↓
- eth_usd [CRYPTO]: last 1412.53, z20 -1.73, zc -0.49, resid-z -0.32 [quiet], 1d -2.06%, |z20|=1.73; 1y-pct=1
- btc_usd [CRYPTO]: last 47106.56, z20 -1.63, zc -0.23, resid-z -0.06 [quiet], 1d -1.00%, |z20|=1.63; 1y-pct=1
- dyn_coin [EQUITIES]: last 98.62, z20 -1.06, zc 0.01, resid-z -0.55 [quiet], 1d 0.07%, 1y-pct=1
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-22 (z-distance 0.31).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.623 vs dyn_coin, historically leads by 1d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.528 vs eth_usd, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.624 vs eth_usd
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.596 vs eth_usd
- Watch next: vix (inverse) — not yet - watch; rho -0.554 vs eth_usd
- Source: Global Market Today: Asian stocks fall ahead of Fed rate decision; Nvidia woes weigh on sentiment — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-fall-ahead-of-fed-rate-decision-nvidia-woes-weigh-on-sentiment/articleshow/136576813.cms
- Source: Bitcoin Pares Losses on Anthropic Move as $35,000 Puts Draw Bids — Mint Markets, 2026-12-08. https://www.livemint.com/market/bitcoin-pares-losses-on-anthropic-move-as-35-000-puts-draw-bids-11796758938413.html
- Source: China’s subsidies fuel global industrial policy arms race, report finds — SCMP Economy, 2026-12-08. https://www.scmp.com/news/china/article/3377200/chinas-subsidies-fuel-global-industrial-policy-arms-race-report-finds
- Historical analogues: 2025-10-22 (d=0.31), 2025-03-31 (d=0.39), 2026-05-22 (d=0.49)

### [RED 4.56] dyn_adanient_bo ↓
- dyn_adanient_bo [EQUITIES]: last 2559.15, z20 -2.56, zc -1.28, resid-z -1.40 [quiet], 1d -2.21%, |z20|=2.56
- **Mechanism**: dyn_adanient_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.734 via dyn_adanient_bo, z -0.52, quiet); dyn_jiofin_bo (rho 0.571 via dyn_adanient_bo, z -2.15, reacted); nifty_midcap_100 (rho 0.558 via dyn_adanient_bo, z 1.78, reacted); dyn_muthootfin_ns (rho 0.536 via dyn_adanient_bo, z -0.18, quiet); nifty_50 (rho 0.52 via dyn_adanient_bo, z 1.27, reacted)
- Watch next: nifty_metal (co-move) — not yet - watch; rho 0.734 vs dyn_adanient_bo, historically leads by 5d
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.536 vs dyn_adanient_bo, historically leads by 5d
- Watch next: wti (inverse) — not yet - watch; rho -0.501 vs dyn_adanient_bo, historically leads by 5d
- **India receivers**: nifty_metal (rho 0.734, z -0.52); dyn_jiofin_bo (rho 0.571, z -2.15); nifty_midcap_100 (rho 0.558, z 1.78); dyn_muthootfin_ns (rho 0.536, z -0.18)
- Source: Adani Power share price falls 5.5% after block deals; should you buy, sell or hold? Stock up 32% in 1 year — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/adani-power-share-price-falls-5-5-after-block-deals-should-you-buy-sell-or-hold-stock-up-32-in-1-year-11796786141923.html
- Source: Top stocks to watch today: Aster DM, Adani Power, Britannia, Godrej Properties, HUDCO, Sky Gold, and 7 others in focus — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/top-stocks-to-watch-today-aster-dm-adani-power-britannia-godrej-properties-hudco-sky-gold-and-7-others-in-focus-11796782212991.html
- Source: GQG is said to sell Adani Power shares worth $1.35 billion — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/gqg-is-said-to-sell-adani-power-shares-worth-135-billion/article71791881.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-01 (d=0.0), 2026-06-04 (d=0.0)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (inverse) — not yet - watch; rho -0.527 vs dyn_tech, historically leads by 3d
- Source: Jensen Huang spotlight hides bigger shift in U.S.-China tech race — CNBC Economy, 2026-12-09. https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html
- Source: Strip out Nvidia and struggling tech stocks, and the S&P 500 actually looks fine this quarter — MarketWatch Top, 2026-12-08. https://www.marketwatch.com/story/aside-from-tech-u-s-stocks-are-actually-holding-up-this-quarter-a54b7bf5?mod=mw_rss_topstories
- Source: TMC Transformers & Integris Medtech IPOs see strong subscription, Travelstack Tech booked 96% — BusinessLine Mkts, 2026-12-08. https://www.thehindubusinessline.com/markets/3-ipos-close-today-tmc-transformers-fully-subscribed-integris-medtech-and-travelstack-tech-see-weak-demand/article71790584.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.18] dyn_techm_ns ↑
- dyn_techm_ns [EQUITIES]: last 956.05, z20 2.18, zc -0.26, resid-z 0.08 [quiet], 1d -0.73%, |z20|=2.18
- **Mechanism**: dyn_techm_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho 0.408 via dyn_techm_ns, z 1.72, reacted); dyn_havells_ns (rho -0.355 via dyn_techm_ns, z -1.03, reacted)
- **India receivers**: dyn_inoxindia_ns (rho 0.408, z 1.72); dyn_havells_ns (rho -0.355, z -1.03)
- Source: Tech Mahindra's AI pivot is exciting, but the road isn’t smooth — Mint Markets, 2026-12-08. https://www.livemint.com/market/mark-to-market/tech-mahindra-techm-ai-strategy-growth-margin-targets-share-price-outlook-11796712977336.html
- Source: Top IT stocks to buy: Nifty IT index up 24% since September 2026 end; Tech Mahindra, Coforge, TCS among 6 shares; list — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/top-it-stocks-to-buy-nifty-it-index-up-24-since-september-2026-end-tech-mahindra-coforge-tcs-among-6-shares-list-11796703530660.html
- Source: Sensex today | Stock Market Highlights: Sensex rises 681 pts to close at 84,478, Nifty 50 jumps to 25,921; Tech Mahindra, HCL Tech top gainers — BusinessLine Mkts, 2026-12-07. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-highlights-7-december-2026/article71783458.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-12-11 (d=0.03), 2025-02-10 (d=0.09)

### [AMBER 4.15] dyn_jiofin_bo ↓
- dyn_jiofin_bo [EQUITIES]: last 214.75, z20 -2.15, zc -0.67, resid-z -0.94 [quiet], 1d -1.08%, |z20|=2.15
- **Mechanism**: dyn_jiofin_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.802 via dyn_jiofin_bo, z 1.78, reacted); nifty_metal (rho 0.688 via dyn_jiofin_bo, z -0.52, quiet); nifty_50 (rho 0.685 via dyn_jiofin_bo, z 1.27, reacted); dyn_muthootfin_ns (rho 0.615 via dyn_jiofin_bo, z -0.18, quiet); nifty_fmcg (rho 0.605 via dyn_jiofin_bo, z 1.18, reacted)
- Watch next: nifty_metal (co-move) — not yet - watch; rho 0.688 vs dyn_jiofin_bo
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.615 vs dyn_jiofin_bo
- Watch next: dyn_indianb_ns (co-move) — not yet - watch; rho 0.56 vs dyn_jiofin_bo
- Watch next: dyn_tatatech_ns (co-move) — not yet - watch; rho 0.534 vs dyn_jiofin_bo
- **India receivers**: nifty_midcap_100 (rho 0.802, z 1.78); nifty_metal (rho 0.688, z -0.52); nifty_50 (rho 0.685, z 1.27); dyn_muthootfin_ns (rho 0.615, z -0.18)
- Source: U.S. TRADE DEFICIT WIDENS TO $120.27 BILLION IN OCTOBER The U.S. trade deficit reached $120.27B in October, above the $119B consensus, compared with a revised $104.54B in September. 🔸 Exports: $331.36B (+2.8%) 🔸 Imports: $451.62B (+5.8%) 🔸 Goods deficit: $150.25B 🔸 Services surplus: $29.99B 🔸 Capita — DeItaone, 2026-12-08. https://t.me/walter_bloomberg/39607
- Source: India's IT services firms sniff Y2K redux amid cybersecurity worries — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/india-it-stocks-ai-bubble-cybersecurity-quantum-computing-cryptography-11796633137436.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-08-14 (d=0.01), 2025-08-06 (d=0.03)

### [AMBER 4.06] brent ↓
- brent [COMMODITIES]: last 88.37, z20 -2.06, zc 0.00, resid-z -0.53 [quiet], 1d 0.01%, |z20|=2.06
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho -0.436 via brent, z 1.72, reacted); dyn_adanient_bo (rho -0.404 via brent, z -2.56, reacted); dyn_jiofin_bo (rho -0.395 via brent, z -2.15, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.66 vs brent, historically leads by 5d
- **India receivers**: dyn_inoxindia_ns (rho -0.436, z 1.72); dyn_adanient_bo (rho -0.404, z -2.56); dyn_jiofin_bo (rho -0.395, z -2.15)
- Source: Oil edges lower as US crude and fuel inventories rise — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/commodities/news/oil-edges-lower-as-us-crude-and-fuel-inventories-rise/articleshow/136577596.cms
- Source: U.S. Sanctions Oil Smuggling Network With Russian Ties — OilPrice, 2026-12-08. https://oilprice.com/Latest-Energy-News/World-News/US-Sanctions-Oil-Smuggling-Network-With-Russian-Ties.html
- Source: Brent Breaks Below $90 as the 2027 Demand Outlook Darkens — OilPrice, 2026-12-08. https://oilprice.com/Energy/Crude-Oil/Brent-Breaks-Below-90-as-the-2027-Demand-Outlook-Darkens.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 4.0] dyn_chkp ↑
- dyn_chkp [EQUITIES]: last 181.51, z20 2.00, zc 0.73, resid-z 0.78 [quiet], 1d 2.07%, |z20|=2.00
- **Mechanism**: dyn_chkp ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho 0.092 via dyn_chkp, leads 1d, z 2.73, reacted)
- **India receivers**: nifty_it (rho 0.092, z 2.73)
- Source: Dr Reddy's, Infosys, UNO Minda shares: Top 3 stocks to buy; check ratings, target price, stop loss by Jay Thakkar — Mint Markets, 2026-12-09. https://www.livemint.com/market/stock-market-news/dr-reddys-infosys-uno-minda-shares-top-3-stocks-to-buy-check-ratings-target-price-stop-loss-by-jay-thakkar-11796778761244.html
- Source: Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key details, should you participate? — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/tata-steels-16-756-crore-open-offer-for-apl-apollo-check-dates-price-and-other-key-details-should-you-participate-11796725657691.html
- Source: Jio Platforms shares up 25% from IPO price; HDFC Securities sees further 20% returns with buy rating; check target price — Mint Markets, 2026-12-08. https://www.livemint.com/market/stock-market-news/jio-platforms-shares-up-25-from-ipo-price-hdfc-securities-sees-further-20-returns-with-buy-rating-check-target-price-11796723254903.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-07 (d=0.01), 2025-05-20 (d=0.04)

### [AMBER 3.92] dyn_nvda ↓
- dyn_nvda [EQUITIES]: last 129.72, z20 -1.92, zc -0.17, resid-z -1.57 [unexplained], 1d -0.88%, 1y-pct=0
- **Mechanism**: dyn_nvda ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.846 vs dyn_nvda
- Watch next: sp500 (co-move) — not yet - watch; rho 0.787 vs dyn_nvda
- Watch next: ust_10y (co-move) — not yet - watch; rho 0.535 vs dyn_nvda, historically leads by 1d
- Watch next: vix (inverse) — not yet - watch; rho -0.658 vs dyn_nvda
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.583 vs dyn_nvda
- Source: Global Market Today: Asian stocks fall ahead of Fed rate decision; Nvidia woes weigh on sentiment — ET Markets, 2026-12-09. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-fall-ahead-of-fed-rate-decision-nvidia-woes-weigh-on-sentiment/articleshow/136576813.cms
- Source: DOJ charges 3 people with smuggling Nvidia chips into China. None of them work for the company. — MarketWatch Top, 2026-12-08. https://www.marketwatch.com/story/doj-charges-chinese-executive-working-on-megaspeeds-behalf-of-diverting-nvidia-chips-with-two-others-also-accused-1608f700?mod=mw_rss_topstories
- Source: Strip out Nvidia and struggling tech stocks, and the S&P 500 actually looks fine this quarter — MarketWatch Top, 2026-12-08. https://www.marketwatch.com/story/aside-from-tech-u-s-stocks-are-actually-holding-up-this-quarter-a54b7bf5?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-24 (d=0.03), 2026-05-04 (d=0.03)

## Watchlist (below surfacing floor)
rates · 2 series ↑ (3.54), dyn_2545_tw ↓ (3.26), dyn_aplapollo_ns ↓ (2.99), dyn_tgt ↑ (2.85), dyn_kaynes_ns ↓ (2.75), nifty_it ↑ (2.73), dyn_4417_t ↑ (2.7), dyn_atherenerg_ns ↑ (2.46), india_vix ↓ (2.11), comex_silver ↑ (2.11), usd_jpy ↑ (1.84), dyn_bac ↓ (1.83)

## India macro
- nifty_50: 25932.2500 (1d 0.04%, z20 1.27, flag none)
- nifty_midcap_100: 62742.7500 (1d 0.80%, z20 1.78, flag amber)
- usd_inr: 92.6225 (1d -0.11%, z20 -0.76, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4195 (1d 0.76%, z20 -0.03, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-2d · Kharif sowing data T-2d · India CPI T-5d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 63.4 — "India Eases Chinese Tanker Ban as Shipping Costs Soar"
- INOXINDIA.NS (INOX INDIA LIMITED) score 60.0 — "India Eases Chinese Tanker Ban as Shipping Costs Soar"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 59.9 — "India Eases Chinese Tanker Ban as Shipping Costs Soar"
- INDIANB.NS (INDIAN BANK) score 50.7 — "GIC, LIC set to lead anchor investment in SoftBank-backed Oyo parent's IPO"
- BAC (Bank of America Corporation) score 37.4 — "U.S.-CHINA TENSIONS RISE OVER SECRET TRIAL OF AMERICAN SCIENTIST China secretly tried U.S."
- HDB (HDFC Bank Limited) score 35.2 — "GIC, LIC set to lead anchor investment in SoftBank-backed Oyo parent's IPO"
- NVDA (NVIDIA Corporation) score 33.1 — "NVDA - NYT REPORTS MULTIPLE MEGASPEED EXECUTIVES HAD CONTACTS WITH CHINESE INTELLIGENCE Mu"
- IDBI.NS (IDBI BANK LIMITED) score 32.8 — "GIC, LIC set to lead anchor investment in SoftBank-backed Oyo parent's IPO"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 32.8 — "GIC, LIC set to lead anchor investment in SoftBank-backed Oyo parent's IPO"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 32.8 — "GIC, LIC set to lead anchor investment in SoftBank-backed Oyo parent's IPO"
- TECHM.NS (TECH MAHINDRA LIMITED) score 31.5 — "US stocks end higher as big technology companies shake off a two-day sell-off: Stock Marke"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 30.8 — "US stocks end higher as big technology companies shake off a two-day sell-off: Stock Marke"
- TECH (Bio-Techne Corp) score 30.8 — "US stocks end higher as big technology companies shake off a two-day sell-off: Stock Marke"
- OHI (Omega Healthcare Investors, In) score 29.4 — "Manchester United shares surge 22% as Saudi investors reportedly eye takeover; how much co"
- TGT (Target Corporation) score 27.0 — "Dr Reddy's, Infosys, UNO Minda shares: Top 3 stocks to buy; check ratings, target price, s"
- 301077.SZ (CHINASTARS) score 26.5 — "NVDA - NYT REPORTS MULTIPLE MEGASPEED EXECUTIVES HAD CONTACTS WITH CHINESE INTELLIGENCE Mu"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 19.6 — "Central Asia’s Trade and Energy Dreams Collide With Afghan Instability"
- BLLN (BillionToOne, Inc.) score 18.8 — "U.S. TRADE DEFICIT WIDENS TO $120.27 BILLION IN OCTOBER The U.S. trade deficit reached $12"
- COIN (Coinbase Global, Inc.) score 16.9 — "Global Market Today: Asian stocks fall ahead of Fed rate decision; Nvidia woes weigh on se"
- LTH (Life Time Group Holdings, Inc.) score 15.4 — "NVDA - NYT REPORTS MULTIPLE MEGASPEED EXECUTIVES HAD CONTACTS WITH CHINESE INTELLIGENCE Mu"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 14.7 — "Jensen Huang spotlight hides bigger shift in U.S.-China tech race"
- CHKP (Check Point Software Technolog) score 14.0 — "Dr Reddy's, Infosys, UNO Minda shares: Top 3 stocks to buy; check ratings, target price, s"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 13.2 — "Top stocks to watch today: Aster DM, Adani Power, Britannia, Godrej Properties, HUDCO, Sky"
- TATASTEEL.BO (TATA STEEL LTD.) score 12.5 — "JSW Steel’s November output rises 16% to 24.40 lakh tonnes"
- BOND (PIMCO Active Bond Exchange-Tra) score 12.4 — "Junk bond investors call it a year after suffering bruising losses"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 10.5 — "Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key de"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 10.5 — "Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key de"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.8 — "IDFC First Bank shares oscillate around preferential issue price; what's next for banking "
- GLO.PA (GL Events) score 9.2 — "NIIF IFL raises ₹500 crore via first listed NCRPS issue in seven years"
- TSLA (Tesla, Inc.) score 9.2 — "Tesla’s stock could fall another 26% now that a SpaceX merger is off the table, analyst sa"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 7.9 — "Veritas Finance IPO: Can loan growth deliver stronger returns?"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 7.7 — "Veritas Finance IPO: Can loan growth deliver stronger returns?"
- BZ=F (Brent Crude Oil Last Day Finan) score 7.1 — "Peterson: Why this could be the last boring Fed meeting"
- JIOFIN.BO (Jio Financial Services Limited) score 6.5 — "U.S. TRADE DEFICIT WIDENS TO $120.27 BILLION IN OCTOBER The U.S. trade deficit reached $12"
- JUSTDIAL.BO (JUST DIAL LTD.) score 5.8 — "Saudi Arabia’s Siemens Deal Is About More Than Just Electricity"
- META (Meta) score 5.3 — "SEBI, Meta launch WhatsApp scam alerts to flag suspicious investment messages"
- MS (Morgan Stanley) score 5.2 — "JPM - JPMORGAN: WE ARE AWARE OF CLAIMS TODAY ON X OF A DATA LEAK OF OUR COMPANY INFORMATIO"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 3.3 — "Tata Steel's  ₹16,756 crore open offer for APL Apollo: Check dates, price and other key de"
- ETERNAL.NS (ETERNAL LIMITED) score 1.7 — "Bharti Airtel, Eternal among 8 largecap stocks Axis Securities sees rising up to 23%"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 1.2 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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