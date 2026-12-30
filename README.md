# Research Paper Aggregator and Weekly Digest

Collects recent research papers, summarises them with an LLM, ranks them against a reader profile and emails the top picks.

## Table of Contents

* [Overview](#overview)
* [Applications](#applications)
* [Data Sources](#data-sources)
* [Tools & Technologies](#tools--technologies)
* [Data Cleaning & Preparation](#data-cleaning--preparation)
* [Project Description](#project-description)
* [How to Run](#how-to-run)
* [Conclusions](#conclusions)
* [Contact](#contact)

## Overview

This project builds an automated research digest. It gathers papers on a chosen topic, stores them in PostgreSQL, generates plain-language summaries, and uses vector similarity and LLM scoring to choose the papers most relevant to the reader, which it sends by email.

## Applications

* Helps students and researchers keep up with new work in their field
* Saves time by summarising papers before the full text is read
* Supports personalised content delivery for research teams and study groups

## Data Sources

* arXiv: (ID, title, abstract, authors, published date, PDF link)
* PubMed: (PMID, title, authors, publication year, link)
* IEEE Xplore: currently simulated placeholder records, not real papers

## Tools & Technologies

* Python (SQLAlchemy, Pydantic, Requests, Markdown)
* PostgreSQL with pgvector
* Google Gemini, with optional OpenAI
* Docker, Render, GitHub

## Data Cleaning & Preparation

* Mapped records from each source to a common paper schema.
* Removed line breaks and extra spaces from arXiv titles and abstracts.
* Filtered arXiv, PubMed and IEEE results by date.
* Prevented duplicates with unique constraints on source and paper ID.
* Generated 1536-dimension embeddings from each title and abstract.

## Project Description

1. Ingestion:

* Fetches papers from each source and stores them with their embeddings. A failure in one source does not stop the others.

2. Summarisation:

* Creates a title and a five-part summary for each new paper: overview, novelty, technical approach, results and takeaway.
* Summaries are based on the title and abstract, not the full paper.

3. Curation:

* Shortlists up to 10 unsent digests using cosine similarity to the topic, preferring the past 7 days.
* Scores each from 0 to 100 against the reader profile and keeps the top 3.

4. Email delivery:

* Builds a personalised HTML email, sends it through Gmail SMTP and records the papers so they are not sent again.

## How to Run

1. Copy `.env.example` to `.env` and fill in the database settings, `GEMINI_API_KEY`, `MY_EMAIL` and `APP_PASSWORD`.
2. Run:

```bash
pip install -r requirements.txt markdown
docker compose --env-file .env -f docker/docker-compose.yml up -d
python app/database/create_tables.py
python run_weekly_digest.py
```

## Conclusions

* The project connects collection, summarisation, ranking and delivery in one pipeline that can run weekly.
* Fallbacks let the pipeline continue when ranking or email generation by the LLM fails.
* Current limits are simulated IEEE data, missing PubMed abstracts and support for only one recipient.

## Contact

Khushi Gouda

📧 Email: khushiriyadh@gmail.com

🔗 [LinkedIn](https://www.linkedin.com/in/khushi-s-84b08b28b/)
