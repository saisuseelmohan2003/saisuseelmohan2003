<p align="center">
  <img src="banner.svg" width="100%" alt="Sai Suseel Mohan Saride, Applied AI Solutions Analyst, Bengaluru, India. I turn manual retail work into systems that run. Chart of JioMart review moderation accuracy: Gemma 2 text moderation 96.2% against 60% for the manual process; spam or unclear 92% on 3,000+ reviews; seller and service 90% on 3,000+ reviews; non-English 86% on 1,600+ reviews; Gemma 3 12B image moderation 90-97.5% across 12 product categories.">
</p>

<p align="center">
  <a href="https://saisuseelmohan2003.github.io/resume.pdf"><img alt="Resume (PDF)" src="https://img.shields.io/badge/Resume-PDF-398AD6?style=flat-square"></a>
  <a href="https://saisuseelmohan2003.github.io"><img alt="Portfolio: saisuseelmohan2003.github.io" src="https://img.shields.io/badge/Portfolio-saisuseelmohan2003.github.io-398AD6?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/sai-suseel-mohan-saride/"><img alt="LinkedIn: sai-suseel-mohan-saride" src="https://img.shields.io/badge/LinkedIn-sai--suseel--mohan--saride-398AD6?style=flat-square"></a>
  <a href="mailto:saisuseelmohan@gmail.com"><img alt="Email: saisuseelmohan@gmail.com" src="https://img.shields.io/badge/Email-saisuseelmohan%40gmail.com-398AD6?style=flat-square"></a>
</p>

**Applied AI Solutions Analyst** with 2+ years of experience deploying multimodal LLM systems, RAG pipelines and full-stack internal applications in retail and e-commerce. At JioMart I deployed Gemma 2 and Gemma 3 (12B) text and image moderation with up to 97.5% accuracy, saving 2,400+ hours a month. Open to AI, analytics and data roles, India or remote.

**Start here:** [Product Q&A with web scraping, RAG and Llama 3](https://github.com/saisuseelmohan2003/Automated-Question-Answering-System-Using-Web-Scraping-RAG-and-Llama-3-with-Ollama), built as a Summer Intern at Reliance Retail. Llama 3 screens each customer question, then answers approved ones from the product page alone; answer accuracy improved by 40%, scored against human-graded answers.

## Experience

**AI Solutions and Business Analyst**, Aukera Grown Diamond Jewellery (31 stores in 7 cities), Bengaluru. Feb 2026 - Sep 2026.

- Engineered a daily store-reputation monitor (Google Places API, Gemini): reviews sorted into 13 categories, alerts for reviews of 3 stars or less and 7-day rating drops.
- Shipped 6+ internal web apps, most on Cloudflare (Workers, Pages, R2, D1, KV): a React national stock lookup, a compliance tracker and a Shopify-synced recommender.
- Audited Generative Engine Optimization (GEO) in 6 AI assistants: 36.1% AI share of voice vs. 16.6% for the nearest rival.
- Replaced a manual Excel merge of 9+ source files with Python notebooks for the daily merchandising ETL, saving 5 manual hours a day.

**Data Analyst**, Reliance Retail (JioMart), Bengaluru. Aug 2024 - Feb 2026.

- Launched Gemma 2 LLM review moderation at 96.2% accuracy vs. 60% for the prior manual process; review handling went from 20 days to real time, with 20x capacity and 83% lower cost.
- Built NLP review classifiers with JSON output: spam or unclear 92% on 3,000+ reviews, seller and service 90% on 3,000+, non-English 86% on 1,600+.
- Extended moderation to images with Gemma 3 12B in 12 product categories at 90-97.5% accuracy (PII, nudity and violence, screenshots, packaging photos).
- Created a Gemma 2 keyword-suggestion tool for review writers: 70%+ fewer vague reviews, 40% more high-quality, keyword-rich reviews.
- Consolidated data for 842 stores into 16 P&L templates (Python, Excel), cutting monthly reporting time by 95%.
- Validated 7 GB a month of delivery-partner billing (Rs. 175 Cr a month), with projected savings of Rs. 0.96 Cr to 1.2 Cr a year.

**Summer Intern**, Reliance Retail (JioMart). May 2024 - Aug 2024. Built the product Q&A system featured below.

The employer work above has no public repo; the projects below are the code I can share.

## Featured projects

| Project | Problem | Built with | Outcome |
|---|---|---|---|
| [**Product Q&A: RAG + Llama 3**](https://github.com/saisuseelmohan2003/Automated-Question-Answering-System-Using-Web-Scraping-RAG-and-Llama-3-with-Ollama) | Customer questions on product pages need screening and accurate answers | Llama 3 on Ollama, LangChain, BeautifulSoup, MySQL | Answer accuracy up 40% (human-graded) in the internship |
| [**InsightRover**](https://github.com/saisuseelmohan2003/InsightRover-AI-Research-Assistant-) | Turning a research question into a sourced summary takes many searches | SerpAPI, sentence-transformers, GPT-4o-mini, SQLite | Working notebook with a saved run; no quality metric yet |
| [**Voice shopping co-pilot**](https://github.com/saisuseelmohan2003/JioMart-AI-Shopping-Co-Pilot-Voice-Regional-Languages-) | Shoppers speak orders in many Indian languages, carts need structured items | Gemma 3 12B on Ollama, LangChain, Vosk, Streamlit | Prototype: speech or text in 11 language settings to an editable cart |
| [**Stock price forecaster**](https://github.com/saisuseelmohan2003/Stock_Price_Prediction_With_Streamlit) | Forecast a ticker's next 30 days from its recent closes | LSTM (TensorFlow / Keras), yfinance, Streamlit | [Live demo](https://stockpricepredictionwithapp-kyxc8oxep2rud8slaiyeed.streamlit.app/); no backtest yet |
| [**Product Q&A: RAG + GPT-3.5**](https://github.com/saisuseelmohan2003/Automated-Question-Answering-System-Using-Web-Scraping-RAG-and-GPT-3.5-Turbo) | Same questions, answered through a hosted model | GPT-3.5 Turbo, BeautifulSoup, MySQL | First version; the Llama 3 build adds screening |
| [**Portfolio site**](https://github.com/saisuseelmohan2003/saisuseelmohan2003.github.io) | Show the work with its real figures | Astro, TypeScript, GitHub Pages | [Live site](https://saisuseelmohan2003.github.io): charts drawn at build time from resume figures |

## Skills

| Area | Used in the work above |
|---|---|
| **GenAI** | Gemma 2 and 3, Llama 3, GPT, Gemini, RAG, LangChain, Ollama, prompt engineering, structured JSON output |
| **ML and NLP** | Text and image classification, embeddings and semantic search, LSTM forecasting, scikit-learn |
| **Data** | Python, SQL (MySQL, SQLite), Pandas, NumPy, Jupyter, Excel, ETL |
| **Apps and cloud** | React, Cloudflare (Workers, Pages, D1, R2, KV), Google Places API, Streamlit, web scraping |

Full skills list in the [resume](https://saisuseelmohan2003.github.io/resume.pdf).

## Education and certifications

- B.Tech, Artificial Intelligence and Data Science, Ramachandra College of Engineering, Eluru. 2020 - 2024.
- DeepLearning.AI: ChatGPT Prompt Engineering for Developers; Fast Prototyping of GenAI Apps with Streamlit.

---

Email [saisuseelmohan@gmail.com](mailto:saisuseelmohan@gmail.com), message me on [LinkedIn](https://www.linkedin.com/in/sai-suseel-mohan-saride/), or read the [resume (PDF)](https://saisuseelmohan2003.github.io/resume.pdf).
