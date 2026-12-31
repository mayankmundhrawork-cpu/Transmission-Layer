# Transmission Layer — board brief · 2026-12-31 12:13Z

data as of **2026-12-31** · 97 series · 10 red / 35 amber · 8 events surfaced (34 suppressed)

## Regime & assumption health (measured at generation)
- **Regime: NEUTRAL** (score 0.532, 2d in regime; vol-pct 0.509, breadth-off 0.556, Markov P(high-vol) 0.05)
- [INVERTED] **safe_haven_gold** — corr20 -0.15, corr60 -0.23, contra nifty_50 corr20=0.33, last shift 2026-11-10. Channel: risk-off safe-haven bid: vol up -> gold bid
- [VALID] **gold_silver_comove** — corr20 0.91, corr60 0.91, last shift 2026-11-06. Channel: monetary metals co-move; ratio extremes are rotations
- [VALID] **metal_copper_channel** — corr20 0.56, corr60 0.3, last shift 2026-09-23. Channel: global copper leads Indian metal equities
- [WEAK] **inr_oil_channel** — corr20 0.01, corr60 -0.05, last shift 2026-10-26. Channel: oil up -> import bill -> INR weakens (usd_inr up)
- [INSUFFICIENT_DATA] **goi_ust_comove** — corr20 None, corr60 None. Channel: global duration transmits to GoI yields
- [VALID] **vix_equity_inverse** — corr20 -0.91, corr60 -0.89, last shift 2026-11-04. Channel: vol spike -> equity drawdown
- [WEAK] **dxy_inr_channel** — corr20 0.04, corr60 0.05, last shift 2026-10-19. Channel: broad dollar strength -> EM FX weakness incl INR
- [INVERTED] **real_rates_gold_inverse** — corr20 0.37, corr60 0.09, last shift 2026-10-23. Channel: real yields up -> non-yielding gold down
- [VALID] **gsr_stress_gauge** — corr20 0.37, corr60 0.38, last shift 2026-10-30. Channel: gold/silver ratio rises under monetary stress

## Scan control & verified transmission setups
- FDR (BH q=0.1): **5 of 88** scanned series survive multiplicity control (effective p ≤ 0.000779424725164013)
- **SETUP** comex_copper → aud_usd: leads 1d (ccf 0.387, β 0.109, p 0.0005); driver zc 4.91 → expected 1.147%. Type hit-rate 0.812 (n=1743).
- **SETUP** comex_silver → aud_usd: leads 1d (ccf 0.338, β 0.0689, p 0.0); driver zc 1.86 → expected 0.332%. Type hit-rate 0.812 (n=1743).
- **SETUP** comex_copper → usd_brl: leads 1d (ccf -0.318, β -0.1308, p 8e-05); driver zc 4.91 → expected -1.377%. Type hit-rate 0.812 (n=1743).
- **SETUP** comex_copper → usd_mxn: leads 1d (ccf -0.307, β -0.0854, p 0.00082); driver zc 4.91 → expected -0.899%. Type hit-rate 0.812 (n=1743).
- **SETUP** comex_silver → usd_mxn: leads 1d (ccf -0.285, β -0.0574, p 0.0); driver zc 1.86 → expected -0.277%. Type hit-rate 0.812 (n=1743).
- Track record · residual_reversion: hit-rate **0.512** (n=1206) — |resid_z|>=2.0 -> fwd 5d return opposes residual
- Track record · transmission_follow: hit-rate **0.812** (n=1743) — first-half-significant lead pairs; driver |zc|>=1.5 on 2nd half -> target next-k cum ret matches beta-implied sign
- Track record · spread_reversion: hit-rate **0.471** (n=17) — |dev| >= 2sigma vs PIT 252d -> |dev| shrinks >=25% within max(half-life,10) sessions

## Events (ranked)

### [RED 18.53] dyn_4417_t ↑
- dyn_4417_t [EQUITIES]: last 9090.00, z20 16.53, zc 2.31, resid-z -0.28 [moved], 1d 7.45%, |z20|=16.53; 1y-pct=100
- **Mechanism**: dyn_4417_t ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-07-10 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Source: US stock market: AMD vs Nvidia - which AI chip stock is a better buy in 2027; comparison, analysis by experts — Mint Markets, 2026-12-31. https://www.livemint.com/market/stock-market-news/us-stock-market-amd-vs-nvidia-which-ai-chip-stock-is-a-better-buy-in-2027-comparison-analysis-by-experts-11798710665950.html
- Source: Hindalco shares rise 5% amid rally in Sensex, Nifty | Experts remain bullish; check target, stop-loss, returns — Mint Markets, 2026-12-31. https://www.livemint.com/market/stock-market-news/hindalco-shares-rise-5-amid-rally-in-sensex-nifty-experts-remain-bullish-check-target-stop-loss-returns-11798689734682.html
- Source: GOOGL - GOOGLE GEMINI CODE THEFT RAISES FEARS OF MAJOR AI SECURITY BREACH Google confirmed that a hacker stole code from its Gemini 4 Hydrogen and Carbon AI models after exploiting an employee credential to access a cloud-testing environment. Cybersecurity experts warn that if the stolen material in — DeItaone, 2026-12-30. https://t.me/walter_bloomberg/40087
- Historical analogues: 2026-07-10 (d=0.0), 2026-06-26 (d=0.02), 2025-09-09 (d=0.26)

### [RED 7.25] comex_copper ↑
- comex_copper [COMMODITIES]: last 6.00, z20 5.25, zc 4.91, resid-z 1.25 [moved], 1d 10.53%, |z20|=5.25
- **Mechanism**: comex_copper ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: gold_silver_ratio (inverse) — not yet - watch; rho -0.77 vs comex_copper
- Watch next: comex_silver (co-move) — not yet - watch; rho 0.716 vs comex_copper
- Source: RR Kabel shares rally 5% after Trump’s tariff order- Can copper rally revive the stock after 37% slump in 3 months? — Mint Markets, 2026-12-31. https://www.livemint.com/market/stock-market-news/rr-kabel-shares-rally-5-after-trump-s-tariff-order-can-copper-rally-revive-the-stock-after-37-slump-in-3-months-11798716510615.html
- Source: Polycab ends 8% higher as copper stocks rally on US tariff — BusinessLine Mkts, 2026-12-31. https://www.thehindubusinessline.com/markets/stock-markets/polycab-shares-jump-9-as-us-tariff-lifts-copper-prices/article71875759.ece
- Source: Copper prices are surging. Here are the winners and losers from Trump’s latest tariff action. — MarketWatch Top, 2026-12-31. https://www.marketwatch.com/story/copper-prices-are-surging-here-are-the-winners-and-losers-from-trumps-latest-tariff-action-0bbc7af1?mod=mw_rss_topstories
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-15 (d=0.01), 2025-08-28 (d=0.02)

### [RED 5.84] dyn_hdb ↓
- dyn_hdb [EQUITIES]: last 27.28, z20 -3.84, zc -1.46, resid-z -0.06 [quiet], 1d -2.29%, |z20|=3.84
- **Mechanism**: dyn_hdb ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_50 (rho 0.457 via dyn_hdb, z -1.58, reacted)
- Watch next: asx_200 (inverse) — not yet - watch; rho -0.179 vs dyn_hdb, historically leads by 1d
- **India receivers**: nifty_50 (rho 0.457, z -1.58)
- Source: HDFC Bank shares gain on year’s last day — BusinessLine Mkts, 2026-12-31. https://www.thehindubusinessline.com/markets/stock-markets/hdfc-bank-shares-gain-on-years-last-day/article71875798.ece
- Source: Banking Stocks to Buy: Nuvama prefers banks over NBFCs, bets on ICICI Bank, HDFC Bank and Kotak Bank | Here's why — Mint Markets, 2026-12-30. https://www.livemint.com/market/stock-market-news/banking-stocks-to-buy-nuvama-prefers-banks-over-nbfcs-bets-on-icici-bank-hdfc-bank-and-kotak-bank-heres-why-11798625798939.html
- Source: HDFC Bank shares dip around 2% — BusinessLine Mkts, 2026-12-30. https://www.thehindubusinessline.com/markets/stock-markets/hdfc-bank-shares-dip-around-2/article71871943.ece
- Historical analogues: 2026-05-22 (d=0.0), 2025-05-14 (d=0.04), 2025-08-21 (d=0.05)

### [AMBER 5.06] wti ↑
- wti [COMMODITIES]: last 81.06, z20 0.06, zc 2.27, resid-z -1.22 [moved], 1d 6.16%, 1-session move +6.16% ≥ 1.5%
- **Mechanism**: wti ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: brent (co-move) — not yet - watch; rho 0.78 vs wti
- Watch next: brent_wti_spread (inverse) — not yet - watch; rho -0.201 vs wti, historically leads by 4d
- Source: Oil’s War Premium Returns With a Vengeance — OilPrice, 2026-12-31. https://oilprice.com/Energy/Oil-Prices/Oils-War-Premium-Returns-With-a-Vengeance.html
- Source: Rupee falls for ninth year as oil, outflows test RBI defences — ET Markets, 2026-12-31. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-falls-for-ninth-year-as-oil-outflows-test-rbi-defences/articleshow/137197269.cms
- Source: Oil Prices Jump 5.7% as Trump Weighs New Iran Strikes — OilPrice, 2026-12-31. https://oilprice.com/Latest-Energy-News/World-News/Oil-Prices-Jump-45-as-Trump-Weighs-New-Iran-Strikes.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-22 (d=0.01), 2025-04-29 (d=0.01)

### [AMBER 5.05] brent ↓
- brent [COMMODITIES]: last 89.42, z20 -0.05, zc 1.04, resid-z -1.22 [quiet], 1d 2.75%, 1-session move +2.75% ≥ 1.5%
- **Mechanism**: brent ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: wti (co-move) — not yet - watch; rho 0.78 vs brent, historically leads by 5d
- Source: Oil’s War Premium Returns With a Vengeance — OilPrice, 2026-12-31. https://oilprice.com/Energy/Oil-Prices/Oils-War-Premium-Returns-With-a-Vengeance.html
- Source: Rupee falls for ninth year as oil, outflows test RBI defences — ET Markets, 2026-12-31. https://economictimes.indiatimes.com/markets/forex/forex-news/rupee-falls-for-ninth-year-as-oil-outflows-test-rbi-defences/articleshow/137197269.cms
- Source: Oil Prices Jump 5.7% as Trump Weighs New Iran Strikes — OilPrice, 2026-12-31. https://oilprice.com/Latest-Energy-News/World-News/Oil-Prices-Jump-45-as-Trump-Weighs-New-Iran-Strikes.html
- Historical analogues: 2026-05-22 (d=0.0), 2025-08-14 (d=0.02), 2025-04-16 (d=0.04)

### [AMBER 5.01] cross-asset · 3 series ↓
- dyn_jiofin_bo [EQUITIES]: last 199.45, z20 -1.69, zc 0.95, resid-z 0.84 [quiet], 1d 1.35%, 1y-pct=0
- nifty_midcap_100 [INDICES]: last 60786.85, z20 -1.63, zc 0.66, resid-z -0.03 [quiet], 1d 0.45%, |z20|=1.63
- nifty_50 [INDICES]: last 25258.85, z20 -1.58, zc 1.01, resid-z -1.48 [quiet], 1d 0.72%, |z20|=1.58
- **Mechanism**: cross-asset · 3 series ↓: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2025-07-17 (z-distance 0.69).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: nifty_metal (rho 0.718 via dyn_jiofin_bo, z -1.46, reacted); dyn_muthootfin_ns (rho 0.641 via nifty_midcap_100, z -1.04, reacted); dyn_idbi_ns (rho 0.641 via nifty_midcap_100, z -2.03, reacted); nifty_fmcg (rho 0.637 via nifty_50, z -2.01, reacted); dyn_havells_ns (rho 0.587 via nifty_50, z -1.19, reacted)
- Watch next: nifty_it (co-move) — not yet - watch; rho 0.545 vs nifty_50, historically leads by 4d
- Watch next: dyn_bajfinance_ns (co-move) — not yet - watch; rho 0.572 vs nifty_50
- Watch next: kospi (inverse) — not yet - watch; rho -0.526 vs nifty_50
- **India receivers**: nifty_metal (rho 0.718, z -1.46); dyn_muthootfin_ns (rho 0.641, z -1.04); dyn_idbi_ns (rho 0.641, z -2.03); nifty_fmcg (rho 0.637, z -2.01)
- Source: Stock market open or closed tomorrow on 1st day of New Year 2027? Sensex, Nifty trading on or off? — Mint Markets, 2026-12-31. https://www.livemint.com/market/stock-market-news/stock-market-open-or-closed-tomorrow-on-1st-day-of-new-year-2027-sensex-nifty-trading-on-or-off-11798717896682.html
- Source: Indian stock market ends decade-long winning streak in 2026: Why Nifty 50, Sensex failed to extend rally into 11th year — Mint Markets, 2026-12-31. https://www.livemint.com/market/stock-market-news/indian-stock-market-ends-decade-long-winning-streak-in-2026-why-nifty-50-sensex-failed-to-extend-rally-into-11th-year-11798715731591.html
- Source: Nifty 50 prediction for tomorrow: Decade-long winning streak ends in 2026; can bulls reclaim 25,500 on 1st January 2027? — Mint Markets, 2026-12-31. https://www.livemint.com/market/stock-market-news/nifty-prediction-for-tomorrow-by-experts-1st-january-2027-11798714386767.html
- Historical analogues: 2025-07-17 (d=0.69), 2025-08-13 (d=1.26), 2025-12-19 (d=1.27)

### [AMBER 4.79] crypto · 2 series ↑
- eth_usd [CRYPTO]: last 1636.76, z20 1.96, zc 0.68, resid-z 1.86 [unexplained], 1d 2.65%, |z20|=1.96
- btc_usd [CRYPTO]: last 50926.38, z20 1.91, zc 0.66, resid-z 1.72 [unexplained], 1d 1.98%, |z20|=1.91
- **Mechanism**: crypto · 2 series ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-09-23 (z-distance 0.09).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: No exposed Indian receivers above the correlation floor.
- Watch next: sp500 (co-move) — not yet - watch; rho 0.637 vs eth_usd, historically leads by 5d
- Watch next: nasdaq_100 (co-move) — not yet - watch; rho 0.625 vs eth_usd, historically leads by 5d
- Watch next: dow_jones (co-move) — not yet - watch; rho 0.552 vs eth_usd, historically leads by 2d
- Watch next: dyn_bac (co-move) — not yet - watch; rho 0.549 vs eth_usd, historically leads by 2d
- Watch next: dyn_coin (co-move) — not yet - watch; rho 0.655 vs eth_usd
- Source: Quantum of solace? Bitcoin’s year-end rally bursts through $50,000 on cryptography hopes — MarketWatch Top, 2026-12-31. https://www.marketwatch.com/story/quantum-of-solace-bitcoins-year-end-rally-bursts-through-50-000-on-cryptography-hopes-3ee7dc6a?mod=mw_rss_topstories
- Source: Bitcoin jumps above $51,000, liquidates bearish bets: What will determine its next move? — Mint Markets, 2026-12-31. https://www.livemint.com/market/cryptocurrency/bitcoin-jumps-above-51-000-liquidates-bearish-bets-what-will-determine-its-next-move-11798694953121.html
- Historical analogues: 2026-09-23 (d=0.09), 2026-04-16 (d=0.1), 2026-01-06 (d=0.15)

### [RED 4.76] dxy ↑
- dxy [FX]: last 107.06, z20 1.76, zc 0.14, resid-z 0.63 [quiet], 1d 0.05%, 20d range extreme; |z20|=1.76; 1y-pct=100
- **Mechanism**: dxy ↑: correlated cluster flagged by the engine. Mechanism narrative unassessed (LLM off). Nearest historical analogue: 2026-05-22 (z-distance 0.0).
- **Gap**: Unassessed (LLM off) — laggard list above is the live math.
- **India take**: dyn_tataelxsi_ns (rho -0.482 via dxy, z -1.03, reacted); dyn_inoxindia_ns (rho -0.399 via dxy, z 0.83, quiet); dyn_cartrade_ns (rho 0.381 via dxy, z -1.58, reacted)
- **India receivers**: dyn_tataelxsi_ns (rho -0.482, z -1.03); dyn_inoxindia_ns (rho -0.399, z 0.83); dyn_cartrade_ns (rho 0.381, z -1.58)
- Historical analogues: 2026-05-22 (d=0.0), 2025-10-10 (d=0.03), 2025-05-14 (d=0.06)

