# Transmission Layer — board brief · 2026-12-30 19:28Z

data as of **2026-12-30** · 97 series · 18 red / 32 amber · 8 events surfaced (35 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.481, 4d in regime; vol-pct 0.373, breadth-off 0.588, Markov P(high-vol) 0.096)
- [WEAK] **safe_haven_gold** — corr20 -0.19, corr60 -0.23, last shift 2026-11-06. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.91, last shift 2026-11-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.15, corr60 0.2, last shift 2026-09-22. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 -0.02, corr60 -0.08, last shift 2026-10-23. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.89, last shift 2026-11-03. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.04, corr60 0.05, last shift 2026-10-16. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.37, corr60 0.07, last shift 2026-10-22. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.53, corr60 0.42, last shift 2026-10-29. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **4 of 88** scanned series survive multiplicity control (effective p ≤ 8.494586157747896e-05)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.511** (n=1206) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.814** (n=1892) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 18.53] dyn_4417_t ↑
- dyn_4417_t [EQUITIES]: last 9090.00, z20 16.53, zc 2.31, resid-z -0.10 [moved], 1d 7.45%, |z20|=16.53; 1y-pct=100
- **Mechanism**: dyn_4417_t ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: GOOGL - GOOGLE GEMINI CODE THEFT RAISES FEARS OF MAJOR AI SECURITY BREACH Google confirmed that a hacker stole code from its Gemini 4 Hydrogen and Carbon AI models after exploiting an employee credential to access a cloud-testing environment. Cybersecurity experts warn that if the stolen material in — DeItaone, 2026-12-30. https://t.me/walter_bloomberg/40087
- Source: HAL vs BEL vs Bharat Dynamics vs GRSE vs Mazagon Dock Shipbuilders: Best defence stock to buy? Experts views, target, SL — Mint Markets, 2026-12-30. https://www.livemint.com/market/stock-market-news/hal-vs-bel-vs-bharat-dynamics-vs-grse-vs-mazagon-dock-shipbuilders-best-defence-stock-to-buy-experts-views-target-sl-11798616805848.html
- Source: Gold vs Silver vs Copper price prediction 2027: Which metal's rate may outperform others on MCX? Experts forecast — Mint Markets, 2026-12-30. https://www.livemint.com/market/commodities/gold-vs-silver-vs-copper-price-prediction-2027-which-metals-rate-may-outperform-others-on-mcx-experts-forecast-11798607636075.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [RED 8.44] natgas ↓
- natgas [COMMODITIES]: last 2.73, z20 -3.44, zc -2.90, resid-z -3.93 [unexplained], 1d -11.27%, 1-session move -11.27% ≥ 5.0%; |z20|=3.44
- **Mechanism**: natgas ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Russia's Biggest Arctic LNG Plant Slows Before EU Ban — OilPrice, 2026-12-30. https://oilprice.com/Energy/Natural-Gas/Russias-Biggest-Arctic-LNG-Plant-Slows-Before-EU-Ban.html
- Source: LNG Tankers Change Course After Trump’s Strikes on Cuba — OilPrice, 2026-12-30. https://oilprice.com/Latest-Energy-News/World-News/LNG-Tankers-Change-Course-After-Trumps-Strikes-on-Cuba.html
- Source: Analysts Question Cuba's Threat to U.S. Oil and LNG Exports — OilPrice, 2026-12-29. https://oilprice.com/Energy/Crude-Oil/Analysts-Question-Cubas-Threat-to-US-Oil-and-LNG-Exports.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [RED 8.03] usd_inr ↑
- usd_inr [FX]: last 93.68, z20 3.03, zc 0.43, resid-z 0.78 [quiet], 1d 0.19%, 20d range extreme; |z20|=3.03
- **Mechanism**: usd_inr ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Rupee falls 5 paise to close at 93.68 against US dollar — BusinessLine Mkts, 2026-12-30. https://www.thehindubusinessline.com/markets/forex/rupee-falls-5-paise-to-close-at-9368-against-us-dollar/article71872415.ece
- Source: Rupee lingers near one-month low as dollar climbs, oil firms step up bids — ET Markets, 2026-12-30. https://economictimes.indiatimes.com/markets/forex/forex-news/india-rupee-rupee-lingers-near-one-month-low-as-dollar-climbs-oil-firms-step-up-bids/articleshow/137167014.cms
- Source: Rupee dips 2 paise to 93.65 against US dollar in early trade — ET Markets, 2026-12-30. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-dips-2-paise-to-93-65-against-us-dollar-in-early-trade/articleshow/137164467.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [RED 7.54] commodities · 2 series ↓
- brent [COMMODITIES]: last 84.61, z20 -1.71, zc -2.02, resid-z -2.20 [unexplained], 1d -5.33%, 1-session move -5.33% ≥ 1.5%; |z20|=1.71
- wti [COMMODITIES]: last 76.63, z20 -1.70, zc -1.11, resid-z -1.07 [quiet], 1d -2.91%, 1-session move -2.91% ≥ 1.5%; |z20|=1.70
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: brent_wti_spread (co-move) — not yet - watch; rho 0.502 vs brent, historically leads by 4d
- Source: Corn and soybean futures dip as dollar firms, crude sags — Mint Markets, 2026-12-30. https://www.livemint.com/market/corn-and-soybean-futures-dip-as-dollar-firms-crude-sags-11798658445210.html
- Source: Nigeria Boosts Oil Production as It Targets 2 Million Bpd Next Year — OilPrice, 2026-12-30. https://oilprice.com/Latest-Energy-News/World-News/Nigeria-Boosts-Oil-Production-as-It-Targets-2-Million-Bpd-Next-Year.html
- Source: Pipelines bypassing Strait of Hormuz provide critical outlets for Middle East crude oil — EIA Today in Energy, 2026-12-30. https://www.eia.gov/todayinenergy/detail.php?id=68684
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [RED 6.93] cross-asset · 3 series ↓
- comex_gold [COMMODITIES]: last 3539.80, z20 -2.13, zc -0.49, resid-z 0.22 [quiet], 1d -0.68%, |z20|=2.13; 1y-pct=1; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 40.78, z20 -1.51, zc -0.32, resid-z 0.55 [quiet], 1d -0.86%, |z20|=1.51; 1y-pct=1; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 86.80, z20 0.61, zc n/a, resid-z n/a [quiet], 1d 0.18%, GSR>85 (extreme high); 1y-pct=97
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.528 via comex_gold, z -1.69, reacted); nifty_metal (rho 0.452 via comex_gold, z -2.78, reacted)
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.641 vs comex_gold, historically leads by 1d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.554 vs comex_silver, historically leads by 4d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.542 vs gold_silver_ratio, historically leads by 4d
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.514 vs comex_silver
- Watch next: ftse_100 (co-move) — not yet - watch; rho 0.501 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.528, z -1.69); nifty_metal (rho 0.452, z -2.78)
- Source: Gold could rally 20% or tumble 15% in 2027: World Gold Council — BusinessLine Mkts, 2026-12-30. https://www.thehindubusinessline.com/markets/gold/gold-could-rally-20-or-tumble-15-in-2027-world-gold-council/article71871867.ece
- Source: Silver outlook for 2027: Why do analysts expect volatility? — BusinessLine Mkts, 2026-12-30. https://www.thehindubusinessline.com/markets/gold/silver-outlook-for-2027-why-do-analysts-expect-volatility/article71871896.ece
- Source: Today’s Gold Rate in India December 30: Gold prices down in Delhi, Mumbai, Kolkata, Chennai, Bengaluru — BusinessLine Mkts, 2026-12-30. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-delhi-mumbai-kolkata-chennai-bengaluru-hyderabad-pune-gold-rates-metro-cities-december-30-2026/article71871911.ece
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [RED 6.71] cross-asset · 5 series ↓
- nifty_metal [INDICES]: last 11083.25, z20 -2.78, zc -1.98, resid-z -1.13 [moved], 1d -2.04%, |z20|=2.78; 1y-pct=4
- nifty_50 [INDICES]: last 25149.35, z20 -2.52, zc -0.71, resid-z -1.42 [quiet], 1d -0.50%, |z20|=2.52
- nifty_midcap_100 [INDICES]: last 60515.55, z20 -2.40, zc -0.78, resid-z 0.02 [quiet], 1d -0.53%, |z20|=2.40
- dyn_jiofin_bo [EQUITIES]: last 196.70, z20 -2.39, zc -1.77, resid-z -1.64 [unexplained], 1d -2.36%, |z20|=2.39; 1y-pct=0
- dyn_muthootfin_ns [EQUITIES]: last 2414.50, z20 -1.69, zc -1.60, resid-z -1.31 [moved], 1d -3.05%, 1y-pct=2
- **Mechanism**: cross-asset · 5 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-26 (z-distance 1.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_bajfinance_ns (rho 0.653 via nifty_50, z -0.27, quiet); dyn_idbi_ns (rho 0.64 via nifty_midcap_100, z -2.7, reacted); nifty_fmcg (rho 0.622 via nifty_50, z -2.81, reacted); dyn_adanient_bo (rho 0.594 via nifty_metal, z -1.61, reacted); dyn_havells_ns (rho 0.578 via nifty_50, z -1.94, reacted)
- Watch next: dyn_bajfinance_ns (co-move) — not yet - watch; rho 0.653 vs nifty_50
- Watch next: kospi (inverse) — not yet - watch; rho -0.531 vs nifty_50
- **India receivers**: dyn_bajfinance_ns (rho 0.653, z -0.27); dyn_idbi_ns (rho 0.64, z -2.7); nifty_fmcg (rho 0.622, z -2.81); dyn_adanient_bo (rho 0.594, z -1.61)
- Source: Adani Ports hits the high notes as ITC, TCS drag in Nifty 50’s 2026 scorecard — ET Markets, 2026-12-30. https://economictimes.indiatimes.com/markets/stocks/news/adani-ports-hits-the-high-notes-as-itc-tcs-drag-in-nifty-50s-2026-scorecard/slideshow/137175528.cms
- Source: Rahul Ghose stock picks: Will Nifty fall to 24,700? HFCL, Netweb Technologies, Black Box top buys for short-term — Mint Markets, 2026-12-30. https://www.livemint.com/market/stock-market-news/rahul-ghose-stock-picks-will-nifty-fall-to-24-700-hfcl-netweb-technologies-black-box-top-buys-for-shortterm-11798634532289.html
- Source: Nifty 50 prediction for tomorrow, 31 December: Can bulls stage a last-minute comeback before 2026 ends? Expert weigh in — Mint Markets, 2026-12-30. https://www.livemint.com/market/stock-market-news/nifty-50-prediction-for-tomorrow-31-december-can-bulls-stage-a-last-minute-comeback-before-2026-ends-expert-weigh-in-11798632565086.html
- Historical analogues: 2025-12-26 (d=1.13), 2025-07-21 (d=1.18), 2025-05-30 (d=1.39)

### [RED 5.68] dyn_hdb ↓
- dyn_hdb [EQUITIES]: last 27.33, z20 -3.68, zc -1.35, resid-z -0.59 [quiet], 1d -2.13%, |z20|=3.68
- **Mechanism**: dyn_hdb ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_50 (rho 0.455 via dyn_hdb, z -2.52, reacted)
- **India receivers**: nifty_50 (rho 0.455, z -2.52)
- Source: Banking Stocks to Buy: Nuvama prefers banks over NBFCs, bets on ICICI Bank, HDFC Bank and Kotak Bank | Here's why — Mint Markets, 2026-12-30. https://www.livemint.com/market/stock-market-news/banking-stocks-to-buy-nuvama-prefers-banks-over-nbfcs-bets-on-icici-bank-hdfc-bank-and-kotak-bank-heres-why-11798625798939.html
- Source: HDFC Bank shares dip around 2% — BusinessLine Mkts, 2026-12-30. https://www.thehindubusinessline.com/markets/stock-markets/hdfc-bank-shares-dip-around-2/article71871943.ece
- Source: HDFC Bank falls, annual streak at risk — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/stock-markets/hdfc-bank-falls-annual-streak-at-risk/article71867749.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-14 (d=0.04), 2025-08-21 (d=0.05)

### [RED 4.93] dyn_yesbank_ns ↑
- dyn_yesbank_ns [EQUITIES]: last 21.50, z20 2.93, zc 0.66, resid-z 0.14 [quiet], 1d 1.37%, |z20|=2.93
- **Mechanism**: dyn_yesbank_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-01-23 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_indianb_ns (rho 0.46 via dyn_yesbank_ns, z -2.68, reacted); dyn_techm_ns (rho -0.399 via dyn_yesbank_ns, z -0.95, quiet); dyn_muthootfin_ns (rho 0.388 via dyn_yesbank_ns, z -1.69, reacted); dyn_karurvysya_ns (rho 0.358 via dyn_yesbank_ns, z -1.69, reacted)
- **India receivers**: dyn_indianb_ns (rho 0.46, z -2.68); dyn_techm_ns (rho -0.399, z -0.95); dyn_muthootfin_ns (rho 0.388, z -1.69); dyn_karurvysya_ns (rho 0.358, z -1.69)
- Source: SMBC set to take the driver's seat at Yes Bank: What you need to know about the Rs 69,928 crore deal — ET Markets, 2026-12-30. https://economictimes.indiatimes.com/markets/stocks/news/smbc-set-to-take-the-drivers-seat-at-yes-bank-what-you-need-to-know-about-the-rs-69928-crore-deal/slideshow/137170740.cms
- Source: Yes Bank-SMBC deal gets board nod: Japanese lender to acquire majority stake, infuse up to  ₹53,180 cr - Stock up 2.4% — Mint Markets, 2026-12-30. https://www.livemint.com/market/stock-market-news/yes-bank-smbc-deal-gets-board-nod-japanese-lender-to-acquire-majority-stake-infuse-up-to-rs-53-180-cr-stock-up-24-11798624972914.html
- Source: Yes Bank shares: How fundraise plan and SMFG stake hike are impacting the stock and what’s next for investors? Decoded — Mint Markets, 2026-12-30. https://www.livemint.com/market/stock-market-news/yes-bank-shares-how-fundraise-plan-and-smfg-stake-hike-are-impacting-the-stock-and-what-s-next-for-investors-decoded-11798622475657.html
- Historical analogues: 2026-01-23 (d=0.0), 2025-08-04 (d=0.09), 2025-12-18 (d=0.15)

## Watchlist (below surfacing floor)
cross-asset · 2 series ↑ (4.75), dxy ↑ (4.71), dyn_chkp ↑ (4.55), dyn_tech ↑ (4.5), dyn_tatatech_ns ↓ (4.12), indices · 3 series ↑ (3.42), fx · 3 series ↓ (3.41), dyn_coalindia_ns ↓ (2.96), dyn_motilalofs_bo ↑ (2.92), dyn_coin ↓ (2.86), nifty_fmcg ↓ (2.81), dyn_idbi_ns ↓ (2.7)

## India macro
- nifty_50: 25149.3496 (1d -0.50%, z20 -2.52, flag red)
- nifty_midcap_100: 60515.5508 (1d -0.53%, z20 -2.40, flag amber)
- usd_inr: 93.6750 (1d 0.19%, z20 3.03, flag red)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4062 (1d -0.04%, z20 -0.68, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-2d · Kharif sowing data T-2d · IMD weekly rainfall T-5d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 61.8 — "Japan’s megabanks are betting billions on India’s credit boom"
- INOXINDIA.NS (INOX INDIA LIMITED) score 61.4 — "Japan’s megabanks are betting billions on India’s credit boom"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 60.0 — "Japan’s megabanks are betting billions on India’s credit boom"
- INDIANB.NS (INDIAN BANK) score 40.1 — "Japan’s megabanks are betting billions on India’s credit boom"
- CHKP (Check Point Software Technolog) score 31.4 — "Arrow Greentech share price ends 1.4% higher despite market sell-off; 453% return in 5 yea"
- TECHM.NS (TECH MAHINDRA LIMITED) score 30.6 — "Arrow Greentech share price ends 1.4% higher despite market sell-off; 453% return in 5 yea"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 30.4 — "Arrow Greentech share price ends 1.4% higher despite market sell-off; 453% return in 5 yea"
- TECH (Bio-Techne Corp) score 30.4 — "Arrow Greentech share price ends 1.4% higher despite market sell-off; 453% return in 5 yea"
- BAC (Bank of America Corporation) score 29.6 — "Japan’s megabanks are betting billions on India’s credit boom"
- HDB (HDFC Bank Limited) score 28.5 — "Japan’s megabanks are betting billions on India’s credit boom"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 27.3 — "Japan’s megabanks are betting billions on India’s credit boom"
- IDBI.NS (IDBI BANK LIMITED) score 27.3 — "Japan’s megabanks are betting billions on India’s credit boom"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 27.3 — "Japan’s megabanks are betting billions on India’s credit boom"
- TGT (Target Corporation) score 24.7 — "Arrow Greentech share price ends 1.4% higher despite market sell-off; 453% return in 5 yea"
- OHI (Omega Healthcare Investors, In) score 21.8 — "Investors seek new winners on D-Street as blue-chip bets unravel"
- 301077.SZ (CHINASTARS) score 20.4 — "From tourism to ‘Chinamaxxing’, is this a very Chinese time for soft power?"
- BOND (PIMCO Active Bond Exchange-Tra) score 16.9 — "India's 10-year bond posts best day in a week as oil retreats"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 15.9 — "GOOGL - GOOGLE GEMINI CODE THEFT RAISES FEARS OF MAJOR AI SECURITY BREACH Google confirmed"
- BLLN (BillionToOne, Inc.) score 15.1 — "Japan’s megabanks are betting billions on India’s credit boom"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 14.1 — "Oil prices dip despite fresh Houthi strikes on Saudi energy facilities"
- YESBANK.NS (YES BANK LIMITED) score 13.9 — "Japan’s megabanks are betting billions on India’s credit boom"
- TATASTEEL.BO (TATA STEEL LTD.) score 12.6 — "Tejas Networks: Tata Group stock to be in focus after signing $77 million international 4G"
- COIN (Coinbase Global, Inc.) score 11.8 — "China Challenges U.S. AI Dominance With New Global Organization"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 11.2 — "Tejas Networks: Tata Group stock to be in focus after signing $77 million international 4G"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 11.2 — "Tejas Networks: Tata Group stock to be in focus after signing $77 million international 4G"
- NVDA (NVIDIA Corporation) score 11.2 — "US Markets Today: Nvidia shares struggle to stage year-end rebound, down 24% in 2026; what"
- LTH (Life Time Group Holdings, Inc.) score 10.2 — "From tourism to ‘Chinamaxxing’, is this a very Chinese time for soft power?"
- GLO.PA (GL Events) score 9.4 — "Micron shares fall 4.5% for seventh straight session: What's behind the decline?"
- MOTILALOFS.BO (MOTILAL OSWAL FINANCIAL SERVIC) score 9.2 — "Oswal Cables, Shriram Food, Transline IPOs get good response"
- BZ=F (Brent Crude Oil Last Day Finan) score 8.0 — "Nifty 50 prediction for tomorrow, 31 December: Can bulls stage a last-minute comeback befo"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.9 — "Sensex today | Stock Market Highlights: Sensex ends 635 pts down at 81,546, Nifty closes a"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 6.7 — "Sensex today | Stock Market Highlights: Sensex ends 635 pts down at 81,546, Nifty closes a"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.7 — "Adani Ports hits the high notes as ITC, TCS drag in Nifty 50’s 2026 scorecard"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.2 — "Why India Just Joined Trump’s Secretive 100-Year Venezuela Oil Power Play"
- JIOFIN.BO (Jio Financial Services Limited) score 5.4 — "How do you stack up financially against your peers? Our most-read money stories answer tha"
- CUPID.NS (CUPID LIMITED) score 4.8 — "Cupid shares plunge 23% to a 3-month low, down 39% from recent peak. What led to the sell-"
- RC (Ready Capital Corporation) score 2.7 — "Want to work less but not ready to retire? Here’s how to make the shift."
- THRC (Havana Roasters Coffee Compani) score 2.1 — "What Comes Next for Cuba After the U.S. Strikes on Havana?"
- ETERNAL.NS (ETERNAL LIMITED) score 2.0 — "Tech picks: Eternal among 4 stocks to buy for healthy returns in short term"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 1.4 — "Nvidia to overhaul compliance, says CEO Jensen Huang"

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