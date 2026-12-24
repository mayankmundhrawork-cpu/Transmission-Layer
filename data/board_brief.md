# Transmission Layer — board brief · 2026-12-24 18:42Z

data as of **2026-12-24** · 97 series · 9 red / 34 amber · 8 events surfaced (31 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_ON** (score 0.333, 1d in regime; vol-pct 0.267, breadth-off 0.4, Markov P(high-vol) 0.11)
- [INVERTED] **safe_haven_gold** — corr20 -0.41, corr60 -0.24, last shift 2026-11-04. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-02-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.56, corr60 0.22, last shift 2026-09-25. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.06, corr60 -0.05, last shift 2026-10-28. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.89, last shift 2026-10-29. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.09, corr60 0.02, last shift 2026-10-14. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.35, corr60 0.07, last shift 2026-08-21. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.58, corr60 0.43, last shift 2026-10-27. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **3 of 88** scanned series survive multiplicity control (effective p ≤ 0.00048302054713555975)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.507** (n=1192) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.806** (n=2004) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.444** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 8.03] natgas ↓
- natgas [COMMODITIES]: last 3.12, z20 -3.03, zc -2.94, resid-z -3.49 [unexplained], 1d -11.91%, 1-session move -11.91% ≥ 5.0%; |z20|=3.03
- **Mechanism**: natgas ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: $320 Billion LNG Investment Boom Revives Oversupply Fears — OilPrice, 2026-12-23. https://oilprice.com/Energy/Natural-Gas/320-Billion-LNG-Investment-Boom-Revives-Oversupply-Fears.html
- Source: LNG Glut Pushed Back as Qatar’s Export Disruptions Drag Into 2027 — OilPrice, 2026-12-23. https://oilprice.com/Energy/Natural-Gas/LNG-Glut-Pushed-Back-as-Qatars-Export-Disruptions-Drag-Into-2027.html
- Source: European Gas Prices Jump as Two LNG Tankers Are Hit Near Hormuz — OilPrice, 2026-12-23. https://oilprice.com/Energy/Energy-General/European-Gas-Prices-Jump-as-Two-LNG-Tankers-Are-Hit-Near-Hormuz.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

### [RED 6.34] cross-asset · 4 series ↓
- nifty_midcap_100 [INDICES]: last 60914.30, z20 -2.68, zc -0.88, resid-z 0.27 [quiet], 1d -0.62%, |z20|=2.68
- nifty_metal [INDICES]: last 11404.35, z20 -1.85, zc -0.24, resid-z 0.56 [quiet], 1d -0.25%, |z20|=1.85
- dyn_jiofin_bo [EQUITIES]: last 202.75, z20 -1.81, zc -0.54, resid-z 0.14 [quiet], 1d -0.73%, 1y-pct=0
- dyn_muthootfin_ns [EQUITIES]: last 2479.00, z20 -0.65, zc 0.63, resid-z 1.12 [quiet], 1d 1.20%, 1y-pct=5
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-23 (z-distance 0.53).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_50 (rho 0.629 via nifty_midcap_100, z -2.93, reacted); nifty_fmcg (rho 0.605 via nifty_midcap_100, z -3.55, reacted); dyn_adanient_bo (rho 0.6 via dyn_jiofin_bo, z -1.61, reacted); dyn_tatatech_ns (rho 0.594 via nifty_midcap_100, z -2.42, reacted); dyn_bajfinance_ns (rho 0.555 via dyn_jiofin_bo, z -1.41, reacted)
- Watch next: comex_gold (co-move) — not yet - watch; rho 0.551 vs dyn_muthootfin_ns
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.534 vs dyn_muthootfin_ns
- **India receivers**: nifty_50 (rho 0.629, z -2.93); nifty_fmcg (rho 0.605, z -3.55); dyn_adanient_bo (rho 0.6, z -1.61); dyn_tatatech_ns (rho 0.594, z -2.42)
- Source: TVS Motor completes acquisition of 100% equity shares in STPL Trading and Services Pvt Ltd — BusinessLine Mkts, 2026-12-24. https://www.thehindubusinessline.com/markets/tvs-motor-completes-acquisition-of-100-equity-shares-in-stpl-trading-and-services-pvt-ltd/article71852730.ece
- Source: Gold financier stocks under pressure: Muthoot Finance, Manappuram, IIFL fall up to 35% in 2026; buy or sell? — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/gold-financier-stocks-under-pressure-muthoot-finance-manappuram-iifl-fall-up-to-35-in-2026-buy-or-sell-11798108776144.html
- Source: Muthoot FinCorp bond issue: Get fixed return of 9.10% annually, minimum investment  ₹1,000; check rating, maturity — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/muthoot-fincorp-bond-issue-get-fixed-return-of-9-10-annually-minimum-investment-rs-1-000-check-rating-maturity-11798095411918.html
- Historical analogues: 2025-12-23 (d=0.53), 2025-12-31 (d=0.69), 2025-07-02 (d=0.77)

