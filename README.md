# RAG College Assistant


## Screenshot

![University College homepage with chat assistant](docs/screenshot.svg)

A Django-based Retrieval-Augmented Generation (RAG) chatbot that answers college admission and information queries from college web pages and PDF documents, with source citations so users can verify where an answer came from.

## Demo

No public deployment is available yet. See the screenshot above for the interface, or run it locally:

```bash
git clone https://github.com/Bineesh627/college_chatbot.git
cd college_chatbot
pip install -r requirements.txt
python manage.py runserver
```

Configure your environment variables for the LLM and database settings used by the project before running, then open `http://127.0.0.1:8000/` in your browser.

## Features

- **Question answering with source citations** over ingested college content
- **URL crawler** (`url_crawler`) that collects pages from college websites for indexing
- **PDF ingestion** (`pdf_data`) for documents such as admission prospectuses
- **Webpage processor** (`webpage_processor`) that cleans and prepares crawled content
- **Prompt management** (`prompt_management`) for controlling assistant behaviour
- **Admin panel and dashboard** (`admin_panel`, `dashboard`) for managing prompts, feedback and logs
- **Feedback collection** (`feedback`) on assistant answers
- **Model API** (`model_api`) exposing model interactions to the interface
- **Logging** configuration to monitor application behaviour and errors

## Tech Stack

- **Backend:** Django
- **RAG / LLM:** LangChain, Ollama
- **Vector store:** ChromaDB
- **Ingestion:** BeautifulSoup, PyPDF

## How It Works

1. **Crawl and ingest:** the URL crawler and PDF pipeline collect college web pages and documents.
2. **Process and chunk:** the webpage processor cleans content and splits it into retrievable chunks.
3. **Embed and store:** chunks are embedded and stored in ChromaDB for similarity search.
4. **Retrieve and answer:** a user question retrieves the most relevant chunks, and the LLM answers using only that context.
5. **Cite sources:** the answer includes citations to the source pages or documents it used.
6. **Review and improve:** admins manage prompts and review feedback and logs in the dashboard.

## Project Structure

| App | Purpose |
|---|---|
| `chatbot` | Core chat application |
| `college_interface` | User-facing templates and views |
| `url_crawler` | Crawls and manages source URLs |
| `webpage_processor` | Content processing for ingestion |
| `pdf_data` | PDF document handling |
| `prompt_management` | Prompt configuration |
| `admin_panel`, `dashboard` | Administration, prompts, feedback and logs |
| `feedback` | User feedback on answers |
| `model_api` | API interface for model interactions |
| `settings` | Project settings |

## Installation

```bash
git clone https://github.com/Bineesh627/college_chatbot.git
cd college_chatbot
pip install -r requirements.txt
```

Configure your environment variables for the LLM and database settings used by the project before running. Do not commit real credentials.

## Usage

```bash
python manage.py runserver
```

Then open `http://127.0.0.1:8000/` in your browser.

## Architecture

```mermaid
flowchart LR
    S[College web pages + PDFs] --> C[Crawler / PDF ingestion]
    C --> E[Embeddings]
    E --> V[(ChromaDB vector store)]
    U[Student question] --> R[RAG retrieval]
    V --> R
    R --> L[LLM via Ollama / LangChain]
    L --> A[Answer with source citations]
    A --> D[Django chat UI]
    AD[Admin panel<br/>prompts, feedback, logs] --> D
```

## Highlights

- Answers admission and college questions from college web pages and PDF documents.
- Every answer carries source citations so users can verify where it came from.
- Crawling and PDF ingestion pipeline keeps the knowledge base updatable.
- Admin panel for prompt management, user feedback and logs.

<!-- TODO screenshots: chat answer with citations, admin panel, ingestion/crawler view. Add live demo or video link when deployed. -->

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
