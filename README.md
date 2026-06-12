# YouTube Video Summarizer and Q&A

A robust and simple web application built with Python and Gradio that takes any YouTube video URL, fetches its transcript, and leverages Azure OpenAI (`gpt-4.1` and `text-embedding-ada-002`) to:
1. Generate concise and accurate video summaries.
2. Answer custom questions based entirely on the video's content using RAG (Retrieval-Augmented Generation) with FAISS vector search.

![Demo Application Screenshot](https://raw.githubusercontent.com/gradio-app/gradio/main/readme_files/gradio.svg) <!-- Replace with your actual screenshot -->

## Features
- **Broad YouTube Link Support**: Extracts video IDs seamlessly, including `youtu.be/` short links and tracking parameters (`?si=...`).
- **Resilient Transcript Fetching**: Intelligently parses transcript structures, prioritizing manually created transcripts over auto-generated ones.
- **RAG Powered Q&A**: Uses `FAISS` and `AzureOpenAIEmbeddings` to contextually query the video's transcript instead of relying on the LLM's static knowledge.
- **Secure Credentials**: Uses `.env` for zero-leakage API Key and Endpoint management.

## Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/ADKWDHQWQHDQI/YouTube-Video-Summarizer-and-Q-A.git
   cd YouTube-Video-Summarizer-and-Q-A
   ```

2. **Set up a Virtual Environment (Recommended)**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows use: .venv\Scripts\activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables**
   - Copy `.env.example` to a new file named `.env`:
     ```bash
     cp .env.example .env
     ```
   - Open `.env` and fill in your Azure OpenAI Endpoint and API Key.

## Usage

Start the application by running the script:
```bash
python ytbot.py
```

- A local URL (e.g., `http://127.0.0.1:7860`) will be printed in your terminal.
- Open this URL in your web browser.
- Paste a YouTube video URL and hit **Summarize Video** or ask a custom question via **Ask a Question**.

## Tech Stack
- **UI:** [Gradio](https://gradio.app/)
- **LLM & Embeddings:** Azure OpenAI & [LangChain](https://python.langchain.com/)
- **Vector Store:** FAISS (Facebook AI Similarity Search)
- **Transcript Extraction:** `youtube-transcript-api`
