# Transmission Layer — board brief · 2026-12-16 00:17Z

data as of **2026-12-16** · 97 series · 6 red / 43 amber · 8 events surfaced (23 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 1.0, 5d in regime; vol-pct None, breadth-off 1.0, Markov P(high-vol) 0.534)
- [INVERTED] **safe_haven_gold** — corr20 -0.41, corr60 -0.25, last shift 2026-10-26. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.95, corr60 0.9, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.51, corr60 0.23, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.14, corr60 0.04, last shift 2026-10-20. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.05, corr60 0.04, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.1, corr60 0.0, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.52, corr60 0.4, last shift 2026-10-26. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **2 of 88** scanned series survive multiplicity control (effective p ≤ 0.0004155596669612738)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.511** (n=1176) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.816** (n=1780) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.556** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 9.14] commodities · 2 series ↓
- brent [COMMODITIES]: last 81.74, z20 -3.31, zc -1.21, resid-z -1.52 [unexplained], 1d -3.59%, 1-session move -3.59% ≥ 1.5%; |z20|=3.31; co-occur[inr_oil] suppressed: channel WEAK
- wti [COMMODITIES]: last 75.98, z20 -2.30, zc 0.00, resid-z -0.87 [quiet], 1d 0.00%, |z20|=2.30
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.433 via brent, z -1.58, reacted); dyn_inoxindia_ns (rho -0.415 via brent, z 1.5, reacted); nifty_fmcg (rho -0.355 via wti, z -0.49, quiet)
- **India receivers**: dyn_jiofin_bo (rho -0.433, z -1.58); dyn_inoxindia_ns (rho -0.415, z 1.5); nifty_fmcg (rho -0.355, z -0.49)
- Source: Oil Holds Near Four-Month Low as Hormuz Flows Remain Resilient — Mint Markets, 2026-12-15. https://www.livemint.com/market/oil-holds-near-four-month-low-as-hormuz-flows-remain-resilient-11797378112348.html
- Source: Gold Rises as Oil Retreats and Traders Weigh Rate-Hike Outlook — Mint Markets, 2026-12-15. https://www.livemint.com/market/commodities/gold-rises-as-oil-retreats-and-traders-weigh-rate-hike-outlook-11797373104519.html
- Source: US Crude Oil Inventories Drop Despite Expected Build — OilPrice, 2026-12-15. https://oilprice.com/Latest-Energy-News/World-News/US-Crude-Oil-Inventories-Drop-Despite-Expected-Build.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [RED 7.6] cross-asset · 12 series ↓
- dow_jones [INDICES]: last 47718.89, z20 -2.62, zc -1.29, resid-z -1.62 [unexplained], 1d -1.61%, |z20|=2.62
- sp500 [INDICES]: last 6893.76, z20 -2.45, zc -0.96, resid-z -1.16 [quiet], 1d -1.30%, |z20|=2.45
- dyn_bac [EQUITIES]: last 44.21, z20 -2.28, zc -0.08, resid-z -0.21 [quiet], 1d -0.11%, |z20|=2.28; 1y-pct=0
- russell_2000 [INDICES]: last 2585.08, z20 -2.25, zc -1.01, resid-z -1.01 [quiet], 1d -1.35%, |z20|=2.25
- ig_oas [RATES]: last 1.01, z20 2.23, zc 1.38, resid-z 1.18 [quiet], 1d 2.02%, |z20|=2.23; 1y-pct=100
- dyn_coin [EQUITIES]: last 90.25, z20 -2.05, zc -0.98, resid-z -0.75 [quiet], 1d -4.69%, |z20|=2.05; 1y-pct=0
- dyn_ms [EQUITIES]: last 158.28, z20 -1.97, zc -0.67, resid-z -0.25 [quiet], 1d -1.34%, 1y-pct=2
- dyn_nvda [EQUITIES]: last 119.13, z20 -1.95, zc -0.85, resid-z 1.21 [quiet], 1d -3.63%, 1y-pct=0
- hy_oas [RATES]: last 3.85, z20 1.88, zc 0.47, resid-z 0.32 [quiet], 1d 1.32%, |z20|=1.88; 1y-pct=100
- nasdaq_100 [INDICES]: last 25728.21, z20 -1.54, zc -0.44, resid-z 1.81 [unexplained], 1d -0.86%, |z20|=1.54
- eth_usd [CRYPTO]: last 1379.24, z20 -1.30, zc 0.05, resid-z 0.21 [quiet], 1d 0.21%, 1y-pct=1
- btc_usd [CRYPTO]: last 44263.36, z20 -1.29, zc -0.42, resid-z -0.34 [quiet], 1d -1.16%, 1y-pct=0
- **Mechanism**: cross-asset · 12 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-20 (z-distance 0.93).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho -0.545 via ig_oas, z -0.52, quiet)
- Watch next: vix (inverse) — not yet - watch; rho -0.763 vs dow_jones, historically leads by 1d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.688 vs sp500, historically leads by 5d
- Watch next: ftse_100 (co-move) — not yet - watch; rho 0.615 vs dow_jones
- Watch next: ust_2y (inverse) — not yet - watch; rho -0.615 vs hy_oas
- Watch next: cac_40 (co-move) — not yet - watch; rho 0.574 vs dow_jones
- **India receivers**: midcap_largecap_ratio (rho -0.545, z -0.52)
- Source: Nvidia Plunges 50% From High as Huang Scrutiny Lingers Over Firm — Mint Markets, 2026-12-15. https://www.livemint.com/market/nvidia-plunges-50-from-high-as-huang-scrutiny-lingers-over-firm-11797376576173.html
- Source: Nvidia’s stock has officially shed 50% in less than 50 trading days: ‘We think it will be hard for a while’ — MarketWatch Top, 2026-12-15. https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=mw_rss_topstories
- Source: Dow and Nasdaq turn negative for 2026 as sellers seize control of the stock market — MarketWatch Top, 2026-12-15. https://www.marketwatch.com/story/dow-and-nasdaq-turn-negative-for-2026-as-sellers-seize-control-of-the-stock-market-841cfe05?mod=mw_rss_topstories
- Historical analogues: 2025-10-20 (d=0.93), 2026-05-21 (d=1.13), 2025-10-31 (d=1.15)

