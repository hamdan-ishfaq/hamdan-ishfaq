# Muhammad Hamdan Ishfaq

I build full stack products, data pipelines and AI systems with Python and TypeScript. I'm a part-time Data Engineer at Victreat Health Tech. BS Data Science, NUST, Islamabad. I'm looking for remote software, data or AI engineering roles and can work US hours. I'm also open to relocating with visa sponsorship.

[Portfolio](https://portfolio-hamdan-ishfaq.vercel.app) | [LinkedIn](https://www.linkedin.com/in/m-hamdan-ishfaq/) | [Contact](https://portfolio-hamdan-ishfaq.vercel.app/#contact)

## DocFlow

Follows a multinational's public purchasing log (BPI 2019, 251,734 order items, 1.6 million events) to show which supplier invoices were blocked and what happened next. The matching rules run in dbt and in PySpark, and both give identical results on every item. In the web app, an AI agent proposes the next step and a person approves it.

Code writes every fact the agent shows, because the model made false claims when it wrote them itself. Rule accuracy against hand labels is not yet measured, and every action is simulated: no SAP system is connected.

[Case study](https://portfolio-hamdan-ishfaq.vercel.app/projects/docflow) | [Code](https://github.com/hamdan-ishfaq/docflow)

## NEXUS

An agent workflow for a support inbox, built with LangGraph and MCP tools. It reads a message, looks up facts and drafts a reply. Anything it cannot fully answer goes to a person, and actions such as refunds need approval and run at most once.

[Case study](https://portfolio-hamdan-ishfaq.vercel.app/projects/nexus) | [Code](https://github.com/hamdan-ishfaq/NEXUS)

## JurisGuard

A self-hosted assistant that checks contracts for clauses and answers GDPR, BDSG, BGB and EU AI Act questions. It can run fully on one laptop with a 6 GB GPU.

| Clause checks on 100 real US contracts (CUAD) | Correct of 1,000 |
| :--- | ---: |
| **JurisGuard** | **835** |
| Same model, reading only the opening | 623 |
| Always answering "missing" | 579 |

It over-reports "missing" (126 of 165 mistakes), German contracts are untested and it is not in production.

[Case study](https://portfolio-hamdan-ishfaq.vercel.app/projects/jurisguard-v2) | [Code](https://github.com/hamdan-ishfaq/juris-slm)

## Other projects

**HaulRank** ranks freight loads for a small carrier by pay, empty miles and legal hours. The score is computed in plain Python; the language model never sets it. It runs on synthetic loads and has no users.<br>
[Case study](https://portfolio-hamdan-ishfaq.vercel.app/projects/haulrank) | [Code](https://github.com/hamdan-ishfaq/HAULRANK) | [Live demo](https://haulrank.vercel.app/)

**Offline Judicial AI**, my final-year project (team of three, in progress), searches 24,113 Pakistani judgments. I build the retrieval. Over 2,000 test queries, adding a citation graph to hybrid search raised the share of applied provisions found in the top 10 from 24% to 69%. Always guessing the commonest provisions scores 55%.<br>
[Case study](https://portfolio-hamdan-ishfaq.vercel.app/projects/final-year-project)

**HERMES** answers from PDFs, web pages and video transcripts and shows its sources. Its search found the expected text for 13 of 20 self-written questions, then 20 of 20 after system and test were rebuilt together, so this is only a smoke test.<br>
[Case study](https://portfolio-hamdan-ishfaq.vercel.app/projects/hermes) | [Code](https://github.com/hamdan-ishfaq/HERMES)

## What I work with

Data: Python, SQL, PySpark, dbt, DuckDB, PostgreSQL, Airflow, Redis, Celery<br>
AI: retrieval and GraphRAG, LangGraph, MCP servers, local model inference, YOLOv8<br>
Web: FastAPI, Django REST, TypeScript, React, Next.js, Flutter, Docker
