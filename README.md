# FinAgent — AI-Powered Financial Analysis Agent

> Autonomous pipeline: collect → clean → visualize → AI analysis (News + Stock prices)

---

## Overview

FinAgent is a notebook-based AI agent that analyzes stock markets using only **free APIs**:

- **Collects** live stock prices (yfinance), commodities, forex, and financial news (Alpha Vantage, NewsAPI)
- **Cleans & engineers** 18 features: RSI-14, MACD, Bollinger Bands, annualized volatility, volume MA, rolling stats
- **Detects** market regimes (Bull/Bear/Sideways), composite signal scores (0–100), news velocity spikes, volume spikes
- **Cross-references** price anomalies with news headlines automatically (±3-day window)
- **Generates** structured AI analysis reports via Google Gemini API (free tier) + rule-based fallback — answering 6 analyst questions per ticker

---

## Project Structure

```
proj/
├── notebooks/
│   ├── 01_setup.ipynb             Setup & API key verification
│   ├── 02_data_collection.ipynb   Collect stocks, forex, commodities, news
│   ├── 03_cleaning.ipynb          Clean + feature engineering (18 indicators)
│   ├── 04_visualization.ipynb     9 interactive chart types (Plotly)
│   ├── 05_ai_analysis.ipynb       3-layer AI analysis + report generation
│   ├── 06_run_all.ipynb           Master pipeline — run this for full analysis
│   └── 07_tests.ipynb             Unit tests (39 cases)
├── data/
│   ├── raw/                       Raw CSVs from APIs + news_raw.csv
│   └── processed/                 Cleaned CSVs + news_clean.csv
├── outputs/                       Charts (PNG) + AI reports (Markdown)
├── report.md                      Full project report
├── .env                           API keys (never commit)
└── requirements.txt
```

---

## Quick Start

```bash
# 1. Create conda environment (recommended)
conda create -n dv python=3.12
conda activate dv

# 2. Install dependencies
pip install -r requirements.txt

# 3. Add API keys to .env (see Environment Variables below)

# 4. Run full pipeline
#    Open notebooks/06_run_all.ipynb → Kernel → Restart & Run All
```

---

## Environment Variables

Create a `.env` file in the project root:

```env
ALPHA_VANTAGE_API_KEY=your_key_here     # https://alphavantage.co/support/#api-key
NEWS_API_KEY=your_key_here              # https://newsapi.org/register
GEMINI_API_KEY=your_key_here           # https://aistudio.google.com/app/apikey (free, optional)

STOCK_TICKERS=AAPL,GOOGL,MSFT,NVDA,TSLA
LOOKBACK_DAYS=180
RATE_LIMIT_SLEEP=12
RAW_DATA_DIR=../data/raw
PROCESSED_DATA_DIR=../data/processed
OUTPUT_DIR=../outputs
```

| Variable | Required | Description |
|----------|----------|-------------|
| `ALPHA_VANTAGE_API_KEY` | Recommended | Free tier — 25 req/day; pipeline skips AV sentiment if absent |
| `NEWS_API_KEY` | Recommended | Free tier — 100 req/day; falls back to Yahoo RSS if absent |
| `GEMINI_API_KEY` | Optional | Enables structured AI narratives via Google Gemini (gemini-2.5-flash, free tier) |
| `STOCK_TICKERS` | Optional | Comma-separated tickers (default: AAPL,GOOGL,MSFT,NVDA,TSLA) |
| `LOOKBACK_DAYS` | Optional | History window in days (default: 180) |

> **No paid API key required.** The pipeline runs fully offline using the rule-based analysis layer.

---

## Data Sources

| Source | Data | Key Required |
|--------|------|-------------|
| yfinance | Stock OHLCV, commodities, forex | No |
| Alpha Vantage | News sentiment scores (pre-scored) | Free tier |
| NewsAPI | Financial headlines (last 30 days) | Free tier |
| Google Gemini | Structured AI analysis (6 questions) | Free (optional key) |
| Yahoo Finance RSS | General market news (fallback) | No |

---

## Tracked Assets

**Stocks:** AAPL · GOOGL · MSFT · NVDA · TSLA  
**Commodities:** Gold (GC=F) · Oil WTI (CL=F) · Silver (SI=F)  
**Forex:** USD/EUR · USD/JPY · USD/GBP

---

## Features

### Data Collection
- Multi-source fetch with 3-attempt retry and exponential backoff
- Rate limiting respects free API tier quotas (12s sleep between AV calls)
- Automatic fallback chain: yfinance → Alpha Vantage → Yahoo RSS

### Feature Engineering (18 indicators)
- Returns: daily return, log return
- Trend: rolling MA 7d, MA 30d, rolling std 30d
- Volatility: 30-day annualized (`log_return × √252`)
- Momentum: RSI-14, MACD (12/26/9), MACD signal, MACD histogram
- Bands: Bollinger upper/middle/lower/width, BB position (0–1)
- Volume: 10-day moving average
- Quality: outlier flag (Z-score > 3.5)

### AI Analysis Engine (3 layers)

**Layer 1 — Rule-based (always runs)**
- Trend, Technical, Risk sections computed from raw indicators
- Zero latency, zero API dependency

**Layer 2 — Google Gemini API (optional)**
- Model: `gemini-2.5-flash` (free REST endpoint, 10 RPM / 250 RPD)
- `thinkingConfig: {thinkingBudget: 0}` — disables extended thinking for fast, complete responses
- Answers **6 structured analyst questions** per ticker (see below)
- Automatic fallback to `rich_rule_narrative()` if quota exceeded or key not set