### [AMBER 5.8] brent ↓
- brent [COMMODITIES]: last 87.73, z20 -0.80, zc -1.05, resid-z -1.20 [quiet], 1d -3.22%, 1-session move -3.22% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.444 via brent, z -1.81, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.755 vs brent, historically leads by 5d
- **India receivers**: dyn_jiofin_bo (rho -0.444, z -1.81)
- Source: Oil Gives Back War Premium After Tanker Attacks Spark Rally — OilPrice, 2026-12-24. https://oilprice.com/Energy/Oil-Prices/Oil-Gives-Back-War-Premium-After-Tanker-Attacks-Spark-Rally.html
- Source: Oil prices, corporate flows push rupee to sharpest weekly fall in sixteen — ET Markets, 2026-12-24. https://economictimes.indiatimes.com/markets/forex/forex-news/oil-prices-corporate-flows-push-rupee-to-sharpest-weekly-fall-in-sixteen/articleshow/137016101.cms
- Source: India bonds post first weekly loss in three on oil spike — ET Markets, 2026-12-24. https://economictimes.indiatimes.com/markets/bonds/india-bonds-post-first-weekly-loss-in-three-on-oil-spike/articleshow/137015550.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [RED 4.98] dyn_cartrade_ns ↓
- dyn_cartrade_ns [EQUITIES]: last 2331.00, z20 -4.98, zc -1.50, resid-z -1.28 [moved], 1d -4.95%, |z20|=4.98
- **Mechanism**: dyn_cartrade_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-13 (d=0.0), 2025-07-18 (d=0.01)

### [RED 4.93] nifty_50 ↓
- nifty_50 [INDICES]: last 25263.35, z20 -2.93, zc -1.51, resid-z -1.68 [unexplained], 1d -1.03%, |z20|=2.93
- **Mechanism**: nifty_50 ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-01-14 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_bajfinance_ns (rho 0.683 via nifty_50, z -1.41, reacted); nifty_midcap_100 (rho 0.629 via nifty_50, z -2.68, reacted); dyn_jiofin_bo (rho 0.626 via nifty_50, z -1.81, reacted); nifty_it (rho 0.595 via nifty_50, z -2.15, reacted); nifty_fmcg (rho 0.54 via nifty_50, z -3.55, reacted)
- Watch next: nikkei_225 (inverse) — not yet - watch; rho -0.515 vs nifty_50, historically leads by 2d
- Watch next: kospi (inverse) — not yet - watch; rho -0.593 vs nifty_50
- Watch next: taiwan_weighted (inverse) — not yet - watch; rho -0.54 vs nifty_50
- Watch next: dyn_eternal_ns (co-move) — not yet - watch; rho 0.505 vs nifty_50
- **India receivers**: dyn_bajfinance_ns (rho 0.683, z -1.41); nifty_midcap_100 (rho 0.629, z -2.68); dyn_jiofin_bo (rho 0.626, z -1.81); nifty_it (rho 0.595, z -2.15)
- Source: Metal company stocks outperform Nifty on better prospects — BusinessLine Mkts, 2026-12-24. https://www.thehindubusinessline.com/markets/metal-company-stocks-outperform-nifty-on-better-prospects/article71852433.ece
- Source: Beating all odds! Nifty Pharma rallies over 38% in 2026, emerges as top sectoral performer: Will the gains hold in 2027? — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/beating-all-odds-nifty-pharma-rallies-over-38-in-2026-emerges-as-top-sectoral-performer-will-the-gains-hold-in-2027-11798111395886.html
- Source: Nifty, Sensex fall 1% as selling hits IT, FMCG before Christmas — BusinessLine Mkts, 2026-12-24. https://www.thehindubusinessline.com/markets/nifty-sensex-fall-1-as-selling-hits-it-fmcg-before-christmas/article71852498.ece
- Historical analogues: 2026-01-14 (d=0.0), 2025-07-18 (d=0.05), 2025-01-27 (d=0.11)

