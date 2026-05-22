# FinAgent — AI-Powered Financial Analysis System
### Project Report

**Course:** Data Visualization & AI Systems  
**Date:** May 21, 2026  
**Assets Analyzed:** AAPL · GOOGL · MSFT · NVDA · TSLA  
**Data Period:** 6 months (Nov 2025 – May 2026)

---

## Abstract

FinAgent is an end-to-end autonomous financial analysis pipeline built entirely on free, open-source APIs and the Google Gemini API (free tier). The system collects live market data from five sources, engineers eighteen technical indicators, detects market regimes, scores composite signals, cross-references price anomalies with news sentiment, detects volume spikes, and generates structured natural-language analysis reports — all without any paid LLM subscription. Each AI analysis answers six specific analyst questions (trend, ranking, news sentiment, news-price correlation, market regime, anomalies) in a fixed structured format. This report documents the system architecture, methodology, and results from the May 21, 2026 analysis run covering five major US technology equities.

---

## 1. Introduction & Motivation

Traditional financial analysis tools require expensive Bloomberg terminals or proprietary data feeds. FinAgent demonstrates that a sophisticated, production-quality analysis pipeline can be built using only free-tier APIs:

- **yfinance** — unlimited historical OHLCV data
- **Alpha Vantage** (free tier) — macro indicators + news sentiment scoring
- **NewsAPI** (free tier) — real-time financial headlines
- **Google Gemini API** (free tier, `gemini-2.5-flash`) — structured 6-question AI analysis
- **Rule-based NLP** — deterministic fallback when API is unavailable

The system targets five large-cap technology stocks — Apple (AAPL), Alphabet (GOOGL), Microsoft (MSFT), NVIDIA (NVDA), and Tesla (TSLA) — collectively representing over $12 trillion in market capitalization.

---

