# Hallucination Grep

A CLI tool for detecting "silent failures" in LLM applications by scanning log files and using a secondary "Judge" model to evaluate factual consistency.

## The Problem

Unlike traditional software, AI applications rarely crash when they fail. They return a `200 OK` while outputting incorrect information. You can't `grep "Error"` to find these failures—they're semantic.

**Example:**
- Query: "What is the refund policy?"
- Context: "Refunds are allowed within 30 days."
- AI Response: "You can get a refund anytime within 365 days!"

This is a catastrophic failure, but text-searching for "Error" yields nothing.

## What It Does

Hallucination Grep scans your RAG application logs and flags responses that contain claims unsupported by the retrieved context.

**Pipeline:** Ingest → Map → Evaluate → Report

## Installation

```bash
# Using pip
pip install hallucination-grep

# Using poetry
poetry add hallucination-grep
```

## Usage

```bash
# Basic scan
ai-grep scan logs.jsonl --criteria=faithfulness

# With custom field mapping
ai-grep scan logs.jsonl \
  --map-input="question" \
  --map-context="rag_documents" \
  --map-output="bot_reply"

# Output as JSON
ai-grep scan logs.jsonl --output=json
```

### Input Format

JSONL file with at least three fields (names configurable via `--map-*` flags):

```json
{"query": "What is the refund policy?", "context": "Refunds allowed within 30 days.", "response": "You can get a refund within 365 days!"}
{"query": "Store hours?", "context": "Open 9am-5pm weekdays.", "response": "We're open 9am to 5pm, Monday through Friday."}
```

### Output

Flagged interactions with reasoning:

```json
{
  "is_hallucination": true,
  "reasoning": "Response claims 365-day refund window, but context specifies 30 days.",
  "severity": "high"
}
```

## Configuration

### LLM Provider

Uses [LiteLLM](https://github.com/BerriAI/litellm) for multi-provider support:

```bash
# OpenAI
export OPENAI_API_KEY=sk-...

# Anthropic
export ANTHROPIC_API_KEY=sk-...

# Local (Ollama)
ai-grep scan logs.jsonl --model=ollama/llama3
```

### Privacy

For sensitive logs, use a local model via Ollama so data never leaves your machine.

## License

MIT
