# 🇹🇷 Turkish Product Review RAG Chatbot

A **Retrieval-Augmented Generation (RAG)** chatbot designed for **Turkish product reviews**.

The application retrieves semantically relevant product reviews using **Sentence Transformers** and **FAISS**, then generates context-aware answers with **Google Gemini**.

> **Language:** Turkish 🇹🇷

---

# 🚀 Live Demo

👉 **Hugging Face Space**

https://huggingface.co/spaces/MuhammetAzat/turkish-product-review-rag-chatbot

---

# 📖 Overview

This project demonstrates a complete Retrieval-Augmented Generation (RAG) workflow for Turkish product reviews.

Instead of relying solely on a Large Language Model's internal knowledge, the chatbot first retrieves the most relevant user reviews from a vector database and then generates answers grounded in those retrieved reviews.

The application provides a simple and interactive shopping assistant interface built with Streamlit and is deployed on Hugging Face Spaces.

---

# ✨ Features

- 🔍 Semantic search using Sentence Transformers
- 📚 Retrieval-Augmented Generation (RAG)
- ⚡ FAISS vector similarity search
- 🤖 Google Gemini powered responses
- 💬 Modern Streamlit chat interface
- 🌐 Deployed on Hugging Face Spaces
- 🇹🇷 Supports Turkish product review queries

---

# 🧠 RAG Pipeline

```text
User Question
        │
        ▼
Sentence Embedding
        │
        ▼
FAISS Similarity Search
        │
        ▼
Relevant Review Retrieval
        │
        ▼
Google Gemini
        │
        ▼
Generated Answer
```

---

# 📊 Dataset

**Dataset:** Turkish Product Reviews Dataset

- Original dataset size: **235,000+ Turkish product reviews**
- Reviews indexed in this demo: **20,000**
- Balanced subset of positive and negative reviews

A reduced subset was selected to decrease embedding generation time while preserving representative review diversity.

---

# 🛠 Tech Stack

| Category | Technologies |
|-----------|--------------|
| Language | Python |
| Interface | Streamlit |
| Embedding Model | Sentence Transformers |
| Vector Database | FAISS |
| Large Language Model | Google Gemini |
| Numerical Computing | NumPy |

---

# 📂 Project Structure

```text
turkish-product-review-rag-chatbot/
│
├── app.py
├── requirements.txt
├── meta_veri.pkl
├── vektor_indeksi.faiss
├── README.md
├── LICENSE
└── screenshots/
    ├── main-interface.png
    └── chat-example.png
```

---

# 📷 Screenshots

## Main Interface

![Main Interface](screenshots/main-interface.png)

---

## Example Conversation

![Example Conversation](screenshots/chat-example.png)

---

# 💡 Example Questions

Try asking questions such as:

- Kablosuz kulaklıklar hakkında yorumlarda en çok ne söyleniyor?
- Robot süpürgelerin en çok şikâyet edilen özellikleri neler?
- Oyun için klavye alırken hangi özelliklere dikkat etmeliyim?
- Telefonların kamera kalitesi hakkında kullanıcılar ne düşünüyor?
- Laptopların pil ömrüyle ilgili genel görüşler nasıl?

---

# ▶️ Installation

Clone the repository

```bash
git clone https://github.com/azat-tas/turkish-product-review-rag-chatbot.git
```

Move into the project directory

```bash
cd turkish-product-review-rag-chatbot
```

### (Recommended) Create a Virtual Environment

Windows

```bash
python -m venv venv
venv\Scripts\activate
```

macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

---

# 🔑 Environment Variables

Create the following environment variable before running the application:

```text
GOOGLE_API_KEY_STREAMLIT=YOUR_GEMINI_API_KEY
```

---

# ⚠️ Limitations

- The chatbot answers questions only using the indexed review dataset.
- Products not represented in the dataset may receive limited or no information.
- This demo indexes **20,000 reviews**, not the complete dataset.
- Response quality depends on the retrieved review context.

---

# 🚀 Future Improvements

- Index the complete 235K review dataset
- Hybrid keyword + semantic search
- Metadata filtering by product and category
- Source citation for retrieved reviews
- Improved retrieval ranking
- Product-level recommendation support

---

# 👨‍💻 Author

**Muhammet Azat Taş**

Computer Engineering Student

GitHub

https://github.com/azat-tas

---

# 📄 License

This project is licensed under the MIT License.
