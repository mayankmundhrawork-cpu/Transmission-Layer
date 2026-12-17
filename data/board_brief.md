# Transmission Layer — board brief · 2026-12-17 10:56Z

data as of **2026-12-17** · 97 series · 11 red / 31 amber · 8 events surfaced (22 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.821, 6d in regime; vol-pct 0.809, breadth-off 0.833, Markov P(high-vol) 0.344)
- [INVERTED] **safe_haven_gold** — corr20 -0.37, corr60 -0.24, last shift 2026-10-27. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.95, corr60 0.91, last shift 2026-02-05. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.53, corr60 0.22, last shift 2026-09-25. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.14, corr60 -0.04, last shift 2026-10-28. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.92, corr60 -0.9, last shift 2026-10-22. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.11, corr60 0.02, last shift 2026-10-14. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.1, corr60 -0.0, last shift 2026-08-21. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.47, corr60 0.41, last shift 2026-10-27. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 0.0003061970051474461)
- **SETUP** comex_copper → aud_usd: leads 1d (ccf 0.377, β 0.1074, p 0.00056); driver zc 2.11 → expected 0.487%. Type hit-rate 0.815 (n=1831).
- Track record · residual_reversion: hit-rate **0.509** (n=1183) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.815** (n=1831) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.556** (n=18) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.25] cross-asset · 7 series ↓
- ig_oas [RATES]: last 1.03, z20 2.92, zc 1.22, resid-z 0.13 [quiet], 1d 1.98%, |z20|=2.92; 1y-pct=100
- hy_oas [RATES]: last 3.91, z20 2.24, zc 0.72, resid-z -0.71 [quiet], 1d 1.56%, |z20|=2.24; 1y-pct=100
- dow_jones [INDICES]: last 47899.12, z20 -2.04, zc 0.30, resid-z 0.57 [quiet], 1d 0.39%, |z20|=2.04
- dyn_bac [EQUITIES]: last 44.76, z20 -1.64, zc 0.86, resid-z 0.33 [quiet], 1d 1.24%, 1y-pct=1
- sp500 [INDICES]: last 6969.90, z20 -1.58, zc 0.83, resid-z -2.21 [unexplained], 1d 1.11%, |z20|=1.58
- russell_2000 [INDICES]: last 2606.90, z20 -1.55, zc 0.62, resid-z 0.71 [quiet], 1d 0.83%, |z20|=1.55
- dyn_nvda [EQUITIES]: last 123.06, z20 -1.41, zc 0.76, resid-z 0.59 [quiet], 1d 3.22%, 1y-pct=0
- **Mechanism**: cross-asset · 7 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-21 (z-distance 0.73).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho -0.522 via ig_oas, z 1.03, reacted)
- Watch next: dyn_tsla (inverse) — not yet - watch; rho -0.657 vs hy_oas, historically leads by 2d
- Watch next: ftse_100 (co-move) — not yet - watch; rho 0.595 vs dow_jones, historically leads by 1d
- Watch next: btc_usd (co-move) — not yet - watch; rho 0.551 vs dyn_nvda, historically leads by 5d
- Watch next: vix (co-move) — not yet - watch; rho 0.506 vs ig_oas, historically leads by 5d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.586 vs ig_oas
- **India receivers**: midcap_largecap_ratio (rho -0.522, z 1.03)
- Source: US Stock Market Today: Nasdaq futures jump 2% as AI rally lifts sentiment; Nvidia gains 5%, Micron results in focus — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/us-stock-market-today-nasdaq-futures-jump-2-as-ai-rally-lifts-sentiment-nvidia-gains-5-micron-results-in-focus-11797501637645.html
- Source: The stock market is pricing in almost double the recession risk that Wall Street economists see — MarketWatch Top, 2026-12-17. https://www.marketwatch.com/story/the-stock-market-is-pricing-in-almost-double-the-recession-risk-that-wall-street-economists-see-f448220a?mod=mw_rss_topstories
- Source: Anthropic eyes $17 billion debt for Nvidia chips — ET Markets, 2026-12-17. https://economictimes.indiatimes.com/markets/us-stocks/news/anthropic-eyes-17-billion-debt-for-nvidia-chips/articleshow/136807497.cms
- Historical analogues: 2025-10-21 (d=0.73), 2025-08-28 (d=1.21), 2025-04-30 (d=1.23)

