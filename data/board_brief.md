# Transmission Layer — board brief · 2026-12-16 23:03Z

data as of **2026-12-16** · 97 series · 12 red / 36 amber · 8 events surfaced (26 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: RISK_OFF** (score 0.866, 5d in regime; vol-pct 0.85, breadth-off 0.882, Markov P(high-vol) 0.327)
- [INVERTED] **safe_haven_gold** — corr20 -0.38, corr60 -0.24, last shift 2026-10-26. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.94, corr60 0.89, last shift 2026-02-04. Channel: monetary metals co-move; ratio extremes are rotations
- [WEAK] **metal_copper_channel** — corr20 0.53, corr60 0.24, last shift 2026-09-24. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.13, corr60 0.01, last shift 2026-10-27. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.93, corr60 -0.9, last shift 2026-09-25. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 -0.06, corr60 0.05, last shift 2026-10-13. Channel: broad dollar strength -> EM FX weakness incl INR
- [WEAK] **real_rates_gold_inverse** — corr20 0.1, corr60 -0.0, last shift 2026-08-13. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.49, corr60 0.42, last shift 2026-10-26. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **1 of 88** scanned series survive multiplicity control (effective p ≤ 4.761345828718788e-08)
- **SETUP** dxy → usd_jpy: leads 1d (ccf 0.645, β 0.8889, p 0.0); driver zc 2.3 → expected 0.713%. Type hit-rate 0.815 (n=1826).
- **SETUP** dxy → usd_brl: leads 1d (ccf 0.312, β 0.6857, p 0.0); driver zc 2.3 → expected 0.55%. Type hit-rate 0.815 (n=1826).
- Track record · residual_reversion: hit-rate **0.509** (n=1178) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.815** (n=1826) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.579** (n=19) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 7.85] dxy ↑
- dxy [FX]: last 106.57, z20 2.85, zc 2.30, resid-z -1.19 [moved], 1d 0.80%, 20d range extreme; |z20|=2.85; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_techm_ns (rho -0.414 via dxy, z 0.75, quiet); dyn_tataelxsi_ns (rho -0.381 via dxy, z -1.65, reacted); nifty_it (rho -0.379 via dxy, z -0.09, quiet); dyn_cartrade_ns (rho 0.365 via dxy, z 1.19, reacted); nifty_50 (rho -0.355 via dxy, z -0.42, quiet)
- Watch next: dyn_bond (inverse) — not yet - watch; rho -0.52 vs dxy, historically leads by 1d
- Watch next: dyn_hdb (inverse) — not yet - watch; rho -0.528 vs dxy
- **India receivers**: dyn_techm_ns (rho -0.414, z 0.75); dyn_tataelxsi_ns (rho -0.381, z -1.65); nifty_it (rho -0.379, z -0.09); dyn_cartrade_ns (rho 0.365, z 1.19)
- Source: Rupee trips to 92.09 against US dollar as Fed rate hike bets lift greenback — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/forex/rupee-trips-to-9209-against-us-dollar-as-fed-rate-hike-bets-lift-greenback/article71822098.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

