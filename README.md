# 🤖 AI-Powered HR Assistant (Nestlé Policy Chatbot)

## 📌 Overview
This project builds a conversational AI chatbot that answers HR-related queries using Nestlé’s HR policy document.

It uses Retrieval-Augmented Generation (RAG) by combining vector search with OpenAI's GPT model.

---

## 🚀 Features
- 📄 PDF-based question answering
- 🔍 Semantic search using embeddings
- 🧠 GPT-powered responses
- 💬 Interactive chatbot UI using Gradio

---

## 🛠️ Tech Stack
- Python
- LangChain
- OpenAI API
- ChromaDB (Vector Database)
- Gradio

---

## 📂 Project Structure
ai-hr-assistant/ <br>
│── data/ <br>
│── notebooks/ <br>
│── requirements.txt <br>
│── README.md <br>

---

## ⚙️ Setup Instructions

1. Clone the repository
```bash
git clone https://github.com/manavdevs/ai-hr-assistant.git
cd ai-hr-assistant
```
2. Install dependencies
```bash
pip install -r requirements.txt
```
3. Add your OpenAI API key in .env
```bash
OPENAI_API_KEY=your_api_key_here
```
4. Run the notebook or Gradio app

### Example Questions
- What is Nestlé’s HR policy?
- How does Nestlé support employee development?
- What are working conditions at Nestlé?

## 📊 Project Workflow
1. Load PDF
2. Split text into chunks
3. Convert to embeddings
4. Store in vector database
5. Retrieve relevant context
6. Generate answers using GPT

## 🚫 Limitations
- Only answers based on provided document
- May not answer external/general questions

## 👨‍💻 Author

Manav Karwa