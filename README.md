# Project Overview

## [voice-ftr-support-agent](https://github.com/rma10000/voice-ftr-support-agent) (Python, Whisper, Gradio, SQLite)
* UK customer support desk and fraud access agent built with Python, Whisper, SQLite, and Gradio with file safety checks, 3 retry attempt blocks, helpdesk plugins, and human-approved error logs

## [merchant-settlement-ledger](https://github.com/rma10000/merchant-settlement-ledger) (Python, Alembic, Playwright, PostgreSQL)
* UK merchant payout and GBP ledger built with Python, FastAPI, PostgreSQL/SQLite, and Alembic. Includes Authentication JWT login, IP rate limits, backups, security testing and mobile tests

## [vendor-invoice-browser-agent](https://github.com/rma10000/vendor-invoice-browser-agent) (Python, Multi-Agent, Playwright, Ollama)
* Local AI invoice agent built with Playwright, FastAPI, and Ollama to collect supplier bills, mask UK GDPR bank data, check GB VAT rules in SQLite, and log audit hashes

## [universal-sql-analyst-agent](https://github.com/rma10000/universal-sql-analyst-agent) (Python, LLM, RAG, Fine-tuning, MySQL)
* SQL data agent that reads messy CSV, Excel, XML, PPTX, and SQL files, cleans mixed currencies and dates, blocks unsafe queries before they run, and fixes failed SQL automatically

## [payment-compliance-orchestrator](https://github.com/rma10000/payment-compliance-orchestrator) (C#, .NET 10, Semantic Kernel, React)
* Local UK payment compliance console that screens sanctions, enforces £10k regulatory limits, and drafts National Crime Agency (NCA) reports with full audit trails

## [kyb-merchant-onboarding-orchestrator](https://github.com/rma10000/kyb-merchant-onboarding-orchestrator) (Python, MCP, LangGraph, SQLite)
* Local MCP merchant onboarding tool that checks UK Companies House records, screens directors and >25% owners against UK OFSI sanctions, and pauses risky cases with a SHA-256 audit log

## [ops-approval-orchestrator](https://github.com/rma10000/ops-approval-orchestrator) (Python, LangGraph, Groq, SQLite)
* Operational approval agent that sorts incoming tickets, blocks overspending against budget rules, generates PDF purchase orders, and pauses for human sign-off before committing to SQLite

## [repo-migration-agent](https://github.com/rma10000/repo-migration-agent) (Python, Tree-sitter, TypeScript, pytest)
* Local-first dependency migration tool combining AST code search, isolated pytest verification, SHA-256 file integrity checks, and a TypeScript PR review interface

## [payment-webhook-reconciler](https://github.com/rma10000/payment-webhook-reconciler) (Python, FastAPI, SQLite, pytest)
* Local payment webhook simulator and SQL audit tool that tests event_id idempotency keys, exponential backoff retries under simulated HTTP 500 load, and LEFT JOIN ledger checks

## [ai-incident-triage-mcp](https://github.com/rma10000/ai-incident-triage-mcp) (Python, MCP, SQLite, pytest)
* Local Model Context Protocol (MCP) triage service that ingests P1 payment alerts, correlates SQLite error logs with markdown runbooks, and writes instant incident summaries
