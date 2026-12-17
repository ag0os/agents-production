# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Frontend Masters workshop project demonstrating production AI agent patterns using OpenAI and TypeScript. It features a CLI-based AI agent with tool calling, memory management, RAG (Retrieval-Augmented Generation), and an evaluation framework.

## Commands

```bash
# Run the agent with a message
npm start "your message here"

# Run all evaluations
npm run eval

# Run a specific evaluation (without .eval.ts extension)
npm run eval dadJoke

# Ingest movie data into Upstash Vector for RAG
npm run ingest

# Dashboard (React/Vite)
cd dashboard && npm run dev
```

## Architecture

### Agent Loop (`src/agent.ts`)
The core agent loop in `runAgent` processes user messages through an LLM with tools. It runs continuously until the LLM returns content (no tool calls). The `generateImage` tool has a special approval flow requiring user confirmation before execution.

### Memory System (`src/memory.ts`)
Uses lowdb with `db.json` for persistence. Implements a sliding window (last 5 messages) with automatic summarization when messages exceed 10. The summary is injected into the system prompt for context continuity.

### Tool Pattern (`src/tools/`)
Each tool exports:
- A Zod-based definition object with `name`, `parameters`, and `description`
- An executor function matching the `ToolFn<Args, Return>` interface

Tools are registered in `src/tools/index.ts` and dispatched via `src/toolRunner.ts`.

### RAG (`src/rag/`)
- `ingest.ts`: Indexes IMDB movie data to Upstash Vector with automatic embedding
- `query.ts`: Semantic search with optional metadata filtering

### Evaluation Framework (`evals/`)
- `evals/experiments/*.eval.ts`: Test cases for tool selection accuracy
- `evals/scorers.ts`: Custom scoring functions (e.g., `ToolCallMatch`)
- `evals/evalTools.ts`: Evaluation runner utilities
- Results stored in `dashboard/public/results.json` for visualization

## Environment Variables

Required in `.env`:
- `OPENAI_API_KEY` - OpenAI API key
- `UPSTASH_VECTOR_REST_URL` - Upstash Vector endpoint (for RAG)
- `UPSTASH_VECTOR_REST_TOKEN` - Upstash Vector token (for RAG)

## Key Types (`types.ts`)

- `AIMessage`: Union type for user/assistant/tool messages
- `ToolFn<A, T>`: Generic tool executor interface
- `Experiment`, `Set`, `Run`, `Score`: Evaluation result types
