# Transmission Layer — board brief · 2027-01-02 02:06Z

data as of **2027-01-02** · 97 series · 6 red / 34 amber · 8 events surfaced (29 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.66, 1d in regime; vol-pct 0.32, breadth-off 1.0, Markov P(high-vol) 0.055)
- [INVERTED] **safe_haven_gold** — corr20 -0.13, corr60 -0.23, contra nifty_50 corr20=0.38, last shift 2026-11-10. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.91, last shift 2026-11-06. Channel: monetary metals co-move; ratio extremes are rotations
- [VALID] **metal_copper_channel** — corr20 0.59, corr60 0.31, last shift 2026-09-23. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.05, corr60 -0.04, last shift 2026-10-26. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.89, corr60 -0.89, last shift 2026-11-04. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.05, corr60 0.06, last shift 2026-10-19. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.37, corr60 0.08, last shift 2026-10-30. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.4, corr60 0.39, last shift 2026-10-30. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **2 of 88** scanned series survive multiplicity control (effective p ≤ 1.3766765505351941e-14)
- **SETUP** dyn_bond → usd_jpy: leads 1d (ccf -0.384, β -0.6429, p 0.0); driver zc -4.13 → expected 0.902%. Type hit-rate 0.819 (n=1703).
- **SETUP** comex_copper → aud_usd: leads 1d (ccf 0.379, β 0.1041, p 0.0004); driver zc 4.71 → expected 1.052%. Type hit-rate 0.819 (n=1703).
- **SETUP** comex_silver → aud_usd: leads 1d (ccf 0.338, β 0.0688, p 0.0); driver zc 2.07 → expected 0.37%. Type hit-rate 0.819 (n=1703).
- **SETUP** comex_copper → usd_brl: leads 1d (ccf -0.313, β -0.1255, p 6e-05); driver zc 4.71 → expected -1.268%. Type hit-rate 0.819 (n=1703).
- **SETUP** comex_copper → usd_mxn: leads 1d (ccf -0.3, β -0.0814, p 0.00069); driver zc 4.71 → expected -0.823%. Type hit-rate 0.819 (n=1703).
- **SETUP** dyn_bond → gbp_usd: leads 1d (ccf 0.29, β 0.3788, p 0.0); driver zc -4.13 → expected -0.531%. Type hit-rate 0.819 (n=1703).
- **SETUP** comex_silver → usd_mxn: leads 1d (ccf -0.283, β -0.0569, p 0.0); driver zc 2.07 → expected -0.306%. Type hit-rate 0.819 (n=1703).
- Track record · residual_reversion: hit-rate **0.509** (n=1208) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.819** (n=1703) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 18.53] dyn_4417_t ↑
- dyn_4417_t [EQUITIES]: last 9090.00, z20 16.53, zc 2.31, resid-z 1.34 [moved], 1d 7.45%, |z20|=16.53; 1y-pct=100
- **Mechanism**: dyn_4417_t ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Stock market outlook 2027: Where to invest? Experts favour capex, defence, industrials and select consumption stocks — Mint Markets, 2027-01-01. https://www.livemint.com/market/stock-market-news/stock-market-outlook-2027-where-to-invest-experts-favour-capex-defence-industrials-and-select-consumption-stocks-11798805146628.html
- Source: Indian stock market in New Year 2027: Can Nifty 50 index break the 8-year 'January Jinx'? Here's what experts predict — Mint Markets, 2027-01-01. https://www.livemint.com/market/stock-market-news/indian-stock-market-in-new-year-2027-can-nifty-50-index-break-the-8-year-january-jinx-heres-what-experts-predict-11798798411495.html
- Source: Hindustan Copper vs Vedanta vs Hindalco Industries: Best copper stock to buy in new year 2027? Here's what experts say — Mint Markets, 2027-01-01. https://www.livemint.com/market/stock-market-news/hindustan-copper-vs-vedanta-vs-hindalco-industries-best-copper-stock-to-buy-in-new-year-2027-heres-what-experts-say-11798785594779.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [RED 7.05] comex_copper ↑
- comex_copper [COMMODITIES]: last 5.98, z20 5.05, zc 4.71, resid-z 7.80 [unexplained], 1d 10.11%, |z20|=5.05
- **Mechanism**: comex_copper ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.367 via comex_copper, z -1.56, reacted)
- Watch next: gold_silver_ratio (inverse) — not yet - watch; rho -0.751 vs comex_copper
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.725 vs comex_copper
- **India receivers**: nifty_metal (rho 0.367, z -1.56)
- Source: Explained: How Polycab, KEI and RR Kabel could face margin pressure as Trump’s 15% copper tariff sends prices soaring — Mint Markets, 2027-01-01. https://www.livemint.com/market/explained-how-polycab-kei-and-rr-kabel-could-face-margin-pressure-as-trump-s-15-copper-tariff-sends-prices-soaring-11798817586086.html
- Source: Hindustan Copper vs Vedanta vs Hindalco Industries: Best copper stock to buy in new year 2027? Here's what experts say — Mint Markets, 2027-01-01. https://www.livemint.com/market/stock-market-news/hindustan-copper-vs-vedanta-vs-hindalco-industries-best-copper-stock-to-buy-in-new-year-2027-heres-what-experts-say-11798785594779.html
- Source: RR Kabel shares rally 5% after Trump’s tariff order- Can copper rally revive the stock after 37% slump in 3 months? — Mint Markets, 2026-12-31. https://www.livemint.com/market/stock-market-news/rr-kabel-shares-rally-5-after-trump-s-tariff-order-can-copper-rally-revive-the-stock-after-37-slump-in-3-months-11798716510615.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-15 (d=0.01), 2025-08-28 (d=0.02)

