# 🤖 Intelligent Internet Search Engine

An AI-powered web crawling and information extraction system built using **Crawl4AI**, **Playwright**, and **Python**.

This project demonstrates how modern AI-driven crawlers can automatically collect, process, and structure information from the web, including job listings and AI-related news articles.

---

## 🚀 Project Overview

Traditional web scraping relies on static HTML parsing and brittle selectors. This project explores a modern approach using **Crawl4AI**, an AI-optimized crawling framework designed for Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and intelligent data extraction.

The system automatically:

* Crawls websites
* Extracts structured information
* Generates clean Markdown content
* Saves results in JSON format
* Supports AI-ready data pipelines

---

## ✨ Features

### 📰 AI News Scraper

* Collects AI-related news articles
* Extracts relevant content
* Generates structured Markdown reports
* Produces AI-friendly outputs

### 💼 Jobs Scraper

* Searches Google Careers
* Extracts:

  * Job Title
  * Location
  * Job URL
* Saves results as JSON

### ⚡ Crawl4AI Integration

* Asynchronous crawling
* Browser automation using Playwright
* CSS selector-based extraction
* Cache control
* Browser configuration management

### 🤖 AI-Ready Output

* Markdown generation
* Structured JSON exports
* RAG-friendly data formatting

---

## 🛠️ Tech Stack

* Python
* Crawl4AI
* Playwright
* AsyncIO
* JSON
* Google Colab

---

## 📂 Project Structure

```text
Intelligent-Internet-Search-Engine/
│
├── Intelligent_Internet_Search_Engine.ipynb
├── ai_news.md
├── extracted_jobs.json
├── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/Shekhar6264/Intelligent-Internet-Search-Engine.git

cd Intelligent-Internet-Search-Engine
```

### Install Dependencies

```bash
pip install crawl4ai
pip install nest_asyncio
```

### Install Playwright

```bash
playwright install
```

---

## ▶️ Usage

### Run the Notebook

Open:

```text
Intelligent_Internet_Search_Engine.ipynb
```

Run all notebook cells sequentially.

---

## 💼 Job Extraction Workflow

1. User specifies a job query.
2. Crawl4AI opens Google Careers.
3. Job listings are extracted using CSS selectors.
4. Results are converted into structured JSON.
5. Output is saved as:

```text
extracted_jobs.json
```

Example extracted fields:

```json
{
  "title": "Software Engineer",
  "location": "Hyderabad, India",
  "url": "https://careers.google.com/..."
}
```

---

## 📰 AI News Extraction Workflow

1. Crawl AI-related websites.
2. Extract article content.
3. Convert content into Markdown.
4. Save output as:

```text
ai_news.md
```

---

## 🔍 Why Crawl4AI?

Crawl4AI provides:

* High-speed crawling
* AI-optimized Markdown extraction
* Playwright integration
* Browser stealth support
* Session persistence
* Proxy support
* Structured extraction strategies

This makes it ideal for:

* AI Agents
* RAG Systems
* Automated Research
* Knowledge Base Generation

---

## 🎯 Applications

* AI Research Automation
* Job Market Analysis
* News Monitoring
* Information Retrieval
* Knowledge Extraction
* LLM Data Collection
* RAG Pipelines

---

## 📈 Learning Outcomes

This project demonstrates:

* Modern Web Crawling
* Browser Automation
* Async Programming
* Information Extraction
* Structured Data Processing
* AI-Powered Search Systems
* Crawl4AI Framework Usage

---

## 🔮 Future Enhancements

* Multi-source job aggregation
* Real-time crawling
* Vector database integration
* Semantic search
* RAG implementation
* AI-powered ranking system
* Streamlit dashboard

---

## 👨‍💻 Author

**Shekhar Jamalpuri**

GitHub: https://github.com/Shekhar6264

---
