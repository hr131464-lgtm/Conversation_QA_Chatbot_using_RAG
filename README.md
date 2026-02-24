# Conversation Q&A Chatbot (RAG)

A Conversational AI chatbot that allows users to upload PDF documents and ask questions based on their content. The system uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from documents and generate accurate answers while maintaining chat history for better context.

## Features
- Upload and process multiple PDF files
- Ask questions based on document content
- Maintains conversation history
- Context-aware responses
- Fast semantic search using a vector database
- Simple and interactive UI built with Streamlit

## Tech Stack
- Python
- LangChain
- ChromaDB (Vector Database)
- HuggingFace Embeddings (`all-MiniLM-L6-v2`)
- Groq LLM
- Streamlit
- PyPDF

## How It Works
1. Upload PDF documents using the Streamlit interface.
2. The documents are split into smaller text chunks.
3. Text chunks are converted into embeddings using HuggingFace.
4. Embeddings are stored in ChromaDB.
5. User queries are matched with relevant document chunks.
6. The LLM generates answers based on retrieved context and conversation history.