## Watchlist (below surfacing floor)
natgas ↓ (4.68), dyn_chkp ↑ (4.64), dyn_cupid_ns ↓ (4.51), cross-asset · 2 series ↑ (4.5), dyn_tech ↑ (4.5), commodities · 2 series ↓ (4.42), usd_inr ↑ (3.96), fx · 3 series ↓ (3.51), indices · 3 series ↑ (3.42), dyn_motilalofs_bo ↑ (3.01), dyn_coin ↓ (2.79), dyn_rc ↓ (2.17)

## India macro
- nifty_50: 25258.8496 (1d 0.72%, z20 -1.58, flag amber)
- nifty_midcap_100: 60786.8516 (1d 0.45%, z20 -1.63, flag amber)
- usd_inr: 93.4600 (1d -0.12%, z20 1.96, flag amber)
- goi_10y: 7.3900 (1d 4.67%, z20 3.07, flag none)
- india_cpi_yoy: 2.9518 (1d 14.13%, z20 n/a, flag none)
- goi_ust_spread: 2.1500 (1d -5.29%, z20 n/a, flag none)
- midcap_largecap_ratio: 2.4066 (1d -0.27%, z20 -0.61, flag none)
- Next India prints: NSDL FPI flows T-0d · RBI Weekly Statistical Supplement T-1d · Kharif sowing data T-1d · IMD weekly rainfall T-4d

