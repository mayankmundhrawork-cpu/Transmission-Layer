# Transmission Layer — board brief · 2026-12-18 17:41Z

data as of **2026-12-18** · 97 series · 6 red / 29 amber · 8 events surfaced (19 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.603, 7d in regime; vol-pct 0.5, breadth-off 0.706, Markov P(high-vol) 0.864)
- [INVERTED] **safe_haven_gold** — corr20 -0.35, corr60 -0.23, last shift 2026-10-28. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-01-29. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.58, corr60 0.23, last shift 2026-09-21. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.15, corr60 -0.0, last shift 2026-10-22. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.91, corr60 -0.89, last shift 2026-10-23. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.13, corr60 0.03, last shift 2026-10-15. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.08, corr60 0.01, last shift 2026-08-17. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.51, corr60 0.43, last shift 2026-10-28. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 0.0011141221380492894)
- **SETUP** hy_oas → usd_mxn: leads 1d (ccf 0.279, β 0.0734, p 0.00098); driver zc -2.36 → expected -0.34%. Type hit-rate 0.821 (n=1673).
- Track record · residual_reversion: hit-rate **0.502** (n=1189) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.821** (n=1673) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.556** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [AMBER 5.73] brent ↓
- brent [COMMODITIES]: last 88.07, z20 -0.73, zc -0.57, resid-z -0.52 [quiet], 1d -1.77%, 1-session move -1.77% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.455 via brent, z -1.52, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.751 vs brent, historically leads by 5d
- **India receivers**: dyn_jiofin_bo (rho -0.455, z -1.52)
- Source: Iran’s Escalation Threatens to Send Oil Prices Even Higher — OilPrice, 2026-12-18. https://oilprice.com/Energy/Crude-Oil/Irans-Escalation-Threatens-to-Send-Oil-Prices-Even-Higher.html
- Source: Angola’s Oil Production Dips Below Government Target — OilPrice, 2026-12-18. https://oilprice.com/Latest-Energy-News/World-News/Angolas-Oil-Production-Dips-Below-Government-Target.html
- Source: Why Cheaper Oil Won’t Bring Down Your Electricity Bill — OilPrice, 2026-12-18. https://oilprice.com/Energy/Energy-General/Why-Cheaper-Oil-Wont-Bring-Down-Your-Electricity-Bill.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 5.61] fx · 3 series ↓
- gbp_usd [FX]: last 1.28, z20 -2.29, zc 0.34, resid-z 0.70 [quiet], 1d 0.13%, |z20|=2.29; 1y-pct=0
- eur_usd [FX]: last 1.07, z20 -2.07, zc 0.26, resid-z 0.79 [quiet], 1d 0.12%, |z20|=2.07; 1y-pct=0
- aud_usd [FX]: last 0.65, z20 -1.37, zc 1.99, resid-z 3.26 [unexplained], 1d 1.28%, 1y-pct=1
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.503 vs aud_usd
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [AMBER 5.35] cross-asset · 6 series ↓
- dyn_coin [EQUITIES]: last 92.46, z20 -1.20, zc -0.09, resid-z -1.43 [quiet], 1d -0.44%, 1y-pct=1
- btc_usd [CRYPTO]: last 45628.67, z20 -0.85, zc 0.80, resid-z 0.56 [quiet], 1d 1.91%, 1y-pct=2
- ig_oas [RATES]: last 0.99, z20 0.66, zc -2.51, resid-z -1.13 [moved], 1d -3.88%, 1y-pct=97
- hy_oas [RATES]: last 3.71, z20 0.25, zc -2.36, resid-z -0.41 [priced], 1d -4.63%, 1y-pct=96
- eth_usd [CRYPTO]: last 1496.83, z20 -0.15, zc 1.04, resid-z 1.38 [quiet], 1d 4.29%, 1y-pct=4
- dyn_nvda [EQUITIES]: last 139.58, z20 -0.00, zc 0.24, resid-z -0.18 [quiet], 1d 1.31%, 1y-pct=4
- **Mechanism**: cross-asset · 6 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-03-31 (z-distance 0.85).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho -0.529 via ig_oas, z 0.63, quiet)
- Watch next: dyn_tsla (inverse) — not yet - watch; rho -0.665 vs hy_oas, historically leads by 2d
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.658 vs dyn_coin, historically leads by 1d
- Watch next: dyn_bac (co-move) — not yet - watch; rho 0.614 vs dyn_coin, historically leads by 2d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.597 vs dyn_coin, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.666 vs dyn_coin
- **India receivers**: midcap_largecap_ratio (rho -0.529, z 0.63)
- Source: Micron shares crash 11% after sales outlook fails to impress investors; why are Nvidia, AMD and other AI stocks falling? — Mint Markets, 2026-12-18. https://www.livemint.com/market/micron-shares-crash-11-after-sales-outlook-fails-to-impress-investors-why-are-nvidia-amd-and-other-ai-stocks-falling-11797608025612.html
- Source: Global markets face fresh risks in 2027 as investors underestimate Fed’s hawkish stance — BusinessLine Mkts, 2026-12-18. https://www.thehindubusinessline.com/markets/global-markets-face-fresh-risks-in-2027-as-investors-underestimate-feds-hawkish-stance/article71830050.ece
- Source: Micron Q1 results impact on US chip stocks: Nvidia, AMD, Intel fall up to 3%; what should investors watch ahead? — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/micron-q1-results-impact-on-us-chip-stocks-nvidia-amd-intel-fall-up-to-3-what-should-investors-watch-ahead-11797570844139.html
- Historical analogues: 2026-03-31 (d=0.85), 2025-10-23 (d=0.9), 2025-04-15 (d=0.98)

