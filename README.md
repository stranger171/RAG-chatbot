 # 🤖 RAG Chatbot (Local AI Document Assistant)

A simple **Retrieval-Augmented Generation (RAG) chatbot** that allows you to ask questions over your own documents using a local LLM.

This project demonstrates how to build a **ChatGPT-like system for private data** using embeddings + vector search + LLM.

---

## 🚀 Features

* 📄 Ask questions from your own documents (Markdown / text files)
* 🧠 Context-aware answers using RAG pipeline
* ⚡ Local LLM (no API cost)
* 🔍 Semantic search using vector database (ChromaDB)
* 💬 Simple and clean UI with Streamlit
* 🔒 Fully offline (privacy-friendly)

---

## 🏗️ Architecture

```
User Query
   ↓
Embedding Model
   ↓
Vector DB (Chroma)
   ↓
Top-K Relevant Chunks
   ↓
LLM (Llama.cpp)
   ↓
Final Answer
```

---

## 🛠️ Tech Stack

* **LLM:** Llama.cpp (local inference)
* **Embeddings:** Sentence Transformers
* **Vector DB:** ChromaDB
* **Backend:** Python
* **Frontend:** Streamlit

---

## 📂 Project Structure

```
rag-chatbot/
│── data/                # Input documents
│── embeddings/          # Stored vector embeddings
│── app.py               # Streamlit UI
│── ingest.py            # Data ingestion & chunking
│── retriever.py         # Vector search logic
│── llm.py               # LLM interaction
│── requirements.txt     # Dependencies
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/rag-chatbot.git
cd rag-chatbot
```

### 2. Create virtual environment

```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 📥 Add Your Data

* Place your documents inside the `data/` folder
* Supported formats:

  * `.md`
  * `.txt`

---

## 🔄 Run Data Ingestion

```bash
python ingest.py
```

This will:

* Load documents
* Split into chunks
* Generate embeddings
* Store in ChromaDB

---

## ▶️ Run the App

```bash
streamlit run app.py
```

Open browser → `http://localhost:8501`

---

## 💡 Example Use Cases

* 📚 Personal knowledge base chatbot
* 📄 Resume / portfolio assistant
* 🏢 Internal company documentation Q&A
* 🎓 Study assistant for notes & PDFs

---

## 📸 Demo

> Add screenshots or GIF here

---

## 🧪 Future Improvements

* 🔁 Add hybrid search (BM25 + embeddings)
* 📊 Reranking for better accuracy
* 🌐 Support PDF, DOCX files
* 🧠 Multi-document context reasoning
* ⚡ Streaming responses (like ChatGPT)

---

## 🤝 Contributing

Pull requests are welcome!
For major changes, please open an issue first.

---

## 📜 License

MIT License

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!

---

## 👨‍💻 Author

**Shashank Singh Bagri**
Aspiring AI Engineer | Data Science Enthusiast

---
