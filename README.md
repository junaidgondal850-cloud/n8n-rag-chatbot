# RAG Chatbot for Business Support (n8n + Supabase + OpenAI)

A Retrieval-Augmented Generation (RAG) chatbot built entirely with **n8n**, using **Supabase** as a vector database and **OpenAI** for both embeddings and chat responses. The chatbot answers customer questions using only the business's own knowledge base — no hallucinated answers.

Built as a demo project for **Zenith Living Furniture** (a fictional furniture company) to showcase how a small business can get an AI support agent without any paid infrastructure.

---

## 🖼️ Screenshots

> Add 2–3 screenshots: the n8n workflow canvas, the chat window answering a question, and the Supabase table with stored chunks.

---

## 🧠 How It Works

**Workflow 1 — Knowledge Base Setup (runs once)**
```
Business document → Chunking → Embeddings → Supabase Vector Store
```

**Workflow 2 — Live Chat (runs on every user message)**
```
User question → AI Agent → Retrieve relevant chunks (Supabase) → OpenAI LLM → Answer
```

The AI Agent decides, per question, whether it needs to search the knowledge base (as a tool) before answering — this keeps responses grounded in the actual business data instead of the model's general knowledge.

---

## 🛠️ Tech Stack

| Component | Tool Used | Why |
|---|---|---|
| Workflow automation | [n8n](https://n8n.io) | Visual, no-code workflow builder |
| Vector database | [Supabase](https://supabase.com) (pgvector) | Free tier, Postgres-based |
| Embeddings | OpenAI `text-embedding-3-small` | Cheap, high quality |
| LLM | [OpenAI](https://platform.openai.com) Chat Model | Reliable, widely-supported models |
| Chat interface | n8n Chat Trigger | Built-in, no separate frontend needed |

---

## 📁 Repository Structure

```
├── workflows/
│   ├── 1-data-upload.json     # Indexes the business document into Supabase
│   └── 2-chat-agent.json      # The live chatbot workflow
├── data/
│   └── business-info.txt      # Sample knowledge base used for this demo
├── screenshots/
└── README.md
```

---

## 🚀 How to Run This Yourself

1. Create a free [n8n Cloud](https://n8n.io) account or self-host n8n.
2. Create a free [Supabase](https://supabase.com) project and run the SQL quickstart (pgvector + `match_documents` function) from the Supabase AI docs.
3. Get an API key from [OpenAI Platform](https://platform.openai.com) (requires billing to be set up).
4. Import `workflows/1-data-upload.json`, set your Supabase and OpenAI credentials, and run it once to index your own document.
5. Import `workflows/2-chat-agent.json`, set your OpenAI and Supabase credentials, and start chatting.

---

## 💡 What I Learned

- Designing a two-stage RAG pipeline (ingestion vs. retrieval) in a visual, no-code tool
- Working with vector embeddings and similarity search (pgvector)
- Debugging real API/permission errors (RLS policies, sequence grants, API endpoint formatting)
- Prompt design to keep an AI agent grounded strictly in provided context

---

## 📬 Contact

> Name: Muhammad Junaid , email: junaidgondal850@gmail.com.

