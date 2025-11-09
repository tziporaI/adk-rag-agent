# 🧠 My First RAG Agent with Vertex AI & ADK

This project is my first hands-on implementation of a **Retrieval-Augmented Generation (RAG)** agent using **Google Cloud Vertex AI** and the **Agent Development Kit (ADK)** — built while following [this tutorial video](https://www.youtube.com/watch?v=TvW4A0a75mw).

It’s a practical introduction to how RAG agents work: combining **retrieval from custom document corpora** with **intelligent answer generation** using Google’s generative models.

---

## 🚀 What This Agent Can Do

- **Query Documents** – Ask natural-language questions and get precise answers sourced from your uploaded documents.  
- **Manage Corpora** – Create, list, and delete document corpora directly through the agent.  
- **Add New Data** – Upload or connect new documents to existing corpora.  
- **Inspect Corpora** – View metadata such as file counts, upload time, and source info.  

This setup is perfect for experimenting with custom knowledge bases and question-answering over private data.

---

## 🧩 Tech Stack

- **Google Vertex AI** (for embeddings and LLM inference)  
- **Google Agent Development Kit (ADK)**  
- **Python 3.9+**  
- **Google Cloud SDK (gcloud CLI)**  

---

## ⚙️ Setup Guide

### 1. Authenticate with Google Cloud
Make sure you’re logged into your Google Cloud account and have access to a project with Vertex AI enabled.

```bash
gcloud init
gcloud auth application-default login
gcloud services enable aiplatform.googleapis.com
```

### 2. Create a Virtual Environment
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Agent
Once configured, you can start the agent and begin sending queries.

```bash
adk web
```

---

## 🧠 How It Works

1. **Corpus Creation** – You create a new corpus that stores document embeddings.  
2. **Data Ingestion** – The agent adds files (from Drive, Cloud Storage, or local).  
3. **Query Time** – When you ask a question, the agent retrieves the most relevant data.  
4. **Response Generation** – Vertex AI’s model summarizes or answers based on that content.  

---

## 🩵 Why This Project Matters

This project taught me how RAG systems combine **retrieval** and **generation**, and how the **ADK framework** simplifies connecting multiple AI tools in Google Cloud.  
It’s a foundation I plan to build on—adding custom logic, UI integration, and smarter retrieval pipelines later.

---

## 🧾 Resources

- [Vertex AI RAG Overview](https://cloud.google.com/vertex-ai/generative-ai/docs/rag-overview)  
- [Google ADK Documentation](https://github.com/google/agents-framework)  
- [Google Cloud Authentication Guide](https://cloud.google.com/docs/authentication)  
