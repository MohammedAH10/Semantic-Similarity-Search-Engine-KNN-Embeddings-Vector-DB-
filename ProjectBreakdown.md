---

# 📌 Semantic Search MLOps System (Embeddings + KNN + FAISS + MLflow)

## 🚀 Overview

This project is a full **end-to-end MLOps machine learning system** for semantic search.

It builds a production-grade pipeline that:

* Ingests raw text data
* Performs EDA and preprocessing
* Generates embeddings using transformer models
* Stores vectors in a FAISS-based KNN index
* Retrieves semantically similar results
* Tracks all experiments using MLflow
* Logs metrics, artifacts, and model versions
* Provides a FastAPI inference service
* Includes monitoring for production usage

This is not just a model—it is a **complete ML system lifecycle implementation**.

---

# 🧠 Core Idea

Instead of keyword search, this system uses:

> **Semantic similarity search using vector embeddings + KNN retrieval**

Text is converted into dense vectors where meaning is preserved, and similarity is computed using distance metrics like:

* Cosine similarity
* L2 distance (FAISS)

---

# 🏗️ System Architecture

```
Raw Data
   ↓
EDA (data understanding & validation)
   ↓
Preprocessing Pipeline
   ↓
Chunking (document segmentation)
   ↓
Embedding Model (Sentence Transformers)
   ↓
Vector Store (FAISS KNN Index)
   ↓
Retrieval Engine
   ↓
Evaluation (Precision@K, Recall@K, MRR)
   ↓
MLflow Tracking (experiments + artifacts)
   ↓
Model Registry (best model selection)
   ↓
API Deployment (FastAPI)
   ↓
Monitoring (logs, drift, performance)
```

---

# 📁 Final Project Structure

```bash
semantic-search-mlops/
│
├── data/
│   ├── raw/                     # Original unprocessed datasets
│   ├── interim/                 # Partially processed data
│   ├── processed/               # Cleaned + chunked datasets
│
├── eda/
│   ├── 01_data_overview.ipynb
│   ├── 02_text_analysis.ipynb
│   ├── 03_embedding_analysis.ipynb
│
├── preprocessing/
│   ├── clean.py                # Text cleaning utilities
│   ├── chunk.py                # Document chunking logic
│   ├── pipeline.py             # End-to-end preprocessing pipeline
│
├── embeddings/
│   ├── embedder.py            # Embedding model wrapper
│   ├── train_embeddings.py    # Embedding generation pipeline
│   ├── inference.py           # Embedding inference utility
│
├── vectorstore/
│   ├── faiss_index.py         # FAISS KNN index wrapper
│   ├── build_index.py         # Index construction
│   ├── load_index.py          # Load saved index
│
├── retrieval/
│   ├── search.py              # Semantic search engine
│   ├── evaluator.py           # Evaluation metrics
│   ├── reranker.py            # Optional ranking improvement
│
├── mlflow/
│   ├── tracking_setup.py      # MLflow configuration
│   ├── experiments.py         # Experiment execution
│   ├── registry.py            # Model registration logic
│
├── monitoring/
│   ├── logs.py                # Query logging
│   ├── drift.py               # Data drift detection
│   ├── metrics.py             # Production metrics tracking
│
├── api/
│   ├── app.py                 # FastAPI inference service
│   ├── schemas.py            # Request/response schemas
│
├── configs/
│   ├── config.yaml           # Global configuration file
│
├── models/
│   ├── embeddings/           # Saved embedding models
│   ├── vector_index/         # Saved FAISS indexes
│
├── tests/
│   ├── test_preprocessing.py
│   ├── test_retrieval.py
│
├── docker/
│   ├── Dockerfile
│
├── mlruns/                   # MLflow tracking directory
│
├── requirements.txt
├── README.md
└── run.py                    # Optional orchestration entry point
```

---

# 📊 Dataset Suggestions

You can use any text-heavy dataset. Recommended:

### Beginner-friendly:

* Wikipedia dataset (HuggingFace)
* StackOverflow Q&A dataset
* AG News dataset

### Advanced:

* MS MARCO (search relevance dataset)
* Amazon Reviews dataset

---

# 🧪 EDA (Exploratory Data Analysis)

Before training embeddings, the system performs:

* Text length distribution analysis
* Duplicate detection
* Noise analysis (HTML, symbols, corrupted text)
* Chunk size validation
* Vocabulary diversity checks

EDA ensures high-quality retrieval performance.

---

# 🧹 Preprocessing Pipeline

Includes:

* Text cleaning (remove noise, symbols, encoding issues)
* Normalization (lowercasing, whitespace cleanup)
* Chunking (splitting documents into retrieval-friendly segments)

---

# 🧠 Embedding Layer

Uses pretrained transformer models:

* `sentence-transformers/all-MiniLM-L6-v2`

