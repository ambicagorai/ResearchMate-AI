
# 📚 ResearchMate AI

### AI-Powered Research and Project Assistant

ResearchMate AI is an intelligent research assistant
designed to simplify academic research using
Generative AI, LLMs and Agentic AI.

## Features

- Research Paper PDF Upload
- Automatic PDF Text Extraction
- AI Research Paper Summarization
- Comparative Literature Review
- Research Gap Analysis
- AI Project Idea Generation
- RAG-based Research Chatbot (Planned)
- Multi-Agent Workflow using LangGraph (Planned)
- MCP Tool Integration (Planned)

## Technology Stack

- Python
- Streamlit
- Google Gemini API
- PyMuPDF
- ChromaDB
- Sentence Transformers
- LangGraph
- MCP
- SQLite

## Project Structure

agents/       - AI agents
backend/      - Backend application
database/     - Database management
frontend/     - Streamlit interface
rag/          - Retrieval Augmented Generation
mcp_server/   - MCP tools and server
utils/        - Utility functions

## Installation

1. Clone the repository.

2. Create a virtual environment.

   python -m venv venv

3. Activate it.

   venv\Scripts\activate

4. Install dependencies.

   pip install -r requirements.txt

5. Create a .env file and configure:

   GEMINI_API_KEY=your_api_key

6. Run the application.

   streamlit run frontend/app.py

## Project Status

Under Development.

## Author

Ambica Gorai