### [RED 6.83] cross-asset · 2 series ↑
- dyn_bond [EQUITIES]: last 86.82, z20 -3.99, zc -4.13, resid-z -0.14 [priced], 1d -1.40%, |z20|=3.99; 1y-pct=2
- ust_30y [RATES]: last 5.47, z20 1.55, zc 0.22, resid-z 0.31 [quiet], 1d 0.18%, |z20|=1.55
- **Mechanism**: cross-asset · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wti (inverse) — not yet - watch; rho -0.557 vs dyn_bond, historically leads by 3d
- Watch next: hy_oas (co-move) — not yet - watch; rho 0.518 vs dyn_bond
- Source: The bond market is flashing a 5% warning for stocks and the economy ahead of 2027 — MarketWatch Top, 2026-12-31. https://www.marketwatch.com/story/the-bond-market-is-flashing-a-5-warning-for-stocks-and-the-economy-ahead-of-2027-5c24b740?mod=mw_rss_topstories
- Source: HSBC MF bets on earnings, bond income in 2027 — BusinessLine Mkts, 2026-12-31. https://www.thehindubusinessline.com/markets/hsbc-mf-bets-on-earnings-bond-income-in-2027/article71875946.ece
- Historical analogues: 2026-05-22 (d=0.0), 2026-04-01 (d=0.06), 2025-04-16 (d=0.08)