### [AMBER 7.47] cross-asset · 3 series ↓
- comex_copper [COMMODITIES]: last 5.30, z20 -1.67, zc 0.00, resid-z 1.81 [unexplained], 1d 0.00%, |z20|=1.67; 1y-pct=0
- gold_silver_ratio [DERIVED]: last 87.09, z20 1.15, zc n/a, resid-z n/a [quiet], 1d 0.02%, GSR>85 (extreme high); 1y-pct=98
- comex_silver [COMMODITIES]: last 42.65, z20 -0.45, zc 0.00, resid-z 1.19 [quiet], 1d 0.00%, 1y-pct=2
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.597 via comex_silver, z -0.98, quiet); nifty_metal (rho 0.5 via comex_silver, z -1.09, reacted)
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.597 vs comex_silver, historically leads by 4d
- Watch next: comex_gold (co-move) — not yet - watch; rho 0.617 vs comex_copper
- Watch next: stoxx_50 (co-move) — not yet - watch; rho 0.568 vs comex_copper
- Watch next: dax (co-move) — not yet - watch; rho 0.539 vs comex_copper
- Watch next: cac_40 (co-move) — not yet - watch; rho 0.518 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.597, z -0.98); nifty_metal (rho 0.5, z -1.09)
- Source: SPOT SILVER RISES NEARLY 3% TO $43.20/OZ — DeItaone, 2026-12-15. https://t.me/walter_bloomberg/39779
- Source: UBS SEES GOLD AT $5,000 AND SILVER AT $90 BY END-2027 UBS reiterated its end-2027 gold price target of $5,000 per ounce, while forecasting silver at $90, supported by a potential recovery in precious metals. UBS expects gold to consolidate near term, with support around $3,500, as the Fed delivers t — DeItaone, 2026-12-15. https://t.me/walter_bloomberg/39776
- Source: Silver price forecast: White metal tanks 42% in 2026 YTD, worst annual fall since 1981; can silver rate recover in 2027? — Mint Markets, 2026-12-15. https://www.livemint.com/market/commodities/silver-price-forecast-white-metal-tanks-42-in-2026-ytd-worst-annual-fall-since-1981-can-silver-rate-recover-in-2027-11797322082214.html
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.22), 2025-10-31 (d=0.34)