### [RED 7.62] commodities · 2 series ↓
- brent [COMMODITIES]: last 84.89, z20 -1.79, zc 0.73, resid-z 0.92 [quiet], 1d 2.07%, 1-session move +2.07% ≥ 1.5%; |z20|=1.79; co-occur[inr_oil] suppressed: channel WEAK
- wti [COMMODITIES]: last 78.72, z20 -1.31, zc 1.26, resid-z 1.41 [quiet], 1d 3.47%, 1-session move +3.47% ≥ 1.5%
- **Mechanism**: commodities · 2 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_jiofin_bo (rho -0.443 via brent, z -1.58, reacted); dyn_inoxindia_ns (rho -0.416 via brent, z 1.4, reacted); nifty_midcap_100 (rho -0.366 via wti, z -0.47, quiet); nifty_fmcg (rho -0.359 via brent, z -0.55, quiet)
- **India receivers**: dyn_jiofin_bo (rho -0.443, z -1.58); dyn_inoxindia_ns (rho -0.416, z 1.4); nifty_midcap_100 (rho -0.366, z -0.47); nifty_fmcg (rho -0.359, z -0.55)
- Source: Oil Glut Forecasts Face a Major Wild Card in 2027 — OilPrice, 2026-12-16. https://oilprice.com/Energy/Crude-Oil/Oil-Glut-Forecasts-Face-a-Major-Wild-Card-in-2027.html
- Source: Oil Jumps as Drones Hit Tankers Off Iraq for a Second Day — OilPrice, 2026-12-16. https://oilprice.com/Latest-Energy-News/World-News/Oil-Jumps-as-Drones-Hit-Tankers-Off-Iraq-for-a-Second-Day.html
- Source: Dallas Fed: America's Oil Patch Is No Longer Chasing Higher Prices — OilPrice, 2026-12-16. https://oilprice.com/Energy/Crude-Oil/Americas-Oil-Patch-Is-No-Longer-Chasing-Higher-Prices.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-04-29 (d=0.06), 2025-08-14 (d=0.06)

### [RED 7.43] cross-asset · 4 series ↓
- comex_copper [COMMODITIES]: last 5.34, z20 -1.25, zc 0.83, resid-z 0.76 [quiet], 1d 1.78%, 1y-pct=1
- gold_silver_ratio [DERIVED]: last 86.40, z20 0.76, zc n/a, resid-z n/a [quiet], 1d -0.75%, GSR>85 (extreme high); 1y-pct=98
- comex_silver [COMMODITIES]: last 42.55, z20 -0.52, zc -0.31, resid-z 1.15 [quiet], 1d -0.90%, 1y-pct=2; co-occur[gold_silver] same-direction (channel VALID)
- comex_gold [COMMODITIES]: last 3676.50, z20 -0.15, zc -1.22, resid-z 0.87 [quiet], 1d -1.65%, 1y-pct=3; co-occur[gold_silver] same-direction (channel VALID)
- **Mechanism**: cross-asset · 4 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_muthootfin_ns (rho 0.587 via comex_silver, z -0.77, quiet); nifty_metal (rho 0.483 via comex_silver, z -1.19, reacted); dyn_aplapollo_ns (rho 0.388 via comex_copper, z -0.46, quiet)
- Watch next: dyn_muthootfin_ns (co-move) — not yet - watch; rho 0.587 vs comex_silver, historically leads by 4d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.514 vs gold_silver_ratio, historically leads by 5d
- **India receivers**: dyn_muthootfin_ns (rho 0.587, z -0.77); nifty_metal (rho 0.483, z -1.19); dyn_aplapollo_ns (rho 0.388, z -0.46)
- Source: Gold, silver extend slide: Four developments investors need to watch — Mint Markets, 2026-12-16. https://www.livemint.com/market/commodities/gold-silver-extend-slide-four-developments-investors-need-to-watch-11797445247464.html
- Source: SEBI expands framework for Electronic Gold Receipts and vaulting services — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/sebi-expands-framework-for-electronic-gold-receipts-and-vaulting-services/article71823471.ece
- Source: Two battered silver miners are joining forces in a $2.6 billion deal. Here’s what it means for the beaten-down metal. — MarketWatch Top, 2026-12-16. https://www.marketwatch.com/story/two-battered-silver-miners-are-joining-forces-in-a-2-6-billion-deal-heres-what-it-means-for-the-beaten-down-metal-ab6c102d?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2026-05-15 (d=0.21), 2025-07-30 (d=0.34)

