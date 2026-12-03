# AI-Assisted Portfolio – RAG-Based Intelligent Chatbot

An AI-powered personal portfolio that allows recruiters, developers, and visitors to interact with my professional profile through an intelligent RAG-based chatbot.

Instead of navigating through multiple sections of a traditional portfolio, users can ask natural-language questions about my education, technical skills, projects, experience, certifications, and technical knowledge. The chatbot retrieves relevant information from my personal knowledge base and generates context-aware responses using a Large Language Model (LLM).

**Live Portfolio:** https://pyarasanisrinivas.netlify.app/

---

## 🚀 Project Overview

The AI-Assisted Portfolio combines a modern web application with a Retrieval-Augmented Generation (RAG) pipeline to create an interactive personal assistant.

The chatbot is designed to:
- Answer questions about my professional background and technical skills.
- Provide detailed explanations of my AI/ML and Generative AI projects.
- Retrieve relevant information from my resume and technical documentation.
- Generate contextual responses grounded in the available knowledge base.
- Help recruiters quickly understand my technical capabilities and project contributions.

## 🏗️ System Architecture

The application follows a React-based frontend and FastAPI backend architecture, with LangChain and LangGraph managing the RAG workflow.

### High-Level Workflow

```text
             User
               |
               v
       React.js Frontend
               |
               v
         FastAPI Backend
               |
               v
        LangGraph Workflow
               |
               v
        Query Processing
               |
               v
        Query Refinement
               |
               v
       Retrieval Pipeline
               |
               v
         ChromaDB
               |
               v
      Relevant Documents
               |
               v
       Context Preparation
               |
               v
           Groq LLM
               |
               v
       Contextual Response
               |
               v
       React.js Frontend
```

### Knowledge Base Preparation

The knowledge base contains structured information about my professional profile.

Sources include:
- Resume and professional information.
- GitHub repositories and project documentation.
- Technical skills and educational background.
- Certifications and technical writings.

The information is consolidated into a structured Markdown knowledge base to maintain consistent and meaningful document chunks.

### Document Processing Pipeline

1. **Document Loading:** Collect information from different professional sources.
2. **Text Splitting:** Use `MarkdownHeaderTextSplitter` to preserve document structure and headings.
3. **Recursive Chunking:** Apply `RecursiveCharacterTextSplitter` to create manageable text chunks.
4. **Metadata Management:** Associate chunks with relevant sections and project information.
5. **Embedding Generation:** Convert text chunks into vector representations using Google Generative AI Embeddings.
6. **Vector Storage:** Store embeddings and associated metadata in ChromaDB.

---

## 🔍 RAG Pipeline

The chatbot follows a Retrieval-Augmented Generation approach.

### 1. Query Processing
- Accepts natural-language questions from users.
- Processes the query to improve retrieval relevance.
- Uses query refinement to handle variations in user questions.

### 2. Document Retrieval
- Retrieves relevant document chunks from ChromaDB.
- Uses vector similarity search to identify semantically relevant information.
- Maintains contextual information through document metadata.

### 3. Context Preparation
- Organizes retrieved chunks into relevant context.
- Passes the retrieved information to the LLM.
- Uses prompt instructions to generate grounded responses.

### 4. Response Generation
- Uses Groq-hosted LLM inference to generate responses.
- Produces answers based on the retrieved knowledge.
- Uses prompt engineering to improve relevance and reduce unsupported responses.

---

## 🧪 Retrieval Strategy Evaluation

Different retrieval strategies were explored to identify an effective retrieval approach.

| Retrieval Strategy | Description |
|---|---|
| Vector Similarity Search | Retrieves documents based on semantic similarity |
| MMR | Balances relevance and diversity in retrieved documents |
| BM25 | Retrieves documents using keyword-based matching |
| Reranking | Reorders retrieved documents using a cross-encoder |

**Selected Approach: Vector Similarity Search**

The retrieval approaches were compared through human evaluation, considering:

- Retrieval relevance.
- Answer quality.
- Contextual accuracy.
- Retrieval latency.

Vector Similarity Search was selected based on the overall evaluation results.

A BGE Cross-Encoder Reranker was also explored as part of the retrieval experiments.

---

## 📊 RAG Evaluation

Evaluating the retrieval pipeline is important to ensure that the chatbot retrieves relevant information and generates reliable responses.

### DeepEval
Used for evaluating RAG pipeline performance with test questions and expected answers.

