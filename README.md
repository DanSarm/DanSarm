# Daniel Sarmiento

I'm a software engineer in New Jersey. I finished my B.S. in Computer Science at NJIT in 2025.

At Prawdzik Properties, a real estate company here in NJ, I was the main developer on the company websites and built its internal finance app by myself. That code is private, so most of what's below is personal and school work.

I write mostly TypeScript and Python, with Postgres or MySQL underneath.

## Projects

**[Family Cup 2026](https://github.com/DanSarm/World-Cup-2026-Website)**

A World Cup prediction pool I made for my family and friends in June 2026. It ran on Vercel during the tournament. Next.js 15, React 19, TypeScript and Supabase Postgres. It pulls live scores from ESPN and odds from The Odds API and Polymarket, sends pick reminders over Web Push, and has 30 test files, most of them around the scoring rules. I built it with Cursor's agent, and it's listed as co-author on every commit.

**[RAG question answering](https://github.com/DanSarm/CS370)** (NJIT CS 370)

A Dockerized pipeline that loads documents into MongoDB, embeds them with MiniLM into Qdrant, and answers questions with a BERT extractive QA model behind a Gradio UI. The repo also has my PyTorch assignments from the class.

**[Soccer stats web app](https://github.com/DanSarm/ds262-IT202-SU24)** (NJIT IT 202)

PHP and MySQL. Registration, hashed-password login, role-based admin pages, and team stats imported from API-Football. 109 commits over 37 feature branches.

**BuildBuddy** (NJIT capstone, team of 4)

An AI assistant that helps people pick parts for a desktop PC. My part was the OpenAI integration and the system prompts that keep the model returning strict JSON and recommending only parts from our catalog. We took [first place in the Start-Up Track](https://news.njit.edu/spring-2025-capstone-showcase-raises-bar-record-success) at NJIT's Spring 2025 Capstone Showcase.

### Private, but happy to walk through them

- Prawdzik's internal finance app: Next.js, TypeScript, Prisma and PostgreSQL. Invoices, payments, contractors, a general ledger, PDF and Excel export.
- A RAG chatbot for the company website, using OpenAI embeddings over the site's content, with leads sent to Monday.com.
- A receipt extraction service in Python and FastAPI. I fine-tuned a small t5 model to turn OCR'd receipts into structured fields.

## How I use AI

I use AI coding tools every day, mostly Claude Code and Cursor. I plan the change, let the agent write a first pass, then read the diff and run the tests before anything ships. Family Cup is the best public example of how that goes in practice: a lot of the commit history is me catching edge cases in scoring as real matches were played.

## Tools

- **Languages:** TypeScript, JavaScript, Python, SQL, PHP, Kotlin
- **Web:** Next.js, React, Node.js, Express
- **Data:** PostgreSQL, Prisma, Supabase, MySQL, MongoDB
- **Infra:** Docker, Vercel, Heroku, Git

[LinkedIn](https://www.linkedin.com/in/dsarm03/)