## News-tracked universe (why each is watched)
- COALINDIA.NS (COAL INDIA LTD) score 67.3 — "Last day of 2026 to begin on a cautious opening note for Indian stocks"
- INOXINDIA.NS (INOX INDIA LIMITED) score 66.9 — "Last day of 2026 to begin on a cautious opening note for Indian stocks"
- HAVELLS.NS (HAVELLS INDIA LIMITED) score 65.8 — "Last day of 2026 to begin on a cautious opening note for Indian stocks"
- INDIANB.NS (INDIAN BANK) score 45.0 — "Last day of 2026 to begin on a cautious opening note for Indian stocks"
- CHKP (Check Point Software Technolog) score 33.7 — "Why is Yes Bank share price falling today? Stock takes U-turn, crashes 6% after 16% rally "
- BAC (Bank of America Corporation) score 30.2 — "NTPC Green Energy plans second debt sale for FY27 in January, bankers say"
- HDB (HDFC Bank Limited) score 29.2 — "NTPC Green Energy plans second debt sale for FY27 in January, bankers say"
- TGT (Target Corporation) score 29.0 — "Hindalco shares rise 5% amid rally in Sensex, Nifty | Experts remain bullish; check target"
- INDUSINDBK.BO (INDUSIND BANK LTD.) score 28.3 — "NTPC Green Energy plans second debt sale for FY27 in January, bankers say"
- IDBI.NS (IDBI BANK LIMITED) score 28.2 — "NTPC Green Energy plans second debt sale for FY27 in January, bankers say"
- KARURVYSYA.NS (KARUR VYSYA BANK LTD) score 28.2 — "NTPC Green Energy plans second debt sale for FY27 in January, bankers say"
- TECHM.NS (TECH MAHINDRA LIMITED) score 28.1 — "Best AI stocks to buy in India: Netweb, Persistent Systems, TCS, Anant Raj, Techno Electri"
- CARTRADE.NS (CARTRADE TECH LIMITED) score 27.9 — "Best AI stocks to buy in India: Netweb, Persistent Systems, TCS, Anant Raj, Techno Electri"
- TECH (Bio-Techne Corp) score 27.9 — "Best AI stocks to buy in India: Netweb, Persistent Systems, TCS, Anant Raj, Techno Electri"
- OHI (Omega Healthcare Investors, In) score 23.6 — "MCX copper rate today: Prices up 7% per kg after Donald Trump's fresh tariff announcement "
- 301077.SZ (CHINASTARS) score 20.2 — "China’s new anti-spy rules target AI and drones, codify powers to inspect financial assets"
- BOND (PIMCO Active Bond Exchange-Tra) score 17.4 — "From Liquidity to Leverage: How 2026 changed the risk-return equation for Indian bonds"
- YESBANK.NS (YES BANK LIMITED) score 16.9 — "NTPC Green Energy plans second debt sale for FY27 in January, bankers say"
- 4417.T (GLOBAL SECURITY EXPERTS INC) score 15.5 — "Hindalco shares rise 5% amid rally in Sensex, Nifty | Experts remain bullish; check target"
- ATHERENERG.NS (ATHER ENERGY LIMITED) score 15.0 — "My brother took in our father — but now he’s evicting my two sisters from our family home."
- COIN (Coinbase Global, Inc.) score 14.7 — "From cautious to bullish: Global brokerages raise India bets as 2026 progresses"
- TATASTEEL.BO (TATA STEEL LTD.) score 13.6 — "SAIL vs Vedanta Iron & Steel vs JSW Steel vs Tata Steel vs Jindal Steel: Best steel stock "
- BLLN (BillionToOne, Inc.) score 12.8 — "Japan’s megabanks are betting billions on India’s credit boom"
- BZ=F (Brent Crude Oil Last Day Finan) score 11.8 — "Last day of 2026 to begin on a cautious opening note for Indian stocks"
- LTH (Life Time Group Holdings, Inc.) score 11.5 — "Last dividend stock record date of 2026: IRCON, RVNL - Check amount, payout timeline"
- TATAELXSI.NS (TATA ELXSI LIMITED) score 11.4 — "SAIL vs Vedanta Iron & Steel vs JSW Steel vs Tata Steel vs Jindal Steel: Best steel stock "
- TATATECH.NS (TATA TECHNOLOGIES LIMITED) score 11.4 — "SAIL vs Vedanta Iron & Steel vs JSW Steel vs Tata Steel vs Jindal Steel: Best steel stock "
- NVDA (NVIDIA Corporation) score 10.5 — "US stock market: AMD vs Nvidia - which AI chip stock is a better buy in 2027; comparison, "
- GLO.PA (GL Events) score 9.9 — "Why Elon Musk’s $1 trillion target for SpaceX revenue in 2027 isn’t as ‘outlandish’ as it "
- JIOFIN.BO (Jio Financial Services Limited) score 8.3 — "China’s new anti-spy rules target AI and drones, codify powers to inspect financial assets"
- MOTILALOFS.BO (MOTILAL OSWAL FINANCIAL SERVIC) score 7.8 — "Oswal Cables, Shriram Food, Transline IPOs get good response"
- BAJFINANCE.NS (BAJAJ FINANCE LIMITED) score 6.8 — "Stocks to Watch, Dec 31: Zydus Life, Bajaj Steel, IndoStar, Uravi Defence"
- ADANIENT.BO (ADANI ENTERPRISES LTD.) score 6.6 — "Reliance and Adani led wealth creation in 2026. Who will top the charts in 2027?"
- JUSTDIAL.BO (JUST DIAL LTD.) score 6.2 — "‘I have no financial safety net’: I’m 66, rely on Social Security and have just $500 in sa"
- CUPID.NS (CUPID LIMITED) score 6.1 — "Cupid share price crashes another 20% after F&O debut. Should you buy multibagger stock af"
- MUTHOOTFIN.NS (MUTHOOT FINANCE LIMITED) score 5.7 — "Sensex today | Stock Market Highlights: Sensex ends 635 pts down at 81,546, Nifty closes a"
- RC (Ready Capital Corporation) score 2.3 — "Want to work less but not ready to retire? Here’s how to make the shift."
- THRC (Havana Roasters Coffee Compani) score 1.8 — "What Comes Next for Cuba After the U.S. Strikes on Havana?"
- ETERNAL.NS (ETERNAL LIMITED) score 1.7 — "Tech picks: Eternal among 4 stocks to buy for healthy returns in short term"
- 2545.TW (HUANG HSIANG CONSTRUCTION) score 1.2 — "Nvidia to overhaul compliance, says CEO Jensen Huang"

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