Evaluation focuses on:
- Answer Relevancy.
- Faithfulness.
- Contextual Relevancy.
- Retrieval quality.

### LangSmith
Used for:
- Tracing RAG pipeline execution.
- Inspecting retrieved document chunks.
- Monitoring LLM interactions.
- Comparing retrieval experiments.
- Analyzing execution performance and token usage.

A test dataset is maintained to evaluate chatbot responses across different categories of the personal knowledge base.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, CSS |
| Backend | Python, FastAPI |
| RAG Framework | LangChain |
| Workflow Orchestration | LangGraph |
| Vector Database | ChromaDB |
| Embeddings | Google Generative AI Embeddings |
| LLM | Groq |
| Reranking | BGE Cross-Encoder |
| Evaluation | DeepEval |
| Observability | LangSmith |
| Version Control | Git, GitHub |

---

## 📁 Project Structure

```text
AI-Assisted-Portfolio-RAG-Based-Intelligent-chatbot/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── graph/
│   │   │   ├── state.py
│   │   │   ├── nodes.py
│   │   │   └── workflow.py
│   │   │
│   │   ├── rag/
│   │   │   ├── embeddings.py
│   │   │   ├── retriever.py
│   │   │   └── knowledge_base.py
│   │   │
│   │   └── llm/
│   │       ├── query_rewriter.py
│   │       └── answer_generator.py
│   │
│   ├── knowledge_base/
│   │   └── Personal_Knowledge_Base.md
│   │
│   ├── evaluation/
│   │
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   └── ...
│   ├── package.json
│   └── ...
│
├── .gitignore
└── README.md
```

*Note: The structure above represents the logical organization of the project. Adjust file names and folders to match the current repository.*

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10+
- Node.js and npm
- Git
- Google Generative AI API Key
- Groq API Key

### 1. Clone the Repository

```bash
git clone https://github.com/PYARASANISRINIVAS/AI-Assisted-Portfolio-RAG-Based-Intelligent-chatbot.git

cd AI-Assisted-Portfolio-RAG-Based-Intelligent-chatbot
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Environment Variables

Create a `.env` file inside the backend directory.

```env
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=your_langsmith_api_key
LANGCHAIN_PROJECT=AI-Assisted-Portfolio
```

Use the environment variable names expected by your implementation. Never commit actual API keys or secrets.

### 4. Run the Backend

```bash
uvicorn app.main:app --reload
```

Backend API documentation:

```text
http://127.0.0.1:8000/docs
```

### 5. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

The frontend will be available at the local URL displayed by Vite.

---

## 🎯 Key Highlights

- Built an interactive personal portfolio powered by a RAG-based chatbot.
- Developed a structured personal knowledge base for professional information retrieval.
- Implemented document processing, chunking, embeddings, and vector storage.
- Integrated LangChain and LangGraph for RAG workflow orchestration.
- Explored and compared Vector Similarity Search, MMR, BM25, and reranking strategies.
- Integrated Groq LLM inference for context-aware response generation.
- Evaluated retrieval and response quality using DeepEval.
- Used LangSmith for tracing, debugging, and analyzing RAG experiments.
- Designed the system to support future expansion of projects and knowledge sources.

---

## 🔮 Future Enhancements

- Implement query rewriting and advanced retrieval techniques.
- Expand the knowledge base with additional projects and technical documentation.
- Improve retrieval accuracy through systematic evaluation.
- Introduce tool calling for dynamic interactions.
- Enhance conversation memory and multi-turn contextual understanding.
- Improve chatbot response streaming and frontend user experience.

---

## 👨‍💻 About Me

**Srinivas Pyarasani**

Aspiring Generative AI Engineer and Data Scientist with an interest in building intelligent applications using Generative AI, Agentic AI, Machine Learning, and Retrieval-Augmented Generation.

**Areas of Interest:**
- Generative AI and LLMs
- Retrieval-Augmented Generation (RAG)
- AI Agents and Agentic Workflows
- LangChain and LangGraph
- Machine Learning and Deep Learning
- Python and Backend Development

### Connect With Me

- **Portfolio:** https://pyarasanisrinivas.netlify.app/
- **GitHub:** https://github.com/PYARASANISRINIVAS
- **Medium:** https://medium.com/@pyarasanisrinivas16

---

⭐ If you find this project interesting, feel free to explore the repository and connect with me!