### [RED 5.0] dyn_tatatech_ns ↓
- dyn_tatatech_ns [EQUITIES]: last 676.25, z20 -3.00, zc -0.71, resid-z -0.53 [quiet], 1d -1.38%, |z20|=3.00
- **Mechanism**: dyn_tatatech_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.583 via dyn_tatatech_ns, z 0.58, quiet); dyn_jiofin_bo (rho 0.538 via dyn_tatatech_ns, z -1.52, reacted); dyn_indusindbk_bo (rho 0.485 via dyn_tatatech_ns, z 1.71, reacted); dyn_tataelxsi_ns (rho 0.464 via dyn_tatatech_ns, z -1.2, reacted); dyn_havells_ns (rho 0.446 via dyn_tatatech_ns, z -1.29, reacted)
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.583 vs dyn_tatatech_ns, historically leads by 3d
- **India receivers**: nifty_midcap_100 (rho 0.583, z 0.58); dyn_jiofin_bo (rho 0.538, z -1.52); dyn_indusindbk_bo (rho 0.485, z 1.71); dyn_tataelxsi_ns (rho 0.464, z -1.2)
- Source: Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Indian stock market's rebound? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/willing-to-pick-a-tata-group-stock-tata-motors-vs-tata-steel-which-stock-to-buy-amid-indian-stock-markets-rebound-11797495418314.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-12-26 (d=0.0), 2025-02-20 (d=0.02)

### [RED 4.88] dyn_inoxindia_ns ↑
- dyn_inoxindia_ns [EQUITIES]: last 2668.00, z20 2.88, zc -0.19, resid-z -0.45 [quiet], 1d -0.68%, |z20|=2.88; 1y-pct=99
- **Mechanism**: dyn_inoxindia_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.389 via dyn_inoxindia_ns, z 0.63, quiet)
- **India receivers**: midcap_largecap_ratio (rho 0.389, z 0.63)
- Source: Multibagger stock INOX India share price jumps 13%, hits 52-week high; will rally continue after 140% gains in 2026? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/multibagger-stock-inox-india-share-price-jumps-13-hits-52-week-high-will-rally-continue-after-140-gains-in-2026-11797490728570.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-18 (d=0.04), 2025-06-30 (d=0.07)