### [RED 6.43] cross-asset · 3 series ↑
- comex_gold [COMMODITIES]: last 3699.20, z20 0.18, zc 0.96, resid-z 0.87 [quiet], 1d 1.66%, 1y-pct=5; co-occur[gold_silver] same-direction (channel VALID)
- comex_silver [COMMODITIES]: last 43.47, z20 0.15, zc 1.66, resid-z 2.08 [unexplained], 1d 5.05%, 1y-pct=5; co-occur[gold_silver] same-direction (channel VALID)
- gold_silver_ratio [DERIVED]: last 85.10, z20 -0.11, zc n/a, resid-z n/a [quiet], 1d -3.23%, GSR>85 (extreme high); 1y-pct=96
- **Mechanism**: cross-asset · 3 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.551 via comex_gold, z -1.36, reacted); nifty_metal (rho 0.441 via comex_silver, z -1.34, reacted)
- Watch next: comex_copper (co-move) — not yet - watch; rho 0.61 vs comex_gold, historically leads by 4d
- Watch next: dax (co-move) — not yet - watch; rho 0.602 vs comex_gold
- Watch next: stoxx_50 (co-move) — not yet - watch; rho 0.595 vs comex_gold
- **India receivers**: dyn_muthootfin_ns (rho 0.551, z -1.36); nifty_metal (rho 0.441, z -1.34)
- Source: Bears hold Bitcoin, loses 50% value this year, faring worse than stocks, bonds, commodities, gold amid tumultuous year — Mint Markets, 2026-12-17. https://www.livemint.com/market/cryptocurrency/bears-hold-bitcoin-loses-50-pc-value-this-year-faring-worse-than-stocks-bonds-commodities-and-gold-amid-tumultuous-2026-11797499603188.html
- Source: Today’s Gold Rate in India December 17: Gold prices down in Delhi, Mumbai, Kolkata, Chennai, Bengaluru — BusinessLine Mkts, 2026-12-17. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-delhi-mumbai-kolkata-chennai-bengaluru-hyderabad-pune-gold-rates-metro-cities-december-17-2026/article71826315.ece
- Source: Today’s Gold Rate in India December 17: Gold prices down in Coimbatore, Nagpur, Visakhapatnam, Surat, Jaipur — BusinessLine Mkts, 2026-12-17. https://www.thehindubusinessline.com/gold-rate-today/gold-price-today-in-coimbatore-nagpur-visakhapatnam-surat-jaipur-lucknow-chandigarh-gold-rates-other-cities-december-17-2026/article71826316.ece
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.29)

### [RED 6.28] dyn_inoxindia_ns ↑
- dyn_inoxindia_ns [EQUITIES]: last 2686.40, z20 4.28, zc 4.53, resid-z 3.61 [unexplained], 1d 12.67%, |z20|=4.28; 1y-pct=100
- **Mechanism**: dyn_inoxindia_ns ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho 0.384 via dyn_inoxindia_ns, z 1.03, reacted)
- **India receivers**: midcap_largecap_ratio (rho 0.384, z 1.03)
- Source: Multibagger stock INOX India share price jumps 13%, hits 52-week high; will rally continue after 140% gains in 2026? — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/multibagger-stock-inox-india-share-price-jumps-13-hits-52-week-high-will-rally-continue-after-140-gains-in-2026-11797490728570.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-18 (d=0.04), 2025-06-30 (d=0.07)

