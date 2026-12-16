# Transmission Layer — board brief · 2026-12-16 09:33Z

data as of **2026-12-16** · 97 series · 12 red / 37 amber · 8 events surfaced (24 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.854, 5d in regime; vol-pct 0.874, breadth-off 0.833, Markov P(high-vol) 0.534)
- [INVERTED] **safe_haven_gold** — corr20 -0.39, corr60 -0.24, last shift 2026-10-26. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.95, corr60 0.9, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.54, corr60 0.25, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.13, corr60 0.01, last shift 2026-10-27. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.08, corr60 0.05, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.1, corr60 0.0, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.47, corr60 0.41, last shift 2026-10-26. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **3 of 88** scanned series survive multiplicity control (effective p ≤ 0.0005605865536324472)
- No live setups: drivers quiet or targets already repriced.
- Track record · residual_reversion: hit-rate **0.511** (n=1179) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.816** (n=1809) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.556** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.92] cross-asset · 4 series ↓
- comex_copper [COMMODITIES]: last 5.29, z20 -1.61, zc 0.45, resid-z 1.11 [quiet], 1d 0.97%, |z20|=1.61; 1y-pct=1
- gold_silver_ratio [DERIVED]: last 87.27, z20 1.25, zc n/a, resid-z n/a [quiet], 1d 0.24%, GSR>85 (extreme high); 1y-pct=98
- comex_silver [COMMODITIES]: last 42.10, z20 -0.80, zc -0.67, resid-z 0.54 [quiet], 1d -1.95%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- comex_gold [COMMODITIES]: last 3673.90, z20 -0.18, zc -1.27, resid-z -0.22 [quiet], 1d -1.72%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.586 via comex_silver, z -0.97, quiet); nifty_metal (rho 0.492 via comex_silver, z -1.18, reacted)
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.586 vs comex_silver, historically leads by 4d
- Watch next: cac_40 (co-move) — not yet - watch; rho 0.506 vs comex_silver
- **India receivers**: dyn_muthootfin_ns (rho 0.586, z -0.97); nifty_metal (rho 0.492, z -1.18)
- Source: Gold, silver, copper prices forecast 2027: Why metals fell in 2026? Likely to remain volatile? Experts' views — Mint Markets, 2026-12-16. https://www.livemint.com/market/commodities/gold-silver-copper-prices-forecast-2027-why-metals-fell-in-2026-likely-to-remain-volatile-experts-views-11797409776719.html
- Source: Today’s Gold Rate in India December 16: Gold prices down in Delhi, Mumbai, Kolkata, Chennai, Bengaluru — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-delhi-mumbai-kolkata-chennai-bengaluru-hyderabad-pune-gold-rates-metro-cities-december-16-2026/article71821655.ece
- Source: Today’s Gold Rate in India December 16: Gold prices down in Coimbatore, Nagpur, Visakhapatnam, Surat, Jaipur — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-coimbatore-nagpur-visakhapatnam-surat-jaipur-lucknow-chandigarh-gold-rates-other-cities-december-16-2026/article71821656.ece
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.34)