## 2. System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     FinAgent Pipeline                        │
│                                                             │
│  01_setup        → Environment & API key verification       │
│  02_collection   → Multi-source data fetch with retry       │
│  03_cleaning     → Feature engineering (18 indicators)      │
│  04_visualization→ 9 interactive chart types (Plotly)       │
│  05_ai_analysis  → 3-layer analysis + report generation     │
│  06_run_all      → Master orchestration (single entry point)│
│  07_tests        → 39-case validation suite                 │
└─────────────────────────────────────────────────────────────┘
```

### Design Principles

| Principle | Implementation |
|-----------|---------------|
| **Resilience** | Every API call has 3-attempt retry with exponential backoff |
| **Graceful degradation** | Rule-based fallback at every layer — pipeline never crashes |
| **Rate-limit awareness** | 12-second sleep between Alpha Vantage calls (free tier: 25 req/day) |
| **Reproducibility** | All outputs saved as timestamped CSV + PNG + Markdown |
| **Zero paid dependencies** | Full pipeline runs rule-based offline with no API keys required |

---

## 3. Data Pipeline

### 3.1 Data Sources

| Source | Endpoint | Data Type | Coverage |
|--------|----------|-----------|----------|
| yfinance | `Ticker.history()` | OHLCV, 6 months | 5 stocks + 3 commodities + 3 forex pairs |
| Alpha Vantage | `NEWS_SENTIMENT` | Article sentiment scores | 50 articles × 3 tickers |
| Alpha Vantage | `FX_DAILY` | Forex daily rates | USD/EUR, USD/JPY, USD/GBP |
| NewsAPI | `/v2/everything` | Headlines + descriptions | 30 articles × 3 tickers |
| Yahoo Finance RSS | RSS feed | General market news | Fallback when NewsAPI fails |

### 3.2 Collection Statistics (May 21, 2026 Run)

```
Stocks collected  : 5 (AAPL, GOOGL, MSFT, NVDA, TSLA) × 124 trading days
Macro assets      : 6 (Gold, Oil, Silver + USD/EUR, USD/JPY, USD/GBP)
AV sentiment data : 150 articles across AAPL, GOOGL, MSFT
NewsAPI headlines : 74 articles (AAPL, GOOGL, MSFT)
Total assets saved: 13 cleaned CSV files
```

### 3.3 Data Integrity

Raw data passes through a standardized cleaning function before any analysis:

1. **Timezone normalization** — all timestamps converted to timezone-naive UTC
2. **Duplicate removal** — keep last on duplicate index
3. **OHLCV validation** — numeric coercion, forward-fill → backward-fill → linear interpolation
4. **Outlier flagging** — Z-score > 3.5 flagged as `is_outlier = True` (not removed)
5. **Volume imputation** — NaN volumes set to 0 (not forward-filled to avoid false spikes)

---

## 4. Feature Engineering

Eighteen technical indicators are computed for every asset in a single vectorized pass:

| Category | Feature | Formula |
|----------|---------|---------|
| Returns | `daily_return` | `Close.pct_change()` |
| Returns | `log_return` | `log(Close / Close.shift(1))` |
| Trend | `rolling_mean_7` | 7-day simple moving average |
| Trend | `rolling_mean_30` | 30-day simple moving average |
| Trend | `rolling_std_30` | 30-day rolling standard deviation |
| Volatility | `volatility_30` | `log_return.rolling(30).std() × √252` |
| Momentum | `rsi_14` | Wilder's RSI, 14-period |
| Momentum | `macd` | EMA(12) − EMA(26) |
| Momentum | `macd_signal` | EMA(9) of MACD |
| Momentum | `macd_hist` | MACD − Signal |
| Bands | `bb_upper` | 20d MA + 2 × 20d std |
| Bands | `bb_middle` | 20-day simple moving average |
| Bands | `bb_lower` | 20d MA − 2 × 20d std |
| Bands | `bb_width` | (Upper − Lower) / Middle |
| Bands | `bb_position` | (Close − Lower) / (Upper − Lower) |
| Volume | `volume_ma_10` | 10-day volume moving average |
| Quality | `is_outlier` | \|Z-score\| > 3.5 flag |

---

## 5. AI Analysis Engine

### 5.1 Three-Layer Architecture

```
Layer 1: Rule-based deterministic analysis
         → Always runs. Computes Trend, Technical, Risk sections.
         → Zero latency, zero API dependency.

Layer 2: Google Gemini API (free tier)
         → Model: gemini-2.5-flash (10 RPM / 250 RPD, REST endpoint)
         → Endpoint: /v1beta/models/gemini-2.5-flash:generateContent
         → thinkingConfig: {thinkingBudget: 0} — prevents token budget truncation
         → Answers 6 structured analyst questions per ticker.
         → Fallback: rich_rule_narrative() generates equivalent structured text.

Layer 3: Alpha Vantage sentiment feed
         → Pre-scored sentiment per article (not keyword heuristics).
         → Sentiment momentum computed: IMPROVING / STABLE / DETERIORATING.
         → Fallback: NewsAPI keyword sentiment (POSITIVE_WORDS vs NEGATIVE_WORDS set).