### [RED 7.25] cross-asset · 7 series ↓
- ig_oas [RATES]: last 1.03, z20 2.92, zc 1.22, resid-z 0.13 [quiet], 1d 1.98%, |z20|=2.92; 1y-pct=100
- hy_oas [RATES]: last 3.91, z20 2.24, zc 0.72, resid-z -0.71 [quiet], 1d 1.56%, |z20|=2.24; 1y-pct=100
- dow_jones [INDICES]: last 47899.12, z20 -2.04, zc 0.30, resid-z 0.50 [quiet], 1d 0.39%, |z20|=2.04
- dyn_bac [EQUITIES]: last 44.76, z20 -1.64, zc 0.86, resid-z 0.33 [quiet], 1d 1.24%, 1y-pct=1
- sp500 [INDICES]: last 6969.90, z20 -1.58, zc 0.83, resid-z -2.21 [unexplained], 1d 1.11%, |z20|=1.58
- russell_2000 [INDICES]: last 2606.90, z20 -1.55, zc 0.62, resid-z 0.68 [quiet], 1d 0.83%, |z20|=1.55
- dyn_nvda [EQUITIES]: last 123.06, z20 -1.41, zc 0.77, resid-z 0.59 [quiet], 1d 3.22%, 1y-pct=0
- **Mechanism**: cross-asset · 7 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-21 (z-distance 0.73).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: midcap_largecap_ratio (rho -0.518 via ig_oas, z 0.0, quiet)
- Watch next: dyn_tsla (inverse) — not yet - watch; rho -0.657 vs hy_oas, historically leads by 2d
- Watch next: vix (co-move) — not yet - watch; rho 0.504 vs ig_oas, historically leads by 5d
- Watch next: nasdaq_100 (inverse) — not yet - watch; rho -0.586 vs ig_oas
- Watch next: midcap_largecap_ratio (inverse) — not yet - watch; rho -0.518 vs ig_oas
- **India receivers**: midcap_largecap_ratio (rho -0.518, z 0.0)
- Source: Nvidia’s stock edges higher, but the company’s challenges are mounting — MarketWatch Top, 2026-12-16. https://www.marketwatch.com/story/nvidias-stock-rallies-but-the-companys-challenges-are-mounting-872c87f7?mod=mw_rss_topstories
- Source: Micron’s earnings report is expected to show major growth — but Wall Street is jittery — MarketWatch Top, 2026-12-16. https://www.marketwatch.com/story/microns-earnings-report-is-expected-to-show-major-growth-but-wall-street-is-jittery-beea1707?mod=mw_rss_topstories
- Source: For the first time since 1941, the S&P 500 is on pace to book losses in each of the final four months of a year — MarketWatch Top, 2026-12-16. https://www.marketwatch.com/story/for-the-first-time-since-1941-the-s-p-500-is-on-pace-to-book-losses-in-each-of-the-final-four-months-of-a-year-55e93c38?mod=mw_rss_topstories
- Historical analogues: 2025-10-21 (d=0.73), 2025-08-28 (d=1.21), 2025-04-30 (d=1.23)

### [RED 6.66] usd_inr ↓
- usd_inr [FX]: last 92.08, z20 -1.66, zc -0.31, resid-z -0.58 [quiet], 1d -0.11%, 20d range extreme; |z20|=1.66; co-occur[inr_oil] suppressed: channel WEAK
- **Mechanism**: usd_inr ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_it (rho -0.555 via usd_inr, z -0.09, quiet); dyn_tataelxsi_ns (rho -0.483 via usd_inr, z -1.65, reacted); dyn_justdial_bo (rho -0.383 via usd_inr, z 0.6, quiet)
- Watch next: nifty_it (inverse) — not yet - watch; rho -0.555 vs usd_inr
- **India receivers**: nifty_it (rho -0.555, z -0.09); dyn_tataelxsi_ns (rho -0.483, z -1.65); dyn_justdial_bo (rho -0.383, z 0.6)
- Source: Rupee sheds 12 paise to settle at 92.11 against US dollar — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-sheds-12-paise-to-settle-at-92-11-against-us-dollar/articleshow/136788176.cms
- Source: Rupee trips to 92.09 against US dollar as Fed rate hike bets lift greenback — BusinessLine Mkts, 2026-12-16. https://www.thehindubusinessline.com/markets/forex/rupee-trips-to-9209-against-us-dollar-as-fed-rate-hike-bets-lift-greenback/article71822098.ece
- Source: Rupee falls by 11 paise to 92.10 against US dollar in early trade — ET Markets, 2026-12-16. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-falls-by-11-paise-to-92-10-against-us-dollar-in-early-trade/articleshow/136778000.cms
- Historical analogues: 2026-07-10 (d=0.0), 2025-09-16 (d=0.01), 2026-05-29 (d=0.02)

