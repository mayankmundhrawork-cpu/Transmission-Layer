# Transmission Layer — board brief · 2026-12-03 07:02Z

data as of **2026-12-03** · 97 series · 8 red / 33 amber · 8 events surfaced (29 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.632, 1d in regime; vol-pct 0.638, breadth-off 0.625, Markov P(high-vol) 0.03)
- [WEAK] **safe_haven_gold** — corr20 -0.18, corr60 -0.27, last shift 2026-09-10. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.93, corr60 0.88, last shift 2026-02-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.49, corr60 0.22, last shift 2026-09-25. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.08, corr60 0.01, last shift 2026-08-27. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-09-29. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.14, corr60 0.06, last shift 2026-10-14. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.15, corr60 -0.03, last shift 2026-08-14. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.38, corr60 0.38, last shift 2026-10-13. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **0 of 88** scanned series survive multiplicity control (effective p ≤ None)
- **SETUP** ust_2y → usd_jpy: leads 1d (ccf 0.487, β 0.2082, p 0.0); driver zc 1.55 → expected 0.439%. Type hit-rate 0.822 (n=1620).
- **SETUP** ust_10y → usd_jpy: leads 1d (ccf 0.462, β 0.2391, p 0.0); driver zc 2.36 → expected 0.63%. Type hit-rate 0.822 (n=1620).
- **SETUP** btc_usd → aud_usd: leads 1d (ccf 0.331, β 0.076, p 0.0); driver zc -2.61 → expected -0.379%. Type hit-rate 0.822 (n=1620).
- **SETUP** btc_usd → usd_mxn: leads 1d (ccf -0.321, β -0.0768, p 0.0); driver zc -2.61 → expected 0.383%. Type hit-rate 0.822 (n=1620).
- **SETUP** btc_usd → asx_200: leads 1d (ccf 0.315, β 0.0979, p 0.0); driver zc -2.61 → expected -0.487%. Type hit-rate 0.822 (n=1620).
- Track record · residual_reversion: hit-rate **0.508** (n=1161) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.822** (n=1620) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.529** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [AMBER 5.66] brent ↓
- brent [COMMODITIES]: last 92.21, z20 -0.66, zc -1.25, resid-z 0.27 [quiet], 1d -3.27%, 1-session move -3.27% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_inoxindia_ns (rho -0.449 via brent, z 1.54, reacted)
- Watch next: wti (co-move) — not yet - watch; rho 0.602 vs brent, historically leads by 5d
- Watch next: dyn_gs (inverse) — not yet - watch; rho -0.504 vs brent
- **India receivers**: dyn_inoxindia_ns (rho -0.449, z 1.54)
- Source: Oil Prices Edge Lower Despite Mounting Middle East Supply Risks — OilPrice, 2026-12-03. https://oilprice.com/Latest-Energy-News/World-News/Oil-Prices-Edge-Lower-Despite-Mounting-Middle-East-Supply-Risks.html
- Source: Crude oil price today: Brent futures trade flat amid continued attacks in West Asia — BusinessLine Mkts, 2026-12-03. https://www.thehindubusinessline.com/markets/commodities/crude-oil-futures-trade-flat-amid-continued-attacks-in-west-asia/article71771827.ece
- Source: Kirloskar Oil Engines among 4 stocks showing RSI Trending Up — ET Markets, 2026-12-03. https://economictimes.indiatimes.com/markets/stocks/news/kirloskar-oil-engines-among-4-stocks-showing-rsi-trending-up/slideshow/136400250.cms
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 4.96] rates · 2 series ↑
- ust_2y [RATES]: last 4.84, z20 1.42, zc 1.55, resid-z 0.79 [priced], 1d 2.11%, 1y-pct=96
- tips_10y_real [RATES]: last 2.88, z20 1.13, zc 1.85, resid-z 1.23 [moved], 1d 3.60%, 1d move +10.0bps ≥ 5bps
- **Mechanism**: rates · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: hy_oas (inverse) — not yet - watch; rho -0.565 vs ust_2y, historically leads by 2d
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.506 vs ust_2y, historically leads by 2d
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-07 (d=0.25), 2026-05-14 (d=0.45)

