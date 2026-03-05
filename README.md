# GPTrader Prompt Library 🤖

AI prompt engineering system for generating and validating 
trading signals using a dual-model architecture (Claude API + Gemini AI).

## Overview

GPTrader is a live SaaS platform that generates AI-validated trading 
signals for Forex, Metals and Crypto markets. This repository documents 
the prompt engineering system, architecture decisions, and frameworks 
used to ensure consistent, structured and measurable AI outputs in 
a production environment.

## Architecture

- **Signal Generation** — Claude API (primary LLM)
- **Signal Validation** — Gemini AI (secondary validation layer)
- **Strategy** — Triada de Ouro V2 (hybrid confidence scoring)
- **Output Format** — Structured JSON for all prompt responses
- **Delivery** — Telegram Bot API in real-time

## Prompt Engineering Principles

- All prompts return structured JSON — never free text
- Every prompt includes: role, context, constraints and output format
- Confidence scoring system with three tiers (High / Medium / Low)
- ATR-based risk management parameters injected into prompts
- Systematic testing and iteration tracked across thousands of signals

## Tech Stack

Claude API · Gemini AI · Supabase · Railway · Telegram Bot API · 
n8n · Groq · Replicate

## Live Platform

👉 [gptrader.online](https://gptrader.online)