### [RED 6.43] fx · 3 series ↓
- aud_usd [FX]: last 0.64, z20 -3.12, zc -0.45, resid-z -1.82 [unexplained], 1d -0.45%, |z20|=3.12; 1y-pct=0
- gbp_usd [FX]: last 1.28, z20 -2.37, zc -0.22, resid-z -1.21 [quiet], 1d -0.08%, |z20|=2.37; 1y-pct=0
- eur_usd [FX]: last 1.08, z20 -1.67, zc 0.42, resid-z -0.82 [quiet], 1d 0.19%, |z20|=1.67; 1y-pct=1
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: ECB selects design for new euro banknotes — ECB press, 2026-12-14. https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261214~b573aaf2f2.en.html
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [AMBER 6.39] usd_inr ↓
- usd_inr [FX]: last 92.18, z20 -1.39, zc -0.58, resid-z -0.18 [quiet], 1d -0.21%, 20d range extreme; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: usd_inr ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.581 via usd_inr, z 0.85, quiet); dyn_tataelxsi_ns (rho -0.5 via usd_inr, z -0.4, quiet); dyn_justdial_bo (rho -0.386 via usd_inr, z 1.24, reacted)
- Watch next: dyn_tataelxsi_ns (inverse) — not yet - watch; rho -0.5 vs usd_inr, historically leads by 1d
- Watch next: nifty_it (inverse) — not yet - watch; rho -0.581 vs usd_inr
- **India receivers**: nifty_it (rho -0.581, z 0.85); dyn_tataelxsi_ns (rho -0.5, z -0.4); dyn_justdial_bo (rho -0.386, z 1.24)
- Source: Rupee appreciates 19 paise on US interim trade deal injects optimism — BusinessLine Mkts, 2026-12-15. https://www.thehindubusinessline.com/markets/forex/rupee-appreciates-19-paise-on-us-interim-trade-deal-injects-optimism/article71818660.ece
- Source: Rupee ticks up as inflows, US trade deal solidify appreciation tilt — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-ticks-up-as-inflows-us-trade-deal-solidify-appreciation-tilt/articleshow/136755626.cms
- Source: Rupee reclaims 92 mark, bond yields ease on US trade deal optimism — BusinessLine Mkts, 2026-12-15. https://www.thehindubusinessline.com/markets/forex/rupee-reclaims-92-mark-bond-yields-ease-on-us-trade-deal-optimism/article71816573.ece
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [RED 4.74] dyn_lth ↓
- dyn_lth [EQUITIES]: last 43.28, z20 -2.74, zc -1.37, resid-z -0.25 [quiet], 1d -3.05%, |z20|=2.74
- **Mechanism**: dyn_lth ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: dyn_ohi (co-move) — not yet - watch; rho 0.652 vs dyn_lth, historically leads by 5d
- Source: Nvidia reportedly gives Amazon extra time to pay billions for chips — testing the AI boom — MarketWatch Top, 2026-12-15. https://www.marketwatch.com/story/nvidia-reportedly-gives-amazon-extra-time-to-pay-billions-for-ai-chips-testing-the-ai-boom-0b94a813?mod=mw_rss_topstories
- Source: Infosys Q3 quarterly results FY 2027 date and time: IT major's December quarter earning schedule out; stock down 28% YTD — Mint Markets, 2026-12-15. https://www.livemint.com/market/stock-market-news/infosys-q3-quarterly-results-fy-2027-date-and-time-it-majors-december-quarter-earning-schedule-out-stock-down-28-ytd-11797338034380.html
- Source: SJVN share price zooms 12% on heavy volumes, clocks biggest single-day rally in months; time to buy or book profit? — Mint Markets, 2026-12-15. https://www.livemint.com/market/stock-market-news/sjvn-share-price-zooms-12-percent-on-heavy-volumes-clocks-biggest-single-day-rally-in-months-time-to-buy-or-book-profit-11797322512182.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-17 (d=0.02), 2025-12-31 (d=0.02)

### [AMBER 4.68] cross-asset · 2 series ↓
- taiwan_weighted [INDICES]: last 36141.54, z20 -1.85, zc -0.80, resid-z 0.02 [quiet], 1d -2.39%, |z20|=1.85
- dyn_2545_tw [EQUITIES]: last 29.50, z20 -1.83, zc -0.08, resid-z -1.59 [unexplained], 1d -0.17%, 1y-pct=0
- **Mechanism**: cross-asset · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-06-18 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: kospi (co-move) — not yet - watch; rho 0.818 vs taiwan_weighted
- Source: Nvidia Plunges 50% From High as Huang Scrutiny Lingers Over Firm — Mint Markets, 2026-12-15. https://www.livemint.com/market/nvidia-plunges-50-from-high-as-huang-scrutiny-lingers-over-firm-11797376576173.html
- Historical analogues: 2026-06-18 (d=0.0), 2025-12-30 (d=0.14), 2026-06-04 (d=0.24)

