# GL_PGP-DSBA_NLP-with-GenAI
This project builds an AI-driven system that analyzes financial news, predicts sentiment using ML models with Word2Vec/GloVe/Sentence Transformer embeddings, and generates weekly LLM-based summaries. It helps investment teams track market sentiment, detect risks, and improve stock prediction strategies.

# Project Summary
This project develops a complete NLP and GenAI pipeline to help an investment startup understand how daily financial news affects stock market behaviour. The dataset includes 349 news articles alongside daily stock prices and trading volumes. Exploratory analysis shows most articles are Neutral, with Negative news having higher trading-volume impact. Prices remain in a stable $40–50 band but show sharp volatility during major events. 

The pipeline begins with preprocessing—date parsing, duplicate checks, statistical profiling, and grouping data by time. Univariate and bivariate analysis reveals strong correlation among stock price variables and volume sensitivity to sentiment. Outliers are retained intentionally because they represent real-world market shocks.

Three embedding techniques are implemented: Word2Vec (300-dimensional vectors), GloVe (100-dimensional vectors), and Sentence Transformer embeddings (384 dimensions). These are converted into sentence-level features and fed into several Random Forest models (base + tuned). Evaluation uses F1-Macro to ensure balanced performance across Positive, Neutral, and Negative sentiment classes. Sentence Transformer models consistently outperform Word2Vec and GloVe, giving richer context and reduced bias toward Neutral. The best model—Tuned Random Forest on Sentence Transformer embeddings—achieves ~50% F1 on test data, making it suitable as an analyst-support tool rather than a fully automated predictor. 

The GenAI component uses the Mistral-7B Instruct model (quantized GGUF) via llama.cpp to generate structured weekly summaries. A carefully engineered prompt extracts the top 3 positive and top 3 negative events from weekly news, returning an RFC-compliant JSON. The pipeline parses, flattens, and exports summaries into Excel, creating an analyst-ready dataset of key market-moving events.

Actionable insights include: negative news triggers heavier trading volumes, baselines overfit due to limited data, sentence-transformer embeddings offer best generalization, weekly summarization provides clarity, and structured JSON outputs reduce manual effort. Recommendations emphasize improving class balance, using domain-specific models (e.g., FinBERT), expanding data sources, integrating macro indicators, deploying interactive dashboards, and using alerting systems for high-impact negative signals.

Overall, the project builds a robust, end-to-end sentiment-intelligence solution that combines classical ML and modern LLMs to support analysts with faster risk detection, clearer insights, and better investment decisions. 
