![Harshit Singh Jadon — AI Engineer and ML Engineer](./signal.svg)

[Portfolio ↗](https://jadon0509.github.io/)　·　[Résumé PDF](https://jadon0509.github.io/Harshit-Singh-Jadon.pdf)　·　[Ask about my work](https://jadon0509.github.io/#ask)　·　[LinkedIn](https://www.linkedin.com/in/jadon-harshit-singh)　·　[AI projects](#ai-projects)　·　[GitHub activity](#github-activity)　·　[Engineering tools](#engineering-tools)　·　[More projects](#more-projects)

I’m **Harshit Singh Jadon**, an **AI Engineer and ML Engineer**. I build retrieval systems that answer questions in Hindi and English, computer vision pipelines that track objects across video frames, and Python APIs that make both usable in applications.

**MCA Silver Medallist** · PG Certificate in Artificial Intelligence, C-DAC Noida · UGC-NET Computer Science, qualified for PhD admission

## AI projects

### 01　Swasthya Saathi　/　[Open demo ↗](https://swasthya-saathi-1s7k.onrender.com/)

How do you keep an answer grounded when a user can ask in either Hindi or English? I built a retrieval pipeline over a knowledge base covering **2,000+ conditions**. Sentence Transformers embeds the query, ChromaDB finds relevant passages, and the language model uses that context to generate a response.

I added a second model provider for fallback, secured the Flask API with JWT and set up **235 automated tests** in the deployment pipeline.

`RAG`　`ChromaDB`　`Gemini`　`Groq`　`PostgreSQL`

### 02　[Real-time object tracking and analytics ↗](https://github.com/Jadon0509/Real-Time-Multi-Object-Detection-Tracking-Analytics-System)

A detector sees the same object in many frames. To count it once per crossing, I use DeepSORT to keep its ID across frames, then record when its track crosses a virtual line. FastAPI serves the counts and a CSV log keeps the events available for analysis.

YOLO-World adds text-based detection for categories outside the standard model’s label set.

`YOLOv8`　`DeepSORT`　`OpenCV`　`PyTorch`　`FastAPI`

[Try both interactive demos](https://jadon0509.github.io/#work)

### 03　[Ticket Router](https://github.com/Jadon0509/Ticket-Router-Lab) · NLP

I compared Complement Naive Bayes and a linear SVM on 3,080 BANKING77 test queries. Accuracy rose from 78.31% to 90.32%. A review threshold routed 91.40% of queries automatically and deferred the other 265.

### 04　[Rank Bench](https://github.com/Jadon0509/Rank-Bench) · Search evaluation

On 225 Cranfield queries, the learned reranker improved nDCG@10 from 0.3804 to 0.3952. Mean reciprocal rank dipped slightly. The [evaluation report](https://github.com/Jadon0509/Rank-Bench/blob/main/report.json) shows where the methods differ.

### 05　[Relay Support](https://github.com/Jadon0509/Relay-Support) · [Try the live desk ↗](https://jadon0509.github.io/Relay-Support/)

I built a Python support agent that retrieves policy evidence, remembers an order and queues eligible refunds for review. The browser demo lets you play both roles. The FastAPI version checks reviewer permissions and supports local Qwen inference.

### 06　[TokriQ](https://github.com/Jadon0509/TokriQ) · [Try the product pitch ↗](https://jadon0509.github.io/TokriQ/)

Plan pizza for eight under ₹1,500 and simulate a stockout after checkout. The customer can approve a lower-priced substitute before dispatch. I built the basket planner, trained demand and ETA models on simulated data and tested order permissions through FastAPI.

### Explore model outputs

| Dashboard | What to inspect | Walkthrough |
| --- | --- | --- |
| [Atlas](https://jadon0509.github.io/Atlas-RAG/) | Compare lexical and Transformer matches across six fictional handbook queries. | [Watch](https://jadon0509.github.io/Atlas-RAG/walkthrough.webm) |
| [Sentinel](https://jadon0509.github.io/Sentinel-Log-Analytics/) | Inspect 78 detected changes and 48 false alerts on 2,100 synthetic sign-in windows. | [Watch](https://jadon0509.github.io/Sentinel-Log-Analytics/walkthrough.webm) |
| [Orbit](https://jadon0509.github.io/Orbit-MLOps/) | Compare four candidates, see a simulated feature shift and follow model rollback. | [Watch](https://jadon0509.github.io/Orbit-MLOps/walkthrough.webm) |

The dashboards replay Python results. Each repository includes a Docker build for running custom requests locally.

## GitHub activity

![Public project counts, 18-week contribution calendar and language mix](./activity.svg)

[![Dashboard refresh](https://github.com/Jadon0509/Jadon0509/actions/workflows/portfolio.yml/badge.svg)](https://github.com/Jadon0509/Jadon0509/actions/workflows/portfolio.yml)　[![Python tests](https://github.com/Jadon0509/longest-valid-parentheses/actions/workflows/tests.yml/badge.svg)](https://github.com/Jadon0509/longest-valid-parentheses/actions/workflows/tests.yml)

<sub>Updated daily with GitHub Actions. Project and language totals cover original public repositories excluding this profile. The calendar shows GitHub contributions.</sub>

![Animated contribution snake across 40 weeks](https://jadon0509.github.io/snake.svg)

[Recently pushed projects](https://jadon0509.github.io/#events)　·　[![Portfolio checks](https://github.com/Jadon0509/Jadon0509.github.io/actions/workflows/portfolio.yml/badge.svg)](https://github.com/Jadon0509/Jadon0509.github.io/actions)

## Engineering tools

| Area | Tools |
| --- | --- |
| Retrieval and LLMs | LangChain, LangGraph, Sentence Transformers, ChromaDB |
| Machine learning | Python, scikit-learn, PyTorch, TensorFlow, pandas, NumPy |
| Vision | OpenCV, YOLOv8, YOLO-World, DeepSORT |
| APIs and data | FastAPI, Flask, Django, SQL, PostgreSQL, MongoDB |
| Deployment and testing | Docker, AWS, GitHub Actions, pytest |

## Experience

**ISEA Project, MeitY** · ML internship · Dec 2024 – Feb 2025  
I trained a multiclass classifier with over 90% accuracy. To evaluate performance on imbalanced data, I compared models using F1 and ROC-AUC and applied SMOTE-ENN during preprocessing.

**C-DAC Noida** · Cyber Gyan internship · May – Jun 2024  
I studied cybersecurity fundamentals and vulnerability assessment, which informed how I approach authentication and API security.

## More projects

| Project | What to explore |
| --- | --- |
| [Atlas RAG](https://github.com/Jadon0509/Atlas-RAG) | Compare access scopes and review citations against a fictional handbook |
| [Sentinel Log Analytics](https://github.com/Jadon0509/Sentinel-Log-Analytics) | Rank synthetic sign-in activity for review with Isolation Forest |
| [Orbit MLOps](https://github.com/Jadon0509/Orbit-MLOps) | Compare validation scores, promote a model and roll back a local deployment |
| [Attendance analytics](https://github.com/Jadon0509/Attendance-API) | Monthly reports and department trends using MongoDB aggregation pipelines |
| [Yozigo Cinema](https://github.com/Jadon0509/movie-ticket-booking) | Live seat selection, temporary holds and simulated checkout |
| [University DBMS](https://github.com/Jadon0509/University-DBMS) | Relational design and foreign keys in a Flask application |
| [Web scraping with Python](https://github.com/Jadon0509/web-scraping-with-python) | How the same extraction task changes across a CLI, desktop GUI and web app |
| [Iris classification](https://github.com/Jadon0509/MLopsLab) | A compact decision tree experiment with a held-out test set |
| [Video downloader](https://github.com/Jadon0509/youtube-video-downloader-python) | A desktop interface built with Tkinter and pytube |
| [Longest valid parentheses](https://github.com/Jadon0509/longest-valid-parentheses) | A linear-time stack algorithm checked against 2,047 short inputs |

[Browse public work](https://github.com/Jadon0509?tab=repositories)　·　[Connect on LinkedIn](https://www.linkedin.com/in/jadon-harshit-singh)
