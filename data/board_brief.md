# Transmission Layer — board brief · 2026-12-19 00:45Z

data as of **2026-12-19** · 97 series · 6 red / 27 amber · 8 events surfaced (20 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.571, 1d in regime; vol-pct 0.437, breadth-off 0.706, Markov P(high-vol) 0.884)
- [INVERTED] **safe_haven_gold** — corr20 -0.35, corr60 -0.23, last shift 2026-10-29. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.96, corr60 0.91, last shift 2026-01-30. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.58, corr60 0.23, last shift 2026-09-22. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.15, corr60 -0.0, last shift 2026-10-23. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.91, corr60 -0.89, last shift 2026-10-26. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.11, corr60 0.03, last shift 2026-10-16. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.19, corr60 0.04, last shift 2026-08-11. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.51, corr60 0.43, last shift 2026-10-29. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 6.891526823005201e-05)
- **SETUP** ust_2y → usd_jpy: leads 1d (ccf 0.493, β 0.2067, p 0.0); driver zc 1.62 → expected 0.439%. Type hit-rate 0.817 (n=1709).
- **SETUP** ust_10y → usd_jpy: leads 1d (ccf 0.448, β 0.2287, p 0.0); driver zc 1.63 → expected 0.42%. Type hit-rate 0.817 (n=1709).
- **SETUP** dyn_tsla → taiwan_weighted: leads 1d (ccf 0.376, β 0.1824, p 0.0); driver zc 1.55 → expected 0.844%. Type hit-rate 0.817 (n=1709).
- **SETUP** hy_oas → usd_mxn: leads 1d (ccf 0.282, β 0.075, p 0.00102); driver zc -2.33 → expected -0.347%. Type hit-rate 0.817 (n=1709).
- Track record · residual_reversion: hit-rate **0.502** (n=1188) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.817** (n=1709) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [AMBER 5.68] brent ↓
- brent [COMMODITIES]: last 88.23, z20 -0.68, zc -0.51, resid-z -0.35 [quiet], 1d -1.59%, 1-session move -1.59% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.458 via brent, z -1.52, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.751 vs brent, historically leads by 5d
- **India receivers**: dyn_jiofin_bo (rho -0.458, z -1.52)
- Source: Trump: In 2 more weeks, Iran will have no more oil — DeItaone, 2026-12-18. https://t.me/walter_bloomberg/39983
- Source: Houthis Claim Attacks on Two Saudi Oil Refineries — OilPrice, 2026-12-18. https://oilprice.com/Latest-Energy-News/World-News/Houthis-Claim-Attacks-on-Two-Saudi-Oil-Refineries.html
- Source: U.S. Oil Drilling Continues to Increase — OilPrice, 2026-12-18. https://oilprice.com/Energy/Crude-Oil/US-Oil-Drilling-Continues-to-Increase.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 5.67] fx · 3 series ↓
- gbp_usd [FX]: last 1.28, z20 -2.36, zc 0.19, resid-z 0.55 [quiet], 1d 0.08%, |z20|=2.36; 1y-pct=0
- eur_usd [FX]: last 1.07, z20 -2.23, zc -0.01, resid-z 0.41 [quiet], 1d -0.00%, |z20|=2.23; 1y-pct=0
- aud_usd [FX]: last 0.65, z20 -1.53, zc 1.68, resid-z 2.87 [unexplained], 1d 1.10%, |z20|=1.53; 1y-pct=1
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.511 vs aud_usd
- Source: EURO LAST DOWN 0.50% AT $1.0673 — DeItaone, 2026-12-18. https://t.me/walter_bloomberg/39963
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [AMBER 5.28] cross-asset · 3 series ↑
- nasdaq_100 [INDICES]: last 27829.19, z20 1.97, zc 0.65, resid-z -0.32 [quiet], 1d 1.54%, |z20|=1.97
- vix [INDICES]: last 17.39, z20 -1.64, zc -1.37, resid-z n/a [quiet], 1d -14.67%, |z20|=1.64
- dyn_nvda [EQUITIES]: last 141.23, z20 0.12, zc 0.47, resid-z 2.30 [unexplained], 1d 2.51%, 1y-pct=4
- **Mechanism**: cross-asset · 3 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-04 (z-distance 0.1).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: sp500 (co-move) — not yet - watch; rho 0.947 vs nasdaq_100, historically leads by 2d
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.779 vs nasdaq_100, historically leads by 2d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.748 vs nasdaq_100, historically leads by 2d
- Watch next: eth_usd (co-move) — not yet - watch; rho 0.654 vs nasdaq_100, historically leads by 5d
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.849 vs nasdaq_100
- Source: TRUMP: SPEAK WITH NVIDIA'S HUANG THROUGH REPRESENTATIVES — DeItaone, 2026-12-18. https://t.me/walter_bloomberg/39982
- Source: How Nvidia’s stock faded from the market’s hottest AI trade to one of its biggest laggards — MarketWatch Top, 2026-12-18. https://www.marketwatch.com/story/how-nvidias-stock-faded-from-the-markets-hottest-ai-trade-to-one-of-its-biggest-laggards-120e2d34?mod=mw_rss_topstories
- Source: NVDA - NVIDIA BOARD ADMITS IT HAD NO CLEAR REPLACEMENT FOR JENSEN HUANG Nvidia's board told Congress it reinstated CEO Jensen Huang because it lacked an obvious successor and feared for the company's future without him, according to The New York Times. The board disclosed discussions with Treasury S — DeItaone, 2026-12-18. https://t.me/walter_bloomberg/39975
- Historical analogues: 2026-05-04 (d=0.1), 2025-04-24 (d=0.27), 2025-08-28 (d=0.32)

