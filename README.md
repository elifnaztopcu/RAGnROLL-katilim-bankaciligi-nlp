# On-Premise NLP & LLM Campaign Analysis Platform for Participation Banking

> **TEKNOFEST 2026 AI Language Agents Competition — 7th Place Finalist in Türkiye**  

## What It Does
This project is an **open-source, fully on-premise** artificial intelligence platform built to collect, index, and analyze campaign announcements from participation banks in alignment with Islamic finance principles and customer segments, providing an interactive natural language Q&A assistant.

To ensure strict financial data privacy and zero third-party vendor lock-in, all vector indexing (`ChromaDB`), text processing, and language model inference run locally without sending sensitive data to external cloud APIs.

### Key Features
- **Automated Campaign Scraping & Processing:** Collects and structures live campaign announcements from participation bank websites.
- **Local Vector Store & RAG Pipeline:** Uses `ChromaDB` for semantic search and evidence-grounded campaign retrieval.
- **On-Premise LLM Engine:** Runs local language models with customizable prompt templates (`prompts/`) and containerized deployment (`Docker`).

---

## How to Run

1. **Clone the repository:**
   `git clone https://github.com/elifnaztopcu/RAGnROLL-katilim-bankaciligi-nlp.git`
   `cd RAGnROLL-katilim-bankaciligi-nlp`

2. **Create and activate a virtual environment:**
   `python -m venv .venv`
   `.venv\Scripts\activate` (Windows) or `source .venv/bin/activate` (macOS/Linux)

3. **Install dependencies:**
   `pip install -r requirements.txt`

4. **Configure environment variables:**
   `cp .env.example .env`

5. **Run the application:**
   See [setup.md](setup.md) for detailed launch commands, or start via Docker Compose:
   `docker-compose up --build`

---

## Screenshots & Demo
- **Live Demo / Presentation Video:** [Presentation & Architecture Report](FINALRAPORU.md)
- **Interface Preview:** Add your UI screenshot to `docs/preview.png` and link it via `![Platform Preview](docs/preview.png)`

---

## Project Structure
- `src/` — Core NLP, RAG, and scraping source modules
- `chroma_db/` — Local vector database storage
- `prompts/` — Domain-specific prompt templates
- `configs/` — Application and model configuration files
- `scripts/` — Data ingestion and automation scripts
- `tests/` — Unit and integration tests
- `docker-compose.yml` — Container orchestration setup
- `setup.md` — Detailed setup guide

## My Contribution (Frontend & UI Developer)
As a member of our 4-person engineering team (**ragnroll**), I designed the user experience (UX) flows, built the interactive frontend interface, and integrated the campaign data collection and analysis modules.

## License
This project is licensed under the **Apache License 2.0** — see the [LICENSE](LICENSE) file for details.