### [AMBER 5.78] fx · 3 series ↓
- eur_usd [FX]: last 1.05, z20 -2.46, zc -1.21, resid-z -0.82 [quiet], 1d -0.50%, |z20|=2.46; 1y-pct=0
- gbp_usd [FX]: last 1.27, z20 -1.68, zc -0.50, resid-z -0.62 [quiet], 1d -0.19%, |z20|=1.68; 1y-pct=0
- aud_usd [FX]: last 0.65, z20 -0.54, zc 0.19, resid-z -0.67 [quiet], 1d 0.09%, 1y-pct=2
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_havells_ns (rho -0.412 via aud_usd, z -1.16, reacted); eur_inr (rho 0.364 via eur_usd, z -0.73, quiet)
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.641 vs aud_usd
- **India receivers**: dyn_havells_ns (rho -0.412, z -1.16); eur_inr (rho 0.364, z -0.73)
- Source: CHINA CUTS U.S. DOLLAR WEIGHTING IN YUAN CURRENCY BASKET The euro overtakes the U.S. dollar as the largest currency in China's CFETS yuan basket, effective January 1, 2027. Currency weighting changes 🔸 Euro: 18.375% (17.862% prior) 🔸 U.S. dollar: 15.946% (18.307% prior) Other adjustments 🔸 Increased — DeItaone, 2027-01-01. https://t.me/walter_bloomberg/40122
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [RED 5.29] dxy ↑
- dxy [FX]: last 107.45, z20 2.29, zc 1.13, resid-z 0.19 [quiet], 1d 0.42%, 20d range extreme; |z20|=2.29; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_tataelxsi_ns (rho -0.47 via dxy, z -0.97, quiet); dyn_inoxindia_ns (rho -0.394 via dxy, z 0.41, quiet); dyn_cartrade_ns (rho 0.372 via dxy, z -1.14, reacted)
- **India receivers**: dyn_tataelxsi_ns (rho -0.47, z -0.97); dyn_inoxindia_ns (rho -0.394, z 0.41); dyn_cartrade_ns (rho 0.372, z -1.14)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [AMBER 5.25] brent ↑
- brent [COMMODITIES]: last 90.33, z20 0.25, zc 1.44, resid-z 1.42 [quiet], 1d 3.79%, 1-session move +3.79% ≥ 1.5%; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: brent ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wti (co-move) — not yet - watch; rho 0.814 vs brent, historically leads by 5d
- Source: Oil prices climb, bitcoin slides as U.S. and Israel launch new strikes on Iran — MarketWatch Top, 2027-01-02. https://www.marketwatch.com/story/oil-prices-climb-bitcoin-slides-as-u-s-and-israel-launch-new-strikes-on-iran-21184e67?mod=mw_rss_topstories
- Source: Mexico Bets Billions on Renewables After Years of Oil and Gas Dominance — OilPrice, 2027-01-01. https://oilprice.com/Alternative-Energy/Renewable-Energy/Mexico-Bets-Billions-on-Renewables-After-Years-of-Oil-and-Gas-Dominance.html
- Source: Pulse of the Street: Benchmarks end week flat as West Asia tensions push oil above $90 — Mint Markets, 2027-01-01. https://www.livemint.com/market/stock-market-news/pulse-of-the-street-benchmarks-end-week-flat-as-west-asia-tensions-push-oil-above-90-11798805836611.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 5.01] wti ↓
- wti [COMMODITIES]: last 80.87, z20 -0.01, zc 2.18, resid-z 2.13 [unexplained], 1d 5.91%, 1-session move +5.91% ≥ 1.5%
- **Mechanism**: wti ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: brent (co-move) — not yet - watch; rho 0.814 vs wti
- Source: Oil prices climb, bitcoin slides as U.S. and Israel launch new strikes on Iran — MarketWatch Top, 2027-01-02. https://www.marketwatch.com/story/oil-prices-climb-bitcoin-slides-as-u-s-and-israel-launch-new-strikes-on-iran-21184e67?mod=mw_rss_topstories
- Source: Mexico Bets Billions on Renewables After Years of Oil and Gas Dominance — OilPrice, 2027-01-01. https://oilprice.com/Alternative-Energy/Renewable-Energy/Mexico-Bets-Billions-on-Renewables-After-Years-of-Oil-and-Gas-Dominance.html
- Source: Pulse of the Street: Benchmarks end week flat as West Asia tensions push oil above $90 — Mint Markets, 2027-01-01. https://www.livemint.com/market/stock-market-news/pulse-of-the-street-benchmarks-end-week-flat-as-west-asia-tensions-push-oil-above-90-11798805836611.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-22 (d=0.01), 2025-04-29 (d=0.01)

