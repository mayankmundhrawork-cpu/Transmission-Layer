# Transmission Layer — board brief · 2026-12-29 12:25Z

data as of **2026-12-29** · 97 series · 9 red / 33 amber · 8 events surfaced (29 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.359, 3d in regime; vol-pct 0.301, breadth-off 0.417, Markov P(high-vol) 0.11)
- [WEAK] **safe_haven_gold** — corr20 -0.16, corr60 -0.24, last shift 2026-10-29. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.91, last shift 2026-01-30. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.24, corr60 0.21, last shift 2026-09-22. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 -0.0, corr60 -0.07, last shift 2026-10-23. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.89, last shift 2026-10-26. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.11, corr60 0.01, last shift 2026-10-16. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.37, corr60 0.07, last shift 2026-10-22. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.4, corr60 0.4, last shift 2026-10-29. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 2.2976509583827465e-10)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.507** (n=1214) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.813** (n=1891) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 8.71] natgas ↓
- natgas [COMMODITIES]: last 2.77, z20 -3.71, zc -1.87, resid-z -0.68 [moved], 1d -7.37%, 1-session move -7.37% ≥ 5.0%; |z20|=3.71
- **Mechanism**: natgas ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: usd_inr (rho -0.387 via natgas, z 3.51, reacted)
- **India receivers**: usd_inr (rho -0.387, z 3.51)
- Source: Another Qatari LNG Carrier Hit in the Strait of Hormuz — OilPrice, 2026-12-29. https://oilprice.com/Latest-Energy-News/World-News/Another-Qatari-LNG-Carrier-Hit-in-the-Strait-of-Hormuz.html
- Source: Europe’s Russian LNG Ban Arrives With Gas Storage at Five-Year Low — OilPrice, 2026-12-28. https://oilprice.com/Energy/Crude-Oil/Europes-Russian-LNG-Ban-Arrives-With-Gas-Storage-at-Five-Year-Low.html
- Source: Patagonia Wants a Share of Argentina’s $51 Billion LNG Boom — OilPrice, 2026-12-28. https://oilprice.com/Energy/Natural-Gas/Patagonia-Wants-a-Share-of-Argentinas-51-Billion-LNG-Boom.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [RED 8.51] usd_inr ↑
- usd_inr [FX]: last 93.57, z20 3.51, zc 2.28, resid-z 2.20 [unexplained], 1d 0.79%, 20d range extreme; |z20|=3.51
- **Mechanism**: usd_inr ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.384 via usd_inr, z -1.64, reacted)
- **India receivers**: nifty_it (rho -0.384, z -1.64)
- Source: Sensex today | Stock Market Highlights: Sensex closed at 0.41%, Nifty down at 0.46% due to rising crude prices, rupee depreciation, elevated US Treasury yields — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-29th-december-2026/article71865352.ece
- Source: Rupee slides 2 paise to settle at 93.60 against US dollar — ET Markets, 2026-12-29. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-slides-2-paise-to-settle-at-93-60-against-us-dollar/articleshow/137137186.cms
- Source: Rupee edges closer to 94 against US dollar as oil prices, corporate demand weigh — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/forex/rupee-edges-closer-to-94-against-us-dollar-as-oil-prices-corporate-demand-weigh/article71868306.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [AMBER 6.03] cross-asset · 4 series ↓
- nifty_50 [INDICES]: last 25223.30, z20 -2.37, zc -0.92, resid-z -1.12 [quiet], 1d -0.66%, |z20|=2.37
- nifty_midcap_100 [INDICES]: last 60840.55, z20 -2.09, zc -0.28, resid-z 0.81 [quiet], 1d -0.20%, |z20|=2.09
- nifty_metal [INDICES]: last 11294.05, z20 -1.98, zc -0.77, resid-z 0.15 [quiet], 1d -0.80%, |z20|=1.98
- dyn_jiofin_bo [EQUITIES]: last 201.35, z20 -1.77, zc -0.96, resid-z -0.22 [quiet], 1d -1.27%, 1y-pct=0
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-07-21 (z-distance 1.2).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.686 via nifty_metal, z -0.35, quiet); dyn_bajfinance_ns (rho 0.671 via nifty_50, z -0.0, quiet); dyn_idbi_ns (rho 0.656 via nifty_midcap_100, z -1.84, reacted); nifty_fmcg (rho 0.637 via nifty_50, z -2.52, reacted); dyn_adanient_bo (rho 0.599 via nifty_metal, z -1.61, reacted)
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.635 vs nifty_midcap_100, historically leads by 4d
- Watch next: dyn_bajfinance_ns (co-move) — not yet - watch; rho 0.671 vs nifty_50
- Watch next: kospi (inverse) — not yet - watch; rho -0.551 vs nifty_50
- **India receivers**: dyn_muthootfin_ns (rho 0.686, z -0.35); dyn_bajfinance_ns (rho 0.671, z -0.0); dyn_idbi_ns (rho 0.656, z -1.84); nifty_fmcg (rho 0.637, z -2.52)
- Source: Sensex today | Stock Market Highlights: Sensex closed at 0.41%, Nifty down at 0.46% due to rising crude prices, rupee depreciation, elevated US Treasury yields — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-29th-december-2026/article71865352.ece
- Source: Tailwinds return to Dalal Street — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/tailwinds-return-to-dalal-street/article71868390.ece
- Source: Sensex sinks 509 points as selling deepens — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/sensex-sinks-509-points-as-selling-deepens/article71867865.ece
- Historical analogues: 2025-07-21 (d=1.2), 2025-12-26 (d=1.26), 2025-12-15 (d=1.32)