### [RED 7.6] cross-asset · 12 series ↓
- dow_jones [INDICES]: last 47718.89, z20 -2.62, zc -1.29, resid-z -1.62 [unexplained], 1d -1.61%, |z20|=2.62
- sp500 [INDICES]: last 6893.76, z20 -2.45, zc -0.96, resid-z -1.16 [quiet], 1d -1.30%, |z20|=2.45
- dyn_bac [EQUITIES]: last 44.21, z20 -2.28, zc -0.08, resid-z -0.21 [quiet], 1d -0.11%, |z20|=2.28; 1y-pct=0
- russell_2000 [INDICES]: last 2585.08, z20 -2.25, zc -1.01, resid-z -1.01 [quiet], 1d -1.35%, |z20|=2.25
- ig_oas [RATES]: last 1.01, z20 2.23, zc 1.38, resid-z 1.18 [quiet], 1d 2.02%, |z20|=2.23; 1y-pct=100
- dyn_coin [EQUITIES]: last 90.27, z20 -2.05, zc -0.97, resid-z -0.75 [quiet], 1d -4.67%, |z20|=2.05; 1y-pct=0
- dyn_ms [EQUITIES]: last 158.28, z20 -1.97, zc -0.67, resid-z -0.25 [quiet], 1d -1.34%, 1y-pct=2
- dyn_nvda [EQUITIES]: last 119.13, z20 -1.95, zc -0.85, resid-z 1.21 [quiet], 1d -3.63%, 1y-pct=0
- hy_oas [RATES]: last 3.85, z20 1.88, zc 0.47, resid-z 0.32 [quiet], 1d 1.32%, |z20|=1.88; 1y-pct=100
- nasdaq_100 [INDICES]: last 25728.21, z20 -1.54, zc -0.44, resid-z 1.81 [unexplained], 1d -0.86%, |z20|=1.54
- eth_usd [CRYPTO]: last 1364.99, z20 -1.42, zc -0.28, resid-z 0.30 [quiet], 1d -1.06%, 1y-pct=0
- btc_usd [CRYPTO]: last 43840.00, z20 -1.35, zc -0.30, resid-z -0.75 [quiet], 1d -0.89%, 1y-pct=0
- **Mechanism**: cross-asset · 12 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-20 (z-distance 0.93).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho -0.551 via ig_oas, z 0.03, quiet)
- Watch next: vix (inverse) — not yet - watch; rho -0.77 vs dow_jones, historically leads by 1d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.688 vs sp500, historically leads by 5d
- Watch next: ftse_100 (co-move) — not yet - watch; rho 0.617 vs dow_jones
- Watch next: ust_2y (inverse) — not yet - watch; rho -0.615 vs hy_oas
- Watch next: cac_40 (co-move) — not yet - watch; rho 0.574 vs dow_jones
- **India receivers**: midcap_largecap_ratio (rho -0.551, z 0.03)
- Source: Nvidia Stock Outlook 2027: Why Wall Street is turning cautious — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/us-stocks/news/nvidia-stock-outlook-2027-why-wall-street-is-turning-cautious/slideshow/136779829.cms
- Source: Sensex trades below 84,000 as global selloff rattles investor sentiment — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/sensex-trades-below-84000-as-global-selloff-rattles-investor-sentiment/article71820926.ece
- Source: US markets today: Oracle stocks rally 10% despite Dow Jones, Nasdaq crash; expert sees further upside | Here's why — Mint Markets, 2026-12-16. https://www.livemint.com/market/stock-market-news/us-markets-today-oracle-stocks-rally-10-despite-dow-jones-nasdaq-crash-expert-sees-further-upside-heres-why-11797389869582.html
- Historical analogues: 2025-10-20 (d=0.93), 2026-05-21 (d=1.13), 2025-10-31 (d=1.15)

### [RED 6.8] usd_cny ↑
- usd_cny [FX]: last 6.71, z20 6.80, zc 4.47, resid-z 5.73 [unexplained], 1d 0.52%, |z20|=6.80
- **Mechanism**: usd_cny ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-09-25 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho -0.058 via usd_cny, leads 4d, z -0.32, quiet)
- Watch next: nifty_midcap_100 (inverse) — not yet - watch; rho -0.058 vs usd_cny, historically leads by 4d
- **India receivers**: nifty_midcap_100 (rho -0.058, z -0.32)
- Historical analogues: 2026-09-25 (d=0.0), 2025-08-22 (d=0.01), 2026-05-05 (d=0.01)