### [AMBER 4.87] indices · 2 series ↑
- vix [INDICES]: last 14.82, z20 -2.04, zc -0.58, resid-z n/a [quiet], 1d -5.48%, |z20|=2.04
- nasdaq_100 [INDICES]: last 28011.60, z20 1.62, zc 0.26, resid-z -1.32 [quiet], 1d 0.53%, |z20|=1.62
- **Mechanism**: indices · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-04 (z-distance 0.12).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: russell_2000 (inverse) — not yet - watch; rho -0.853 vs vix, historically leads by 1d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.683 vs nasdaq_100, historically leads by 1d
- Watch next: dyn_nvda (inverse) — not yet - watch; rho -0.681 vs vix, historically leads by 4d
- Watch next: dow_jones (inverse) — not yet - watch; rho -0.787 vs vix
- Watch next: eth_usd (inverse) — not yet - watch; rho -0.582 vs vix, historically leads by 5d
- Source: US Markets: Xerox shares jump 172% in 6 sessions! What's behind this explosive rally in Nasdaq stock? Explained — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/us-markets-xerox-shares-pop-172-in-6-sessions-whats-behind-this-explosive-rally-in-nasdaq-listed-stock-explained-11798125384343.html
- Source: Stock market outlook today, Dec 24: Sensex, Nifty prediction-DJIA, S&P, NASDAQ, GIFT Nifty, Kospi, Nikkei, Taiwan cues — Mint Markets, 2026-12-24. https://www.livemint.com/market/stock-market-news/stock-market-outlook-today-dec-24-sensex-nifty-prediction-djia-s-p-nasdaq-gift-nifty-kospi-nikkei-taiwan-11798072657412.html
- Source: Stock market outlook today, Dec 23: Sensex, Nifty prediction-DJIA, S&P, NASDAQ, GIFT Nifty, Kospi, Nikkei, Taiwan cues — Mint Markets, 2026-12-23. https://www.livemint.com/market/stock-market-news/stock-market-outlook-today-dec-23-sensex-nifty-prediction-djia-s-p-nasdaq-gift-nifty-kospi-nikkei-taiwan-11797986657848.html
- Historical analogues: 2026-05-04 (d=0.12), 2025-10-23 (d=0.14), 2026-05-20 (d=0.14)

