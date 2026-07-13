<div align="center">

# LLM Gateway (LiteLLM + LangChain)

**A production-grade, highly resilient middleware gateway to route, balance, cache, and secure LLM interactions across multiple providers.**

[![Python](https://img.shields.io/badge/Python-3.13+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-1.0+-000000?style=for-the-badge)](https://github.com/BerriAI/litellm)
[![LangChain](https://img.shields.io/badge/LangChain-Integration-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://langchain.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<br/>

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Project Structure](#project-structure)
- [Setup](#setup)
- [Environment Variables](#environment-variables)
- [Core Architecture](#core-architecture)
- [Tech Stack](#tech-stack)
- [Media](#media)
- [License](#license)

---

## Overview

This repository contains a **robust LLM Gateway implementation** designed to act as smart middleware between your applications and various downstream LLM providers (OpenAI, Anthropic, Google Gemini, Groq, etc.). 

By abstracting provider-specific SDKs and APIs into a single unified endpoint, the gateway provides enterprise-essential features like automatic failovers, intelligent load balancing, performance caching, cost attribution, and input/output guardrails.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Unified API Interface** | Call 100+ models from different providers using a single standard format. |
| **Resilient Fallbacks** | Automatic, multi-provider failover chains to guarantee uptime if a provider goes down. |
| **Smart Routing** | Dynamic routing strategies including `simple-shuffle`, `least-busy`, and `latency-based-routing`. |
| **Performance Caching** | Local in-memory caching to serve repeated requests instantly and eliminate duplicate costs. |
| **Cost & Token Tracking** | Instant token count and exact USD cost calculations per completion call. |
| **Custom Guardrails** | In-flight PII redaction, prompt injection filtering, and forbidden topic enforcement. |
| **LangChain Ready** | Native compatibility with LangChain and LangGraph workflows using `ChatLiteLLM`. |

---

## Project Structure

```
LLM-Gateways-LITE-LLM/
├── main.py
├── pyproject.toml
├── README.md
└── LLM-Gateway/
    └── llm_gateway.ipynb        # Core Gateway codebase, implementations, and routing tests
```

---

## Setup

Ensure you have [uv](https://github.com/astral-sh/uv) installed, then run:

```bash
# Clone the repository
git clone https://github.com/<your-username>/LLM-Gateways-LITE-LLM.git
cd LLM-Gateways-LITE-LLM

# Set up virtual environment and install dependencies
uv sync

# Add required dependencies to the project if not present
uv add litellm langchain langchain-community langchain-openai langchain-litellm python-dotenv
```

---

## Environment Variables

Create a `.env` file in the root directory to manage your model credentials securely:

```env
OPENAI_API_KEY=your_openai_key_here
ANTHROPIC_API_KEY=your_anthropic_key_here
GROQ_API_KEY=your_groq_key_here
GEMINI_API_KEY=your_gemini_key_here
```

> **Note:** Do not commit your `.env` file to version control. The `.gitignore` has been updated to prevent this.

---

## Core Architecture

### 1. Dynamic Routing & Load Balancing
Pool multiple models and configurations under an abstract alias (e.g., `fast-cheap`, `smart-coding`). The gateway automatically distributes traffic using your selected strategy:
- **Simple Shuffle**: Randomly balances across healthy instances.
- **Least Busy**: Routes to the model instance with the fewest active, in-flight requests.
- **Latency-Based**: Dynamically logs latency history and prioritizes the fastest responding provider.

### 2. Multi-Provider Fallbacks
```python
response = completion(
    model="gemini/gemini-1.5-flash",
    messages=[{"role": "user", "content": "Query"}],
    fallbacks=["gpt-4o-mini", "groq/llama-3.3-70b-versatile"]
)
```
If Gemini is suspended or rate-limited, the request falls back silently to OpenAI and then Groq without impacting downstream client operations.

### 3. Middleware & Safety Guardrails
Interceptors capture requests before they reach the model and inspect responses before they return:
- **PII Scrubbing**: Strips out and redacts emails, SSNs, Aadhaar cards, PANs, and phone numbers.
- **Prompt Injection Defense**: Evaluates incoming queries against regex jailbreak heuristics.
- **Forbidden Topics**: Restricts conversations around unsafe keyword categories (e.g., weapons, self-harm, hacking).

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| **Gateway Proxy** | LiteLLM |
| **Orchestration** | LangChain / LangChain-LiteLLM |
| **Configuration** | Python Dotenv |
| **Language** | Python 3.13+ |
| **Package Manager** | uv |

---

## Media

### Architecture Diagram

```
                    ┌─────────────────────────────┐
                    │       Your Application      │
                    │  (Chatbot, RAG, Agent, etc) │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                    ┌─────────────────────────────┐
                    │       LLM GATEWAY           │
                    │  • Routing & Load Balancer  │
                    │  • Fallbacks & Retries      │
                    │  • Safety Guardrails        │
                    │  • Performance Cache        │
                    │  • Cost & Observability     │
                    └──────┬─────┬─────┬─────┬────┘
                           │     │     │     │
                           ▼     ▼     ▼     ▼
                        OpenAI Claude Gemini Groq
```

---

## License

This project is licensed under the MIT License.

---

<div align="center">

**Built with LiteLLM & LangChain**

</div>
