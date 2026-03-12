# RAG PDF Chatbot

This project implements a Retrieval-Augmented Generation (RAG) pipeline that allows users to ask questions about PDF documents.

The system retrieves relevant text chunks from the document and uses a language model to generate accurate answers.

## Features

- Load PDF documents
- Split documents into chunks
- Generate embeddings using HuggingFace models
- Store embeddings in FAISS vector database
- Retrieve relevant document chunks
- Answer questions using a QA model

## Tech Stack

- Python
- LangChain
- FAISS
- HuggingFace Transformers
- Sentence Transformers

## Architecture

1. Document Loading
2. Text Chunking
3. Embedding Generation
4. Vector Database Storage
5. Retrieval
6. Question Answering

## Installation

Install required libraries:
