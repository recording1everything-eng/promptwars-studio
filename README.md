# PromptWars Prompt Engineering Studio

A context-aware prompt engineering, clarity scoring, and execution web application built with **FastAPI** and the **Google GenAI SDK** (`gemini-2.5-flash`).

## Features
- **Prompt Clarity Scoring:** Evaluates role specificity, technique clarity, constraint definition, and task detail (0–100 score with per-dimension breakdown).
- **Structured Prompt Compilation:** Combines persona, prompting strategy, guardrails, and user task into a structured prompt.
- **Input Validation & Security:** Uses Pydantic validation, HTML escaping, prompt-override pattern checks, rate limiting, and defensive response headers.
- **Caching & Telemetry:** Uses bounded in-memory caching (`lru_cache`) and reports request latency in milliseconds.
- **Accessible Interface:** Uses semantic HTML landmarks, explicit `<label>` bindings, visible focus outlines, and `aria-live="polite"` status updates.

## Run Tests Locally
```bash
pytest
