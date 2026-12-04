# Transmission Layer — board brief · 2026-12-04 06:51Z

data as of **2026-12-04** · 97 series · 9 red / 33 amber · 8 events surfaced (31 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.607, 1d in regime; vol-pct 0.588, breadth-off 0.625, Markov P(high-vol) 0.017)
- [WEAK] **safe_haven_gold** — corr20 -0.18, corr60 -0.27, last shift 2026-09-11. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.9, last shift 2026-01-29. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.55, corr60 0.23, last shift 2026-09-21. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.07, corr60 0.03, last shift 2026-09-07. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-22. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.13, corr60 0.07, last shift 2026-10-15. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.12, corr60 -0.03, last shift 2026-08-17. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.4, corr60 0.38, last shift 2026-10-14. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **3 of 88** scanned series survive multiplicity control (effective p ≤ 0.0017480630312631806)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.509** (n=1162) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.825** (n=1565) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 6.73] brent ↓
- brent [COMMODITIES]: last 89.84, z20 -1.73, zc -1.28, resid-z -1.08 [quiet], 1d -3.34%, 1-session move -3.34% ≥ 1.5%; |z20|=1.73
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho -0.482 via brent, z 2.29, reacted); dyn_adanient_bo (rho -0.424 via brent, z -1.74, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.614 vs brent, historically leads by 5d
- Watch next: dyn_gs (inverse) — not yet - watch; rho -0.502 vs brent
- **India receivers**: dyn_inoxindia_ns (rho -0.482, z 2.29); dyn_adanient_bo (rho -0.424, z -1.74)
- Source: Oil Prices Slide Despite Escalating Attacks on Gulf Energy Infrastructure — OilPrice, 2026-12-04. https://oilprice.com/Latest-Energy-News/World-News/Oil-Prices-Slide-Despite-Escalating-Attacks-on-Gulf-Energy-Infrastructure.html
- Source: Crude oil price today: Brent futures fall as US production increases — BusinessLine Mkts, 2026-12-04. https://www.thehindubusinessline.com/markets/commodities/crude-oil-price-today-brent-futures-fall-as-us-production-increases/article71775808.ece
- Source: Oil inches up after more than 2% drop, investors eye Middle East disruptions — ET Markets, 2026-12-04. https://economictimes.indiatimes.com/markets/commodities/news/oil-inches-up-after-more-than-2-drop-investors-eye-middle-east-disruptions/articleshow/136437692.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 5.56] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 51572.26, z20 -2.24, zc -0.27, resid-z -6.37 [unexplained], 1d -1.43%, |z20|=2.24; 1y-pct=0
- eth_usd [CRYPTO]: last 1551.46, z20 -1.56, zc -1.04, resid-z -1.12 [quiet], 1d -3.87%, |z20|=1.56; 1y-pct=0
- dyn_coin [EQUITIES]: last 97.43, z20 -1.50, zc -2.13, resid-z -0.16 [priced], 1d -9.87%, 1y-pct=0
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-16 (z-distance 0.54).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.632 vs eth_usd, historically leads by 5d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.553 vs btc_usd, historically leads by 5d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.595 vs eth_usd
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.589 vs eth_usd
- Watch next: dyn_nvda (co-move) — not yet - watch; rho 0.563 vs eth_usd
- Source: Stocks fall as Bitcoin rout spurs flight from risk: Markets wrap — BusinessLine Mkts, 2026-12-04. https://www.thehindubusinessline.com/markets/stocks-fall-as-bitcoin-rout-spurs-flight-from-risk-markets-wrap/article71775753.ece
- Source: Crypto crisis deepens as Bitcoin fails to offer refuge, demand for AI stocks as risk asset continues — Mint Markets, 2026-12-04. https://www.livemint.com/market/cryptocurrency/crypto-crisis-depends-as-bitcoin-fails-to-offer-refuge-demand-for-ai-stocks-as-risk-asset-continues-11796345373191.html
- Source: Global Market Today: Asian stocks rise as Korea rallies, Bitcoin sinks — ET Markets, 2026-12-04. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-to-track-us-chip-rally-bitcoin-sinks/articleshow/136437109.cms
- Historical analogues: 2025-10-16 (d=0.54), 2026-05-22 (d=0.65), 2025-04-10 (d=0.71)

### [RED 4.96] dyn_lth ↑
- dyn_lth [EQUITIES]: last 49.64, z20 2.96, zc 0.89, resid-z 1.40 [quiet], 1d 2.33%, |z20|=2.96; 1y-pct=100
- **Mechanism**: dyn_lth ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.352 via dyn_lth, z -1.26, reacted)
- Watch next: dyn_ohi (co-move) — not yet - watch; rho 0.642 vs dyn_lth, historically leads by 5d
- Watch next: wti (inverse) — not yet - watch; rho -0.545 vs dyn_lth
- **India receivers**: dyn_muthootfin_ns (rho 0.352, z -1.26)
- Source: RBI MPC meeting: Will Governor Sanjay Malhotra deliver 50 bps rate hike? Check date, time, expectations, where to watch — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/rbi-mpc-meeting-will-governor-sanjay-malhotra-deliver-50-bps-rate-hike-check-date-time-expectations-where-to-watch-11796290544164.html
- Source: 51% rally in a week! Small-cap textile stock skyrockets 20% on huge trading volume | Is it time to book profits? — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/51-rally-in-a-week-small-cap-textile-stock-kitex-garments-skyrockets-20-today-is-it-time-to-book-profits-11796285699990.html
- Source: Time to bet on pharma? Jefferies picks 5 turnaround plays for next 6 months — ET Markets, 2026-12-03. https://economictimes.indiatimes.com/markets/stocks/news/time-to-bet-on-pharma-jefferies-picks-5-turnaround-plays-for-next-6-months/slideshow/136401325.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-17 (d=0.02), 2025-12-31 (d=0.02)

