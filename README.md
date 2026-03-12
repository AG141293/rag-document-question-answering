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

pip install langchain
pip install langchain-community
pip install langchain-text-splitters
pip install faiss-cpu
pip install pypdf
pip install sentence-transformers
pip install transformers


## Usage

1. Upload a PDF document
2. Run the notebook
3. Ask questions related to the document


## Future Improvements

- Multi-document support
- Chat interface
- Streamlit deployment
- Advanced RAG pipeline

## requirements.txt

langchain
langchain-community
langchain-text-splitters
faiss-cpu
pypdf
sentence-transformers
transformers



Install required libraries:
