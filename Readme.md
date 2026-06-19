# AlphaLens AI

Financial Intelligence & Investment Signal Detection Platform

## Overview
AlphaLens AI is a multi-agent financial intelligence platform that aggregates market data, earnings transcripts, SEC filings, news, and macroeconomic indicators to generate investment insights and analyst-grade reports.

## Features
- Multi-source financial data aggregation
- Multi-agent AI analysis
- Investment signal generation
- Risk and sentiment scoring
- Analyst report generation
- LiteLLM-based model routing

## Architecture

User Query -> API Gateway -> LiteLLM Router -> Data Sources -> Data Fusion Layer -> Multi-Agent System -> Investment Agent -> Report Generation

## Tech Stack

### Frontend
- Next.js
- TypeScript
- Tailwind CSS
- ShadCN UI

### Backend
- Fastify
- TypeScript

### AI Layer
- LiteLLM
- Gemini
- Qwen

### Storage
- PostgreSQL
- Redis
- pgvector

### Observability
- Langfuse

## Workflow
1. User submits a company query.
2. Data is collected from financial APIs.
3. Data is normalized.
4. Specialized agents analyze finance, sentiment, risk, and opportunities.
5. Investment Agent generates recommendations.
6. Report Generator produces analyst-grade outputs.

## Author
Moksh Bhardwaj