### [RED 4.75] dxy ↑
- dxy [FX]: last 105.13, z20 1.75, zc 0.27, resid-z 0.14 [quiet], 1d 0.09%, 20d range extreme; |z20|=1.75; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.419 via dxy, z -0.27, quiet)
- **India receivers**: dyn_techm_ns (rho -0.419, z -0.27)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [RED 4.7] dyn_chkp ↑
- dyn_chkp [EQUITIES]: last 176.29, z20 2.70, zc 3.10, resid-z -0.86 [moved], 1d 8.31%, |z20|=2.70
- **Mechanism**: dyn_chkp ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_karurvysya_ns (rho -0.412 via dyn_chkp, z -2.6, reacted); dyn_coalindia_ns (rho -0.395 via dyn_chkp, z -0.76, quiet); nifty_it (rho 0.08 via dyn_chkp, leads 1d, z 0.62, quiet)
- Watch next: nifty_it (co-move) — not yet - watch; rho 0.08 vs dyn_chkp, historically leads by 1d
- **India receivers**: dyn_karurvysya_ns (rho -0.412, z -2.6); dyn_coalindia_ns (rho -0.395, z -0.76); nifty_it (rho 0.08, z 0.62)
- Source: RBI MPC meeting: Will Governor Sanjay Malhotra deliver 50 bps rate hike? Check date, time, expectations, where to watch — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/rbi-mpc-meeting-will-governor-sanjay-malhotra-deliver-50-bps-rate-hike-check-date-time-expectations-where-to-watch-11796290544164.html
- Source: Vodafone Idea shares jump 4% despite Sensex, Nifty crash | What's behind the rally? Check target price, stop-loss — Mint Markets, 2026-12-03. https://www.livemint.com/market/stock-market-news/vodafone-idea-shares-jump-4-despite-sensex-nifty-crash-whats-behind-the-rally-check-target-price-stoploss-11796273114821.html
- Source: Why Varun Beverages shares will remain in focus on Thursday, December 3? Buy or sell? Check target price, stock returns — Mint Markets, 2026-12-02. https://www.livemint.com/market/stock-market-news/why-varun-beverages-shares-will-remain-in-focus-on-thursday-december-3-buy-or-sell-check-target-price-stock-returns-11796216812287.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-07 (d=0.01), 2025-05-20 (d=0.04)

