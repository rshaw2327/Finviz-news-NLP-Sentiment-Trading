# FinViz NLP Sentiment · Trading Dashboard

A full-stack trading dashboard combining:
- **finviz_scrapper.ipynb** — FinViz data fetching (news, fundamentals, insiders, ratings)
- **FinViz-NewsCrawler-Claude-Sentimental-Analysis.ipynb** — NLP sentiment engine (TextBlob + financial keywords)

---

## Quick Start

### 1. Install dependencies
```bash
pip install -r requirements.txt
python -m textblob.download_corpora
```

### 2. Run the backend
```bash
python app.py
```

### 3. Open the dashboard
Visit: **http://localhost:5000**

---

## What It Does

### Backend (app.py)
| Endpoint | Description |
|---|---|
| `GET /api/status` | Check if FinViz + TextBlob are available |
| `GET /api/news` | Fetch all FinViz general market news + sentiment |
| `GET /api/ticker/<SYM>` | Ticker fundamentals, news, ratings, insiders |
| `POST /api/analyze` | Analyze any custom text with NLP engine |
| `GET /api/insiders` | Latest insider trades |
| `GET /api/keywords` | NLP keyword lists |

### NLP Sentiment Pipeline
From your notebook — runs on every headline:
1. `clean_text()` — lowercase + regex normalization
2. `TextBlob` — polarity (-1 to +1) + subjectivity (0 to 1)
3. `analyze_financial_keywords()` — bull/bear keyword scoring
4. `detect_market_direction()` — upward/downward signal counts
5. `detect_risk_signals()` — high/medium risk keyword detection
6. `calculate_confidence_score()` — weighted multi-factor confidence
7. `get_trading_recommendation()` — BUY / SELL / HOLD / AVOID / WAIT

### Frontend (index.html)
- **Watchlist** — 7 tickers with live sentiment dots
- **News Feed** — FinViz headlines with NLP scores, keywords, recommendations
- **Signal Analysis** — Bull/bear counts, sentiment momentum, risk/reward matrix
- **NLP Engine** — Token extraction, pipeline visualization, polarity histogram
- **Insider Trades** — Latest insider buy/sell activity
- **Custom Analysis** — Paste any text for instant NLP scoring

---

## Demo Mode
If `finvizfinance` or `textblob` are not installed, the system automatically falls back to mock data so the UI is always functional. The badge in the top-right shows **LIVE** or **DEMO**.

---

## Notes
- FinViz may rate-limit frequent requests. The notebooks used a 30-second polling loop — the same pattern is preserved in the backend.
- TextBlob polarity is combined with financial keyword scoring for more accurate financial sentiment vs. general-purpose NLP alone.
- The `ticker_fundament()`, `ticker_news()`, `ticker_outer_ratings()`, `ticker_inside_trader()` calls are all from your `finviz_scrapper.ipynb`.
# Finviz-news-NLP-Sentiment-Trading
