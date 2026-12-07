# Transmission Layer — board brief · 2026-12-07 15:07Z

data as of **2026-12-07** · 97 series · 4 red / 33 amber · 8 events surfaced (27 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.718, 2d in regime; vol-pct 0.848, breadth-off 0.588, Markov P(high-vol) 0.121)
- [WEAK] **safe_haven_gold** — corr20 -0.14, corr60 -0.25, last shift 2026-10-19. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.54, corr60 0.22, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.13, corr60 0.06, last shift 2026-09-03. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.02, corr60 0.09, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.17, corr60 0.04, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.39, corr60 0.39, last shift 2026-10-19. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **3 of 88** scanned series survive multiplicity control (effective p ≤ 0.0005401753879268334)
- **SETUP** vix → asx_200: leads 1d (ccf -0.484, β -0.0413, p 0.0); driver zc 1.75 → expected -0.719%. Type hit-rate 0.825 (n=1577).
- **SETUP** vix → aud_usd: leads 1d (ccf -0.459, β -0.0286, p 0.0); driver zc 1.75 → expected -0.497%. Type hit-rate 0.825 (n=1577).
- **SETUP** dyn_nvda → aud_usd: leads 1d (ccf 0.361, β 0.0768, p 0.0); driver zc -1.71 → expected -0.6%. Type hit-rate 0.825 (n=1577).
- **SETUP** vix → india_vix: leads 1d (ccf 0.36, β 0.2236, p 0.00497); driver zc 1.75 → expected 3.889%. Type hit-rate 0.825 (n=1577).
- **SETUP** btc_usd → aud_usd: leads 1d (ccf 0.339, β 0.0743, p 0.0); driver zc 1.57 → expected 0.668%. Type hit-rate 0.825 (n=1577).
- **SETUP** btc_usd → usd_mxn: leads 1d (ccf -0.326, β -0.0771, p 0.0); driver zc 1.57 → expected -0.694%. Type hit-rate 0.825 (n=1577).
- **SETUP** eth_usd → aud_usd: leads 1d (ccf 0.293, β 0.0428, p 0.0); driver zc 2.09 → expected 0.421%. Type hit-rate 0.825 (n=1577).
- **SETUP** eth_usd → usd_mxn: leads 1d (ccf -0.286, β -0.0441, p 0.0); driver zc 2.09 → expected -0.434%. Type hit-rate 0.825 (n=1577).
- **SETUP** vix → nifty_midcap_100: leads 1d (ccf -0.252, β -0.0284, p 0.00036); driver zc 1.75 → expected -0.493%. Type hit-rate 0.825 (n=1577).
- Track record · residual_reversion: hit-rate **0.507** (n=1161) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.825** (n=1577) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [AMBER 5.42] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 46890.35, z20 -2.10, zc 1.57, resid-z -5.03 [unexplained], 1d 9.00%, |z20|=2.10; 1y-pct=1
- eth_usd [CRYPTO]: last 1458.71, z20 -1.70, zc 2.09, resid-z -4.03 [unexplained], 1d 9.85%, |z20|=1.70; 1y-pct=1
- dyn_coin [EQUITIES]: last 95.63, z20 -1.37, zc -1.28, resid-z -2.23 [unexplained], 1d 4.72%, 1y-pct=0
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-16 (z-distance 0.5).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_karurvysya_ns (rho 0.375 via btc_usd, z -1.28, reacted)
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.625 vs dyn_coin, historically leads by 1d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.518 vs eth_usd, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.512 vs btc_usd, historically leads by 5d
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.584 vs eth_usd
- Watch next: vix (inverse) — not yet - watch; rho -0.543 vs eth_usd
- **India receivers**: dyn_karurvysya_ns (rho 0.375, z -1.28)
- Source: Bitcoin's worst may be over? Binance co-CEO Richard Teng dismisses quantum fears, says market sell-off may be ending — Mint Markets, 2026-12-07. https://www.livemint.com/market/cryptocurrency/bitcoin-nearing-bottom-binance-co-ceo-richard-teng-dismisses-quantum-fears-says-market-sell-off-may-be-ending-11796640186976.html
- Source: Praj Industries’ biofuel DMCO powers US Navy drone in global first — BusinessLine Mkts, 2026-12-07. https://www.thehindubusinessline.com/markets/stock-markets/praj-industries-biofuel-dmco-powers-us-navy-drone-in-global-first/article71786343.ece
- Source: 23-hour US stock trading begins: Opportunities and risks for global investors — ET Markets, 2026-12-07. https://economictimes.indiatimes.com/markets/us-stocks/wall-street-guide/23-hour-us-stock-trading-begins-opportunities-and-risks-for-global-investors/slideshow/136519114.cms
- Historical analogues: 2025-10-16 (d=0.5), 2026-05-22 (d=0.54), 2025-04-10 (d=0.62)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wheat (inverse) — not yet - watch; rho -0.609 vs dyn_tech, historically leads by 3d
- Source: Sensex today | Stock Market Highlights: Sensex rises 681 pts to close at 84,478, Nifty 50 jumps to 25,921; Tech Mahindra, HCL Tech top gainers — BusinessLine Mkts, 2026-12-07. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-highlights-7-december-2026/article71783458.ece
- Source: Tech picks: Tata Motors, Cohance among 5 stocks to buy for up to 20% returns in short term — ET Markets, 2026-12-07. https://economictimes.indiatimes.com/markets/stocks/news/tech-picks-tata-motors-cohance-among-5-stocks-to-buy-for-up-to-20-returns-in-short-term/slideshow/136517642.cms
- Source: Nifty IT index jumps 3% today | LTM, Tech Mahindra, TCS among top gainers - Which IT stock to buy? Experts' views — Mint Markets, 2026-12-07. https://www.livemint.com/market/stock-market-news/nifty-it-index-jumps-3-today-ltm-tech-mahindra-tcs-among-top-gainers-which-it-stock-to-buy-experts-views-11796616425855.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.35] dyn_chkp ↑
- dyn_chkp [EQUITIES]: last 182.62, z20 2.35, zc 1.09, resid-z 3.46 [unexplained], 1d 0.48%, |z20|=2.35
- **Mechanism**: dyn_chkp ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho 0.088 via dyn_chkp, leads 1d, z 2.97, reacted)
- **India receivers**: nifty_it (rho 0.088, z 2.97)
- Source: Oyo's Rs 3,350 crore IPO set to hit D-Street this week. Check all key details — ET Markets, 2026-12-07. https://economictimes.indiatimes.com/markets/stocks/news/oyos-rs-3350-crore-ipo-set-to-hit-d-street-this-week-check-all-key-details/slideshow/136530276.cms
- Source: Cybersecurity stock Saksoft jumps 13%, extends rally for third straight session; here's why: Check returns, target price — Mint Markets, 2026-12-07. https://www.livemint.com/market/stock-market-news/cybersecurity-stock-saksoft-jumps-13-extends-rally-for-third-straight-session-heres-why-check-returns-target-price-11796631173567.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-07 (d=0.01), 2025-05-20 (d=0.04)