### [AMBER 4.64] fx · 2 series ↓
- eur_usd [FX]: last 1.08, z20 -1.81, zc -0.88, resid-z -0.42 [quiet], 1d -0.31%, |z20|=1.81; 1y-pct=0
- gbp_usd [FX]: last 1.29, z20 -1.75, zc -1.47, resid-z -0.00 [quiet], 1d -0.54%, |z20|=1.75; 1y-pct=0
- **Mechanism**: fx · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: usd_cny (inverse) — not yet - watch; rho -0.024 vs eur_usd, historically leads by 1d
- Source: Philip R. Lane: The euro yield curve: 2026 versus 2019 — ECB press, 2026-12-02. https://www.ecb.europa.eu//press/key/date/2026/html/ecb.sp261202_1~29936d0754.en.html
- Source: ECB publishes new digital euro progress report — ECB press, 2026-12-02. https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261202~8d3afd2a05.en.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-06 (d=0.12), 2025-08-15 (d=0.3)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (inverse) — not yet - watch; rho -0.502 vs dyn_tech, historically leads by 3d
- Source: Nifty IT index jumps over 2%; IT stocks HCL Tech, Tech Mahindra, TCS among top gainers | What's behind the rally? — Mint Markets, 2026-12-04. https://www.livemint.com/market/stock-market-news/nifty-it-index-jumps-over-2-it-stocks-hcl-tech-tech-mahindra-tcs-among-top-gainers-whats-behind-the-rally-11796357191040.html
- Source: Stocks to focus today: Tech Mahindra, IEX, Dr Reddy’s, IREDA, Refex Ind, NBCC, TVS Motor and others — BusinessLine Mkts, 2026-12-04. https://www.thehindubusinessline.com/markets/stocks-to-focus-today-tech-mahindra-iex-dr-reddys-ireda-refex-ind-nbcc-tvs-motor-and-others/article71775661.ece
- Source: Hackers could steal your data and unlock it years later — unless a Y2K-style tech overhaul happens — MarketWatch Top, 2026-12-03. https://www.marketwatch.com/story/hackers-could-steal-your-data-and-unlock-it-years-later-unless-a-y2k-style-tech-overhaul-takes-place-d82e094e?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.39] dyn_jiofin_bo ↓
- dyn_jiofin_bo [EQUITIES]: last 216.00, z20 -2.39, zc -0.57, resid-z -0.06 [quiet], 1d -0.94%, |z20|=2.39
- **Mechanism**: dyn_jiofin_bo ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.812 via dyn_jiofin_bo, z 0.0, quiet); nifty_metal (rho 0.686 via dyn_jiofin_bo, z -1.4, reacted); nifty_50 (rho 0.679 via dyn_jiofin_bo, z 0.66, quiet); dyn_muthootfin_ns (rho 0.66 via dyn_jiofin_bo, z -1.26, reacted); nifty_fmcg (rho 0.609 via dyn_jiofin_bo, z 0.95, quiet)
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.812 vs dyn_jiofin_bo
- Watch next: nifty_50 (co-move) — not yet - watch; rho 0.679 vs dyn_jiofin_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.609 vs dyn_jiofin_bo
- Watch next: dyn_indianb_ns (co-move) — not yet - watch; rho 0.546 vs dyn_jiofin_bo
- Watch next: dyn_tatatech_ns (co-move) — not yet - watch; rho 0.541 vs dyn_jiofin_bo
- **India receivers**: nifty_midcap_100 (rho 0.812, z 0.0); nifty_metal (rho 0.686, z -1.4); nifty_50 (rho 0.679, z 0.66); dyn_muthootfin_ns (rho 0.66, z -1.26)
- Source: Jio Financial Services Share Price Live Updates: Jio Financial Services Stock Price History — ET Markets, 2026-12-03. https://economictimes.indiatimes.com/markets/stocks/stock-liveblog/jio-financial-services-share-price-today-live-03-dec-2026/liveblog/136405739.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-08-14 (d=0.01), 2025-08-06 (d=0.03)

## Watchlist (below surfacing floor)
natgas ↑ (3.95), cross-asset · 3 series ↓ (3.88), corn ↑ (3.86), dyn_tgt ↑ (3.79), dyn_bac ↓ (3.71), dyn_2545_tw ↓ (3.22), dyn_aplapollo_ns ↓ (3.11), dyn_4417_t ↑ (3.1), dyn_kaynes_ns ↓ (2.87), dyn_nvda ↓ (2.69), dyn_eternal_ns ↑ (2.67), dyn_karurvysya_ns ↓ (2.6)