### [RED 4.79] natgas ↓
- natgas [COMMODITIES]: last 2.69, z20 -2.79, zc -0.40, resid-z -1.12 [quiet], 1d -2.15%, |z20|=2.79
- **Mechanism**: natgas ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Petronet LNG invokes force majeure: Qatar supply uncertainty raises concerns over India's gas imports — Mint Markets, 2027-01-01. https://www.livemint.com/market/petronet-lng-invokes-force-majeure-qatar-supply-uncertainty-raises-concerns-over-indias-gas-imports-11798800995228.html
- Source: No communication from Qatar Energy on LNG supply from January: Petronet LNG — BusinessLine Mkts, 2026-12-31. https://www.thehindubusinessline.com/markets/commodities/no-communication-from-qatar-energy-on-lng-supply-from-january-petronet-lng/article71876911.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-23 (d=0.01), 2025-05-14 (d=0.02)

## Watchlist (below surfacing floor)
dyn_tech ↑ (4.5), cross-asset · 2 series ↓ (4.39), cross-asset · 2 series ↑ (4.31), dyn_cupid_ns ↓ (4.13), usd_inr ↑ (3.87), dyn_chkp ↑ (3.82), dyn_motilalofs_bo ↑ (3.63), dyn_301077_sz ↓ (3.6), cross-asset · 2 series ↓ (3.34), comex_gold ↓ (3.17), dyn_havells_ns ↓ (3.16), dyn_eternal_ns ↑ (3.12)

