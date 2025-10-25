# RAG Introduction Project

This project demonstrates a Retrieval-Augmented Generation (RAG) implementation using ChromaDB and OpenAI.

## Features

- Document chunking and processing
- Vector storage using ChromaDB
- OpenAI integration for embeddings and completions
- News article processing capabilities

## Prerequisites

- Python 3.12 or higher
- OpenAI API key

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd rag-intro
```

2. Create a virtual environment and activate it:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows, use `.venv\Scripts\activate`
```

3. Install dependencies:
```bash
pip install -r requirements.txt
# or using UV (recommended)
uv pip install -r requirements.txt
```

4. Create a `.env` file in the project root and add your OpenAI API key:
```
OPENAI_API_KEY=your-api-key-here
```

## Usage

1. Place your news articles as .txt files in the `news_articles` directory.

2. Run the application:
```bash
python app.py
# or using UV
uv run app.py
```

## Project Structure

```
rag-intro/
├── news_articles/      # Directory for text documents
├── app.py             # Main application file
├── requirements.txt   # Project dependencies
└── .env              # Environment variables (not in version control)
```

## License

[MIT License](LICENSE)