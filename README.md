# RAG with Ollama

A Retrieval-Augmented Generation (RAG) implementation using Ollama's Llama 3.1 model, LangChain, and FAISS for querying custom PDF documents.

## Overview

This project demonstrates how to build a RAG system that enables an LLM to answer questions based on custom document content. It combines:
- **Ollama** for local LLM inference (Llama 3.1:8b)
- **LangChain** for orchestrating the RAG pipeline
- **FAISS** for efficient vector similarity search
- **HuggingFace Embeddings** for document vectorization

## Features

- Local LLM deployment using Ollama
- PDF document loading and processing
- Document chunking with overlap for context preservation
- Vector store creation and similarity search
- Conversational retrieval with chat history support
- Source document tracking

## Prerequisites

- Python 3.8+
- [Ollama](https://ollama.ai/) installed and running
- Llama 3.1:8b model pulled in Ollama

## Installation

Install the required Python packages:

```bash
pip install faiss-cpu langchain-community
```

Pull the Llama model in Ollama:

```bash
ollama pull llama3.1:8b
```

## Usage

1. **Basic LLM Query**: Test Ollama connection with a simple question
2. **RAG Pipeline**: 
   - Load PDF documents
   - Split text into chunks (1000 chars with 200 char overlap)
   - Create embeddings and FAISS vector store
   - Set up conversational retrieval chain
   - Query documents with chat history support

## Project Structure

- `Rag with Ollama.ipynb` - Main notebook with complete RAG implementation
- `README.md` - This file
- `RAGPaper.pdf` - Sample document for testing (not included)

## How It Works

1. **Document Processing**: PDFs are loaded and split into manageable chunks
2. **Embedding**: Text chunks are converted to vectors using HuggingFace embeddings
3. **Indexing**: FAISS creates an efficient searchable index
4. **Retrieval**: Relevant chunks are retrieved based on query similarity
5. **Generation**: Llama model generates answers using retrieved context

## Example Queries

The notebook includes examples for:
- General knowledge questions
- Document-specific queries (e.g., "What is RAG-sequence model?")
- Author attribution queries

## License

MIT

## Acknowledgments

- Built with [LangChain](https://github.com/langchain-ai/langchain)
- Powered by [Ollama](https://ollama.ai/)
- Uses [FAISS](https://github.com/facebookresearch/faiss) for vector search