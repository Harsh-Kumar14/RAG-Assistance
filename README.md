# RAG Assistant

A Retrieval-Augmented Generation (RAG) system for insurance policy Q&A.

## Features

- Dynamic document processing
- Natural language policy queries
- Insurance claim evaluation
- Real-time response generation

## Setup

1. Clone the repository
```bash
git clone YOUR_GITHUB_REPO_URL
```

2. Install dependencies
```bash
# Frontend
cd RAg\ Frontend
npm install

# Backend
cd ../backend
npm install
```

3. Create environment variables
```bash
# Backend .env
GEMINI_API_KEY=your_key
PINECONE_API_KEY=your_key
PINECONE_INDEX_NAME=your_index
```

4. Run the application
```bash
# Frontend
npm run dev

# Backend
npm start
```
