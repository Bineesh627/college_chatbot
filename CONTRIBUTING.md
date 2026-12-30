# Contributing to RAG College Assistant

Thanks for your interest in contributing. Django RAG chatbot with LangChain, ChromaDB and Ollama, cited answers, PDF/web ingestion and admin panel.

## Getting started

```bash
git clone https://github.com/Bineesh627/college_chatbot.git
cd college_chatbot
pip install -r requirements.txt
python manage.py runserver
```

See README.md for full setup, architecture and usage details. Never commit `.env` files, API keys, model weights with private data, or personal data.

## Before opening a pull request

- Open an issue first for large changes so the approach can be discussed.
- Keep changes focused: one feature or fix per pull request.
- Run the checks below and make sure CI passes.

```bash
python -m compileall -q .  # smoke check, same as CI
```

## Code style

- Follow the existing project structure and naming.
- Python: PEP 8, clear function names, type hints where practical.
- Keep ML changes reproducible: note dataset, model and metric changes in the PR description.
- Update README.md when behaviour, setup or architecture changes.

## Pull request guidelines

- Use a clear title and describe what changed and why.
- Link the related issue if there is one.
- Include screenshots for UI changes and metrics for model changes.
- Do not include secrets, large binary files or generated caches.

## Reporting issues

Include steps to reproduce, expected vs actual behaviour, environment details and relevant logs or screenshots.