### [RED 6.76] fx · 3 series ↓
- aud_usd [FX]: last 0.64, z20 -3.45, zc -0.74, resid-z -1.18 [quiet], 1d -0.74%, |z20|=3.45; 1y-pct=0
- gbp_usd [FX]: last 1.28, z20 -3.14, zc -1.53, resid-z -1.44 [moved], 1d -0.60%, |z20|=3.14; 1y-pct=0
- eur_usd [FX]: last 1.07, z20 -2.24, zc -0.48, resid-z -0.38 [quiet], 1d -0.21%, |z20|=2.24; 1y-pct=0
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.541 vs aud_usd
- Source: ECB selects design for new euro banknotes — ECB press, 2026-12-14. https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261214~b573aaf2f2.en.html
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

### [RED 6.69] usd_inr ↓
- usd_inr [FX]: last 92.07, z20 -1.69, zc -0.34, resid-z -0.32 [quiet], 1d -0.12%, 20d range extreme; |z20|=1.69; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: usd_inr ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.552 via usd_inr, z -0.07, quiet); dyn_tataelxsi_ns (rho -0.484 via usd_inr, z -1.58, reacted); dyn_justdial_bo (rho -0.383 via usd_inr, z 0.72, quiet)
- Watch next: nifty_it (inverse) — not yet - watch; rho -0.552 vs usd_inr
- **India receivers**: nifty_it (rho -0.552, z -0.07); dyn_tataelxsi_ns (rho -0.484, z -1.58); dyn_justdial_bo (rho -0.383, z 0.72)
- Source: Rupee falls by 11 paise to 92.10 against US dollar in early trade — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-falls-by-11-paise-to-92-10-against-us-dollar-in-early-trade/articleshow/136778000.cms
- Source: Rupee appreciates 19 paise on US interim trade deal injects optimism — BusinessLine Mkts, 2026-12-15. https://www.thehindubusinessline.com/markets/forex/rupee-appreciates-19-paise-on-us-interim-trade-deal-injects-optimism/article71818660.ece
- Source: Rupee ticks up as inflows, US trade deal solidify appreciation tilt — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-ticks-up-as-inflows-us-trade-deal-solidify-appreciation-tilt/articleshow/136755626.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [RED 5.41] commodities · 2 series ↓
- brent [COMMODITIES]: last 82.14, z20 -2.58, zc -0.44, resid-z -0.86 [quiet], 1d -1.24%, |z20|=2.58; co-occur[inr_oil] suppressed: channel WEAK
- wti [COMMODITIES]: last 76.31, z20 -2.20, zc 0.11, resid-z -0.83 [quiet], 1d 0.30%, |z20|=2.20
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.435 via brent, z -1.6, reacted); dyn_inoxindia_ns (rho -0.41 via brent, z 1.33, reacted); nifty_fmcg (rho -0.363 via brent, z -0.44, quiet)
- **India receivers**: dyn_jiofin_bo (rho -0.435, z -1.6); dyn_inoxindia_ns (rho -0.41, z 1.33); nifty_fmcg (rho -0.363, z -0.44)
- Source: India-US trade deal may boost LPG, LNG flows, but crude sourcing to hinge on economics — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/commodities/india-us-trade-deal-may-boost-lpg-lng-flows-but-crude-sourcing-to-hinge-on-economics/article71821520.ece
- Source: Japan’s Crude Oil Import Prices Soar 82% to Record High — OilPrice, 2026-12-16. https://oilprice.com/Latest-Energy-News/World-News/Japans-Crude-Oil-Import-Prices-Soar-82-to-Record-High.html
- Source: Oil Prices Recover After Surprise U.S. Crude Inventory Draw — OilPrice, 2026-12-16. https://oilprice.com/Latest-Energy-News/World-News/Oil-Prices-Recover-After-Surprise-US-Crude-Inventory-Draw.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [RED 5.39] dxy ↑
- dxy [FX]: last 106.28, z20 2.39, zc 1.27, resid-z -0.34 [quiet], 1d 0.44%, 20d range extreme; |z20|=2.39; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.431 via dxy, z 0.76, quiet); dyn_tataelxsi_ns (rho -0.361 via dxy, z -1.58, reacted); dyn_cartrade_ns (rho 0.356 via dxy, z 1.09, reacted)
- Watch next: ust_2y (co-move) — not yet - watch; rho 0.514 vs dxy, historically leads by 1d
- **India receivers**: dyn_techm_ns (rho -0.431, z 0.76); dyn_tataelxsi_ns (rho -0.361, z -1.58); dyn_cartrade_ns (rho 0.356, z 1.09)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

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