### [RED 5.0] dyn_tatatech_ns ↓
- dyn_tatatech_ns [EQUITIES]: last 676.25, z20 -3.00, zc -0.71, resid-z -0.50 [quiet], 1d -1.38%, |z20|=3.00
- **Mechanism**: dyn_tatatech_ns ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.582 via dyn_tatatech_ns, z 0.58, quiet); dyn_jiofin_bo (rho 0.537 via dyn_tatatech_ns, z -1.52, reacted); dyn_indusindbk_bo (rho 0.487 via dyn_tatatech_ns, z 1.71, reacted); dyn_tataelxsi_ns (rho 0.463 via dyn_tatatech_ns, z -1.2, reacted); dyn_havells_ns (rho 0.448 via dyn_tatatech_ns, z -1.29, reacted)
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.582 vs dyn_tatatech_ns, historically leads by 3d
- **India receivers**: nifty_midcap_100 (rho 0.582, z 0.58); dyn_jiofin_bo (rho 0.537, z -1.52); dyn_indusindbk_bo (rho 0.487, z 1.71); dyn_tataelxsi_ns (rho 0.463, z -1.2)
- Source: Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Indian stock market's rebound? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/willing-to-pick-a-tata-group-stock-tata-motors-vs-tata-steel-which-stock-to-buy-amid-indian-stock-markets-rebound-11797495418314.html
- Historical analogues: 2026-07-10 (d=0.0), 2025-12-26 (d=0.0), 2025-02-20 (d=0.02)