### [RED 4.86] corn ↑
- corn [COMMODITIES]: last 466.75, z20 4.86, zc 3.01, resid-z 0.54 [moved], 1d 3.95%, |z20|=4.86
- **Mechanism**: corn ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_indianb_ns (rho -0.379 via corn, z -0.79, quiet)
- **India receivers**: dyn_indianb_ns (rho -0.379, z -0.79)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-21 (d=0.01), 2025-12-31 (d=0.02)

### [RED 4.73] dyn_4417_t ↑
- dyn_4417_t [EQUITIES]: last 8500.00, z20 2.73, zc 0.03, resid-z -0.12 [quiet], 1d 0.12%, |z20|=2.73; 1y-pct=100
- **Mechanism**: dyn_4417_t ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Bitcoin price today: Trapped in pattern of steady decline? What experts say on crypto outlook as token hovers below $60K — Mint Markets, 2026-12-03. https://www.livemint.com/market/cryptocurrency/bitcoin-price-today-below-60000-trapped-steady-decline-what-experts-crypto-outlook-loss-risk-ai-tech-investments-economy-11796267565618.html
- Source: Best telecom stock to buy: Vodafone Idea vs Jio Platforms vs Bharti Airtel — which is a better share? What experts say? — Mint Markets, 2026-12-02. https://www.livemint.com/market/stock-market-news/best-telecom-stock-to-buy-vodafone-idea-vs-jio-platforms-vs-bharti-airtel-which-is-a-better-share-what-experts-say-11796200559653.html
- Source: Best Gautam Adani stock to buy: Adani Green Energy, Adani Power to Adani Ports — which is better? Experts' views, target — Mint Markets, 2026-12-01. https://www.livemint.com/market/stock-market-news/best-gautam-adani-stock-to-buy-adani-green-energy-adani-power-to-adani-ports-which-is-better-experts-views-target-11796112289063.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [RED 4.71] dxy ↑
- dxy [FX]: last 105.02, z20 1.71, zc 0.52, resid-z -0.11 [quiet], 1d 0.17%, 20d range extreme; |z20|=1.71; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.42 via dxy, z -0.44, quiet)
- **India receivers**: dyn_techm_ns (rho -0.42, z -0.44)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [AMBER 4.67] cross-asset · 3 series ↓
- btc_usd [CRYPTO]: last 56850.28, z20 -1.35, zc -2.61, resid-z 0.72 [priced], 1d -4.98%, 1y-pct=0
- eth_usd [CRYPTO]: last 1595.19, z20 -1.28, zc -1.29, resid-z 0.78 [quiet], 1d -4.74%, 1y-pct=2
- dyn_coin [EQUITIES]: last 108.04, z20 -0.85, zc -0.30, resid-z 0.89 [quiet], 1d -1.41%, 1y-pct=2
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-22 (z-distance 0.21).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: sp500 (co-move) — not yet - watch; rho 0.69 vs btc_usd, historically leads by 5d
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.662 vs btc_usd, historically leads by 5d
- Watch next: dyn_nvda (co-move) — not yet - watch; rho 0.595 vs btc_usd, historically leads by 5d
- Watch next: dyn_bac (co-move) — not yet - watch; rho 0.532 vs dyn_coin, historically leads by 2d
- Watch next: dyn_gs (co-move) — not yet - watch; rho 0.628 vs btc_usd
- Source: Bitcoin price today: Trapped in pattern of steady decline? What experts say on crypto outlook as token hovers below $60K — Mint Markets, 2026-12-03. https://www.livemint.com/market/cryptocurrency/bitcoin-price-today-below-60000-trapped-steady-decline-what-experts-crypto-outlook-loss-risk-ai-tech-investments-economy-11796267565618.html
- Source: Global economy to add 89 million net new jobs by 2032 — but worker skills gap looms — CNBC Economy, 2026-12-03. https://www.cnbc.com/2026/12/03/global-economy-jobs-skills-gap.html
- Source: Makaibari takes Darjeeling tea heritage to a global fashion platform — BusinessLine Mkts, 2026-12-03. https://www.thehindubusinessline.com/economy/agri-business/makaibari-takes-darjeeling-tea-heritage-to-a-global-fashion-platform/article71768595.ece
- Historical analogues: 2025-10-22 (d=0.21), 2025-10-30 (d=0.24), 2025-03-31 (d=0.32)