### [AMBER 4.04] dyn_bac ↓
- dyn_bac [EQUITIES]: last 46.63, z20 -2.04, zc -0.95, resid-z -1.20 [quiet], 1d -0.36%, |z20|=2.04; 1y-pct=0
- **Mechanism**: dyn_bac ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: vix (inverse) — not yet - watch; rho -0.618 vs dyn_bac, historically leads by 1d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.734 vs dyn_bac
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.692 vs dyn_bac
- Watch next: sp500 (co-move) — not yet - watch; rho 0.655 vs dyn_bac
- Source: Indian refiners likely to continue to procure crude from W Asia, South America in December — BusinessLine Mkts, 2026-12-06. https://www.thehindubusinessline.com/markets/commodities/indian-refiners-likely-to-continue-to-procure-crude-from-w-asia-s-america-in-december/article71784172.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-23 (d=0.03), 2025-03-31 (d=0.12)

### [AMBER 3.97] dyn_nvda ↓
- dyn_nvda [EQUITIES]: last 130.61, z20 -1.97, zc -1.71, resid-z -0.33 [priced], 1d -5.91%, 1y-pct=0

### [AMBER 3.96] dyn_lth ↑
- dyn_lth [EQUITIES]: last 49.55, z20 1.96, zc -0.05, resid-z 0.85 [quiet], 1d -0.02%, 1y-pct=99
- **Mechanism**: dyn_lth ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wti (inverse) — not yet - watch; rho -0.514 vs dyn_lth
- Source: U.S. Diesel Prices Dip Below $5.50 for First Time Since August — OilPrice, 2026-12-07. https://oilprice.com/Latest-Energy-News/World-News/US-Diesel-Prices-Dip-Below-550-for-First-Time-Since-August.html
- Source: European Gas Falls Below €80 for First Time Since October — OilPrice, 2026-12-07. https://oilprice.com/Latest-Energy-News/World-News/European-Gas-Falls-Below-80-for-First-Time-Since-October.html
- Source: Bitcoin plunges below $42,000 for the first time in 3 years on AI-driven encryption fears — ET Markets, 2026-12-06. https://economictimes.indiatimes.com/markets/cryptocurrency/bitcoin-tumbles-below-42000-on-ai-driven-encryption-fears/articleshow/136493011.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-17 (d=0.02), 2025-12-31 (d=0.02)