### [RED 6.47] usd_cny ↑
- usd_cny [FX]: last 6.71, z20 6.47, zc 4.19, resid-z 5.46 [unexplained], 1d 0.49%, |z20|=6.47
- **Mechanism**: usd_cny ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-09-25 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_midcap_100 (rho -0.065 via usd_cny, leads 4d, z -0.47, quiet)
- Watch next: nifty_midcap_100 (inverse) — not yet - watch; rho -0.065 vs usd_cny, historically leads by 4d
- **India receivers**: nifty_midcap_100 (rho -0.065, z -0.47)
- Historical analogues: 2026-09-25 (d=0.0), 2025-08-22 (d=0.01), 2026-05-05 (d=0.01)

### [AMBER 5.81] cross-asset · 3 series ↓
- dyn_coin [EQUITIES]: last 86.60, z20 -2.49, zc -0.86, resid-z -0.05 [quiet], 1d -4.10%, |z20|=2.49; 1y-pct=0
- eth_usd [CRYPTO]: last 1352.78, z20 -1.51, zc -0.51, resid-z -0.87 [quiet], 1d -1.94%, |z20|=1.51; 1y-pct=0
- btc_usd [CRYPTO]: last 43842.41, z20 -1.35, zc -0.30, resid-z -0.36 [quiet], 1d -0.89%, 1y-pct=0
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-10-22 (z-distance 0.19).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.596 vs dyn_coin, historically leads by 1d
- Watch next: vix (inverse) — not yet - watch; rho -0.584 vs dyn_coin, historically leads by 2d
- Source: BITCOIN SLIDES AS ODDS OF A DROP BELOW $40K SURGE Bitcoin fell 3.9% to $43,455 amid mounting expectations of further Fed rate hikes and persistent ETF outflows. Prediction market odds of Bitcoin falling below $40,000: 🔸 By December 20 — 34% 🔸 By December 27 — 48% 🔸 By January 3, 2027 — 56% US spot B — DeItaone, 2026-12-16. https://t.me/walter_bloomberg/39844
- Source: U.S. BUSINESS ACTIVITY SLUMPS AS FACTORY OUTPUT CONTRACTS AND INFLATION PRESSURES RISE U.S. economic activity slowed sharply in December, with S&P Global's Composite PMI falling to 51.3 from 53.7, its lowest reading since March. Manufacturing output contracted for the first time since May 2025, with — DeItaone, 2026-12-16. https://t.me/walter_bloomberg/39843
- Source: U.S. S&P GLOBAL DECEMBER FLASH COMPOSITE PMI AT 51.3 (VS 53.7 IN NOVEMBER) U.S. S&P GLOBAL DECEMBER FLASH SERVICES PMI AT 51.7 (FORECAST 54.4) U.S. S&P GLOBAL DECEMBER FLASH MANUFACTURING PMI AT 52.2 (FORECAST 54.0) — DeItaone, 2026-12-16. https://t.me/walter_bloomberg/39842
- Historical analogues: 2025-10-22 (d=0.19), 2025-03-31 (d=0.25), 2025-10-30 (d=0.31)

### [RED 5.06] fx · 3 series ↓
- aud_usd [FX]: last 0.64, z20 -3.74, zc -1.00, resid-z -1.97 [unexplained], 1d -1.00%, |z20|=3.74; 1y-pct=0
- gbp_usd [FX]: last 1.28, z20 -3.31, zc -1.82, resid-z -1.88 [unexplained], 1d -0.71%, |z20|=3.31; 1y-pct=0
- eur_usd [FX]: last 1.07, z20 -2.87, zc -1.48, resid-z -1.76 [unexplained], 1d -0.66%, |z20|=2.87; 1y-pct=0
- **Mechanism**: fx · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-06 (z-distance 0.13).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: asx_200 (co-move) — not yet - watch; rho 0.536 vs aud_usd
- Historical analogues: 2026-05-06 (d=0.13), 2025-05-20 (d=0.28), 2026-04-29 (d=0.44)