## Watchlist (below surfacing floor)
rates · 2 series ↓ (4.62), dyn_tech ↑ (4.5), dyn_adanient_bo ↓ (4.21), dyn_tgt ↓ (4.01), dyn_2545_tw ↓ (3.98), dyn_eternal_ns ↑ (3.72), natgas ↑ (3.6), dyn_jiofin_bo ↓ (3.6), sofr ↑ (2.55), dyn_aplapollo_ns ↓ (2.48), dyn_indianb_ns ↓ (2.44), usd_jpy ↑ (2.16)

## India macro
- nifty_50: 25680.0000 (1d -1.00%, z20 -0.30, flag none)
- nifty_midcap_100: 61932.1992 (1d -0.78%, z20 -0.32, flag none)
- usd_inr: 92.0700 (1d -0.12%, z20 -1.69, flag red)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4117 (1d 0.23%, z20 0.03, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-2d · Kharif sowing data T-2d · IMD weekly rainfall T-5d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 80.7 — "Soaring LNG Prices Are Forcing South Korea to Rethink Its Coal Exit"
- INOXINDIA.NS (INOX INDIA LIMITED) score 76.7 — "Stock recommendations for 16 December from MarketSmith India"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 76.4 — "Stock recommendations for 16 December from MarketSmith India"
- INDIANB.NS (INDIAN BANK) score 54.3 — "AUSTRALIA SELLS NEARLY HALF ITS GOLD AS KALSHI ODDS DROP The Reserve Bank of Australia rev"
- BAC (Bank of America Corporation) score 46.2 — "AUSTRALIA SELLS NEARLY HALF ITS GOLD AS KALSHI ODDS DROP The Reserve Bank of Australia rev"
- HDB (HDFC Bank Limited) score 43.2 — "AUSTRALIA SELLS NEARLY HALF ITS GOLD AS KALSHI ODDS DROP The Reserve Bank of Australia rev"
- IDBI.NS (IDBI BANK LIMITED) score 41.7 — "AUSTRALIA SELLS NEARLY HALF ITS GOLD AS KALSHI ODDS DROP The Reserve Bank of Australia rev"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 41.7 — "AUSTRALIA SELLS NEARLY HALF ITS GOLD AS KALSHI ODDS DROP The Reserve Bank of Australia rev"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 41.7 — "AUSTRALIA SELLS NEARLY HALF ITS GOLD AS KALSHI ODDS DROP The Reserve Bank of Australia rev"
- TGT (Target Corporation) score 34.1 — "FED'S WILLIAMS SIGNALS MORE RATE HIKES IN 2027 New York Fed President John Williams expect"
- TECHM.NS (TECH MAHINDRA LIMITED) score 31.6 — "BANK OF CANADA WARNS AI FINANCING RISKS COULD TRIGGER BROADER MARKET SELLOFF Bank of Canad"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 31.5 — "BANK OF CANADA WARNS AI FINANCING RISKS COULD TRIGGER BROADER MARKET SELLOFF Bank of Canad"
- TECH (Bio-Techne Corp) score 31.5 — "BANK OF CANADA WARNS AI FINANCING RISKS COULD TRIGGER BROADER MARKET SELLOFF Bank of Canad"
- CHKP (Check Point Software Technolog) score 30.9 — "Gold, silver prices India forecast: Where should investors bet in 2027? Check Kotak Neo's "
- OHI (Omega Healthcare Investors, In) score 28.0 — "BITCOIN REALIZED LOSSES HIT HIGHEST LEVEL SINCE 2016 Bitcoin's 7-day average realized loss"
- 301077.SZ (CHINASTARS) score 27.4 — "US ‘willing’ to export more chips to China, Trump tells Xi after G20 – as it happened"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 25.8 — "OPENAI'S SAM ALTMAN PUSHES FOR FEDERAL AI REGULATION AND NEW OVERSIGHT AGENCY OpenAI CEO S"
- NVDA (NVIDIA Corporation) score 20.8 — "NVDA $ORCL - NVIDIA REPORTEDLY BEHIND ORACLE'S $15.7 BILLION VENDOR FINANCING Nvidia provi"
- BLLN (BillionToOne, Inc.) score 18.6 — "BITCOIN REALIZED LOSSES HIT HIGHEST LEVEL SINCE 2016 Bitcoin's 7-day average realized loss"
- BOND (PIMCO Active Bond Exchange-Tra) score 18.5 — "Indian bonds tiptoe as oil, US yields turn higher"
- LTH (Life Time Group Holdings, Inc.) score 18.3 — "Sensex trades below 84,000 as global selloff rattles investor sentiment"
- COIN (Coinbase Global, Inc.) score 17.6 — "TRUMP: US TOTALLY REJECTS ANY GLOBAL ATTEMPT TO OVERRGULATE ARTIFICAL INTELLIGENCE"
- TATASTEEL.BO (TATA STEEL LTD.) score 12.1 — "This smallcap stock zooms 14% after signing  ₹10,000-crore steel plant MoU with Maharashtr"
- JIOFIN.BO (Jio Financial Services Limited) score 11.1 — "FED'S WILLIAMS SIGNALS MORE RATE HIKES IN 2027 New York Fed President John Williams expect"
- GLO.PA (GL Events) score 10.6 — "Oracle shares climb 11% after Q2 earnings beat estimates; cloud revenue jumps 80% to $14.3"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 10.2 — "InCred Holdings, Veritas Finance make subdued stock market debut"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.5 — "How PC Jeweller shares jumped 5% after falling 15% in 5 sessions | Technical experts decod"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 9.2 — "Why are steel stocks gaining in a weak market? Jindal Steel, JSW Steel, Tata Steel rise up"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 9.2 — "Why are steel stocks gaining in a weak market? Jindal Steel, JSW Steel, Tata Steel rise up"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 8.1 — "InCred Holdings, Veritas Finance make subdued stock market debut"
- JUSTDIAL.BO (JUST DIAL LTD.) score 7.3 — "Did New York Fed President John Williams just tip the central bank’s hand? Goldman Sachs t"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 6.5 — "Nvidia Plunges 50% From High as Huang Scrutiny Lingers Over Firm"
- TSLA (Tesla, Inc.) score 6.0 — "MUSK: THANK YOU TO THE EUROPEAN UNION MEMBER COUNTRIES WHO VOTED OVERWHELMINGLY TO APPROVE"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.0 — "Adani Ports, BEL among Motilal Oswal’s top 10 least attractive stocks. Do you own any?"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.7 — "SPOT GOLD PARES GAINS AFTER US PPI DATA, LAST UP 1% AT $3,701.15/OZ"
- SPICEJET.BO (SPICEJET LTD.) score 4.1 — "SpiceJet's BSE trading trouble: SAT refuses to overturn BSE’s suspension of share trading;"
- MS (Morgan Stanley) score 3.3 — "JP Morgan, Jefferies cut S&P 500 targets as AI risks and Fed uncertainty cloud outlook"
- ETERNAL.NS (ETERNAL LIMITED) score 2.7 — "Bharat Forge, Eternal among the latest stock holdings of Government of Singapore. Check th"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.4 — "Stocks to Watch, Dec 15: L&T, Apollo Hospital, Happiest Minds, Fedbank, Ultratech"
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