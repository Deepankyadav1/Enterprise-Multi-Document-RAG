
# Enterprise Multi-Document AI Assistant

An AI-powered enterprise document assistant that allows users to upload and interact with multiple documents using Retrieval-Augmented Generation (RAG).

## Project Goals

- Upload and process PDF, DOCX, and XLSX documents.
- Ask questions using natural language.
- Generate answers grounded in uploaded documents.
- Display source citations for answers.
- Maintain conversation history.
- Implement Hybrid Search using semantic and keyword retrieval.
- Build Agentic RAG workflows using LangGraph.
- Evaluate retrieval and answer quality using RAGAS.

## Technology Stack

### Backend
- Python
- FastAPI
- LangChain
- LangGraph
- Gemini API

### Database and Retrieval
- PostgreSQL
- pgvector
- PostgreSQL Full-Text Search
- Reciprocal Rank Fusion (RRF)

### Frontend
- React
- Vite
- Tailwind CSS

### DevOps
- Git and GitHub
- Docker
- Docker Compose
- Azure

## Project Status

Milestone 1: Project Foundation — In Progress

## Architecture

Document Upload → Document Processing → Chunking → Embeddings → Vector Database → Hybrid Retrieval → Agentic RAG → LLM Response with Citations

## Author

Deepank Yadav
