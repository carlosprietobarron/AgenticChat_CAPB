# AgenticChat_CAPB

End-to-end project on Agentic AI using Python, LangGraph, LangChain and Streamlit.

## Development setup

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Keep API keys in local environment variables or ignored secret files. Never commit credentials.

## Project layout

- `src/app.py`: application entry point.
- `src/langgraphagenticai/`: graph, nodes, state, tools and LLM integrations.
- `tests/`: automated tests (to be added alongside implementation).

The application is currently a scaffold. Dependencies are not yet locked; establish a tested Python version and dependency lock before release.