```

### 5.2 Six Analyst Questions

The Gemini prompt is structured to answer exactly these six questions, matching the analytical framework used by quantitative analysts:

| Question | Per-Ticker Prompt | Data Provided |
|----------|------------------|---------------|
| **Q1 TREND** | Up/down? Momentum strong/weakening? Reversal warning? | 30d return, price vs MA30, RSI, MACD, BB position |
| **Q2 RELATIVE STRENGTH** | Strong or weak performer right now? | Return, RSI, signal score |
| **Q3 NEWS** | Positive/negative? Improving/deteriorating? | AV sentiment score, article count, momentum delta |
| **Q4 NEWS-PRICE** | Anomalies coincide with news? Sentiment match price? | Anomaly dates + headlines, sentiment momentum |
| **Q5 REGIME** | Market state? Volatility elevated? Near-term outlook? | Bull/Bear/Sideways regime, annualized vol |
| **Q6 ANOMALIES** | Unusual price jumps (>3σ)? Volume spikes? | Price anomaly dates/returns + volume spike dates/ratios |

**Portfolio prompt** additionally answers:
- Q2 RANKING — strongest→weakest by return, most volatile→most stable
- Q5 MARKET TONE — macro direction from regime breakdown
- Q6 VOLUME ANOMALIES — cross-ticker spike patterns (isolated vs sector-wide)

**Comparison prompt** answers Q1 TREND EDGE, Q2 RISK-ADJUSTED EDGE, Q3 SENTIMENT EDGE + VERDICT between the top two tickers.

### 5.3 Composite Signal Score

A single 0–100 score aggregating four technical indicators:

| Component | Scoring logic | Weight |
|-----------|--------------|--------|
| RSI-14 | ≤30 → 85 pts, ≤45 → 70, ≤55 → 50, ≤70 → 35, >70 → 15 | Equal |
| Bollinger Band position | Linear: (1 − bb_pos) × 100 | Equal |
| Price vs MA30 | Above → 65, Below → 35 | Equal |
| MACD histogram | Bullish+expanding → 75, Bullish → 62, Bearish+expanding → 25, Bearish → 38 | Equal |

**Interpretation:** >70 = Buy bias · 55–70 = Slight buy · 45–55 = Neutral · 30–45 = Slight sell · <30 = Sell bias

### 5.4 Market Regime Detection

```python
if price > MA50 and price > MA200 and annualized_return_20d > 5%:  → BULL
elif price < MA50 and price < MA200 and annualized_return_20d < -5%: → BEAR
else:                                                                  → SIDEWAYS
```

### 5.5 Anomaly × News Cross-Reference

Price anomalies defined as daily returns beyond ±3σ from the 6-month mean. For each anomaly, the system searches both NewsAPI and Alpha Vantage article databases within a ±3-day window, returning matching headlines. This automatically links market-moving events to their news catalysts.

### 5.6 Volume Spike Detection

Identifies unusual trading activity over the last 90 days. A trading day is flagged as a volume spike when volume exceeds the 20-day rolling mean by more than 2 standard deviations. The detection returns the spike date and a ratio to the rolling average (e.g., "2.1x avg"). Cross-ticker patterns (same dates spiking across multiple stocks) indicate macro or sector-wide events rather than stock-specific catalysts.

### 5.7 News Velocity Alert

Detects unusual article volume surges: a ticker's daily article count exceeding its 6-month baseline mean by more than 2 standard deviations triggers a **News Velocity Alert**, indicating coordinated media attention that historically precedes large price moves.

---

## 6. Visualization

Nine chart types rendered via Plotly (interactive HTML + PNG export via kaleido ≥1.0):

| Chart | Purpose | Key Features |
|-------|---------|-------------|
| 1. Price Trend + Volume | Multi-asset overview | 30d MA overlay, volume bars |
| 2. Correlation Heatmap | Inter-asset relationships | Annotated RdBu colorscale |
| 3. Return Distribution | Risk profile | Histogram + KDE per ticker |
| 4. Bollinger Bands + RSI | Single-asset technical | Dual subplot, overbought zones |
| 5. Candlestick (90d) | Short-term price action | Color-coded volume |
| 6. Volatility Comparison | Portfolio risk snapshot | Annualized 30d vol bar chart |
| 7. MACD | Momentum detail | Histogram + signal line |
| 8. Composite Signal Timeline | Signal score over time | Dual: price + rolling score |
| 9. Sentiment vs Price | News–price relationship | Dual-axis overlay |

---

## 7. Results — May 21, 2026

### 7.1 Price Performance (Trailing 30 Days)

| Ticker | 30d Return | Current Price | 52w Range | Position in Range |
|--------|-----------|--------------|-----------|------------------|
| GOOGL | **+22.6%** | $388.89 | $272.11–$408.61 | 86% |
| TSLA | **+19.4%** | $416.45 | $337.24–$498.83 | 48% |
| NVDA | **+16.5%** | $219.69 | $164.27–$236.54 | 76% |
| AAPL | **+16.1%** | $302.20 | $242.97–$303.20 | 99% |
| MSFT | **+12.8%** | $418.30 | $356.28–$492.38 | 46% |

All five stocks posted positive returns. GOOGL led at +22.6%; AAPL is trading at 99% of its 52-week high. MSFT lagged at +12.8% in a SIDEWAYS regime.

### 7.2 Technical Signal Summary

| Ticker | RSI-14 | MACD | BB Position | Signal Score | Regime |
|--------|--------|------|-------------|-------------|--------|
| AAPL | 74.6 ⚠️ Overbought | Bullish ▲ | 0.80 (mid) | 40.4 — Slight SELL | BULL 📈 |
| GOOGL | 62.7 Neutral | Bearish ▼ | 0.57 (mid) | 42.0 — Slight SELL | BULL 📈 |
| MSFT | 54.3 Neutral | Bearish ▼ | 0.55 (mid) | 46.2 — NEUTRAL | SIDEWAYS ↔️ |
| NVDA | 57.9 Neutral | Bearish ▼ | 0.62 (mid) | 40.6 — Slight SELL | BULL 📈 |
| TSLA | 54.8 Neutral | Bearish ▼ | 0.60 (mid) | 45.0 — NEUTRAL | BULL 📈 |

**Notable:** AAPL is the only overbought ticker (RSI 74.6) while trading at 99% of its 52-week high — the strongest reversal warning in the portfolio. Four of five stocks show bearish MACD despite positive price returns, characteristic of a maturing rally phase.

**Why "Slight SELL" score in BULL regime?** Regime (Bull/Bear/Sideways) reflects macro price structure from MA50/MA200. Composite Signal Score is a short-term timing indicator from RSI + BB + MA30 + MACD. A score of 40–46 during a BULL regime signals that near-term momentum is cooling within an intact uptrend — a mean-reversion caution signal, not a trend-reversal call.

### 7.3 Risk Profile

| Ticker | Ann. Volatility | Classification | Max Daily Gain | Max Daily Loss |
|--------|----------------|----------------|---------------|----------------|
| AAPL | 22.1% | **Medium** | +4.06% | -5.00% |
| MSFT | 30.9% | **Medium** | +4.61% | -9.99% |
| GOOGL | 36.1% | **High** | +9.96% | -3.85% |
| NVDA | 39.0% | **High** | +7.87% | -5.46% |
| TSLA | 42.1% | **High** | +7.62% | -5.42% |

**Portfolio blended volatility:** ~34.0% annualized. Three of five holdings are high-risk. AAPL is the lowest-risk and best risk-adjusted holding (return/vol ratio: 0.73).

### 7.4 Sentiment Analysis

| Ticker | Score | Label | Momentum | Source | Articles |
|--------|-------|-------|----------|--------|---------|
| AAPL | +0.2530 | Bullish | STABLE → (Δ+0.05) | Alpha Vantage | 50 |
| GOOGL | +0.1710 | Bullish | STABLE → (Δ−0.03) | Alpha Vantage | 50 |
| MSFT | +0.1628 | Bullish | STABLE → (Δ+0.03) | Alpha Vantage | 50 |
| NVDA | — | N/A | — | No AV data | 0 |
| TSLA | — | N/A | — | No AV data | 0 |

All three covered tickers show Bullish stable sentiment. AAPL has the strongest sentiment score (+0.2530) with the highest article coverage.

### 7.5 Anomaly × News Cross-Reference (Q4 + Q6)

| Ticker | Date | Move | News Found? |
|--------|------|------|------------|
| AAPL | 2026-02-12 | -5.00% drop | No news |
| GOOGL | 2025-11-24 | +6.31% spike | No news |
| GOOGL | 2026-04-30 | +9.96% spike | No news |
| MSFT | 2026-01-29 | -9.99% drop | No news |
| NVDA | 2026-02-06 | +7.87% spike | No news |
| TSLA | 2026-04-15 | +7.62% spike | No news |

All anomalies across all five tickers occurred **without coinciding news headlines**. This suggests the moves were driven by institutional order flow, macro events, or earnings-related positioning not captured in the NewsAPI/Alpha Vantage article windows.

### 7.6 Volume Spike Detection (Q6)

| Ticker | Spike Dates (last 90 days) | Ratio | Pattern |
|--------|---------------------------|-------|---------|
| AAPL | 2026-03-20, 2026-04-30, 2026-05-01 | 2.1x, 2.1x, 1.7x | Cross-ticker |
| GOOGL | 2026-03-20, 2026-04-30 | 1.5x, 2.7x | Cross-ticker |
| MSFT | 2026-03-20, 2026-04-30 | 1.5x, 2.1x | Cross-ticker |
| NVDA | 2026-02-25–27, 2026-04-30 | 1.4–1.9x | Mixed |
| TSLA | 2026-03-20, 2026-04-02, 2026-04-15 | 1.3–1.7x | Mixed |

**Key finding:** March 20 and April 30 show simultaneous volume spikes across 4–5 tickers — consistent with **macro/sector-wide events** (e.g., Fed announcement, index rebalancing) rather than stock-specific news.

### 7.7 Portfolio Risk Commentary (Q2 + Q5)

**Ranking — Strongest to Weakest (30d return):**
GOOGL (+22.6%) > TSLA (+19.4%) > NVDA (+16.5%) > AAPL (+16.1%) > MSFT (+12.8%)

**Ranking — Most Volatile to Most Stable:**
TSLA (42.1%) > NVDA (39.0%) > GOOGL (36.1%) > MSFT (30.9%) > AAPL (22.1%)

**Market Tone (Q5):** 4 of 5 stocks in BULL regime, MSFT SIDEWAYS. Average signal score 42.8/100 — bullish macro structure with cooling short-term momentum. All-technology concentration is the primary portfolio risk: a sector-wide correction would affect all five holdings simultaneously.

### 7.8 AAPL vs GOOGL Pairwise Comparison

| Metric | AAPL | GOOGL |
|--------|------|-------|
| 30d Return | +16.1% | +22.6% |
| Return/Vol Ratio | **0.73** | 0.63 |
| RSI | 74.6 (overbought) | 62.7 (neutral) |
| MACD | Bullish | Bearish |
| Regime | BULL | BULL |
| Sentiment | Bullish | Bullish |

GOOGL has stronger raw momentum (+22.6% vs +16.1%); AAPL delivers better risk-adjusted returns (ratio 0.73 vs 0.63) with lower volatility (22.1% vs 36.1%). AAPL's RSI at 74.6 signals near-term overbought risk; GOOGL's bearish MACD suggests momentum may already be fading despite strong recent price gains.

---

## 8. Testing & Validation

The `07_tests.ipynb` notebook contains 39 automated test cases organized across six functional areas:

| Category | Tests | What is covered |
|----------|-------|----------------|
| Feature Engineering & Data Integrity | 14 | DataFrame structure, column presence (daily_return, rsi_14, bb_upper, volatility_30), RSI bounds [0,100], BB upper ≥ lower, volatility non-negative, is_outlier dtype, duplicate removal, NaN interpolation |
| Sentiment Analysis | 4 | Positive/negative/neutral keyword scoring, score range [−1, 1] |
| Visualization | 1 | Plotly figure creation and trace count |
| Integration | 4 | Multi-ticker dict construction, rsi_14 present for all tickers, correlation matrix shape 2×2, diagonal = 1 |
| Rule-based Logic & Parsing | 5 | `vol_cls()` for High/Medium/Low/None inputs, Alpha Vantage sentiment score parser average |
| Signal Logic & Anomaly Detection | 11 | Composite score range [0,100] and type, RSI oversold > overbought ordering, empty-input edge case, BULL/BEAR/SIDEWAYS regime classification, flat-series produces zero anomalies, injected ±3σ spike detected, news headline matching within ±3-day window |

All 39 tests pass on a clean Kernel → Restart & Run All execution.

---

## 9. Limitations & Future Work

### Current Limitations

| Limitation | Impact | Mitigation in place |
|-----------|--------|-------------------|
| Alpha Vantage free tier: 25 req/day | Only 3 tickers get AV sentiment | NewsAPI keyword-sentiment fallback |
| Google Gemini free tier: 10 RPM / 250 RPD | Quota may be exhausted in multi-run testing sessions | Fail-fast on 429 → immediate rule-based fallback |
| NewsAPI 30-day article window | Anomaly cross-references fail for older events | Expanded to ±3-day window; AV news also searched |
| Alpha Vantage 50-article cap | Historical anomalies older than ~2–3 weeks have no matching headlines | Both AV and NewsAPI datasets searched |
| Single sector concentration | No cross-sector diversification signal | Portfolio commentary explicitly flags this |
| No backtesting engine | Signal scores not validated against future returns | Future work |
| NVDA/TSLA sentiment gap | No AV sentiment data for these tickers (free tier limit) | Q3/Q4 answered as N/A with fallback rule-based text |

### Future Work

1. **Backtesting module** — validate composite signal scores against 30-day forward returns
2. **Portfolio optimizer** — mean-variance optimization using computed covariance matrix
3. **Real-time dashboard** — Dash web app with live price updates via WebSocket
4. **Expanded universe** — extend to 20+ tickers across sectors (Healthcare, Energy, Financials)
5. **Additional analyst questions** — macro overlay (interest rates, VIX), earnings calendar integration

---

## 10. Conclusion

FinAgent successfully demonstrates that a production-quality financial analysis system can be built entirely from free APIs and open-source tooling. The pipeline reliably:

- Collects and cleans live data for 13 assets across stocks, commodities, and forex
- Engineers 18 technical indicators per asset in a single vectorized pass
- Detects market regimes, composite signal scores, price anomalies, and volume spikes
- Cross-references unusual price moves with news headlines automatically
- Generates structured AI reports answering six specific analyst questions per ticker — with no dependency on paid AI services

The six-question structured format (TREND / RELATIVE STRENGTH / NEWS / NEWS-PRICE / REGIME / ANOMALIES) ensures every report is directly actionable, replacing generic narrative paragraphs with targeted answers to the questions analysts actually ask.

---

## Appendix A — Output Artifacts

| File | Format | Description |
|------|--------|-------------|
| `chart1_price_trend.png` | PNG | Multi-asset price + volume |
| `chart2_correlation_heatmap.png` | PNG | Pairwise return correlation |
| `chart3_return_distribution.png` | PNG | KDE + histogram per asset |
| `chart4_rolling_stats_AAPL.png` | PNG | Bollinger Bands + RSI (AAPL) |
| `chart5_candlestick_AAPL.png` | PNG | 90-day candlestick (AAPL) |
| `chart6_volatility_comparison.png` | PNG | Annualized vol comparison |
| `chart7_macd_AAPL.png` | PNG | MACD indicator (AAPL) |
| `chart8_signal_score.png` | PNG | Composite score timeline |
| `chart9_sentiment_vs_price.png` | PNG | Sentiment overlay |
| `ai_analysis_YYYYMMDD_HHMMSS.md` | Markdown | Full AI analysis report |

## Appendix B — Environment

```
Python     : 3.12
pandas     : 2.2.3
yfinance   : 1.3.0
plotly     : 6.7.0
kaleido    : ≥1.0.0 (fast renderer)
Gemini     : gemini-2.5-flash (free REST, 10 RPM / 250 RPD)
```

## Appendix C — API Keys Required

| Key | Source | Tier |
|-----|--------|------|
| `ALPHA_VANTAGE_API_KEY` | alphavantage.co | Free |
| `NEWS_API_KEY` | newsapi.org | Free |
| `GEMINI_API_KEY` | aistudio.google.com/app/apikey | Free (optional) |