### [AMBER 4.62] rates · 2 series ↓
- ust_30y [RATES]: last 5.24, z20 -1.79, zc -0.84, resid-z -0.68 [quiet], 1d -0.38%, |z20|=1.79
- ust_10y [RATES]: last 4.86, z20 -1.59, zc -0.89, resid-z -0.77 [quiet], 1d -0.41%, |z20|=1.59
- **Mechanism**: rates · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: ust_2y (co-move) — not yet - watch; rho 0.729 vs ust_30y, historically leads by 3d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.531 vs ust_10y
- Source: India 10-year bond yield at 3-week low on lower oil prices, steady Treasury yields — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/bonds/india-10-year-bond-yield-at-3-week-low-on-lower-oil-prices-steady-treasury-yields/articleshow/136759062.cms
- Source: Rupee reclaims 92 mark, bond yields ease on US trade deal optimism — BusinessLine Mkts, 2026-12-15. https://www.thehindubusinessline.com/markets/forex/rupee-reclaims-92-mark-bond-yields-ease-on-us-trade-deal-optimism/article71816573.ece
- Source: Indian benchmark bond yield drops to 3-week low on easing oil, Treasury yields — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/bonds/indian-benchmark-bond-yield-drops-to-3-week-low-on-easing-oil-treasury-yields/articleshow/136746786.cms
- Historical analogues: 2026-05-22 (d=0.0), 2026-03-30 (d=0.11), 2025-05-16 (d=0.19)

## Watchlist (below surfacing floor)
dyn_tech ↑ (4.5), dyn_adanient_bo ↓ (4.23), dyn_eternal_ns ↑ (4.15), dyn_tgt ↓ (4.01), dyn_jiofin_bo ↓ (3.58), sofr ↑ (2.55), dyn_aplapollo_ns ↓ (2.49), comex_gold ↑ (2.31), dyn_atherenerg_ns ↑ (1.95), dxy ↑ (1.94), brent_wti_spread ↓ (1.92), ust_2s10s ↓ (1.82)