### [RED 4.88] dyn_inoxindia_ns ↑
- dyn_inoxindia_ns [EQUITIES]: last 2668.00, z20 2.88, zc -0.19, resid-z -0.47 [quiet], 1d -0.68%, |z20|=2.88; 1y-pct=99
- **Mechanism**: dyn_inoxindia_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.391 via dyn_inoxindia_ns, z 0.64, quiet)
- **India receivers**: midcap_largecap_ratio (rho 0.391, z 0.64)
- Source: Multibagger stock INOX India share price jumps 13%, hits 52-week high; will rally continue after 140% gains in 2026? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/multibagger-stock-inox-india-share-price-jumps-13-hits-52-week-high-will-rally-continue-after-140-gains-in-2026-11797490728570.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-18 (d=0.04), 2025-06-30 (d=0.07)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: GAVEKAL CEO WARNS AI BOOM IS OVER, TECH FACES TOUGH 2027 Louis-Vincent Gave, CEO of Gavekal Research, believes the AI capital expenditure boom has reached its limit, warning that the industry's financing model is becoming increasingly unsustainable. In an interview with The Market NZZ, Gave outlined — DeItaone, 2026-12-18. https://t.me/walter_bloomberg/39961
- Source: Accenture Q1 results impact: How Infosys, TCS, HCL Tech and other IT stocks reacted; here's what investors need to know — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/accenture-q1-results-impact-how-infosys-tcs-hcl-tech-and-other-it-stocks-reacted-heres-what-investors-need-to-know-11797567468948.html
- Source: Stocks to buy today: Pradip Halder bets on VA Tech Wabag, Kwality Wall's, Bluestone Jewellery, KRN Heat Exchanger — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/stocks-to-buy-today-pradip-halder-bets-on-va-tech-wabag-kwality-walls-bluestone-jewellery-krn-heat-exchanger-11797561194137.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

### [AMBER 4.39] dyn_4417_t ↓
- dyn_4417_t [EQUITIES]: last 8400.00, z20 -2.39, zc 0.04, resid-z -0.58 [quiet], 1d 0.12%, |z20|=2.39
- **Mechanism**: dyn_4417_t ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Nifty prediction for Monday, December 21: Experts see pullback towards 26,000; Lupin, L&T top stocks to buy — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/nifty-prediction-for-monday-december-21-experts-see-pullback-towards-26-000-lupin-l-t-top-stocks-to-buy-11797610327893.html
- Source: NSE vs BSE: Which exchange stock to buy after sharp rally, brokerage upgrades and fee changes? Experts decode, target — Mint Markets, 2026-12-18. https://www.livemint.com/market/stock-market-news/nse-vs-bse-which-exchange-stock-to-buy-after-sharp-rally-brokerage-upgrades-and-fee-changes-experts-decode-target-11797580673602.html
- Source: PVR Inox shares: Up 81% in 6 months - Can Avengers: Doomsday, Dune: Part Three, King fuel next rally? Experts decode — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/pvr-inox-shares-up-81-in-6-months-can-avengers-doomsday-dune-part-three-king-fuel-next-rally-experts-decode-11797516339276.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [AMBER 3.85] cross-asset · 2 series ↓
- dyn_coin [EQUITIES]: last 93.68, z20 -1.02, zc 0.18, resid-z -0.51 [quiet], 1d 0.87%, 1y-pct=2
- btc_usd [CRYPTO]: last 46200.36, z20 -0.68, zc 0.36, resid-z 0.63 [quiet], 1d 0.89%, 1y-pct=3
- **Mechanism**: cross-asset · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-04-03 (z-distance 0.07).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_karurvysya_ns (rho 0.352 via btc_usd, z -0.71, quiet)
- Watch next: russell_2000 (co-move) — not yet - watch; rho 0.661 vs dyn_coin, historically leads by 1d
- Watch next: dyn_bac (co-move) — not yet - watch; rho 0.618 vs dyn_coin, historically leads by 2d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.604 vs dyn_coin, historically leads by 2d
- Watch next: sp500 (co-move) — not yet - watch; rho 0.675 vs dyn_coin
- Watch next: eth_usd (co-move) — not yet - watch; rho 0.664 vs dyn_coin
- **India receivers**: dyn_karurvysya_ns (rho 0.352, z -0.71)
- Source: Global markets face fresh risks in 2027 as investors underestimate Fed’s hawkish stance — BusinessLine Mkts, 2026-12-18. https://www.thehindubusinessline.com/markets/global-markets-face-fresh-risks-in-2027-as-investors-underestimate-feds-hawkish-stance/article71830050.ece
- Source: Global Market Today: Asian stocks gain on AI trade bounce, bonds drop — ET Markets, 2026-12-18. https://economictimes.indiatimes.com/markets/us-stocks/news/global-market-today-asian-stocks-gain-on-ai-trade-bounce-bonds-drop/articleshow/136836527.cms
- Source: Global seaborne diesel exports recovered in October — EIA Today in Energy, 2026-12-17. https://www.eia.gov/todayinenergy/detail.php?id=68624
- Historical analogues: 2025-04-03 (d=0.07), 2025-08-08 (d=0.21), 2025-12-29 (d=0.23)