### [RED 4.76] dyn_glo_pa ↑
- dyn_glo_pa [EQUITIES]: last 30.95, z20 2.76, zc 0.19, resid-z -0.01 [quiet], 1d 0.49%, |z20|=2.76
- **Mechanism**: dyn_glo_pa ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_idbi_ns (rho -0.513 via dyn_glo_pa, z -1.91, reacted)
- **India receivers**: dyn_idbi_ns (rho -0.513, z -1.91)
- Source: ‘Jarring’ new forecast shows Social Security’s insolvency arriving even earlier in 2032, with deeper cuts — MarketWatch Top, 2026-12-23. https://www.marketwatch.com/story/social-security-could-run-out-of-money-sooner-than-expected-heres-how-much-your-monthly-check-could-get-cut-75aefee5?mod=mw_rss_topstories
- Source: Bitcoin could see more pain even after a 65% plunge — ET Markets, 2026-12-23. https://economictimes.indiatimes.com/markets/cryptocurrency/crypto-news/bitcoin-could-see-more-pain-even-after-a-65-plunge/articleshow/136966270.cms
- Source: Bitcoin bears see more pain even after a 65% plunge from peak — ET Markets, 2026-12-23. https://economictimes.indiatimes.com/markets/cryptocurrency/bitcoin-could-see-more-pain-even-after-a-65-plunge/articleshow/136966270.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-10-16 (d=0.01), 2025-09-04 (d=0.01)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: IT Q3 preview: Where Motilal Oswal sees growth, margin pressure and value in tech stocks — ET Markets, 2026-12-24. https://economictimes.indiatimes.com/markets/stocks/news/it-q3-preview-where-motilal-oswal-sees-growth-margin-pressure-and-value-in-tech-stocks/slideshow/137013751.cms
- Source: Global Market Today: Asian stocks gain on tech rebound, trade truce — ET Markets, 2026-12-24. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-gain-on-tech-rebound-trade-truce/articleshow/137000012.cms
- Source: Retailers are patenting tech that could use your data to set in-store prices — and takes it further online — MarketWatch Top, 2026-12-23. https://www.marketwatch.com/story/retailers-are-patenting-tech-that-could-use-your-data-to-set-in-store-prices-and-takes-it-further-online-de179efa?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

## Watchlist (below surfacing floor)
dyn_tatatech_ns ↓ (4.42), dyn_techm_ns ↓ (4.27), dyn_coalindia_ns ↓ (4.17), dyn_chkp ↑ (4.02), commodities · 2 series ↓ (3.67), indices · 3 series ↑ (3.62), nifty_fmcg ↓ (3.55), gold_silver_ratio ↓ (3.05), dyn_eternal_ns ↑ (2.89), dyn_boschltd_ns ↑ (2.79), dyn_motilalofs_bo ↑ (2.75), fx · 3 series ↓ (2.54)