**Layer 3 — Sentiment (Alpha Vantage + NewsAPI)**
- Pre-scored article sentiment per ticker
- Sentiment momentum: IMPROVING ↑ / STABLE → / DETERIORATING ↓
- Fallback to keyword-sentiment from NewsAPI headlines

### 6 Analyst Questions (per-ticker AI output)

Every Gemini analysis answers exactly these questions in structured format:

| # | Question | Covers |
|---|----------|--------|
| **Q1 TREND** | Up or down? Momentum strong or weakening? Reversal warning? | RSI divergence, MACD flip, price vs MA |
| **Q2 RELATIVE STRENGTH** | Strong or weak performer right now? | 30d return, RSI, signal score |
| **Q3 NEWS** | Sentiment positive or negative? Improving or deteriorating? | AV sentiment score + momentum |
| **Q4 NEWS-PRICE** | Did anomalies coincide with news? Does sentiment match price direction? | Anomaly × news cross-reference |
| **Q5 REGIME** | Bull/bear/sideways? Volatility elevated? Near-term outlook? | MA50/MA200 regime + volatility |
| **Q6 ANOMALIES** | Unusual price jumps (>3σ)? Volume spikes? What do they suggest? | Price anomalies + volume spike detection |

Portfolio section additionally answers **Q2 RANKING** (strongest→weakest, most volatile→most stable) and **Q6 VOLUME ANOMALIES** across all tickers.

### Advanced Analysis Modules
- **Composite Signal Score (0–100):** RSI + Bollinger + MA30 + MACD → single actionable score
- **Market Regime Detection:** Bull/Bear/Sideways from MA50/MA200 structure + 20d return
- **News Velocity Alert:** Flags article volume spikes > 2σ above baseline
- **Anomaly × News Cross-reference:** Links ±3σ price moves to nearby headlines (±3 days)
- **Volume Spike Detection:** Flags days where volume > 2σ above 20-day MA (last 90 days)
- **Sentiment Momentum:** IMPROVING / STABLE / DETERIORATING delta across recent vs prior articles
- **Portfolio Risk Commentary:** Volatility ranking + regime breakdown + concentration risk + cross-ticker volume anomaly patterns
- **Pairwise Comparison:** Returns, risk-adjusted edge, sentiment edge, verdict

### Visualization (9 charts)

| # | Chart | Key Features |
|---|-------|-------------|
| 1 | Price Trend + Volume | Multi-asset, 30d MA overlay |
| 2 | Correlation Heatmap | Annotated return correlation |
| 3 | Return Distribution | Histogram + KDE per ticker |
| 4 | Bollinger Bands + RSI | Dual subplot, overbought zones |
| 5 | Candlestick (90d) | Color-coded volume |
| 6 | Volatility Comparison | Annualized 30d vol bar chart |
| 7 | MACD | Histogram + signal line |
| 8 | Composite Signal Timeline | Rolling score over time |
| 9 | Sentiment vs Price | Dual-axis news/price overlay |

---

## Output Reports

Each pipeline run generates `outputs/ai_analysis_YYYYMMDD_HHMMSS.md` containing:

```
Per ticker (Q1–Q6 answered):
  ├── Market Regime (Bull/Bear/Sideways) + Signal Score (0–100)
  ├── Rule-based stats (Trend · Technical · Risk)
  ├── Alpha Vantage sentiment + momentum
  ├── News Velocity Alert (if spike detected)
  ├── Anomaly × News cross-reference (price jumps >3σ)
  ├── Volume Spikes (last 90 days, ratio to 20d avg)
  └── AI narrative — structured Q1/Q2/Q3/Q4/Q5/Q6 + SYNTHESIS

Portfolio-level:
  ├── Q2 RANKING: Strongest→weakest by return + most volatile→stable
  ├── Q5 MARKET TONE: Regime breakdown + macro direction
  ├── Q6 VOLUME ANOMALIES: Cross-ticker volume spike patterns
  └── CONCENTRATION: Sector concentration risk

Comparison (AAPL vs GOOGL):
  ├── Q1 TREND EDGE: Which has stronger momentum
  ├── Q2 RISK-ADJUSTED EDGE: Return/vol ratio for both
  ├── Q3 SENTIMENT EDGE: News flow comparison
  └── VERDICT
```

---

## Tests

```bash
# Run 07_tests.ipynb → Kernel → Restart & Run All
# Expected: 39/39 PASS
```

Test categories: Feature Engineering · Data Integrity · Sentiment · Visualization · Integration · Signal Logic · Anomaly Detection

---

## API Rate Limits (Free Tiers)

| API | Limit | Strategy |
|-----|-------|---------|
| Alpha Vantage | 25 req/day | Fetch sentiment for first 3 tickers only; 12s sleep between calls |
| NewsAPI | 100 req/day | 30 articles × 3 tickers; keyword-sentiment for remaining tickers |
| Google Gemini | 10 RPM / 250 RPD (free tier) | Fail-fast on 429 → rule-based fallback; 7s sleep between calls |
| yfinance | Unlimited | No throttling needed |

---

## Resilience Design

The pipeline **never crashes** regardless of API availability:

```
yfinance unavailable  → skip that ticker, continue with others
AV sentiment 404      → keyword_sentiment from NewsAPI headlines
Gemini 429 quota      → rich_rule_narrative() (data-driven, structured)
No news for anomaly   → flag as "No related news found"
No Volume column      → volume_spike() returns empty gracefully
nbformat missing      → _safe_show() swallows the error silently
```
