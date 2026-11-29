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

**Start here:** [Product Q&A with web scraping, RAG and Llama 3](https://github.com/saisuseelmohan2003/Automated-Question-Answering-System-Using-Web-Scraping-RAG-and-Llama-3-with-Ollama), the system I built as a Summer Intern at Reliance Retail. Llama 3 screens each customer question, then answers approved ones from the product page alone. It improved answer accuracy by 40%, scored against human-graded answers.

## Experience

**AI Solutions and Business Analyst**, Aukera Grown Diamond Jewellery, Bengaluru. Feb 2026 - Sep 2026.<br>
A lab-grown diamond jewellery brand with 31 stores in 7 cities.

- Engineered a daily store-reputation monitor (Google Places API, Gemini) that sorts reviews into 13 categories and alerts on reviews of 3 stars or less and on 7-day rating drops.
- Shipped 6+ internal web apps, most on Cloudflare (Workers, Pages, R2, D1, KV), replacing spreadsheets: a React national stock lookup, a compliance tracker and a Shopify-synced recommender.
- Audited Generative Engine Optimization (GEO) in 6 AI assistants: 36.1% AI share of voice vs. 16.6% for the nearest rival.
- Owned the daily merchandising ETL: Python notebooks replaced a manual Excel merge of 9+ source files that feeds store replenishment, saving 5 manual hours a day.

**Data Analyst**, Reliance Retail (JioMart), Bengaluru. Aug 2024 - Feb 2026.

- Launched Gemma 2 LLM review moderation at 96.2% accuracy vs. 60% for the prior manual process. Review handling went from 20 days to real time, with 20x moderation capacity and 83% lower cost.
- Designed NLP review classifiers (prompt engineering, JSON output): spam or unclear text 92% on 3,000+ reviews, seller and service issues 90% on 3,000+, non-English 86% on 1,600+.
- Extended moderation to images with Gemma 3 12B (multimodal) in 12 product categories at 90-97.5% accuracy: PII, nudity and violence, screenshots and packaging photos.
- Created a Gemma 2 keyword-suggestion tool for review writers: 70%+ fewer vague reviews and 40% more high-quality, keyword-rich reviews.
- For the Finance team: consolidated data for 842 stores into 16 analytical P&L templates (Python, Excel), cutting monthly reporting time by 95%; validated 7 GB a month of delivery-partner billing (Rs. 175 Cr a month) in Python and Jupyter, with projected savings of Rs. 0.96 Cr to 1.2 Cr a year.
- Computed Rs. 26.2 Cr of distance-based incentives for 3,240 stores from 19.8M delivery records.

**Summer Intern**, Reliance Retail (JioMart), Bengaluru. May 2024 - Aug 2024.

- Developed a product Q&A system (web scraping, RAG, Llama 3 on Ollama, MySQL) that improved answer accuracy by 40% (human-graded) and rejected abusive, prohibited, personal and non-English questions. [Code](https://github.com/saisuseelmohan2003/Automated-Question-Answering-System-Using-Web-Scraping-RAG-and-Llama-3-with-Ollama)

The moderation and finance work above is employer-owned and has no public repo; the projects below are the code I can share.

## Featured projects

| Project | What it does | Built with |
|---|---|---|
| [**Product Q&A: RAG + Llama 3**](https://github.com/saisuseelmohan2003/Automated-Question-Answering-System-Using-Web-Scraping-RAG-and-Llama-3-with-Ollama) | Screens customer questions against 5 rejection rules, then answers approved ones from the scraped product page. Internship result: answer accuracy up 40%, human-graded. | Python, LangChain, Ollama (Llama 3), GPT-3.5 Turbo, BeautifulSoup, MySQL |
| [**InsightRover**](https://github.com/saisuseelmohan2003/InsightRover-AI-Research-Assistant-) | Research agent: Google search through SerpAPI, page fetch, MiniLM embedding re-rank and a GPT-4o-mini executive summary, logged to SQLite. | Python, OpenAI, sentence-transformers, scikit-learn, SQLite |
| [**Voice shopping co-pilot**](https://github.com/saisuseelmohan2003/JioMart-AI-Shopping-Co-Pilot-Voice-Regional-Languages-) | Turns speech or text in 11 Indian language settings into a structured cart (product, quantity, unit, category) with Gemma 3 12B, and replies in the shopper's language. | Streamlit, LangChain, Ollama (Gemma 3), Vosk, SpeechRecognition |
| [**Stock price forecaster**](https://github.com/saisuseelmohan2003/Stock_Price_Prediction_With_Streamlit) | Trains an LSTM on a year of daily closing prices and forecasts the next 30 days. [Live demo](https://stockpricepredictionwithapp-kyxc8oxep2rud8slaiyeed.streamlit.app/) | TensorFlow / Keras, yfinance, Streamlit |
| [**Product Q&A: RAG + GPT-3.5**](https://github.com/saisuseelmohan2003/Automated-Question-Answering-System-Using-Web-Scraping-RAG-and-GPT-3.5-Turbo) | A simpler variant: answers stored product questions with GPT-3.5 Turbo, using the scraped page as context. | Python, OpenAI, BeautifulSoup, MySQL |
| [**Portfolio site**](https://github.com/saisuseelmohan2003/saisuseelmohan2003.github.io) | Case studies whose charts are drawn at build time from resume figures. [Live site](https://saisuseelmohan2003.github.io) | Astro, TypeScript, GitHub Pages |

## Skills

| Area | Tools and methods |
|---|---|
| **GenAI** | Gemma, Llama 3, GPT, Claude, Gemini, RAG, LangChain, Ollama, prompt engineering, AI agents |
| **ML and NLP** | Text and image classification, structured output, model evaluation, scikit-learn |
| **Programming and data** | Python, SQL, JavaScript, Pandas, NumPy, MySQL, PostgreSQL, Jupyter, Git |
| **Statistics** | Statistical analysis, A/B testing, regression, clustering, time-series forecasting |
| **BI and ETL** | Excel (Power Query, VBA), Power BI, Tableau, Plotly, data visualization, ETL, data cleaning |
| **Web and cloud** | React, Cloudflare (Workers, Pages, D1, R2, KV), Google Places API, Streamlit, web scraping |

## Education and certifications

- B.Tech, Artificial Intelligence and Data Science, Ramachandra College of Engineering, Eluru. 2020 - 2024.
- DeepLearning.AI: ChatGPT Prompt Engineering for Developers; Fast Prototyping of GenAI Apps with Streamlit.

---

Email [saisuseelmohan@gmail.com](mailto:saisuseelmohan@gmail.com), message me on [LinkedIn](https://www.linkedin.com/in/sai-suseel-mohan-saride/), or read the [resume (PDF)](https://saisuseelmohan2003.github.io/resume.pdf).