### [AMBER 4.65] indices · 2 series ↑
- nasdaq_100 [INDICES]: last 27733.41, z20 1.82, zc 0.50, resid-z 0.45 [quiet], 1d 1.19%, |z20|=1.82
- vix [INDICES]: last 17.89, z20 -1.51, zc -1.14, resid-z n/a [quiet], 1d -12.22%, |z20|=1.51
- **Mechanism**: indices · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-04 (z-distance 0.12).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: sp500 (co-move) — not yet - watch; rho 0.946 vs nasdaq_100, historically leads by 2d
- Watch next: dyn_nvda (co-move) — not yet - watch; rho 0.874 vs nasdaq_100, historically leads by 4d
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.772 vs nasdaq_100, historically leads by 2d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.746 vs nasdaq_100, historically leads by 2d
- Watch next: ig_oas (inverse) — not yet - watch; rho -0.646 vs nasdaq_100, historically leads by 1d
- Source: Stocks surge, Nasdaq jumps nearly 4% as tech rally heats up — Mint Markets, 2026-12-17. https://www.livemint.com/market/stocks-surge-nasdaq-jumps-nearly-4-as-tech-rally-heats-up-11797537541169.html
- Source: U.S. STOCKS EXTEND GAINS, NASDAQ <.IXIC> UP 4.00% — DeItaone, 2026-12-17. https://t.me/walter_bloomberg/39926
- Source: US Markets Today: Nasdaq rises 3%, Nvidia soars 10% as AI stocks extend Wall Street rally for 2nd day; Accenture Q1 out — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/us-markets-today-nasdaq-rises-3-nvidia-soars-10-as-ai-stocks-extend-wall-street-rally-for-2nd-day-accenture-q1-out-11797520843030.html
- Historical analogues: 2026-05-04 (d=0.12), 2025-10-23 (d=0.14), 2026-05-20 (d=0.14)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Accenture Q1 results impact: How Infosys, TCS, HCL Tech and other IT stocks reacted; here's what investors need to know — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/accenture-q1-results-impact-how-infosys-tcs-hcl-tech-and-other-it-stocks-reacted-heres-what-investors-need-to-know-11797567468948.html
- Source: Stocks to buy today: Pradip Halder bets on VA Tech Wabag, Kwality Wall's, Bluestone Jewellery, KRN Heat Exchanger — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/stocks-to-buy-today-pradip-halder-bets-on-va-tech-wabag-kwality-walls-bluestone-jewellery-krn-heat-exchanger-11797561194137.html
- Source: Stocks surge, Nasdaq jumps nearly 4% as tech rally heats up — Mint Markets, 2026-12-17. https://www.livemint.com/market/stocks-surge-nasdaq-jumps-nearly-4-as-tech-rally-heats-up-11797537541169.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.39] dyn_4417_t ↓
- dyn_4417_t [EQUITIES]: last 8400.00, z20 -2.39, zc 0.04, resid-z -0.43 [quiet], 1d 0.12%, |z20|=2.39
- **Mechanism**: dyn_4417_t ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_coalindia_ns (rho -0.398 via dyn_4417_t, z 0.62, quiet)
- **India receivers**: dyn_coalindia_ns (rho -0.398, z 0.62)
- Source: Nifty prediction for Monday, December 21: Experts see pullback towards 26,000; Lupin, L&T top stocks to buy — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/nifty-prediction-for-monday-december-21-experts-see-pullback-towards-26-000-lupin-l-t-top-stocks-to-buy-11797610327893.html
- Source: NSE vs BSE: Which exchange stock to buy after sharp rally, brokerage upgrades and fee changes? Experts decode, target — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/nse-vs-bse-which-exchange-stock-to-buy-after-sharp-rally-brokerage-upgrades-and-fee-changes-experts-decode-target-11797580673602.html
- Source: PVR Inox shares: Up 81% in 6 months - Can Avengers: Doomsday, Dune: Part Three, King fuel next rally? Experts decode — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/pvr-inox-shares-up-81-in-6-months-can-avengers-doomsday-dune-part-three-king-fuel-next-rally-experts-decode-11797516339276.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

## Watchlist (below surfacing floor)
commodities · 3 series ↓ (3.59), dyn_eternal_ns ↑ (3.55), dyn_jiofin_bo ↓ (3.52), dyn_muthootfin_ns ↓ (3.25), gold_silver_ratio ↓ (3.07), dyn_atherenerg_ns ↑ (2.78), dyn_bac ↓ (2.15), dyn_2545_tw ↓ (2.09), india_vix ↓ (1.96), dxy ↑ (1.79), sofr ↑ (1.7), usd_cny ↑ (1.69)