### [RED 6.0] dyn_4417_t ↓
- dyn_4417_t [EQUITIES]: last 8380.00, z20 -4.00, zc -0.29, resid-z 0.26 [quiet], 1d -0.95%, |z20|=4.00
- **Mechanism**: dyn_4417_t ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_coalindia_ns (rho -0.484 via dyn_4417_t, z -0.39, quiet)
- **India receivers**: dyn_coalindia_ns (rho -0.484, z -0.39)
- Source: Unichem Labs share price jumps 13% as USFDA gives VAI status to Goa plant; experts see further upside | Check key levels — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/unichem-labs-share-price-jumps-13-as-usfda-gives-vai-status-to-goa-plant-experts-see-further-upside-check-key-levels-11797484037580.html
- Source: Nifty prediction for tomorrow, December 17: Experts turn cautious as index tests 20-DEMA; 25,500 make-or-break level — Mint Markets, 2026-12-16. https://www.livemint.com/market/stock-market-news/nifty-prediction-for-tomorrow-december-17-experts-turn-cautious-25-500-make-or-break-level-rsi-below-60-11797426441568.html
- Source: Gold, silver, copper prices forecast 2027: Why metals fell in 2026? Likely to remain volatile? Experts' views — Mint Markets, 2026-12-16. https://www.livemint.com/market/commodities/gold-silver-copper-prices-forecast-2027-why-metals-fell-in-2026-likely-to-remain-volatile-experts-views-11797409776719.html
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [AMBER 5.81] cross-asset · 3 series ↓
- dyn_coin [EQUITIES]: last 86.60, z20 -2.49, zc -0.86, resid-z -0.05 [quiet], 1d -4.10%, |z20|=2.49; 1y-pct=0
- btc_usd [CRYPTO]: last 45350.99, z20 -0.99, zc 1.25, resid-z -0.21 [quiet], 1d 3.10%, 1y-pct=1
- eth_usd [CRYPTO]: last 1422.03, z20 -0.83, zc 1.23, resid-z -0.66 [quiet], 1d 4.65%, 1y-pct=2
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-12-29 (z-distance 0.18).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.596 vs dyn_coin, historically leads by 1d
- Watch next: vix (inverse) — not yet - watch; rho -0.588 vs dyn_coin, historically leads by 2d
- Source: Bears hold Bitcoin, loses 50% value this year, faring worse than stocks, bonds, commodities, gold amid tumultuous year — Mint Markets, 2026-12-17. https://www.livemint.com/market/cryptocurrency/bears-hold-bitcoin-loses-50-pc-value-this-year-faring-worse-than-stocks-bonds-commodities-and-gold-amid-tumultuous-2026-11797499603188.html
- Source: Soaring LNG Prices Push Global Coal Demand Toward Another Record High — OilPrice, 2026-12-17. https://oilprice.com/Latest-Energy-News/World-News/Soaring-LNG-Prices-Push-Global-Coal-Demand-Toward-Another-Record-High.html
- Source: Sensex, Nifty open lower despite global tech rebound — BusinessLine Mkts, 2026-12-17. https://www.thehindubusinessline.com/markets/sensex-nifty-open-lower-despite-global-tech-rebound/article71825585.ece
- Historical analogues: 2025-12-29 (d=0.18), 2025-10-30 (d=0.24), 2025-10-23 (d=0.32)

### [AMBER 5.0] equities · 2 series ↓
- dyn_adanient_bo [EQUITIES]: last 2403.00, z20 -2.17, zc -0.44, resid-z -0.34 [quiet], 1d -0.76%, |z20|=2.17
- dyn_jiofin_bo [EQUITIES]: last 210.70, z20 -1.59, zc -0.02, resid-z 0.12 [quiet], 1d -0.02%, 1y-pct=2
- **Mechanism**: equities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho 0.79 via dyn_jiofin_bo, z 0.08, quiet); nifty_metal (rho 0.715 via dyn_adanient_bo, z -1.34, reacted); nifty_50 (rho 0.669 via dyn_jiofin_bo, z -0.46, quiet); nifty_fmcg (rho 0.594 via dyn_adanient_bo, z -0.31, quiet); dyn_muthootfin_ns (rho 0.589 via dyn_adanient_bo, z -1.36, reacted)
- Watch next: nifty_50 (co-move) — not yet - watch; rho 0.544 vs dyn_adanient_bo, historically leads by 3d
- Watch next: nifty_midcap_100 (co-move) — not yet - watch; rho 0.657 vs dyn_adanient_bo
- Watch next: nifty_fmcg (co-move) — not yet - watch; rho 0.594 vs dyn_adanient_bo
- **India receivers**: nifty_midcap_100 (rho 0.79, z 0.08); nifty_metal (rho 0.715, z -1.34); nifty_50 (rho 0.669, z -0.46); nifty_fmcg (rho 0.594, z -0.31)
- Source: HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock picks for 2027; check full list — Mint Markets, 2026-12-17. https://www.livemint.com/market/stock-market-news/hdfc-bank-airtel-eternal-groww-adani-energy-and-more-jefferies-reveals-top-10-stock-picks-for-2027-check-full-list-11797486230319.html
- Source: Rs 1.17 lakh crore wipeout! TCS, Adani Green, among top 10 biggest wealth eroders in 5 years — ET Markets, 2026-12-17. https://economictimes.indiatimes.com/markets/stocks/news/rs-1-17-lakh-crore-wipeout-tcs-adani-green-among-top-10-biggest-wealth-eroders-in-5-years/slideshow/136809731.cms
- Source: SEBI expands framework for Electronic Gold Receipts and vaulting services — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/sebi-expands-framework-for-electronic-gold-receipts-and-vaulting-services/article71823471.ece
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.23), 2026-01-05 (d=0.29)