## India macro
- nifty_50: 25293.1504 (1d -0.07%, z20 -1.31, flag none)
- nifty_midcap_100: 60807.8984 (1d 0.03%, z20 -1.41, flag none)
- usd_inr: 93.5550 (1d -0.13%, z20 1.87, flag amber)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4041 (1d 0.10%, z20 -0.81, flag none)
- Next India prints: NSDL FPI flows T-2d · IMD weekly rainfall T-2d · AMFI SIP / MF flows T-6d · RBI Weekly Statistical Supplement T-6d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 62.8 — "US Treasury selloff drags India bonds to 2-month low"
- INOXINDIA.NS (INOX INDIA LIMITED) score 62.5 — "US Treasury selloff drags India bonds to 2-month low"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 61.8 — "US Treasury selloff drags India bonds to 2-month low"
- INDIANB.NS (INDIAN BANK) score 38.9 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- CHKP (Check Point Software Technolog) score 27.5 — "Dividend, buyback record date today, 1st January 2027: IRCTC, Kama Holdings; check details"
- TGT (Target Corporation) score 27.1 — "TRUMP DOES NOT RULE OUT SENDING GROUND TROOPS INTO CUBA Trump said “all options are open” "
- BAC (Bank of America Corporation) score 25.9 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- TECHM.NS (TECH MAHINDRA LIMITED) score 24.5 — "Stocks to buy in 2027! PL Capital selects Sona BLW, KEI Industries, 3 others as its top te"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 24.4 — "Stocks to buy in 2027! PL Capital selects Sona BLW, KEI Industries, 3 others as its top te"
- TECH (Bio-Techne Corp) score 24.4 — "Stocks to buy in 2027! PL Capital selects Sona BLW, KEI Industries, 3 others as its top te"
- HDB (HDFC Bank Limited) score 23.7 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 23.0 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- IDBI.NS (IDBI BANK LIMITED) score 23.0 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 23.0 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- OHI (Omega Healthcare Investors, In) score 22.9 — "Up to 480% returns: 10 SME IPOs that delivered bumper wealth to investors in 2026"
- 301077.SZ (CHINASTARS) score 22.2 — "NVDA $AMD $AVGO $ASML - NEW US CHIP CURBS ON CHINA SET TO BECOME LAW Sweeping US restricti"
- BOND (PIMCO Active Bond Exchange-Tra) score 16.3 — "US Treasury selloff drags India bonds to 2-month low"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 15.3 — "Stock market outlook 2027: Where to invest? Experts favour capex, defence, industrials and"
- YESBANK.NS (YES BANK LIMITED) score 15.1 — "‘This keeps me awake at night’: Could rogue AI agents empty my bank account and life savin"
- COIN (Coinbase Global, Inc.) score 12.9 — "BSE tops global IPO listings again"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 12.7 — "Top stocks to watch today: Cupid, Axis Bank, RVNL, Adani Energy shares in focus on Friday,"
- BLLN (BillionToOne, Inc.) score 12.3 — "RBI receives $166.88 billion under concessional foreign-exchange swap facility"
- BZ=F (Brent Crude Oil Last Day Finan) score 10.6 — "U.S. JOBLESS CLAIMS HOLD NEAR HISTORIC LOWS AT 188,000 Initial jobless claims rose by 6,00"
- NVDA (NVIDIA Corporation) score 9.8 — "US markets today: Nvidia, Broadcom to Anthropic – Which AI stocks ended 2026 with biggest "
- TATASTEEL.BO (TATA STEEL LTD.) score 9.5 — "SAIL vs Vedanta Iron & Steel vs JSW Steel vs Tata Steel vs Jindal Steel: Best steel stock "
- JIOFIN.BO (Jio Financial Services Limited) score 9.3 — "TRUMP PREDICTS RECORD-BREAKING U.S. ECONOMY IN 2027 NEW YEAR MESSAGE President Trump says "
- LTH (Life Time Group Holdings, Inc.) score 9.0 — "NVDA $MSFT $GOOGL $META - JEFFRIES CALLS FOR PAUSE IN ADVANCED AI DEVELOPMENT Incoming Hou"
- GLO.PA (GL Events) score 8.7 — "ANTHROPIC APOLOGIZES FOR SHARING USER DATA WITH THIRD-PARTY VENDOR Anthropic disclosed tha"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 7.9 — "SAIL vs Vedanta Iron & Steel vs JSW Steel vs Tata Steel vs Jindal Steel: Best steel stock "
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 7.9 — "SAIL vs Vedanta Iron & Steel vs JSW Steel vs Tata Steel vs Jindal Steel: Best steel stock "
- JUSTDIAL.BO (JUST DIAL LTD.) score 7.8 — "CHINA CUTS U.S. DOLLAR WEIGHTING IN YUAN CURRENCY BASKET The euro overtakes the U.S. dolla"
- MOTILALOFS.BO (MOTILAL OSWAL FINANCIAL SERVIC) score 7.2 — "Real estate stock: Why does Motilal Oswal see 49% upside in this Aditya Birla Group compan"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 7.0 — "Stock Market Highlights: Sensex falls 95 points, Nifty ends below 25,300 on 2027's 1st day"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.5 — "Bajaj Auto among 9 stocks showing White Marubozu Pattern. Do you own any?"
- CUPID.NS (CUPID LIMITED) score 5.9 — "Cupid shares: Up 7,600% in 5 years, multibagger stock crashes another 15% despite record Q"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 4.0 — "Sensex today | Stock Market Highlights: Sensex ends 635 pts down at 81,546, Nifty closes a"
- RVNL (GraniteShares 2x Long RIVN Dai) score 2.2 — "RVNL shares edge up, stay near 52-week low"
- ETERNAL.NS (ETERNAL LIMITED) score 2.1 — "Eternal among 5 stocks hitting 52-week low; slipped up to 11% in a month"
- THRC (Havana Roasters Coffee Compani) score 2.0 — "ARMED MILITARY VEHICLES SEEN AT HAVANA'S PLAZA DE LA REVOLUCION, WESTERN SUBURBS OF HAVANA"
- RC (Ready Capital Corporation) score 1.6 — "Want to work less but not ready to retire? Here’s how to make the shift."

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