### [AMBER 3.72] dyn_tgt ↑
- dyn_tgt [EQUITIES]: last 177.81, z20 1.72, zc 0.23, resid-z -0.04 [quiet], 1d 0.55%, 1y-pct=100
- **Mechanism**: dyn_tgt ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Multibagger defence stock Apollo Micro Systems retraces 8% from record high; opportunity to buy? Experts' views, target — Mint Markets, 2026-12-07. https://www.livemint.com/market/stock-market-news/multibagger-defence-stock-apollo-micro-systems-retraces-8-from-record-high-opportunity-to-buy-experts-views-target-11796635454527.html
- Source: Cybersecurity stock Saksoft jumps 13%, extends rally for third straight session; here's why: Check returns, target price — Mint Markets, 2026-12-07. https://www.livemint.com/market/stock-market-news/cybersecurity-stock-saksoft-jumps-13-extends-rally-for-third-straight-session-heres-why-check-returns-target-price-11796631173567.html
- Source: KPIT Technologies shares jump 7% despite 57% fall in a year | Buy or sell? Brokerages' views, target price — Mint Markets, 2026-12-07. https://www.livemint.com/market/stock-market-news/kpit-technologies-shares-jump-7-despite-57-fall-in-a-year-buy-or-sell-brokerages-views-target-price-11796624214073.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-14 (d=0.01), 2025-09-30 (d=0.01)

### [RED 3.7] dyn_tataelxsi_ns ↑
- dyn_tataelxsi_ns [EQUITIES]: last 4071.60, z20 3.70, zc 0.91, resid-z 0.36 [quiet], 1d 6.87%, |z20|=3.70
- **Mechanism**: dyn_tataelxsi_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho 0.599 via dyn_tataelxsi_ns, z 2.97, reacted); dyn_indianb_ns (rho 0.589 via dyn_tataelxsi_ns, z -0.36, quiet); usd_inr (rho -0.543 via dyn_tataelxsi_ns, z -0.74, quiet); nifty_midcap_100 (rho 0.526 via dyn_tataelxsi_ns, z 0.93, quiet); nifty_metal (rho 0.496 via dyn_tataelxsi_ns, z -0.71, quiet)
- Watch next: dyn_indianb_ns (co-move) — not yet - watch; rho 0.589 vs dyn_tataelxsi_ns
- Watch next: usd_inr (inverse) — not yet - watch; rho -0.543 vs dyn_tataelxsi_ns
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.526 vs dyn_tataelxsi_ns
- **India receivers**: nifty_it (rho 0.599, z 2.97); dyn_indianb_ns (rho 0.589, z -0.36); usd_inr (rho -0.543, z -0.74); nifty_midcap_100 (rho 0.526, z 0.93)
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-16 (d=0.01), 2026-06-26 (d=0.03)

## Watchlist (below surfacing floor)
dyn_eternal_ns ↑ (3.56), dyn_aplapollo_ns ↓ (3.13), corn ↑ (3.03), nifty_it ↑ (2.97), dyn_4417_t ↑ (2.86), rates · 2 series ↑ (2.42), fx · 2 series ↓ (2.19), dyn_2545_tw ↓ (2.18), usd_cny ↓ (2.17), comex_silver ↑ (2.02), dyn_inoxindia_ns ↑ (1.75), india_vix ↓ (1.62)

