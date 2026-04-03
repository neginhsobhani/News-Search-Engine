# 📰 News Search Engine

Persian News Search Engine developed as part of an Information Retrieval course.  
This project implements a complete **information retrieval system** over a large dataset of Persian news documents.

---

## 🚀 Overview

This project focuses on building a search engine that supports efficient document retrieval and ranking using classical IR techniques.

It includes:
- Text preprocessing and normalization
- Index construction
- Query processing
- Vector space model ranking

---

## 🏗️ System Architecture

<p align="center">
  <img src="docs/architecture.svg" width="800"/>
</p>


## ⚙️ Phase 1 – Core Information Retrieval

### 📄 Document Preprocessing

- Normalization  
- Tokenization  
- Stopword removal  
- Stemming  

### 📊 Statistical Analysis

#### Zipf’s Law

<p align="left">
  <img src="https://user-images.githubusercontent.com/72709191/217290254-635d6696-1f3f-4bad-9e99-686d3e6cdf84.png" width="35%">
</p>

<p align="left">
  <img src="https://user-images.githubusercontent.com/72709191/217290290-2d600027-bfff-403f-8cf3-29f90448da69.png" width="35%">
</p>

#### Heaps’ Law

<p align="left">
  <img src="https://user-images.githubusercontent.com/72709191/217289460-efa3e028-2d58-4dac-b63c-bfbe7f8a3942.JPG" width="35%">
</p>

---

### 📌 Index Construction

- Positional index implementation for efficient term lookup

---

### 🔍 Query Processing

Supports multiple query types:

- Normal queries  
- Phrase queries  
- Boolean queries (NOT)  
- Combined query types  

---

## ⚙️ Phase 2 – Ranked Retrieval

The second phase focuses on improving retrieval quality using the **Vector Space Model**.

### 🧠 Key Techniques

1. **TF-IDF weighting**
2. **Cosine similarity ranking**
3. Performance optimization:
   - Index elimination  
   - Champion lists  

Documents are ranked based on their similarity to the query vector.

---

## 📁 Project Structure

```

News-Search-Engine/
│
├── IR_phase1.py       # Preprocessing, indexing, and query handling
├── IR_phase2.py       # Vector space model and ranking
├── docs/
│   └── architecture.svg
└── README.md

````

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/news-search-engine.git
cd news-search-engine
````

---

### 2. Run Phase 1

```bash
python IR_phase1.py
```

---

### 3. Run Phase 2

```bash
python IR_phase2.py
```

---

## ✨ Features

* Persian text processing pipeline
* Positional indexing
* Multiple query types (boolean, phrase, combined)
* TF-IDF based ranking
* Cosine similarity scoring
* Search optimization techniques

---

## 🛠️ Technologies Used

* Python
* Information Retrieval algorithms
* Natural Language Processing (NLP)
* Vector Space Model

---

## 📈 Future Improvements

* Add web-based user interface
* Implement BM25 ranking
* Improve query expansion
* Optimize indexing for large-scale datasets

---

## 📄 License

This project is licensed under the MIT License.
