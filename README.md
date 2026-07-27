# AI Resume Generator

A Streamlit app that uses LLM agents to generate professional, styled HTML resumes from user-provided details.

## Overview
Users enter their personal/career info and upload a profile photo. An AI agent (Google Gemini or Groq) writes a complete resume as HTML/CSS/JS, which is rendered directly in the browser.

## Features
- **API key inputs** — Google, Groq, and Tavily keys entered via sidebar (password fields).
- **Web-search tool** — `search_latest_news_jobs` uses Tavily to pull job/market context for the agent.
- **Prompt engineering step** — `prompt_generator()` asks the LLM to draft a detailed, chain-of-thought resume-writing prompt, saved to `prompt.txt` and reused each run.
- **Photo upload** — user's profile picture is saved to a temp file and referenced in the resume prompt.
- **Agent-driven generation** — `create_agent` combines the model + search tool to produce a full HTML resume.
- **Live preview** — generated HTML is rendered in-app via `st.html()`.

## Tech Stack
- Streamlit (UI)
- LangChain (`create_agent`)
- `langchain_google_genai` (Gemini model)
- `langchain_groq` (Groq model, alternate option)
- Tavily (web search tool)
- Tempfile (photo handling)

## User Flow
1. Enter API keys in the sidebar.
2. Fill in personal/career details.
3. Upload a profile photo.
4. Click **Generate Resume**.
5. Agent returns HTML, rendered as the final resume.

## Requirements
- Google, Groq, and Tavily API keys.
- Python packages: `streamlit`, `langchain`, `langchain-google-genai`, `langchain-groq`, `tavily-python`.