## India macro
- nifty_50: 25809.0508 (1d 0.58%, z20 0.15, flag none)
- nifty_midcap_100: 62391.1016 (1d 0.41%, z20 0.58, flag none)
- usd_inr: 92.2950 (1d 0.22%, z20 -0.83, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4174 (1d -0.17%, z20 0.63, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-0d · Kharif sowing data T-0d · IMD weekly rainfall T-3d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 95.3 — "Upcoming PSU IPOs in 2027: SECL, NLC India, IIFCL - Tentative timeline, issue size, divide"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 91.0 — "Upcoming PSU IPOs in 2027: SECL, NLC India, IIFCL - Tentative timeline, issue size, divide"
- INOXINDIA.NS (INOX INDIA LIMITED) score 90.9 — "Upcoming PSU IPOs in 2027: SECL, NLC India, IIFCL - Tentative timeline, issue size, divide"
- INDIANB.NS (INDIAN BANK) score 63.3 — "20 Stocks to watch, Dec 17: BSE, E2E Networks, ICICI Bank, Shalimar Paints, KEC Internatio"
- BAC (Bank of America Corporation) score 52.8 — "20 Stocks to watch, Dec 17: BSE, E2E Networks, ICICI Bank, Shalimar Paints, KEC Internatio"
- HDB (HDFC Bank Limited) score 49.5 — "20 Stocks to watch, Dec 17: BSE, E2E Networks, ICICI Bank, Shalimar Paints, KEC Internatio"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 47.9 — "20 Stocks to watch, Dec 17: BSE, E2E Networks, ICICI Bank, Shalimar Paints, KEC Internatio"
- IDBI.NS (IDBI BANK LIMITED) score 47.2 — "20 Stocks to watch, Dec 17: BSE, E2E Networks, ICICI Bank, Shalimar Paints, KEC Internatio"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 47.2 — "20 Stocks to watch, Dec 17: BSE, E2E Networks, ICICI Bank, Shalimar Paints, KEC Internatio"
- TGT (Target Corporation) score 39.0 — "Angola’s Oil Production Dips Below Government Target"
- TECHM.NS (TECH MAHINDRA LIMITED) score 37.9 — "Atomberg Technologies end 40% above IPO price, OYO clocks 13% listing gains"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 37.2 — "Atomberg Technologies end 40% above IPO price, OYO clocks 13% listing gains"
- TECH (Bio-Techne Corp) score 37.2 — "Atomberg Technologies end 40% above IPO price, OYO clocks 13% listing gains"
- CHKP (Check Point Software Technolog) score 36.2 — "US Markets Q1 Results Today: Carnival, Darden, Winnebago among 17 companies set to report "
- OHI (Omega Healthcare Investors, In) score 34.0 — "Micron shares crash 11% after sales outlook fails to impress investors; why are Nvidia, AM"
- BLLN (BillionToOne, Inc.) score 27.8 — "The Kremlin’s €7 Billion Disinformation Empire Is Growing"
- 301077.SZ (CHINASTARS) score 27.4 — "China-Bound Tankers Carrying 1.3 Million Barrels of Venezuelan Oil Make U-Turn"
- NVDA (NVIDIA Corporation) score 24.8 — "Micron shares crash 11% after sales outlook fails to impress investors; why are Nvidia, AM"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 23.0 — "Prices of agri commodities set to rise in 2027, but energy and metals rates may ease"
- LTH (Life Time Group Holdings, Inc.) score 20.5 — "Upcoming PSU IPOs in 2027: SECL, NLC India, IIFCL - Tentative timeline, issue size, divide"
- BOND (PIMCO Active Bond Exchange-Tra) score 18.6 — "India bonds end week flat as oil spike spooks bulls"
- COIN (Coinbase Global, Inc.) score 17.7 — "Global Market Today: Asian stocks gain on AI trade bounce, bonds drop"
- JIOFIN.BO (Jio Financial Services Limited) score 14.7 — "Celebrity endorsements in financial ads to require prior approval under Sebi's common code"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 12.4 — "L&T Finance stock up 247% in 5 yrs: ICICI Securities sees 39% upside in NBFC stock - Shoul"
- MU (Micron Technology, Inc.) score 11.2 — "Why Micron’s stock is sliding after earnings — and weighing down the broader AI trade"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 10.4 — "Nifty prediction for Monday, December 21: Experts see pullback towards 26,000; Lupin, L&T "
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 10.2 — "JENSEN HUANG EXIT ODDS COLLAPSE AS NVIDIA SURGES 12% Following Howard Lutnick's hearing, p"
- GLO.PA (GL Events) score 10.1 — "Iran’s Escalation Threatens to Send Oil Prices Even Higher"
- TATASTEEL.BO (TATA STEEL LTD.) score 9.2 — "Small-cap stock under  ₹100 Jai Balaji shares gain 31% in 2 days on  ₹10,000 cr Maharashtr"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 8.7 — "Adani Green, Adani Energy, Adani Enterprises shares: Group stocks soar up to 3.6% despite "
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 8.6 — "L&T Finance stock up 247% in 5 yrs: ICICI Securities sees 39% upside in NBFC stock - Shoul"
- JUSTDIAL.BO (JUST DIAL LTD.) score 8.6 — "Chip stocks just entered a new bull market. Here’s what history says could happen next."
- TATAELXSI.NS (TATA ELXSI LIMITED) score 6.7 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 6.7 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- TSLA (Tesla, Inc.) score 4.9 — "TESLA SEEKS DRIVERLESS VEHICLE TESTING PERMIT IN CALIFORNIA"
- BZ=F (Brent Crude Oil Last Day Finan) score 4.8 — "Multibagger Voltamp Transformers shares to be in focus after  ₹341 crore order win; stock "
- ACN (Accenture plc) score 4.1 — "Accenture Q1 results impact: How Infosys, TCS, HCL Tech and other IT stocks reacted; here'"
- INDIGOPNTS.NS (INDIGO PAINTS LIMITED) score 3.7 — "Sensex, Nifty slip after higher open; IndiGo falls 3.26%"
- ETERNAL.NS (ETERNAL LIMITED) score 2.3 — "HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock p"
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