### [AMBER 4.54] rates · 2 series ↓
- ust_10y [RATES]: last 4.84, z20 -1.71, zc -0.37, resid-z 0.38 [quiet], 1d -0.41%, |z20|=1.71
- ust_30y [RATES]: last 5.24, z20 -1.62, zc 0.00, resid-z 0.58 [quiet], 1d 0.00%, |z20|=1.62
- **Mechanism**: rates · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: eur_inr (rho 0.373 via ust_30y, z -1.41, reacted)
- Watch next: dyn_bond (inverse) — not yet - watch; rho -0.928 vs ust_10y
- Watch next: kospi (co-move) — not yet - watch; rho 0.57 vs ust_10y, historically leads by 1d
- Watch next: dyn_tsla (co-move) — not yet - watch; rho 0.528 vs ust_10y
- **India receivers**: eur_inr (rho 0.373, z -1.41)
- Source: India 10-year bond yield at 3-week low on lower oil prices, steady Treasury yields — ET Markets, 2026-12-15. https://economictimes.indiatimes.com/markets/bonds/india-10-year-bond-yield-at-3-week-low-on-lower-oil-prices-steady-treasury-yields/articleshow/136759062.cms
- Historical analogues: 2026-05-22 (d=0.0), 2026-03-30 (d=0.11), 2025-05-16 (d=0.19)

### [RED 4.5] dyn_tech ↑
- dyn_tech [EQUITIES]: last 72.99, z20 2.50, zc 0.00, resid-z -0.02 [quiet], 1d 0.00%, |z20|=2.50; 1y-pct=99
- **Mechanism**: dyn_tech ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: Sensex, Nifty open lower despite global tech rebound — BusinessLine Mkts, 2026-12-17. https://www.thehindubusinessline.com/markets/sensex-nifty-open-lower-despite-global-tech-rebound/article71825585.ece
- Source: India tech stocks’ lead over Asian peers faces Accenture earnings test — ET Markets, 2026-12-17. https://economictimes.indiatimes.com/markets/stocks/news/india-tech-stocks-lead-over-asian-peers-faces-accenture-earnings-test/articleshow/136807592.cms
- Source: India Tech’s Widest Lead in Asia Since 2000 Faces Accenture Test — Mint Markets, 2026-12-17. https://www.livemint.com/market/india-tech-s-widest-lead-in-asia-since-2000-faces-accenture-test-11797470869798.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-12 (d=0.0), 2025-05-19 (d=0.0)

## Watchlist (below surfacing floor)
dyn_lth ↓ (4.32), dyn_mu ↑ (4.18), dyn_2545_tw ↓ (4.02), fx · 3 series ↓ (4.01), dxy ↑ (3.84), dyn_eternal_ns ↑ (3.81), usd_cny ↑ (3.77), dyn_muthootfin_ns ↓ (3.36), dyn_atherenerg_ns ↑ (3.3), sofr ↑ (2.87), hang_seng ↓ (2.07), comex_copper ↓ (2.04)