## India macro
- nifty_50: 25700.0996 (1d 0.20%, z20 0.66, flag none)
- nifty_midcap_100: 61578.0000 (1d -0.76%, z20 0.00, flag none)
- usd_inr: 93.0400 (1d 0.06%, z20 -0.40, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.3960 (1d -0.96%, z20 -1.27, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI MPC decision T-0d · RBI Weekly Statistical Supplement T-0d · Kharif sowing data T-0d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 68.7 — "Stock recommendations for 4 December from MarketSmith India"
- INDIANB.NS (INDIAN BANK) score 67.5 — "Spain’s Pablo Hernández de Cos set to lead European Central Bank"
- INOXINDIA.NS (INOX INDIA LIMITED) score 65.5 — "Stock recommendations for 4 December from MarketSmith India"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 65.5 — "Stock recommendations for 4 December from MarketSmith India"
- BAC (Bank of America Corporation) score 52.4 — "Spain’s Pablo Hernández de Cos set to lead European Central Bank"
- HDB (HDFC Bank Limited) score 48.6 — "Spain’s Pablo Hernández de Cos set to lead European Central Bank"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 45.9 — "Spain’s Pablo Hernández de Cos set to lead European Central Bank"
- IDBI.NS (IDBI BANK LIMITED) score 45.9 — "Spain’s Pablo Hernández de Cos set to lead European Central Bank"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 45.9 — "Spain’s Pablo Hernández de Cos set to lead European Central Bank"
- NVDA (NVIDIA Corporation) score 45.2 — "US market ends mixed after senators grill Nvidia CEO: Stock Market Highlights"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 32.5 — "NVIDIA'S HUANG: ALICE HUANG RAISED NO RED FLAGS"
- TECHM.NS (TECH MAHINDRA LIMITED) score 29.2 — "Hackers could steal your data and unlock it years later — unless a Y2K-style tech overhaul"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 27.1 — "Hackers could steal your data and unlock it years later — unless a Y2K-style tech overhaul"
- TECH (Bio-Techne Corp) score 27.1 — "Hackers could steal your data and unlock it years later — unless a Y2K-style tech overhaul"
- 301077.SZ (CHINASTARS) score 26.2 — "China state media outlet criticises ‘simplistic’ denial of Harbin bathhouse rumour"
- OHI (Omega Healthcare Investors, In) score 25.0 — "Tesla’s annual meeting covers everything under the sun — except what investors care about "
- TGT (Target Corporation) score 21.8 — "NVDA - DAN IVES MAINTAINS $250 PRICE TARGET DESPITE CONGRESSIONAL SCRUTINY Yorkville's Dan"
- BLLN (BillionToOne, Inc.) score 20.9 — "KKR-backed InCred Holdings sets IPO price band, eyes $1 billion valuation"
- TATASTEEL.BO (TATA STEEL LTD.) score 20.9 — "Top stocks to watch today: Tata Steel, Dr Reddy's, TVS Motor, Paras Defence, IEX and 10 ot"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 19.8 — "Top stocks to watch today: Tata Steel, Dr Reddy's, TVS Motor, Paras Defence, IEX and 10 ot"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 19.8 — "Top stocks to watch today: Tata Steel, Dr Reddy's, TVS Motor, Paras Defence, IEX and 10 ot"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 19.2 — "Why Europe's New Energy Security Plan May Not Survive the Next Crisis"
- COIN (Coinbase Global, Inc.) score 17.9 — "Global Market Today: Asian stocks rise as Korea rallies, Bitcoin sinks"
- CHKP (Check Point Software Technolog) score 15.6 — "RBI MPC meeting: Will Governor Sanjay Malhotra deliver 50 bps rate hike? Check date, time,"
- BOND (PIMCO Active Bond Exchange-Tra) score 15.4 — "India bonds slip as market braces for pivotal RBI verdict"
- LTH (Life Time Group Holdings, Inc.) score 15.3 — "No bedtime for Wall Street: US stocks gear up for 23-hour trading"
- META (Meta) score 9.9 — "Vedanta Aluminium Metal among 3 stocks closing below VWAP"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.2 — "RBI MPC meeting: Market expects up to 50 bps rate hike — experts unveil this investment st"
- BZ=F (Brent Crude Oil Last Day Finan) score 7.9 — "EISENKOT SAYS HE MET WITH NETANYAHU LAST NIGHT, SAYS NETANYAHU DOES NOT WANT UNITY EISENKO"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.9 — "‘I’m appalled’: Why were people so mean to this 66-year-old nurse with just $500 to her na"
- JIOFIN.BO (Jio Financial Services Limited) score 6.9 — "RBI MPC Meeting 50 bps decision sparks market rally! Here's how banking, financial and hom"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.7 — "Veritas Finance IPO to open on Dec 9; price band fixed at ₹333-351"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.2 — "Adani Ent Share Price Highlights: Adani Ent. Stock Price History"
- GLO.PA (GL Events) score 5.9 — "SENATE BANKING COMMITTEE VOTES TO AUTHORIZE SUBPOENA OF COMMERCE SECRETARY LUTNICK IN THE "
- GS (Goldman Sachs Group, Inc. (The) score 5.4 — "Goldman Sachs, JPMorgan and other Wall Street banks see more upside in Jio Platforms after"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 5.1 — "Tata Steel says leverage to stay below 2.5x after revised APL Apollo deal; shares slip"
- MS (Morgan Stanley) score 4.7 — "Goldman Sachs, JPMorgan and other Wall Street banks see more upside in Jio Platforms after"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 4.1 — "Veritas Finance IPO to open on Dec 9; price band fixed at ₹333-351"
- ETERNAL.NS (ETERNAL LIMITED) score 1.9 — "Eternal shares close to record high after receipt of ‘buy’ rating from Jefferies India des"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.9 — "Kaynes Technology among 5 stocks hitting 52-week low; shares slipped up to 16% in a month"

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