## India macro
- nifty_50: 25263.3496 (1d -1.03%, z20 -2.93, flag red)
- nifty_midcap_100: 60914.3008 (1d -0.62%, z20 -2.68, flag red)
- usd_inr: 92.8270 (1d 0.08%, z20 1.20, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4112 (1d 0.41%, z20 -0.02, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-1d · Kharif sowing data T-1d · IMD weekly rainfall T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 76.9 — "From Wall Street to India: How AI cyberattack fears sparked a rally in paper stocks"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 73.7 — "From Wall Street to India: How AI cyberattack fears sparked a rally in paper stocks"
- INOXINDIA.NS (INOX INDIA LIMITED) score 73.7 — "From Wall Street to India: How AI cyberattack fears sparked a rally in paper stocks"
- INDIANB.NS (INDIAN BANK) score 46.3 — "Weak opening seen for Indian stocks ahead of holidays"
- BAC (Bank of America Corporation) score 38.2 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- HDB (HDFC Bank Limited) score 35.4 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- TECHM.NS (TECH MAHINDRA LIMITED) score 34.9 — "IT Q3 preview: Where Motilal Oswal sees growth, margin pressure and value in tech stocks"
- CHKP (Check Point Software Technolog) score 34.6 — "Stock split: Up to 1000% return in 3 yrs! 2 multibagger stocks to split before 2026 ends -"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 34.5 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- IDBI.NS (IDBI BANK LIMITED) score 34.3 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 34.3 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 34.0 — "IT Q3 preview: Where Motilal Oswal sees growth, margin pressure and value in tech stocks"
- TECH (Bio-Techne Corp) score 34.0 — "IT Q3 preview: Where Motilal Oswal sees growth, margin pressure and value in tech stocks"
- 301077.SZ (CHINASTARS) score 26.8 — "Secondary explosions risk after at least 2 killed in chemical plant blast in Shanxi, China"
- TGT (Target Corporation) score 25.5 — "500% return in 5 years: BEL bags  ₹1034 crore order in less than 2 weeks- Buy Navratna def"
- OHI (Omega Healthcare Investors, In) score 23.9 — "CDSL hits 20 crore demat accounts milestone; what does it mean for investors and should yo"
- NVDA (NVIDIA Corporation) score 20.6 — "How Nvidia tumbled from its perch as the world’s most valuable company — in one chart"
- BOND (PIMCO Active Bond Exchange-Tra) score 18.3 — "India's sovereign green bond market tops $10 bln, steady 'greenium' underscores investor d"
- LTH (Life Time Group Holdings, Inc.) score 17.3 — "Diesel drops below $5 a gallon for the first time since the summer, easing inflation fears"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 17.3 — "Syria’s Energy Comeback Threatens Russia’s Middle Eastern Ambitions"
- BLLN (BillionToOne, Inc.) score 15.6 — "RBI sells $23.8 billion net in spot forex market in October"
- COIN (Coinbase Global, Inc.) score 15.5 — "ER&D firm Quest Global files papers for ₹10,766-crore IPO"
- GLO.PA (GL Events) score 11.2 — "SEBI proposes wider automated trading curbs to prevent insider trading"
- JIOFIN.BO (Jio Financial Services Limited) score 9.8 — "TVS Motor completes acquisition of 100% equity shares in STPL Trading and Services Pvt Ltd"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 8.8 — "Quick Heal, TechD, TAC Infosec to eMudhra - 6 cybersecurity stocks to benefit as AI-cybera"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 8.6 — "Emkay’s top stock picks for 2027: HDFC Bank, Adani Ports, 9 others with up to 37% upside p"
- TATASTEEL.BO (TATA STEEL LTD.) score 7.3 — "Can Tata Capital’s diversified book cushion it against headwinds?"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 7.0 — "Gold financier stocks under pressure: Muthoot Finance, Manappuram, IIFL fall up to 35% in "
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 6.5 — "Muthoot FinCorp bond issue: Get fixed return of 9.10% annually, minimum investment  ₹1,000"
- JUSTDIAL.BO (JUST DIAL LTD.) score 5.7 — "‘I’m no Warren Buffett’: I just sold a property for $2.5 million. How do I replace the $15"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 5.7 — "Nvidia to overhaul compliance, says CEO Jensen Huang"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.6 — "Secondary explosions risk after at least 2 killed in chemical plant blast in Shanxi, China"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 5.4 — "Can Tata Capital’s diversified book cushion it against headwinds?"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 5.4 — "Can Tata Capital’s diversified book cushion it against headwinds?"
- MOTILALOFS.BO (MOTILAL OSWAL FINANCIAL SERVIC) score 4.2 — "IT Q3 preview: Where Motilal Oswal sees growth, margin pressure and value in tech stocks"
- MU (Micron Technology, Inc.) score 3.8 — "Dow Jones Highlights: US stocks extend rally for third day as Micron drags on chipmakers"
- JEF (Jefferies Financial Group Inc.) score 2.7 — "Stock to buy: Down 11% in 3 months, AU Small Finance Bank is Jefferies' preferred midcap b"
- BOSCHLTD.NS (BOSCH LIMITED) score 2.5 — "Bosch among 3 stocks closed crossing above VWAP. Do you own any?"
- ETERNAL.NS (ETERNAL LIMITED) score 2.2 — "Eternal among 3 stocks flashing White Marubozu pattern"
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