## Watchlist (below surfacing floor)
rates · 2 series ↓ (4.54), dyn_tech ↑ (4.5), dyn_lth ↓ (4.32), dyn_adanient_bo ↓ (4.22), dyn_mu ↑ (4.18), dyn_2545_tw ↓ (3.98), natgas ↑ (3.58), dyn_jiofin_bo ↓ (3.58), sofr ↑ (2.87), indices · 2 series ↓ (2.72), dyn_aplapollo_ns ↓ (2.46), dyn_indianb_ns ↓ (2.38)

## India macro
- nifty_50: 25651.2500 (1d -0.96%, z20 -0.42, flag none)
- nifty_midcap_100: 61860.0508 (1d -0.89%, z20 -0.47, flag none)
- usd_inr: 92.0800 (1d -0.11%, z20 -1.66, flag red)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4116 (1d 0.07%, z20 0.00, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-2d · Kharif sowing data T-2d · IMD weekly rainfall T-5d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 83.2 — "India’s Crude Oil Imports Slump 16% to Three-Month Low"
- INOXINDIA.NS (INOX INDIA LIMITED) score 77.8 — "India’s Crude Oil Imports Slump 16% to Three-Month Low"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 77.5 — "India’s Crude Oil Imports Slump 16% to Three-Month Low"
- INDIANB.NS (INDIAN BANK) score 55.2 — "OPENAI FACES RESISTANCE FROM SOME BANKS ON EXPANDED CREDIT LINE — SOURCES OPENAI HAS APPRO"
- BAC (Bank of America Corporation) score 47.3 — "OPENAI FACES RESISTANCE FROM SOME BANKS ON EXPANDED CREDIT LINE — SOURCES OPENAI HAS APPRO"
- HDB (HDFC Bank Limited) score 42.6 — "OPENAI FACES RESISTANCE FROM SOME BANKS ON EXPANDED CREDIT LINE — SOURCES OPENAI HAS APPRO"
- IDBI.NS (IDBI BANK LIMITED) score 41.3 — "OPENAI FACES RESISTANCE FROM SOME BANKS ON EXPANDED CREDIT LINE — SOURCES OPENAI HAS APPRO"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 41.3 — "OPENAI FACES RESISTANCE FROM SOME BANKS ON EXPANDED CREDIT LINE — SOURCES OPENAI HAS APPRO"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 41.3 — "OPENAI FACES RESISTANCE FROM SOME BANKS ON EXPANDED CREDIT LINE — SOURCES OPENAI HAS APPRO"
- TGT (Target Corporation) score 35.6 — "FED'S BOWMAN: INFLATION IS TOO HIGH AND PRICE PRESSURES WELL ABOVE TARGET"
- OHI (Omega Healthcare Investors, In) score 33.5 — "Honasa Consumer block deal: Peak XV, Sequoia among investors likely to sell 10% stake: Rep"
- TECHM.NS (TECH MAHINDRA LIMITED) score 32.6 — "AAPL $MU - APPLE AND MICRON ANNOUNCE $8.5 BILLION U.S. MEMORY CHIP PARTNERSHIP Apple and M"
- CHKP (Check Point Software Technolog) score 31.8 — "China’s food safety under fire after diseased pork reportedly clears checks"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 31.6 — "AAPL $MU - APPLE AND MICRON ANNOUNCE $8.5 BILLION U.S. MEMORY CHIP PARTNERSHIP Apple and M"
- TECH (Bio-Techne Corp) score 31.6 — "AAPL $MU - APPLE AND MICRON ANNOUNCE $8.5 BILLION U.S. MEMORY CHIP PARTNERSHIP Apple and M"
- 301077.SZ (CHINASTARS) score 28.8 — "China’s $40 Billion Push Into Central Asia Reaches Outer Space"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 24.6 — "FED'S BOWMAN: IMPORTANT TO WATCH CONDITIONS BEFORE HIKING AGAIN *BOWMAN: IMPORTANT TO GIVE"
- BLLN (BillionToOne, Inc.) score 24.1 — "AAPL $MU - APPLE AND MICRON ANNOUNCE $8.5 BILLION U.S. MEMORY CHIP PARTNERSHIP Apple and M"
- LTH (Life Time Group Holdings, Inc.) score 21.8 — "U.S. BUSINESS ACTIVITY SLUMPS AS FACTORY OUTPUT CONTRACTS AND INFLATION PRESSURES RISE U.S"
- NVDA (NVIDIA Corporation) score 21.1 — "Nvidia’s stock edges higher, but the company’s challenges are mounting"
- COIN (Coinbase Global, Inc.) score 19.3 — "U.S. S&P GLOBAL DECEMBER FLASH COMPOSITE PMI AT 51.3 (VS 53.7 IN NOVEMBER) U.S. S&P GLOBAL"
- BOND (PIMCO Active Bond Exchange-Tra) score 19.0 — "Indian bonds fall, hit by higher oil prices, US yields"
- JIOFIN.BO (Jio Financial Services Limited) score 18.5 — "AAPL $MU - APPLE AND MICRON ANNOUNCE $8.5 BILLION U.S. MEMORY CHIP PARTNERSHIP Apple and M"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 13.6 — "Auto stocks: Buy, hold or sell? Kotak revises targets for TVS Motor, Hero MotoCorp and Baj"
- TATASTEEL.BO (TATA STEEL LTD.) score 11.6 — "Tata Motors PV shares in focus as company to invest  ₹4,000 crore in new plant; stock down"
- GLO.PA (GL Events) score 10.3 — "Zen Technologies shares: Why Elara Capital sees 36% more upside in multibagger stock even "
- JUSTDIAL.BO (JUST DIAL LTD.) score 9.4 — "FED'S BOWMAN: IMPORTANT TO WATCH CONDITIONS BEFORE HIKING AGAIN *BOWMAN: IMPORTANT TO GIVE"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 9.3 — "Nifty prediction for tomorrow, December 17: Experts turn cautious as index tests 20-DEMA; "
- TATAELXSI.NS (TATA ELXSI LIMITED) score 9.0 — "Tata Motors PV shares in focus as company to invest  ₹4,000 crore in new plant; stock down"
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 9.0 — "Tata Motors PV shares in focus as company to invest  ₹4,000 crore in new plant; stock down"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 9.0 — "InCred Holdings end with 8.5% listing gain, Veritas Finance falls 11%"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 6.6 — "Nvidia shares down 45% since affair row! How Jensen Huang's new revelations, China chip ha"
- BZ=F (Brent Crude Oil Last Day Finan) score 6.0 — "FED'S BOWMAN: SUPPORTED LAST WEEK'S RATE HIKE"
- TSLA (Tesla, Inc.) score 5.3 — "MUSK: THANK YOU TO THE EUROPEAN UNION MEMBER COUNTRIES WHO VOTED OVERWHELMINGLY TO APPROVE"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 5.3 — "Adani Ports, BEL among Motilal Oswal’s top 10 least attractive stocks. Do you own any?"
- MU (Micron Technology, Inc.) score 4.9 — "AAPL $MU - APPLE AND MICRON ANNOUNCE $8.5 BILLION U.S. MEMORY CHIP PARTNERSHIP Apple and M"
- MS (Morgan Stanley) score 2.9 — "JP Morgan, Jefferies cut S&P 500 targets as AI risks and Fed uncertainty cloud outlook"
- ETERNAL.NS (ETERNAL LIMITED) score 2.4 — "Bharat Forge, Eternal among the latest stock holdings of Government of Singapore. Check th"
- APLAPOLLO.NS (APL APOLLO TUBES LTD) score 2.1 — "Stocks to Watch, Dec 15: L&T, Apollo Hospital, Happiest Minds, Fedbank, Ultratech"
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