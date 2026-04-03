# Financial News NLP Sentiment Analyzer

## 📌 Project Overview
This project is an automated Natural Language Processing (NLP) pipeline designed to extract breaking financial news and analyze market sentiment in real-time. It provides actionable, algorithmic insights for quantitative analysts and algorithmic trading systems.

## 🚀 The AI Architecture
* **Model:** Utilizes `ProsusAI/finbert`, a specialized Large Language Model (LLM) built on Google's BERT architecture, specifically fine-tuned on financial lexicons to understand Wall Street context.
* **Data Pipeline:** Integrates `yfinance` to fetch the absolute latest headlines for targeted assets (e.g., AAPL) directly from market sources.
* **Output:** Generates a structured DataFrame categorizing headlines into Positive, Negative, or Neutral sentiment, alongside the neural network's exact confidence percentage.

## 🛠️ Tech Stack
* **Python**
* **Hugging Face `transformers`** (FinBERT deployment)
* **yfinance** (Live API Integration)
* **Pandas** (Data Structuring)

---
*Developed to demonstrate practical API integration and domain-specific LLM deployment for financial technologies.*