## India macro
- nifty_50: 25939.2500 (1d 0.03%, z20 0.90, flag none)
- nifty_midcap_100: 62416.3984 (1d 0.32%, z20 0.75, flag none)
- usd_inr: 92.1829 (1d -0.21%, z20 -1.39, flag amber)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4063 (1d 0.29%, z20 -0.52, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-2d · Kharif sowing data T-2d · IMD weekly rainfall T-5d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 76.2 — "INDIA AND EU FAIL TO AGREE KEY TERMS OF INVESTMENT PROTECTION PACT, INDUSTRY SOURCES SAY E"
- INOXINDIA.NS (INOX INDIA LIMITED) score 74.0 — "INDIA AND EU FAIL TO AGREE KEY TERMS OF INVESTMENT PROTECTION PACT, INDUSTRY SOURCES SAY E"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 73.7 — "INDIA AND EU FAIL TO AGREE KEY TERMS OF INVESTMENT PROTECTION PACT, INDUSTRY SOURCES SAY E"
- INDIANB.NS (INDIAN BANK) score 45.2 — "GOLDMAN SACHS CUTS U.S. 2027 GROWTH FORECAST AS AI CONCERNS MOUNT Goldman Sachs lowered it"
- BAC (Bank of America Corporation) score 38.5 — "GOLDMAN SACHS CUTS U.S. 2027 GROWTH FORECAST AS AI CONCERNS MOUNT Goldman Sachs lowered it"
- HDB (HDFC Bank Limited) score 35.2 — "GOLDMAN SACHS CUTS U.S. 2027 GROWTH FORECAST AS AI CONCERNS MOUNT Goldman Sachs lowered it"
- IDBI.NS (IDBI BANK LIMITED) score 33.5 — "GOLDMAN SACHS CUTS U.S. 2027 GROWTH FORECAST AS AI CONCERNS MOUNT Goldman Sachs lowered it"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 33.5 — "GOLDMAN SACHS CUTS U.S. 2027 GROWTH FORECAST AS AI CONCERNS MOUNT Goldman Sachs lowered it"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 33.5 — "GOLDMAN SACHS CUTS U.S. 2027 GROWTH FORECAST AS AI CONCERNS MOUNT Goldman Sachs lowered it"
- TGT (Target Corporation) score 28.6 — "UBS SEES GOLD AT $5,000 AND SILVER AT $90 BY END-2027 UBS reiterated its end-2027 gold pri"
- TECHM.NS (TECH MAHINDRA LIMITED) score 28.0 — "US Stock Market Highlights: Dow falls over 700 pts as energy shares slide, Oracle rally fa"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 27.9 — "US Stock Market Highlights: Dow falls over 700 pts as energy shares slide, Oracle rally fa"
- TECH (Bio-Techne Corp) score 27.9 — "US Stock Market Highlights: Dow falls over 700 pts as energy shares slide, Oracle rally fa"
- OHI (Omega Healthcare Investors, In) score 26.3 — "BOFA SURVEY: GLOBAL INVESTORS REMAIN BULLISH DESPITE AI BUBBLE FEARS Bank of America's Dec"
- CHKP (Check Point Software Technolog) score 26.2 — "OYO IPO Day 3 Live Updates: OYO IPO subscribed 1.74 times as retail investors show strong "
- 301077.SZ (CHINASTARS) score 24.5 — "GREER SAYS NOT EXPECTED TO GET CHINA TRUCE EXTENDED AT G20 *GREER SAYS HE PREFERS SHORTER "
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 22.8 — "US Stock Market Highlights: Dow falls over 700 pts as energy shares slide, Oracle rally fa"
- NVDA (NVIDIA Corporation) score 19.5 — "WHITE HOUSE INVITED NVIDIA CEO JENSEN TO G20 DINNER, BUT HE COULD NOT ATTEND - SOURCE"
- LTH (Life Time Group Holdings, Inc.) score 18.9 — "US Stock Market Highlights: Dow falls over 700 pts as energy shares slide, Oracle rally fa"
- BOND (PIMCO Active Bond Exchange-Tra) score 18.0 — "Global Market Today: Asian stocks edge lower on AI jitters, bonds climb"
- COIN (Coinbase Global, Inc.) score 16.0 — "BOFA SURVEY: GLOBAL INVESTORS REMAIN BULLISH DESPITE AI BUBBLE FEARS Bank of America's Dec"
- BLLN (BillionToOne, Inc.) score 16.0 — "Oracle shares climb 11% after Q2 earnings beat estimates; cloud revenue jumps 80% to $14.3"
- GLO.PA (GL Events) score 11.6 — "Oracle shares climb 11% after Q2 earnings beat estimates; cloud revenue jumps 80% to $14.3"
- JIOFIN.BO (Jio Financial Services Limited) score 11.1 — "GOLDMAN SACHS CUTS U.S. 2027 GROWTH FORECAST AS AI CONCERNS MOUNT Goldman Sachs lowered it"
- TATASTEEL.BO (TATA STEEL LTD.) score 11.1 — "Tata Communications among 4 stocks showing RSI trending up"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 9.0 — "Tata Communications among 4 stocks showing RSI trending up"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 9.0 — "Tata Communications among 4 stocks showing RSI trending up"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 8.2 — "India-US trade deal: 30 stocks in focus as 15 sectors eye export gains from lower tariffs;"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 7.1 — "Nvidia Plunges 50% From High as Huang Scrutiny Lingers Over Firm"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.9 — "BOFA SURVEY: GLOBAL INVESTORS REMAIN BULLISH DESPITE AI BUBBLE FEARS Bank of America's Dec"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.8 — "Stocks to buy for short term: Bajaj Broking expert picks HDFC Bank, Tata Steel, LIC Housin"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.6 — "Adani Ports, BEL among Motilal Oswal’s top 10 least attractive stocks. Do you own any?"
- BZ=F (Brent Crude Oil Last Day Finan) score 6.2 — "SPOT GOLD PARES GAINS AFTER US PPI DATA, LAST UP 1% AT $3,701.15/OZ"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 5.6 — "Bajaj Finance invests $1 million in Vaani AI to advance speech technology"
- TSLA (Tesla, Inc.) score 5.5 — "TSLA - TESLA'S ASSISTED DRIVING SYSTEM SET FOR EU-WIDE APPROVAL BY JANUARY Tesla's assiste"
- SPICEJET.BO (SPICEJET LTD.) score 4.5 — "SpiceJet's BSE trading trouble: SAT refuses to overturn BSE’s suspension of share trading;"
- MS (Morgan Stanley) score 3.6 — "JP Morgan, Jefferies cut S&P 500 targets as AI risks and Fed uncertainty cloud outlook"
- ETERNAL.NS (ETERNAL LIMITED) score 2.9 — "Bharat Forge, Eternal among the latest stock holdings of Government of Singapore. Check th"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.6 — "Stocks to Watch, Dec 15: L&T, Apollo Hospital, Happiest Minds, Fedbank, Ultratech"
- KAYNES.NS (KAYNES TECHNOLOGY IND LTD) score 0.2 — "Cupid, Kaynes Technology among 19 smallcap stocks to report rising profits for 4 straight "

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