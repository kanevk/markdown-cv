---
layout: cv
title: Kamen Kanev
comment: CV 2027 – Staff Engineer (AI)
---
# Kamen Kanev
Staff Software Engineer · AI Search, Retrieval & LLM Data Pipelines

<div id="webaddress">
<a target="_blank" rel="noopener" href="tel:+359879666995">+359-879-666-995</a>
| <a target="_blank" rel="noopener" href="mailto:kamen.e.kanev@gmail.com">kamen.e.kanev@gmail.com</a>
| <a target="_blank" rel="noopener" href="https://github.com/kanevk">GitHub</a>
| <a target="_blank" rel="noopener" href="https://www.linkedin.com/in/kamen-kanev-97889b116/">LinkedIn</a>
| Sofia · Remote
</div>

## Summary

I'm a product-minded engineer with **11+ years in production**, building **AI search and LLM data systems**.
I was part of the **early team at GlassDollar** and spent five years building its data and AI platform:
**semantic search over a multi-million-company index** and **LLM extraction and entity linking over 1M+ B2B case studies**, served through **hybrid retrieval** and an **MCP server**, for a product that **peaked at €2–3M ARR**.

I like owning a system end to end, from the data model to the cost of each answer.
I work **AI-natively**: I run my own development through coordinated coding agents.

## Highlights

- **1M+ case studies turned into a linked graph** of who bought what from whom, using LLM extraction, entity linking and a **≥98% link-precision guardrail** checked by a weekly LLM audit
- **Cut LLM extraction cost to about €0.23 per 1,000 documents** by batching, using compact output schemas and routing each task to a model by difficulty, inside a **€10/day AI budget**
- **Problem-to-supplier semantic search** over millions of companies: Elasticsearch to Qdrant, HyDE and multi-query retrieval, LLM reranking
- **Early team to Head of Engineering**: designed the architecture that carried GlassDollar to product-market fit and **€2–3M ARR**

## Experience

### Head of Product & Engineering

`November 2021 - October 2026`
__[GlassDollar | Corporate–Startup Collaboration](https://glassdollar.com){:target="_blank" rel="noopener"}__

A platform where large corporates (**Siemens Energy, LG, Porsche, Telefónica**) find and adopt startup solutions. Backed by HTGF and Techstars.
Head of Engineering 2021–2023, then Head of Product 2024–2026; I stayed hands-on with the data and AI platform throughout.

*AI search*
  - Built **problem-to-supplier search over a multi-million-company index**: started on Elasticsearch, moved to **Qdrant** vector search, then added **HyDE / multi-query retrieval** and **LLM rerank cascades**
  - Kept search quality measurable: ranking changes shipped only after a check against expert-validated golden sets and a stored baseline
  - Shipped **Directory Search**: enter a website and get the corporates that fit, a fit score and the sources behind it

*LLM data platform*
  - Designed the data model for **1M+ B2B case studies**: raw ingest tables, thin app-facing core tables and evolutionary boundaries that are cheap to split later
  - Built **LLM extraction pipelines** for buyers, suppliers, countries and industries. Bulk calls go to a fast model, the few hard calls to a frontier model, and a typed classifier model handles yes/no judgements
  - Built **entity linking** of extracted buyers to a company master database. Cheap, auditable SQL rules come first and an LLM judge handles the rest, at **≥98% link precision** <!-- TODO: add the recall number you've actually reached -->
  - Built **hybrid retrieval**: Postgres full-text search for candidates, **Qdrant** vectors for ranking, served to AI agents over an **MCP server**
  - Built a **web crawler with a gold-set eval** that targets 99% precision, and pipelines on **AWS Batch** that store their inputs so a prompt change re-runs only the documents it affects

*Team and architecture*
  - Joined the early team, built and led an engineering team of six, and designed the architecture that carried the company to product-market fit
  - Later led an **11-person product team** through team leads while staying hands-on: architecture, code review and the hardest parts of the platform
  - Set the team's definition of done and quality bars
  - Owned the technical product direction for a platform that **peaked at €2–3M ARR**

### Co-founder & CEO

`April 2020 - September 2021`
__[Bakalin.bg](https://bakalin.bg/){:target="_blank" rel="noopener"}__

  - Built a multi-vendor marketplace from scratch and led a team of five
  - Wrote a stock-matching system that matched **up to 95% of orders** to products in stock

### Technical Team Lead

`July 2019 - March 2020`
__[FM:Systems (formerly Rifiniti)](https://fmsystems.com/acq/rifiniti-is-now-fm-systems/){:target="_blank" rel="noopener"}__

  - Got **sub-0.5 s** analytics queries over **500M+ rows** of time-series data for custom time ranges
  - Made the main page **30%+ faster** and data deploys **twice as fast**; led three engineers

### Senior Product Engineer

`May 2017 - May 2019`
__[Receipt Bank (now Dext)](https://dext.com){:target="_blank" rel="noopener"}__

  - Ran **zero-downtime migrations over tens of millions of rows** in a London fintech
  - Helped build GDPR deletion across **80+ database tables**

### Software Developer

`January 2015 - May 2017`
__[Tradeo](https://tradeo.com/){:target="_blank" rel="noopener"}__

  - Started a green-field Node.js microservice using ZeroMQ, built a Rails CMS and integrated a payment provider

## Technical Skills

`AI & Retrieval` RAG, hybrid search (full-text + vector), Qdrant, Elasticsearch, HyDE, multi-query retrieval, LLM reranking, LLM extraction & classification, entity linking, MCP servers

`Evals` Golden sets, Recall@K, nDCG, MRR, LLM-as-judge with human checks, regression baselines, cost and latency budgets

`Data & Infra` PostgreSQL at scale, TypeScript / Node.js, AWS Batch, web crawling, time-series analytics, zero-downtime migrations

`Models` Gemini (Flash and frontier tiers), Claude, typed classifier APIs; routing each task to a model by cost and difficulty

`Leadership` Technical strategy, architecture, hiring and mentoring, AI-agent-driven development

## Open-source

  [Poker engine – functional game-logic library](https://github.com/kanevk/poker-engine){:target="_blank" rel="noopener"}
| [Google Keep File System Sync](https://github.com/kanevk/gkeep-files-sync){:target="_blank" rel="noopener"}
| [Dalek – configuration-first deletion utility](https://github.com/kanevk/dalek){:target="_blank" rel="noopener"}

## Education

`2013 - 2017` __Faculty of Mathematics and Informatics, Sofia University__

`2008 - 2013` __School of Mathematics and Natural Sciences, Haskovo__ Mathematician of the class of 2013. **1st at 6+ regional olympiads**, **5th twice at national mathematics competitions**