### [AMBER 5.63] brent ↓
- brent [COMMODITIES]: last 88.15, z20 -0.63, zc -0.79, resid-z 0.11 [quiet], 1d -2.22%, 1-session move -2.22% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.432 via brent, z -1.77, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.758 vs brent, historically leads by 5d
- **India receivers**: dyn_jiofin_bo (rho -0.432, z -1.77)
- Source: Sensex today | Stock Market Highlights: Sensex closed at 0.41%, Nifty down at 0.46% due to rising crude prices, rupee depreciation, elevated US Treasury yields — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/sensex-nifty50-today-stock-market-live-updates-29th-december-2026/article71865352.ece
- Source: Rupee edges closer to 94 against US dollar as oil prices, corporate demand weigh — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/forex/rupee-edges-closer-to-94-against-us-dollar-as-oil-prices-corporate-demand-weigh/article71868306.ece
- Source: Experts Question Trump’s Claim That Cuba Threatened U.S. Oil Refineries — OilPrice, 2026-12-29. https://oilprice.com/Latest-Energy-News/World-News/Experts-Question-Trumps-Claim-That-Cuba-Threatened-US-Oil-Refineries.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 5.48] dyn_yesbank_ns ↑
- dyn_yesbank_ns [EQUITIES]: last 21.16, z20 3.48, zc -0.08, resid-z -0.27 [quiet], 1d -0.19%, |z20|=3.48
- **Mechanism**: dyn_yesbank_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-01-23 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_indianb_ns (rho 0.449 via dyn_yesbank_ns, z -2.54, reacted); dyn_muthootfin_ns (rho 0.418 via dyn_yesbank_ns, z -0.35, quiet); dyn_idbi_ns (rho 0.4 via dyn_yesbank_ns, z -1.84, reacted); dyn_techm_ns (rho -0.394 via dyn_yesbank_ns, z -1.61, reacted); dyn_jiofin_bo (rho 0.373 via dyn_yesbank_ns, z -1.77, reacted)
- **India receivers**: dyn_indianb_ns (rho 0.449, z -2.54); dyn_muthootfin_ns (rho 0.418, z -0.35); dyn_idbi_ns (rho 0.4, z -1.84); dyn_techm_ns (rho -0.394, z -1.61)
- Source: Yes Bank shares slips after rally on SMFG stake reports — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/stock-markets/yes-bank-slips-after-rally-on-smfg-stake-reports/article71867645.ece
- Source: Japan's SMFG plans to raise stake in Yes Bank; open offer, fresh equity issue likely: Report. Shares up 18% in December — Mint Markets, 2026-12-28. https://www.livemint.com/market/stock-market-news/japans-smfg-plans-to-raise-stake-in-yes-bank-open-offer-fresh-equity-issue-likely-report-shares-up-18-in-december-11798452941983.html
- Source: Yes Bank rises as Japan's SMFG aims to increase stake — BusinessLine Mkts, 2026-12-28. https://www.thehindubusinessline.com/money-and-banking/yes-bank-rises-as-japans-smfg-aims-to-increase-stake/article71864027.ece
- Historical analogues: 2026-01-23 (d=0.0), 2025-08-04 (d=0.09), 2025-12-18 (d=0.15)

