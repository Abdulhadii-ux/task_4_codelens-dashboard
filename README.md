# 🧭 CodeLens — Local AI Code Review Dashboard

A Streamlit dashboard that reviews source code using a locally running LLM (via Ollama). Paste a snippet or upload a file, and get a PR-style review: a quality score, issues broken down by severity, strengths, refactor suggestions, and a chat panel to ask follow-up questions about the code.

Everything runs on your own machine — no API keys, no cloud calls, no data leaving your computer.

## Features

- ✅ Paste code or upload a file (`.py`, `.js`, `.ts`, `.java`, `.go`, `.rb`, `.php`, `.c`, `.cpp`, `.cs`, `.rs`, `.sql`, `.txt`)
- ✅ 100% local processing via Ollama — no external API costs
- ✅ Quality score (1–10) with per-file breakdown
- ✅ Issues grouped by severity: Critical / High / Medium / Low
- ✅ Strengths and refactor suggestions, not just complaints
- ✅ Session history — review multiple files and switch between them
- ✅ Interactive chat to ask follow-up questions about any reviewed file
- ✅ Dark, dashboard-style UI (tabs + stat tiles)

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10+ | Core language |
| Streamlit | Web UI / dashboard |
| Ollama | Local LLM runtime |
| Llama 3 (or any Ollama model) | Code review analysis |
| Requests | HTTP communication with Ollama |

## Project Structure

```
code-review-dashboard/
│
├── app.py              # Main application
├── requirements.txt    # Python dependencies
└── README.md
```

## Prerequisites

**1. Python 3.10+**
```
python --version
```

**2. Ollama** — download from [ollama.com](https://ollama.com)
```
ollama --version
```

**3. A model**
```
ollama pull llama3
ollama list
```

## Installation

```
git clone <your-repo-url>
cd code-review-dashboard
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Running

**Step 1 — start Ollama**
```
ollama serve
```

**Step 2 — launch the app**
```
streamlit run app.py
```

Open http://localhost:8501

## Usage

1. Paste code into the text box, or upload a source file.
2. Click **Run Review**.
3. Explore the tabs: Overview, Issues, Strengths, Refactor Ideas, and Ask CodeLens (chat).
4. Review multiple files in one session — they're all saved in the sidebar history so you can flip between them.

## Configuration

Default Ollama endpoint is set in `app.py`:
```python
OLLAMA_HOST = "http://localhost:11434"
```
Change this if Ollama is running on another machine on your network.

## Troubleshooting

**Ollama not responding**
```
ollama serve
curl http://localhost:11434/api/tags
```

**Model not found**
```
ollama pull llama3
ollama list
```

## Privacy

This app runs entirely locally. No code is sent anywhere except your own local Ollama instance.

## Notes

This project was built as part of a local-LLM training exercise, using Streamlit + Ollama in the same spirit as other local resume/document analyzer tools built during the same training — adapted here into a code review use case with its own layout and feature set (session history, severity-based issue breakdown, refactor suggestions tab).

## Author

Abdul Hadi

## License

MIT — free to use, modify, and distribute.