## Watchlist (below surfacing floor)
dyn_eternal_ns ↑ (3.55), dyn_jiofin_bo ↓ (3.52), dyn_muthootfin_ns ↓ (3.25), gold_silver_ratio ↓ (3.11), commodities · 2 series ↓ (2.96), dyn_atherenerg_ns ↑ (2.78), dyn_bac ↓ (2.27), dyn_2545_tw ↓ (2.09), india_vix ↓ (1.96), dxy ↑ (1.94), usd_cny ↑ (1.77), usd_mxn ↑ (1.72)

## India macro
- nifty_50: 25808.0996 (1d 0.58%, z20 0.14, flag none)
- nifty_midcap_100: 62391.1016 (1d 0.41%, z20 0.58, flag none)
- usd_inr: 92.2950 (1d 0.22%, z20 -0.83, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4175 (1d -0.16%, z20 0.64, flag none)
- Next India prints: NSDL FPI flows T-2d · IMD weekly rainfall T-2d · RBI Weekly Statistical Supplement T-6d · Kharif sowing data T-6d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 89.0 — "Upcoming PSU IPOs in 2027: SECL, NLC India, IIFCL - Tentative timeline, issue size, divide"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 85.0 — "Upcoming PSU IPOs in 2027: SECL, NLC India, IIFCL - Tentative timeline, issue size, divide"
- INOXINDIA.NS (INOX INDIA LIMITED) score 85.0 — "Upcoming PSU IPOs in 2027: SECL, NLC India, IIFCL - Tentative timeline, issue size, divide"
- INDIANB.NS (INDIAN BANK) score 61.0 — "Kotak Mahindra Bank gets RBI nod to acquire up to 9.99% stake in IndusInd Bank"
- BAC (Bank of America Corporation) score 51.3 — "Kotak Mahindra Bank gets RBI nod to acquire up to 9.99% stake in IndusInd Bank"
- HDB (HDFC Bank Limited) score 48.2 — "Kotak Mahindra Bank gets RBI nod to acquire up to 9.99% stake in IndusInd Bank"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 46.7 — "Kotak Mahindra Bank gets RBI nod to acquire up to 9.99% stake in IndusInd Bank"
- IDBI.NS (IDBI BANK LIMITED) score 46.0 — "Kotak Mahindra Bank gets RBI nod to acquire up to 9.99% stake in IndusInd Bank"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 46.0 — "Kotak Mahindra Bank gets RBI nod to acquire up to 9.99% stake in IndusInd Bank"
- TGT (Target Corporation) score 38.4 — "NVDA - U.S. EXPANDS AI CHIP BLACKLIST, TARGETING MEGASPEED The Trump administration has bl"
- TECHM.NS (TECH MAHINDRA LIMITED) score 37.3 — "GAVEKAL CEO WARNS AI BOOM IS OVER, TECH FACES TOUGH 2027 Louis-Vincent Gave, CEO of Gaveka"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 35.7 — "GAVEKAL CEO WARNS AI BOOM IS OVER, TECH FACES TOUGH 2027 Louis-Vincent Gave, CEO of Gaveka"
- TECH (Bio-Techne Corp) score 35.7 — "GAVEKAL CEO WARNS AI BOOM IS OVER, TECH FACES TOUGH 2027 Louis-Vincent Gave, CEO of Gaveka"
- CHKP (Check Point Software Technolog) score 33.8 — "US Markets Q1 Results Today: Carnival, Darden, Winnebago among 17 companies set to report "
- OHI (Omega Healthcare Investors, In) score 32.7 — "Gold set for second weekly fall as hawkish Fed keeps investors wary"
- 301077.SZ (CHINASTARS) score 28.5 — "NVDA - U.S. EXPANDS AI CHIP BLACKLIST, TARGETING MEGASPEED The Trump administration has bl"
- NVDA (NVIDIA Corporation) score 28.1 — "TRUMP: SPEAK WITH NVIDIA'S HUANG THROUGH REPRESENTATIVES"
- BLLN (BillionToOne, Inc.) score 26.0 — "The Kremlin’s €7 Billion Disinformation Empire Is Growing"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 22.5 — "The Question Man’s Uncomfortable Truths About the Future of Energy"
- LTH (Life Time Group Holdings, Inc.) score 22.1 — "CBOE VOLATILITY INDEX DROPS BELOW 20 POINTS FOR THE FIRST TIME SINCE DEC 10"
- BOND (PIMCO Active Bond Exchange-Tra) score 17.3 — "India bonds end week flat as oil spike spooks bulls"
- COIN (Coinbase Global, Inc.) score 16.5 — "Global Market Today: Asian stocks gain on AI trade bounce, bonds drop"
- JIOFIN.BO (Jio Financial Services Limited) score 15.7 — "MSFT - MICROSOFT ACCELERATES POST-QUANTUM ENCRYPTION DEADLINE BY TWO YEARS Microsoft is ac"
- MU (Micron Technology, Inc.) score 14.4 — "Dow Jones Highlights: US stocks extend rally for third day as Micron drags on chipmakers"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 12.4 — "TRUMP: SPEAK WITH NVIDIA'S HUANG THROUGH REPRESENTATIVES"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 11.6 — "L&T Finance stock up 247% in 5 yrs: ICICI Securities sees 39% upside in NBFC stock - Shoul"
- GLO.PA (GL Events) score 11.4 — "SPY $QQQ - RECORD $7.6 TRILLION OPTIONS EXPIRATION MEETS MAJOR INDEX REBALANCES Wall Stree"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.7 — "Nifty prediction for Monday, December 21: Experts see pullback towards 26,000; Lupin, L&T "
- TATASTEEL.BO (TATA STEEL LTD.) score 8.6 — "Small-cap stock under  ₹100 Jai Balaji shares gain 31% in 2 days on  ₹10,000 cr Maharashtr"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 8.1 — "Adani Green, Adani Energy, Adani Enterprises shares: Group stocks soar up to 3.6% despite "
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 8.1 — "L&T Finance stock up 247% in 5 yrs: ICICI Securities sees 39% upside in NBFC stock - Shoul"
- JUSTDIAL.BO (JUST DIAL LTD.) score 8.0 — "Chip stocks just entered a new bull market. Here’s what history says could happen next."
- BZ=F (Brent Crude Oil Last Day Finan) score 6.4 — "EURO LAST DOWN 0.50% AT $1.0673"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 6.3 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 6.3 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- TSLA (Tesla, Inc.) score 4.5 — "TESLA SEEKS DRIVERLESS VEHICLE TESTING PERMIT IN CALIFORNIA"
- ACN (Accenture plc) score 3.8 — "Accenture Q1 results impact: How Infosys, TCS, HCL Tech and other IT stocks reacted; here'"
- INDIGOPNTS.NS (INDIGO PAINTS LIMITED) score 3.5 — "Sensex, Nifty slip after higher open; IndiGo falls 3.26%"
- ETERNAL.NS (ETERNAL LIMITED) score 2.2 — "HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock p"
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