## India macro
- nifty_50: 25662.5508 (1d -0.02%, z20 -0.46, flag none)
- nifty_midcap_100: 62135.6484 (1d 0.45%, z20 0.08, flag none)
- usd_inr: 92.0900 (1d 0.09%, z20 -1.49, flag none)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4213 (1d 0.46%, z20 1.03, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-1d · Kharif sowing data T-1d · IMD weekly rainfall T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 95.9 — "Gift Nifty indicates a cautious beginning for Indian stocks on Thursday"
- INOXINDIA.NS (INOX INDIA LIMITED) score 90.1 — "Gift Nifty indicates a cautious beginning for Indian stocks on Thursday"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 89.9 — "Gift Nifty indicates a cautious beginning for Indian stocks on Thursday"
- INDIANB.NS (INDIAN BANK) score 60.1 — "Gift Nifty indicates a cautious beginning for Indian stocks on Thursday"
- BAC (Bank of America Corporation) score 50.0 — "From HDFC Bank to Groww: Jefferies bets on these 10 stocks for 2027"
- HDB (HDFC Bank Limited) score 47.9 — "From HDFC Bank to Groww: Jefferies bets on these 10 stocks for 2027"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 45.7 — "From HDFC Bank to Groww: Jefferies bets on these 10 stocks for 2027"
- IDBI.NS (IDBI BANK LIMITED) score 44.7 — "From HDFC Bank to Groww: Jefferies bets on these 10 stocks for 2027"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 44.7 — "From HDFC Bank to Groww: Jefferies bets on these 10 stocks for 2027"
- TGT (Target Corporation) score 38.7 — "Siemens share price extends rally for fourth session, gains 12%; what's driving the stock?"
- CHKP (Check Point Software Technolog) score 35.4 — "How India-EU trade deal will impact Gokaldas Exports, SRF, Bharat Forge stocks and others "
- TECHM.NS (TECH MAHINDRA LIMITED) score 35.0 — "India tech stocks’ lead over Asian peers faces Accenture earnings test"
- OHI (Omega Healthcare Investors, In) score 34.8 — "Demerger News: HFCL promoter group MNV Alliances raises stake ahead of business split - Wh"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 34.1 — "India tech stocks’ lead over Asian peers faces Accenture earnings test"
- TECH (Bio-Techne Corp) score 34.1 — "India tech stocks’ lead over Asian peers faces Accenture earnings test"
- 301077.SZ (CHINASTARS) score 27.6 — "China launches space centres to track junk and avoid collisions in orbit"
- BLLN (BillionToOne, Inc.) score 27.3 — "Anthropic eyes $17 billion debt for Nvidia chips"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 23.9 — "HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock p"
- NVDA (NVIDIA Corporation) score 21.8 — "Anthropic eyes $17 billion debt for Nvidia chips"
- LTH (Life Time Group Holdings, Inc.) score 21.4 — "US Stock Market Today: Nasdaq futures jump 2% as AI rally lifts sentiment; Nvidia gains 5%"
- COIN (Coinbase Global, Inc.) score 20.2 — "Sensex, Nifty open lower despite global tech rebound"
- BOND (PIMCO Active Bond Exchange-Tra) score 19.9 — "India bonds slip as Brent surges 5.5% in two sessions, fans inflation worries"
- JIOFIN.BO (Jio Financial Services Limited) score 18.4 — "Stocks to Watch, Dec 17: Hindalco, Nippon Life, Jio Financial"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 14.1 — "Gold rates fluctuations impact: IIFL Finance vs Muthoot vs Manappuram shares - JPMorgan wa"
- TATASTEEL.BO (TATA STEEL LTD.) score 12.3 — "Small-cap stock under  ₹100 Jai Balaji shares gain 31% in 2 days on  ₹10,000 cr Maharashtr"
- GLO.PA (GL Events) score 10.1 — "Accenture Q1 results FY 2027 expectations: Why shares fell 3% ahead of earnings; revenue a"
- JUSTDIAL.BO (JUST DIAL LTD.) score 9.3 — "U.S. JUSTICE DEPARTMENT TARGETED IN MASSIVE AI-POWERED CYBERATTACK Hackers reportedly comp"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.3 — "Unichem Labs share price jumps 13% as USFDA gives VAI status to Goa plant; experts see fur"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 9.0 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 9.0 — "Willing to pick a Tata Group stock? Tata Motors vs Tata Steel: Which stock to buy amid Ind"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 9.0 — "Gold rates fluctuations impact: IIFL Finance vs Muthoot vs Manappuram shares - JPMorgan wa"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.7 — "Rs 1.17 lakh crore wipeout! TCS, Adani Green, among top 10 biggest wealth eroders in 5 yea"
- TSLA (Tesla, Inc.) score 6.5 — "TESLA SEEKS DRIVERLESS VEHICLE TESTING PERMIT IN CALIFORNIA"
- MU (Micron Technology, Inc.) score 6.4 — "Micron stock surges on expanded Apple deal ahead of earnings"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 5.9 — "Nvidia shares down 45% since affair row! How Jensen Huang's new revelations, China chip ha"
- BZ=F (Brent Crude Oil Last Day Finan) score 5.4 — "FED'S BOWMAN: SUPPORTED LAST WEEK'S RATE HIKE"
- MS (Morgan Stanley) score 3.6 — "Gold rates fluctuations impact: IIFL Finance vs Muthoot vs Manappuram shares - JPMorgan wa"
- ETERNAL.NS (ETERNAL LIMITED) score 3.1 — "HDFC Bank, Airtel, Eternal, Groww, Adani Energy and more: Jefferies reveals top 10 stock p"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.8 — "GOLDMAN, APOLLO WEIGH $17 BILLION CHIP DEBT DEAL FOR ANTHROPIC"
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