# 📚 AI Study Assistant Bot

An intelligent Telegram bot that helps students understand and study PDF materials using AI-powered summarization, quizzes, flashcards, and contextual question answering.

Built with Retrieval-Augmented Generation (RAG) architecture.

---

## 🚀 Features

* 📄 Upload PDF files
* 🧠 AI-powered document summarization
* ❓ Context-aware question answering (RAG)
* 📝 Automatic quiz generation
* 🎴 Flashcard creation
* 🎙 Voice explanations (Text-to-Speech)
* 🔎 Semantic search using FAISS embeddings

---

## 🏗 Architecture

This project uses a **Retrieval-Augmented Generation (RAG)** pipeline:

1. Extract text from uploaded PDF
2. Split text into chunks
3. Generate embeddings
4. Store embeddings in vector database (FAISS)
5. Retrieve relevant chunks
6. Send context to OpenAI for response generation

---

## 🛠 Tech Stack

* Python 3.10+
* python-telegram-bot
* OpenAI API
* LangChain
* FAISS
* PyPDF
* dotenv

---

## 📂 Project Structure

```
ai-study-bot/
│
├── bot.py
├── rag.py
├── pdf_utils.py
├── prompts.py
├── .env
├── requirements.txt
└── vector_store/
```

---

## ⚙️ Installation

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/ai-study-bot.git
cd ai-study-bot
```

---

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate
```

Windows:

```bash
venv\Scripts\activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Setup Environment Variables

Create `.env` file:

```
BOT_TOKEN=your_telegram_bot_token
OPENAI_API_KEY=your_openai_api_key
```

---

### 5️⃣ Run Bot

```bash
python bot.py
```

---

## 🤖 Bot Commands

| Command          | Description                   |
| ---------------- | ----------------------------- |
| /start           | Start the bot                 |
| /summary         | Summarize uploaded document   |
| /quiz            | Generate quiz questions       |
| /flashcards      | Generate flashcards           |
| Ask any question | Context-aware answer from PDF |

---

## 🧠 How RAG Works Here

Instead of sending the entire PDF to the model:

* The document is chunked
* Relevant chunks are retrieved using semantic similarity
* Only relevant context is sent to the LLM
* This improves:

  * Accuracy
  * Efficiency
  * Cost

---

## 📈 Future Improvements

* Multi-user persistent vector stores
* Cloud deployment (Render / Railway)
* User authentication
* Usage limits
* Premium tier
* Web dashboard
* Database integration

---

## 💡 Use Case

Perfect for:

* University students
* Online course learners
* Competitive exam preparation
* Researchers reviewing papers

---

## 👩‍💻 Author

Nada Ayman
Machine Learning Engineer