### [AMBER 4.61] fx · 3 series ↓
- eur_usd [FX]: last 1.07, z20 -1.29, zc -0.47, resid-z -0.30 [quiet], 1d -0.20%, 1y-pct=1
- gbp_usd [FX]: last 1.28, z20 -0.94, zc 0.13, resid-z 0.28 [quiet], 1d 0.05%, 1y-pct=2
- aud_usd [FX]: last 0.65, z20 -0.17, zc 0.18, resid-z 0.53 [quiet], 1d 0.09%, 1y-pct=4
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_havells_ns (rho -0.434 via aud_usd, z -1.8, reacted); dyn_coalindia_ns (rho -0.358 via gbp_usd, z -1.87, reacted)
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.595 vs aud_usd
- **India receivers**: dyn_havells_ns (rho -0.434, z -1.8); dyn_coalindia_ns (rho -0.358, z -1.87)
- Source: Euro set for worst year since 2015; yen on intervention watch — ET Markets, 2026-12-28. https://economictimes.indiatimes.com/markets/forex/euro-set-for-worst-year-since-2015-yen-on-intervention-watch/articleshow/137094842.cms
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: 360 ONE WAM, Divis Lab, KFin Tech shares: Top 3 stocks to buy; check ratings, target price, stop loss by Jay Thakkar — Mint Markets, 2026-12-29. https://www.livemint.com/market/stock-market-news/360-one-wam-divis-lab-kfin-tech-shares-top-3-stocks-to-buy-check-ratings-target-price-stop-loss-by-jay-thakkar-11798544773774.html
- Source: AI trade faces tougher test as investors seek winners beyond tech in 2027 — BusinessLine Mkts, 2026-12-29. https://www.thehindubusinessline.com/markets/ai-trade-faces-tougher-test-as-investors-seek-winners-beyond-tech-in-2027/article71868480.ece
- Source: U.S. strikes Cuba. Why tech stocks were already falling. — MarketWatch Top, 2026-12-28. https://www.marketwatch.com/story/u-s-strikes-cuba-why-tech-stocks-were-already-falling-04261818?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.31] usd_jpy ↑
- usd_jpy [FX]: last 162.73, z20 2.31, zc 1.28, resid-z 1.11 [quiet], 1d 0.51%, |z20|=2.31; 1y-pct=97
- **Mechanism**: usd_jpy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.581 via usd_jpy, z 0.04, quiet); dyn_idbi_ns (rho 0.421 via usd_jpy, z -1.84, reacted)
- Watch next: midcap_largecap_ratio (co-move) — not yet - watch; rho 0.581 vs usd_jpy
- **India receivers**: midcap_largecap_ratio (rho 0.581, z 0.04); dyn_idbi_ns (rho 0.421, z -1.84)
- Source: Strategists Downplay Intervention Threat Despite Yen Weakness — Mint Markets, 2026-12-29. https://www.livemint.com/market/strategists-downplay-intervention-threat-despite-yen-weakness-11798512353946.html
- Source: Dollar stands strong as strikes on Cuba lift safe-haven demand, yen lingers — ET Markets, 2026-12-29. https://economictimes.indiatimes.com/markets/forex/forex-news/dollar-stands-strong-as-strikes-on-cuba-lift-safe-haven-demand-yen-lingers/articleshow/137125621.cms
- Source: Euro set for worst year since 2015; yen on intervention watch — ET Markets, 2026-12-28. https://economictimes.indiatimes.com/markets/forex/euro-set-for-worst-year-since-2015-yen-on-intervention-watch/articleshow/137094842.cms
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-12 (d=0.0), 2025-07-30 (d=0.01)

## Watchlist (below surfacing floor)
commodities · 2 series ↓ (4.28), dyn_glo_pa ↑ (4.16), dyn_tatatech_ns ↓ (4.09), dyn_chkp ↑ (3.88), indices · 3 series ↑ (3.46), dyn_eternal_ns ↑ (3.01), dyn_motilalofs_bo ↑ (2.88), dyn_cartrade_ns ↓ (2.6), dyn_indianb_ns ↓ (2.54), nifty_fmcg ↓ (2.52), dyn_rc ↓ (2.5), dyn_coin ↓ (2.09)

