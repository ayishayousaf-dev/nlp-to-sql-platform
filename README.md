
# 🤖 AI-Powered NLP to SQL Platform

> Natural language interface for enterprise databases — ask questions in plain English, get instant SQL query results.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square&logo=pinecone&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)

---

## Overview

Built at Tata Consultancy Services, this platform allows business users across 5 enterprise units to query databases using plain English — no SQL knowledge required. The system uses a multi-agent RAG pipeline to interpret natural language, retrieve relevant schema context, and generate accurate SQL queries via Azure OpenAI.

---

## Key Features

- 🧠 **Multi-agent RAG pipeline** — LangGraph orchestrates multiple agents for query planning, schema retrieval, and SQL generation
- 🔍 **Vector search** — Pinecone stores and retrieves database schema embeddings for accurate context injection
- ⚡ **Agentic query orchestration** — agents validate, refine, and self-correct SQL output before returning results
- 🎯 **Prompt engineering** — optimised prompt templates reduce hallucinations and improve output precision
- 📊 **GraphQL API layer** — exposes query results to downstream dashboards and reporting tools
- 🔒 **Enterprise-grade** — deployed on AWS (Lambda, S3) and Azure with 99.9% uptime

---

## Architecture

```
User (Plain English Query)
        ↓
  LangGraph Agent Orchestrator
        ↓
  Schema Retrieval (Pinecone Vector Search)
        ↓
  SQL Generation (Azure OpenAI)
        ↓
  Query Validation Agent
        ↓
  Database Execution → Results
        ↓
  GraphQL API → Dashboards
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| LLM | Azure OpenAI (GPT-4) |
| Agent Framework | LangChain · LangGraph |
| Vector Database | Pinecone |
| Backend | Python · FastAPI |
| API Layer | GraphQL |
| Cloud | AWS Lambda · S3 · Azure |
| Orchestration | Apache Airflow |

---

## Results

| Metric | Impact |
|---|---|
| Data access time | ⬇️ 60% reduction |
| Incorrect query outputs | ⬇️ 40% reduction |
| LLM output precision | ⬆️ 30% improvement |
| Business units served | 5 enterprise units |

---

## About This Project

This project was built during my role as AI Engineer at Tata Consultancy Services (Jan 2024 – May 2026). The codebase contains proprietary enterprise data and cannot be shared publicly. This repository documents the architecture, design decisions, and outcomes of the system.

---

## Author

**Ayisha Yousaf** — Full Stack Developer & AI Engineer, Dubai UAE

📧 ayishayousafai@gmail.com · 🔗 [linkedin.com/in/ayishayousaf](https://linkedin.com/in/ayishayousaf) · 🐙 [github.com/ayishayousaf-dev](https://github.com/ayishayousaf-dev)
```
