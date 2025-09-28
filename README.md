# 📄 AI Document Search (RAG Chatbot)

A full-stack AI-powered chatbot that enables semantic search and natural language Q&A over PDF documents. Built using **LangChain**, **React.js**, and **OpenAI's GPT-4** with support for vector stores like **QDrant**.

---

## 🚀 Features

- 🔍 Semantic search across uploaded PDFs
- 🤖 LLM-powered Q&A using Retrieval-Augmented Generation (RAG)
- 📚 Vector embedding with QDrant
- 🧠 LangChain integration for prompt orchestration
- ☁️ Deployable with Vercel

---

## 🧱 Tech Stack

| Layer       | Tools/Frameworks |
|-------------|------------------|
| Frontend    | React.js, Tailwind CSS |
| Backend     | LangChain |
| Vector DB   | QDrant |
| LLM         | OpenAI GPT-3.5/4 |
| Deployment  | Vercel |
| DevOps      | GitHub Actions (for CI/CD) |

---

## 📂 Project Structure

```bash
pdf-rag-code-main/
├── docker-compose.yml           # Docker setup for deployment
├── client/                      # Frontend (Next.js + Tailwind CSS)
│   ├── app/                     # Pages and layout
│   ├── components/              # Reusable UI components
│   ├── public/                  # Static assets
│   ├── lib/                     # Utility functions
│   └── package.json             # Frontend dependencies
├── server/                      # Backend (Node.js)
│   ├── index.js                 # Express server entrypoint
│   ├── worker.js                # Handles PDF embedding & OpenAI logic
│   ├── uploads/                 # Uploaded PDF files
│   └── package.json             # Backend dependencies
└── README.md
```

## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/pdf-rag-code-main.git
cd pdf-rag-code-main
```
## 🚀 Run the App

Ensure both frontend and backend servers are running. Then access the app at:

- **Frontend**: [http://localhost:3000](http://localhost:3000)  
- **Backend API**: [http://localhost:8000](http://localhost:8000)

---

## 💡 How It Works

1. 📤 Upload a PDF document.
2. 📄 The backend parses and splits the PDF into text chunks.
3. 🔎 Each chunk is embedded using OpenAI embeddings.
4. 📚 Embeddings are stored in QDrant (vector DB).
5. ❓ On user query, top relevant chunks are retrieved based on similarity.
6. 🤖 LangChain constructs a prompt with the retrieved chunks and sends it to GPT-4.
7. 💬 Response is generated and streamed back to the user via chat UI.

---