## India macro
- nifty_50: 25223.3008 (1d -0.66%, z20 -2.37, flag amber)
- nifty_midcap_100: 60840.5508 (1d -0.20%, z20 -2.09, flag amber)
- usd_inr: 93.5725 (1d 0.79%, z20 3.51, flag red)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4121 (1d 0.46%, z20 0.04, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-3d · Kharif sowing data T-3d · IMD weekly rainfall T-6d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 61.0 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- INOXINDIA.NS (INOX INDIA LIMITED) score 60.5 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 58.7 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- INDIANB.NS (INDIAN BANK) score 37.4 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- TECHM.NS (TECH MAHINDRA LIMITED) score 30.3 — "Syrma SGS Technology among 6 stocks closing above VWAP"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 30.0 — "Syrma SGS Technology among 6 stocks closing above VWAP"
- TECH (Bio-Techne Corp) score 30.0 — "Syrma SGS Technology among 6 stocks closing above VWAP"
- CHKP (Check Point Software Technolog) score 29.8 — "US Markets: Best AI stock to buy in 2027 by Jefferies - It's neither Nvidia nor Anthropic;"
- BAC (Bank of America Corporation) score 28.3 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- HDB (HDFC Bank Limited) score 25.6 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 25.3 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- IDBI.NS (IDBI BANK LIMITED) score 25.2 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 25.2 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- 301077.SZ (CHINASTARS) score 22.3 — "US markets today: USA Rare Earth, MP Materials and other rare earth stocks jump after esca"
- OHI (Omega Healthcare Investors, In) score 19.9 — "Down 59% in 2026! Inox Wind shares fall 6% today on profit booking | What should investors"
- TGT (Target Corporation) score 19.6 — "US Markets: Best AI stock to buy in 2027 by Jefferies - It's neither Nvidia nor Anthropic;"
- BOND (PIMCO Active Bond Exchange-Tra) score 14.3 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 14.2 — "This Tata group stock falls over 5% today; what’s driving the decline? Experts weigh in"
- NVDA (NVIDIA Corporation) score 13.9 — "US Markets: Best AI stock to buy in 2027 by Jefferies - It's neither Nvidia nor Anthropic;"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 13.1 — "IndiGo shares edge up amid weather disruption, tax order"
- BLLN (BillionToOne, Inc.) score 12.9 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- COIN (Coinbase Global, Inc.) score 11.0 — "Saudi Prince Alwaleed’s Kingdom Holding sells $2 billion in global stocks, trims stakes in"
- GLO.PA (GL Events) score 10.1 — "Stock market tax revenue rises 8.4 times in 9 years, trade body seeks investor relief in B"
- LTH (Life Time Group Holdings, Inc.) score 8.7 — "Stock market tax revenue rises 8.4 times in 9 years, trade body seeks investor relief in B"
- TATASTEEL.BO (TATA STEEL LTD.) score 8.2 — "This Tata group stock falls over 5% today; what’s driving the decline? Experts weigh in"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 7.5 — "This Tata group stock falls over 5% today; what’s driving the decline? Experts weigh in"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 7.5 — "This Tata group stock falls over 5% today; what’s driving the decline? Experts weigh in"
- JUSTDIAL.BO (JUST DIAL LTD.) score 7.2 — "Singer Børns sells charming L.A. bungalow for $1.3 million, just 2 years after buying it"
- YESBANK.NS (YES BANK LIMITED) score 7.2 — "Union Bank of India eyes $1 billion infrastructure bond sale, bankers say"
- BZ=F (Brent Crude Oil Last Day Finan) score 7.1 — "PSU stock dividend alert: Last chance to buy stock today to qualify for  ₹3/share; record "
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.5 — "Adani Group steals the Dalal Street show, leaves Tata and Reliance behind in 2026"
- MOTILALOFS.BO (MOTILAL OSWAL FINANCIAL SERVIC) score 5.2 — "Motilal Oswal spots the next big winners for 2027! 10 stocks across 4 themes to buy"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 4.3 — "Tech Query: Tata Steel, Bharat Petroleum Corporation Limited (BPCL), Jaiprakash Power Vent"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 4.2 — "Tech Query: Tata Steel, Bharat Petroleum Corporation Limited (BPCL), Jaiprakash Power Vent"
- JIOFIN.BO (Jio Financial Services Limited) score 3.7 — "Global investors return to Indian financial stocks, favour banks over NBFCs: Nuvama"
- ETERNAL.NS (ETERNAL LIMITED) score 2.7 — "Tech picks: Eternal among 4 stocks to buy for healthy returns in short term"
- GOOGL (Google) score 2.7 — "Alphabet Stock: Why Google parent shares are under pressure"
- RC (Ready Capital Corporation) score 2.6 — "TRUMP: WE MAY GO ALL THE WAY IN CUBA TRUMP: CUBA IS READY TO COLLAPSE TRUMP: CUBA WILL BE "
- MU (Micron Technology, Inc.) score 2.1 — "US Markets today: Nasdaq Futures down 1%; Nvidia, Anthropic, Micron fall up to 4%; can Cub"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 1.9 — "Nvidia to overhaul compliance, says CEO Jensen Huang"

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