### [AMBER 4.61] fx · 2 series ↓
- eur_usd [FX]: last 1.08, z20 -1.78, zc -0.80, resid-z -0.30 [quiet], 1d -0.29%, |z20|=1.78; 1y-pct=0
- gbp_usd [FX]: last 1.30, z20 -1.63, zc -0.92, resid-z -0.25 [quiet], 1d -0.35%, |z20|=1.63; 1y-pct=0
- **Mechanism**: fx · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: aud_usd (co-move) — not yet - watch; rho 0.537 vs gbp_usd, historically leads by 5d
- Source: Philip R. Lane: The euro yield curve: 2026 versus 2019 — ECB press, 2026-12-02. https://www.ecb.europa.eu//press/key/date/2026/html/ecb.sp261202_1~29936d0754.en.html
- Source: ECB publishes new digital euro progress report — ECB press, 2026-12-02. https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261202~8d3afd2a05.en.html
- Source: Euro zone inflation eases from three-year high — but rate hike still looms — CNBC Economy, 2026-12-01. https://www.cnbc.com/2026/12/01/euro-zone-inflation-interest-rates.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-05-06 (d=0.12), 2025-08-15 (d=0.3)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z 0.25 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_coalindia_ns (rho 0.498 via dyn_tech, z -0.75, quiet)
- **India receivers**: dyn_coalindia_ns (rho 0.498, z -0.75)
- Source: Big Tech's Fusion Bet Gets a Reality Check From a Swiss Plasma Model — OilPrice, 2026-12-01. https://oilprice.com/Alternative-Energy/Nuclear-Power/Big-Techs-Fusion-Bet-Gets-a-Reality-Check-From-a-Swiss-Plasma-Model.html
- Source: VA Tech Wabag: Looking beyond the Saudi order cancellation — Mint Markets, 2026-12-01. https://www.livemint.com/market/mark-to-market/va-tech-wabag-share-price-falls-saudi-desalination-order-cancelled-11796107944569.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

## Watchlist (below surfacing floor)
dyn_adanient_bo ↓ (4.46), usd_jpy ↑ (4.41), dyn_tgt ↑ (4.05), dyn_lth ↑ (3.52), commodities · 2 series ↓ (3.26), dyn_aplapollo_ns ↓ (3.21), dyn_idbi_ns ↓ (3.07), dyn_eternal_ns ↑ (3.06), dyn_nvda ↓ (2.67), dyn_kaynes_ns ↓ (2.64), sofr ↑ (2.58), dyn_2545_tw ↓ (2.46)

