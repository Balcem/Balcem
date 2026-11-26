<h1 align="center">Hi, I'm Balsem 👋</h1>

<p align="center">
  <b>AI & Data Engineering student at TEK-UP University</b><br>
  Building agentic LLM systems, hybrid RAG pipelines, and production-ready ML
</p>

<p align="center">
  📍 Ariana, Tunisia &nbsp;·&nbsp; 🗣️ Arabic · English · French<br>
  <a href="https://www.linkedin.com/in/alaoua-balsem-7662aa224/">LinkedIn</a> &nbsp;·&nbsp; ✉️ alaouabalsem@gmail.com
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to-PFE%20Internship%202027-2ea44f?style=for-the-badge" alt="Open to PFE 2027"/>
</p>

---

## 👩‍💻 About me

I build **complete AI solutions**: from data preparation and model experimentation to deployment, monitoring, and BI reporting. My work focuses on:

- 🤖 **Agentic AI & LLMs**: multi-agent workflows with LangGraph and MCP, with cited, evidence-grounded answers
- 🔎 **Hybrid RAG**: dense search + BM25 + rank fusion + reranking
- 👁️ **Computer Vision**: detection pipelines with YOLO11 and PyTorch
- ⚙️ **MLOps**: experiment tracking, drift monitoring, reproducibility, and containerized delivery
- ☁️ **Cloud**: practical experience with cloud and AWS services

🎯 **I'm looking for an end-of-studies (PFE) internship in 2027 in AI or Data Engineering.**

---

## 🚀 Featured projects

### 🤖 [CofoundrTN](https://github.com/Balcem/CofoundrTN) · Agentic AI Copilot for SaaS Startups
Gives founders verified, cited answers from company data, internal documents, and Tunisian startup regulation.
- **LangGraph multi-agent system** (supervisor, analytics, knowledge agents) calling validated tools via an **MCP server**; every number and citation is checked before answering
- **Multilingual hybrid RAG** (dense + BM25, rank fusion, reranking) with page-level citations
- **XGBoost churn prediction** with SHAP explanations, MLflow registry, drift monitoring, and a CI evaluation gate
- 🧰 `Python` `LangGraph` `MCP` `Qdrant` `FastAPI` `React` `XGBoost` `MLflow` `Docker`

### ⚡ [EnergyOps](https://github.com/Balcem/EnergyOps) · AI-Powered Energy Operations Copilot
Multi-agent decision-support system that turns energy data and technical documents into evidence-based recommendations.
- **LightGBM demand forecasting** with **residual-based anomaly detection**
- **Hybrid RAG** (dense + BM25 + RRF) over technical documentation via Qdrant
- **3-agent LangGraph workflow** (Anomaly Analyst, Knowledge Agent, Recommendation Agent) with **human-in-the-loop validation** and full execution tracing
- Deployed with FastAPI + React and a full **MLOps layer** (MLflow, Airflow, Docker) for tracking, drift monitoring, and containerized delivery
- 🧰 `Python` `LightGBM` `LangGraph` `RAG` `Qdrant` `FastAPI` `React` `MLflow` `Airflow` `Docker`

### 🛣️ [RoadVision](https://github.com/Balcem/RoadVision) · Road Damage Detection with YOLO11
End-to-end computer vision pipeline detecting cracks and potholes on **RDD2022** (38K images, 7 countries, 4 classes).
- **Leakage-free split** using perceptual hashing (dHash) and union-find: near-duplicates shared between splits reduced from **5,754 to 0**
- Config-driven YOLO11 training CLI with MLflow tracking, checkpoint resume, and clean stops before cloud GPU time limits
- Reproducible with DVC, pinned versions, pre-run dataset checks, and **384 pytest tests**
- 🧰 `Python` `PyTorch` `CUDA` `YOLO11` `MLflow` `DVC` `Pydantic` `pytest`

### 🧠 [MindGuard](https://github.com/Balcem/MindGuard) · AI-Powered Mental Health Platform
Three containerized services (React, .NET 8, FastAPI ML microservice) orchestrated with Docker Compose, JWT authentication, and 3-tier role-based access.
- Trained Decision Tree, Random Forest, and XGBoost on **261,328 records** after EDA, deduplication, and class-imbalance correction, tracked in MLflow
- XGBoost served via FastAPI with a formula-based fallback
- **Claude API chatbot** grounded in live database context
- 🧰 `React` `.NET 8` `FastAPI` `XGBoost` `scikit-learn` `MLflow` `Docker`

### 💬 [CoreBridge HR Assistant](https://github.com/Balcem/CoreBridge-HR-Assistant) · RAG Chatbot for Internal HR Policy Q&A
Multi-document RAG pipeline: ingestion, chunking, embeddings, vector storage, and **local LLM generation with Ollama**.
- **Citation-grounded answers**: every response traces back to its source policy document
- FastAPI backend **streaming responses via Server-Sent Events (SSE)** into a real-time React chat interface
- 🧰 `Python` `FastAPI` `ChromaDB` `Sentence-Transformers` `Ollama` `React` `SSE`

### 📊 [Sales Management & BI Platform](https://github.com/Balcem/sales-bi-platform)
React / Spring Boot application on MySQL for products, customers, and orders, with a **star schema** and **Pandas ETL pipelines** feeding interactive **Power BI** dashboards (revenue and sales-trend KPIs). Containerized with Docker.
- 🧰 `React` `Spring Boot` `MySQL` `Pandas` `Power BI` `Docker`

---

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| **LLM & Agentic AI** | LangGraph, LangChain, MCP, RAG, Ollama, Sentence-Transformers |
| **Machine Learning** | XGBoost, LightGBM, scikit-learn, SHAP, Isolation Forest, K-Means, DBSCAN |
| **Computer Vision** | YOLO11, PyTorch, CUDA, CNNs, Transfer Learning |
| **MLOps** | MLflow, DVC, Airflow, Docker, CI/CD, Git |
| **Cloud** | AWS (hands-on practice with core services), cloud GPU training |
| **Data & BI** | Pandas, Apache Spark, Databricks, Snowflake, Power BI, ETL |
| **Databases** | PostgreSQL, MySQL, MongoDB, Neo4j, Qdrant, ChromaDB, SQLite |
| **Backend & Web** | FastAPI, Spring Boot, .NET Core, Django, React, REST APIs |
| **Languages** | Python, JavaScript, Java, C, C++ |

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,fastapi,react,docker,aws,postgres,mongodb,spring,dotnet,git&perline=11" alt="Tech icons"/>
</p>

---

## 🔭 Currently exploring

- 🤖 **Advanced automation & multi-agent systems**: agents that plan, use tools, collaborate, and hand control to a human when it matters, with solid evaluation and observability
- 🕶️ **VR / AR & the computer vision world**: spatial understanding, real-time perception, and bringing detection and tracking models into immersive experiences
- 🚀 **From prototype to production**: scaling data and AI pipelines with Spark, Databricks, and MLOps best practices

---

<p align="center">
  💬 <b>Open to PFE opportunities in AI / Data Engineering.</b> Let's connect!<br>
  <a href="https://linkedin.com/in/alaoua-balsam-7662aa224">LinkedIn</a> · alaouabalsem@gmail.com
</p>
