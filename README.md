---
title: GAIA Benchmark Agent
emoji: 🕵🏻‍♂️
colorFrom: indigo
colorTo: indigo
sdk: gradio
sdk_version: 5.25.2
app_file: app.py
pinned: false
hf_oauth: true
# optional, default duration is 8 hours/480 minutes. Max duration is 30 days/43200 minutes.
hf_oauth_expiration_minutes: 480
---

# 🕵🏻‍♂️ GAIA Benchmark Agent

[![Sync to HuggingFace Hub](https://github.com/biplavpoudel/GAIA-Benchmark-Agent/actions/workflows/main.yml/badge.svg)](https://github.com/biplavpoudel/GAIA-Benchmark-Agent/actions/workflows/main.yml)

A tool-calling **ReAct agent** built with **LangGraph** and **GPT-4o** for the final assignment of the [Hugging Face Agents Course](https://huggingface.co/learn/agents-course). It answers real-world questions from the [GAIA benchmark](https://huggingface.co/gaia-benchmark) by searching the web, reading files, transcribing audio and doing exact arithmetic.

## 📊 Result

| Benchmark | Questions | Course target | Score |
| :--- | :--- | :--- | :--- |
| GAIA validation set, Level 1 | 20 | 30% | **80%** |

The questions, attached files and scoring come from the course's evaluation API (`GET /questions`, `GET /files/{task_id}`, `POST /submit`).

## 🏗️ Architecture

```mermaid
graph LR
    S([START]) --> R[document_retriever]
    R --> A[assistant<br/>GPT-4o + bound tools]
    A -->|tool calls| T[tools<br/>ToolNode]
    T --> A
    A -->|final answer| E([END])
```

- **`document_retriever`**: looks up context for the question in an in-memory vector store (`all-mpnet-base-v2` embeddings) before the first model call.
- **`assistant`**: GPT-4o (temperature 0) with the tools bound, guided by a ReAct-style system prompt that ends with a strict `FINAL ANSWER:` line.
- **`tools`**: LangGraph's `ToolNode` runs whichever tools the model calls, then loops back to the assistant until it returns an answer.
- **Answer cleanup**: removes reasoning text and everything before `FINAL ANSWER:` so the answer matches GAIA's exact-match scoring.

## 🧰 Tools

| Category | Tools |
| :--- | :--- |
| **Search** | Web search (DuckDuckGo, falling back to Tavily), Wikipedia, arXiv |
| **Files** | File downloader for task attachments, PDF, Excel and CSV loaders, source-code reader, save-to-file |
| **Audio & video** | YouTube audio downloader, Whisper audio transcription |
| **Vision** | Chess-board image to FEN position (`chessimg2pos`) |
| **Math & text** | Add, subtract, multiply, divide, modulo, power, string reversal |

## 🔌 Model backends

`build_graph(llm_provider=...)` supports several backends. **OpenAI GPT-4o** produced the submitted score.

| Provider | Model |
| :--- | :--- |
| `openai` | GPT-4o |
| `gemma` | Gemini 2.0 Flash-Lite |
| `ollama` | Qwen3 8B (local) |
| `huggingface` | Hugging Face Inference endpoint |

## 🚀 Running locally

```bash
git clone https://github.com/biplavpoudel/GAIA-Benchmark-Agent.git
cd GAIA-Benchmark-Agent
make install                # pip install -r requirements.txt

export OPENAI_API_KEY=...   # plus TAVILY_API_KEY / GOOGLE_API_KEY if you use those backends
python app.py               # Gradio app: log in with Hugging Face, run the agent and submit
```

To try one question without the UI, edit the `question` in `builderGraph.py` and run `python builderGraph.py`.

## 🔄 Deployment

Every push to `main` triggers a GitHub Actions workflow that mirrors the repository to its Hugging Face Space (Git LFS included).

## 🛠️ Tech stack

Python · LangGraph · LangChain · OpenAI GPT-4o · Hugging Face (Spaces, embeddings) · Whisper · Gradio · GitHub Actions