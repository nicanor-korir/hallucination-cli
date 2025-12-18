# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Hallucination Grep is a CLI tool that detects "silent failures" (hallucinations) in LLM application logs. It uses a secondary "Judge" LLM to evaluate whether AI responses are faithful to the provided context.

**Pipeline:** Ingest → Map → Evaluate → Report

## Technology Stack

- **Language:** Python 3.10+
- **CLI Framework:** Typer (or Click)
- **Data Validation:** Pydantic
- **LLM Interface:** LiteLLM (supports OpenAI, Anthropic, Azure, Ollama)
- **Progress/Output:** Rich
- **Package Manager:** Poetry or UV

## Architecture

### Core Components

1. **Ingestion:** Stream-based file reading for large JSONL/JSON logs
2. **Schema Mapper:** Normalizes varied log formats to internal `Interaction` schema (`input_text`, `context_text`, `output_text`). Uses CLI flags for field mapping:
   - `--map-input`, `--map-context`, `--map-output`
3. **Evaluation Engine:** Async/concurrent processing (5-10 parallel requests) with exponential backoff for rate limits
4. **Judge:** LLM-based faithfulness checker - determines if responses contain claims unsupported by context
5. **Reporter:** Console (human-readable) or JSON output

### Internal Schema

```python
# Pydantic model fields
input_text: str    # User query
context_text: str  # Retrieved context (RAG documents)
output_text: str   # AI response to evaluate
```

## CLI Commands

```bash
# Scan logs for hallucinations
ai-grep scan <logfile> --criteria=faithfulness

# With field mapping
ai-grep scan logs.jsonl \
  --map-input="question" \
  --map-context="rag_documents" \
  --map-output="bot_reply"
```

## Key Considerations

- **Context truncation:** Large contexts (100k+ tokens) need truncation to avoid token limits
- **Privacy:** Support local LLMs via Ollama for sensitive data
- **Performance target:** 1,000 logs in under 5 minutes
- **Cost target:** < $0.01 per evaluated log line