## India macro
- nifty_50: 25845.6504 (1d 0.57%, z20 1.04, flag none)
- nifty_midcap_100: 62245.3516 (1d 0.35%, z20 0.93, flag none)
- usd_inr: 92.7150 (1d 0.50%, z20 -0.74, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4083 (1d -0.22%, z20 -0.73, flag none)
- Next India prints: NSDL FPI flows T-0d · IMD weekly rainfall T-0d · AMFI SIP / MF flows T-1d · RBI Weekly Statistical Supplement T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 63.7 — "Indian equities may rebound in 2027, Nifty 50 seen at 28,500 as earnings growth accelerate"
- INOXINDIA.NS (INOX INDIA LIMITED) score 61.2 — "Indian equities may rebound in 2027, Nifty 50 seen at 28,500 as earnings growth accelerate"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 61.2 — "Indian equities may rebound in 2027, Nifty 50 seen at 28,500 as earnings growth accelerate"
- INDIANB.NS (INDIAN BANK) score 47.2 — "Indian equities may rebound in 2027, Nifty 50 seen at 28,500 as earnings growth accelerate"
- BAC (Bank of America Corporation) score 34.7 — "Indian refiners likely to continue to procure crude from W Asia, South America in December"
- HDB (HDFC Bank Limited) score 33.0 — "Mutual Funds raise banking bets as credit growth, asset quality improve"
- IDBI.NS (IDBI BANK LIMITED) score 30.7 — "Mutual Funds raise banking bets as credit growth, asset quality improve"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 30.7 — "Mutual Funds raise banking bets as credit growth, asset quality improve"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 30.7 — "Mutual Funds raise banking bets as credit growth, asset quality improve"
- NVDA (NVIDIA Corporation) score 28.4 — "NVDA - JENSEN HUANG'S U.S. SECURITY CLEARANCE REPORTEDLY REVOKED Nvidia CEO Jensen Huang's"
- TECHM.NS (TECH MAHINDRA LIMITED) score 25.0 — "In the wreckage of crypto, a warning for Wall Street’s tech boom"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 24.0 — "In the wreckage of crypto, a warning for Wall Street’s tech boom"
- TECH (Bio-Techne Corp) score 24.0 — "In the wreckage of crypto, a warning for Wall Street’s tech boom"
- OHI (Omega Healthcare Investors, In) score 21.5 — "Wall Street’s 23-hour trading shift: What it means for investors and the risks ahead"
- TGT (Target Corporation) score 21.0 — "Bitcoin price rebounds 7.5% to $47,000 after sharp sell-off; still down 37% in one month |"
- 301077.SZ (CHINASTARS) score 20.8 — "26 killed in smoke-filled tunnel after truck catches fire in China’s Fujian province"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 17.1 — "Jensen Huang Grilled by US Senators: Confessions, Chip Smuggling & Unanswered Questions"
- TATASTEEL.BO (TATA STEEL LTD.) score 15.1 — "Stock Market Highlights: Sensex ends 468 pts higher, Nifty above 25,800; TCS jumps 4%, JSW"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 15.0 — "Tech Query: Indian Renewable Energy Development Agency (IREDA), HFCL, Rashi Peripherals, R"
- COIN (Coinbase Global, Inc.) score 14.3 — "How the Iran War Is Permanently Reshaping Global Energy Markets"
- LTH (Life Time Group Holdings, Inc.) score 13.8 — "Bitcoin plunges below $42,000 for the first time in 3 years on AI-driven encryption fears"
- BOND (PIMCO Active Bond Exchange-Tra) score 13.8 — "Govt bonds steady as traders await US Fed decision"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 13.6 — "Tata Motors among 5 stocks showing White Marubozu pattern"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 13.6 — "Tata Motors among 5 stocks showing White Marubozu pattern"
- BLLN (BillionToOne, Inc.) score 11.7 — "Oyo parent seeks $2.5 billion valuation in IPO, steep cut from earlier target"
- CHKP (Check Point Software Technolog) score 11.2 — "KMT chair Cheng’s post-election checklist: cross-strait policy divide, party leadership"
- GLO.PA (GL Events) score 9.4 — "Seven IPOs to hit primary market next week to raise ₹6,000 crore"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 7.7 — "Nifty IT index jumps 3% today | LTM, Tech Mahindra, TCS among top gainers - Which IT stock"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 5.9 — "Stocks in focus today: Aether, BASF, Acme Solar, Adani Ports, Dr Reddy’s Lab, Zydus, Brook"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 5.1 — "AU Small Finance Bank launches up to ₹6,000 crore QIP; floor price set at ₹950"
- META (Meta) score 5.1 — "Escaping mold, humidity and toxic metals: 6 celebrities  talk about moving to save their h"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 4.9 — "Muthoot FinCorp to raise up to ₹700 crore through NCD Tranche II"
- BZ=F (Brent Crude Oil Last Day Finan) score 4.2 — "U.S. S&P 500 E-MINI FUTURES, NASDAQ 100 FUTURES EXTEND LOSSES AS NVIDIA STOCK FALLS AFTER "
- JIOFIN.BO (Jio Financial Services Limited) score 4.2 — "Geojit Financial Services launches digital account opening facility for NRIs"
- MS (Morgan Stanley) score 3.7 — "Gold price prediction 2027: Morgan Stanley, UBS, CIBC, TD Securities expect gold rate in I"
- GS (Goldman Sachs Group, Inc. (The) score 3.5 — "Indian equities may rebound in 2027, Nifty 50 seen at 28,500 as earnings growth accelerate"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 3.4 — "Multibagger defence stock Apollo Micro Systems retraces 8% from record high; opportunity t"
- JUSTDIAL.BO (JUST DIAL LTD.) score 3.2 — "‘I’m appalled’: Why were people so mean to this 66-year-old nurse with just $500 to her na"
- ETERNAL.NS (ETERNAL LIMITED) score 2.4 — "Bharti Airtel, Eternal among 8 largecap stocks Axis Securities sees rising up to 23%"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.4 — "Kaynes Technology among 5 stocks hitting 52-week low; shares slipped up to 16% in a month"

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