## India macro
- nifty_50: 25525.0000 (1d -0.56%, z20 0.41, flag none)
- nifty_midcap_100: 61812.6992 (1d -0.41%, z20 0.42, flag none)
- usd_inr: 92.9350 (1d 0.44%, z20 -0.63, flag none)
- goi_10y: 7.3800 (1d 4.53%, z20 3.03, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1400 (1d -5.73%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4217 (1d 0.15%, z20 -0.29, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI MPC decision T-1d · RBI Weekly Statistical Supplement T-1d · Kharif sowing data T-1d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 61.2 — "Warren Buffett Invested Little in India, But Inspired Many"
- INOXINDIA.NS (INOX INDIA LIMITED) score 58.2 — "Warren Buffett Invested Little in India, But Inspired Many"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 58.2 — "Warren Buffett Invested Little in India, But Inspired Many"
- INDIANB.NS (INDIAN BANK) score 56.9 — "FRENCH BANK BRED BANQUE POPULAIRE: HIT BY CYBERATTACK ON DECEMBER 1 BRED BANQUE POPULAIRE:"
- BAC (Bank of America Corporation) score 45.4 — "Even the price of toys is on the rise. How Americans are scaling back holiday plans"
- HDB (HDFC Bank Limited) score 39.3 — "FRENCH BANK BRED BANQUE POPULAIRE: HIT BY CYBERATTACK ON DECEMBER 1 BRED BANQUE POPULAIRE:"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 38.4 — "FRENCH BANK BRED BANQUE POPULAIRE: HIT BY CYBERATTACK ON DECEMBER 1 BRED BANQUE POPULAIRE:"
- IDBI.NS (IDBI BANK LIMITED) score 38.4 — "FRENCH BANK BRED BANQUE POPULAIRE: HIT BY CYBERATTACK ON DECEMBER 1 BRED BANQUE POPULAIRE:"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 38.4 — "FRENCH BANK BRED BANQUE POPULAIRE: HIT BY CYBERATTACK ON DECEMBER 1 BRED BANQUE POPULAIRE:"
- NVDA (NVIDIA Corporation) score 34.7 — "NVIDIA SHARES FALL 2.6% AFTER EDGING HIGHER FOR THREE CONSECUTIVE SESSIONS"
- 301077.SZ (CHINASTARS) score 27.1 — "NVIDIA’S RTX PRO 5500, DESIGNED FOR DESKTOPS, IS BECOMING THE FALLBACK OPTION FOR AI TRAIN"
- TECHM.NS (TECH MAHINDRA LIMITED) score 27.1 — "MTAR Technologies among 4 stocks closing below VWAP"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 25.7 — "MTAR Technologies among 4 stocks closing below VWAP"
- TECH (Bio-Techne Corp) score 25.7 — "MTAR Technologies among 4 stocks closing below VWAP"
- TGT (Target Corporation) score 22.9 — "Vodafone Idea shares jump 4% despite Sensex, Nifty crash | What's behind the rally? Check "
- TATASTEEL.BO (TATA STEEL LTD.) score 21.5 — "Tata Steel says leverage to stay below 2.5x after revised APL Apollo deal; shares slip"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 21.4 — "Tata Steel says leverage to stay below 2.5x after revised APL Apollo deal; shares slip"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 21.4 — "Tata Steel says leverage to stay below 2.5x after revised APL Apollo deal; shares slip"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 21.3 — "NVIDIA CEO JENSEN HUANG SET TO APPEAR AT GTC: SEMAFOR"
- OHI (Omega Healthcare Investors, In) score 20.9 — "Upcoming IPO: TMC Transformers’  ₹550 cr public issue; opening date, price band, other key"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 19.3 — "PRESIDENT TRUMP TO SIGN ENERGY PERMITTING BILL ON THURSDAY, WHITE HOUSE OFFICIAL SAYS"
- BLLN (BillionToOne, Inc.) score 19.2 — "Venezuela’s Opposition Vows to Attract $200 Billion Energy Investment"
- COIN (Coinbase Global, Inc.) score 19.0 — "Indian stocks look expensive as Buffett indicator rises to 134%, but global markets are pr"
- CHKP (Check Point Software Technolog) score 18.5 — "Vodafone Idea shares jump 4% despite Sensex, Nifty crash | What's behind the rally? Check "
- LTH (Life Time Group Holdings, Inc.) score 14.6 — "Time to bet on pharma? Jefferies picks 5 turnaround plays for next 6 months"
- BOND (PIMCO Active Bond Exchange-Tra) score 13.2 — "RBI's Jain calls for stronger repo, derivatives markets to improve bond liquidity"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.3 — "Bitcoin price today: Trapped in pattern of steady decline? What experts say on crypto outl"
- BZ=F (Brent Crude Oil Last Day Finan) score 8.8 — "NVIDIA SHARES EXTEND LOSSES; LAST DOWN 3.8%"
- META (Meta) score 7.7 — "OPENAI EXPANDS ACCESS TO DOTS AGENT IN RIVALRY WITH META OPENAI ROLLS OUT DOTS AGENT TO CH"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 6.4 — "Tata Steel says leverage to stay below 2.5x after revised APL Apollo deal; shares slip"
- JIOFIN.BO (Jio Financial Services Limited) score 6.2 — "Upcoming IPO: TMC Transformers’  ₹550 cr public issue; opening date, price band, other key"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.2 — "Should I move up my wedding just to get on my fiancé’s health insurance, or will that make"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.0 — "Bajaj Life launches global equity fund tracking S&P Global 100"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 5.6 — "US-based FPI GQG Partners trims stake in Adani Enterprises to 3.35% by offloading 2,674,70"
- GS (Goldman Sachs Group, Inc. (The) score 4.4 — "Goldman Sees a Higher Bar for Risk-Taking Across Markets in 2027"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 3.9 — "Binance widens stock trading in push into traditional finance"
- MS (Morgan Stanley) score 3.5 — "Tata Steel shares: Jefferies, CLSA, Nuvama, Morgan Stanley see up to 50% rise; should you "
- GLO.PA (GL Events) score 2.6 — "Even the price of toys is on the rise. How Americans are scaling back holiday plans"
- ETERNAL.NS (ETERNAL LIMITED) score 2.4 — "Eternal shares close to record high after receipt of ‘buy’ rating from Jefferies India des"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 1.1 — "Kaynes Technology among 5 stocks hitting 52-week low; shares slipped up to 16% in a month"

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