Converts text into dense vector representations for semantic search.

---

# 📦 Vector Store (FAISS)

FAISS is used for fast approximate KNN search:

* Efficient similarity search over large datasets
* L2 distance / cosine similarity support
* Scales to millions of vectors

---

# 🔍 Retrieval System

Pipeline:

1. Query is embedded
2. KNN search is performed
3. Top-k most similar documents are retrieved
4. Optional reranking improves precision

---

# 📈 Evaluation Metrics

The system evaluates retrieval performance using:

* Precision@K
* Recall@K
* Mean Reciprocal Rank (MRR)

These metrics are tracked across experiments in MLflow.

---

# 🧪 MLflow MLOps Integration

MLflow tracks:

### Experiments:

* embedding model type
* chunk size
* similarity metric
* K value

### Metrics:

* Precision@K
* Recall@K
* latency

### Artifacts:

* FAISS index
* processed dataset
* embedding models

### Model Registry:

* best performing embedding + index combinations

---

# 📊 Monitoring System

In production, the system monitors:

* Query logs
* Response latency
* Retrieval quality drift
* Embedding distribution shift

---

# 🌐 API Service

FastAPI service exposes:

```
GET /search?q=your_query
```

Returns:

* top-k semantically similar documents

---

# 🐳 Deployment

Dockerized for production:

```bash
docker build -t semantic-search .
docker run -p 8000:8000 semantic-search
```

---

# 🚀 How to Run the Project

## 1. Install dependencies

```bash
pip install -r requirements.txt
```

## 2. Run preprocessing

```bash
python preprocessing/pipeline.py
```

## 3. Generate embeddings

```bash
python embeddings/train_embeddings.py
```

## 4. Build FAISS index

```bash
python vectorstore/build_index.py
```

## 5. Run MLflow tracking

```bash
mlflow ui
```

## 6. Start API

```bash
uvicorn api.app:app --reload
```

---

# 🧠 What You Are Building

This project is a:

> Production-grade semantic search system with full MLOps lifecycle

It includes:

* Data engineering
* NLP preprocessing
* Embedding models
* Vector search engine
* MLflow experiment tracking
* Model registry
* API deployment
* Monitoring system

---

# 🔥 Future Improvements

You can extend this into:

* Hybrid search (BM25 + embeddings)
* Cross-encoder reranking
* Full RAG pipeline with LLM (GPT/LLaMA/Mistral)
* Distributed vector DB (Pinecone, Weaviate)
* CI/CD pipeline (GitHub Actions)
* Auto-retraining system

---
Here are clean, production-ready versions of both files for your MLOps semantic search project.

---

# 📦 `requirements.txt`

```txt
# =====================
# Core ML / NLP
# =====================
numpy
pandas
scikit-learn

# =====================
# Embeddings
# =====================
sentence-transformers
torch

# =====================
# Vector Search
# =====================
faiss-cpu

# =====================
# MLflow (MLOps tracking)
# =====================
mlflow

# =====================
# API Layer
# =====================
fastapi
uvicorn

# =====================
# Data Processing
# =====================
beautifulsoup4
lxml

# =====================
# Utilities
# =====================
pyyaml
tqdm

# =====================
# Optional (monitoring / logging)
# =====================
loguru
```

---

# ⚙️ `config.yaml`

This centralizes all hyperparameters and system settings so Codex CLI or MLflow experiments can easily modify them.

```yaml
# =====================
# PROJECT CONFIG
# =====================
project:
  name: semantic-search-mlops
  version: 1.0.0

# =====================
# DATA SETTINGS
# =====================
data:
  raw_path: data/raw/
  interim_path: data/interim/
  processed_path: data/processed/
  dataset_name: wikipedia_subset

# =====================
# PREPROCESSING
# =====================
preprocessing:
  chunk_size: 200
  overlap: 20
  lowercase: true
  remove_stopwords: false

# =====================
# EMBEDDING MODEL
# =====================
embedding:
  model_name: sentence-transformers/all-MiniLM-L6-v2
  batch_size: 32
  normalize_embeddings: true

# =====================
# VECTOR STORE (FAISS)
# =====================
vectorstore:
  index_type: IndexFlatL2   # or IndexFlatIP for cosine-like behavior
  metric: l2
  save_path: models/vector_index/faiss.index

# =====================
# RETRIEVAL SETTINGS
# =====================
retrieval:
  top_k: 5
  similarity_metric: cosine

# =====================
# MLFLOW TRACKING
# =====================
mlflow:
  tracking_uri: file:./mlruns
  experiment_name: semantic-search-knn
  register_model: true

# =====================
# API SETTINGS
# =====================
api:
  host: 0.0.0.0
  port: 8000
  debug: true

# =====================
# MONITORING
# =====================
monitoring:
  log_queries: true
  log_latency: true
  drift_check: true
```

---.
