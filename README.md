# EStore-AI 🌼

![EStore-AI Logo](public/estore_ai_logo.png)

EStore-AI is an **AI-powered intelligent shopping assistant** designed to bring natural, conversational shopping experiences to life. Built with a focus on **performance**, **scalability**, and **usability**, it integrates state-of-the-art LLMs, semantic routing, and retrieval-augmented generation (RAG) to make online shopping smarter, faster, and more personalized.

---

## ✨ Features

- 🧠 **Large Language Models (LLMs)** — Powered by Google’s Gemini model for contextual, human-like interactions.  
- 📚 **RAG (Retrieval-Augmented Generation)** — Enhances responses using live product data from SQLite for accurate and current details.  
- 🛣️ **Semantic Router** — Intelligently classifies and routes user queries with embedding-based similarity checks.  
- 🔍 **Advanced Product Search** — Case-insensitive and partial matches supported via optimized SQLite indexing.  
- 💬 **Conversational Interface** — Clean, chat-style UI that supports personalized product recommendations and shopping conversations.

---

## 🏗️ System Architecture

EStore-AI follows a **modular and scalable** architecture built for flexibility and performance.

1. **User Interface (Flask Web App)**  
   - Captures user input and displays AI responses.  

2. **Semantic Router**  
   - Uses `GoogleGenerativeAIEmbeddings` to classify and route queries to the correct logic chain.  

3. **Query Handlers**
   - **Chitchat Chain** — Handles general dialogue using `Gemini-1.5-flash` and `ConversationBufferMemory`.  
   - **Shopping Agent** — Manages product-related queries with specialized tools:
     - Product Search Tool (SQLite)
     - Policy Search Tool (FAISS)

4. **Data Storage**
   - SQLite for structured product information.  
   - FAISS for fast vector-based similarity search on policies.  

5. **External Services**
   - Google Generative AI API for LLM completions and embeddings.

This structure ensures **low latency**, **context-aware responses**, and easy integration with your existing data sources.

---

## ⚙️ Core Components

- **RAG System** — Combines FAISS (for policies) and SQLite (for products) for fast, relevant information retrieval.  
- **LLM Integration** — Uses `ChatGoogleGenerativeAI` with Gemini-1.5-flash to generate coherent, natural replies.  
- **Product Data Layer** — Implements an efficient `ProductDataLoader` for dynamic SQL-based product lookups.  
- **Policy Search** — Uses FAISS similarity search for instant access to store and return policies.

---

## 🧭 Advanced Routing and Classification

EStore-AI uses intelligent query classification to ensure that each message is processed optimally:

1. **Semantic Router** — Built using the [Semantic Router](https://github.com/aurelio-labs/semantic-router) library for lightweight and efficient routing.  
2. **Cosine Similarity** — Calculates semantic closeness between queries and known routes for accurate intent mapping.

---

## 🗂️ Data Structure

EStore-AI stores product information in a SQLite database with the following schema:

| Field | Type | Description |
|-------|------|-------------|
| `product_code` | TEXT | Unique product identifier |
| `product_name` | TEXT | Name of the product |
| `material` | TEXT | Material composition |
| `size` | TEXT | Available sizes |
| `color` | TEXT | Available colors |
| `brand` | TEXT | Brand or seller |
| `gender` | TEXT | Target demographic |
| `stock_quantity` | INTEGER | Quantity available |
| `price` | REAL | Product price |

---

## 🛠️ Installation

Follow these steps to set up and run EStore-AI locally:

1. **Clone the repository**  
   ```bash
   git clone https://github.com/yourusername/EStore-AI.git
   cd EStore-AI
   ```

2. **Create and activate a virtual environment**  
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**  
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure your environment**  
   Create a `.env` file in the root directory:  
   ```
   GOOGLE_API_KEY=your_google_api_key
   ```

5. **Initialize the database**  
   ```bash
   python scripts/init_db.py
   ```

---

## 🖥️ Usage

To launch EStore-AI:

1. **Run the Flask app**  
   ```bash
   python app.py
   ```

2. **Open in your browser**  
   Visit [http://localhost:5000](http://localhost:5000)

3. **Start chatting!**  
   - Ask about products: “What red shirts do you have in stock?”  
   - Inquire about policies: “What’s your return policy?”  

---

## ⚙️ Customization

You can easily adapt EStore-AI to your store’s specific needs:

1. **Update Product Data** — Modify `data/products.db` with your catalog.  
2. **Edit Policies** — Update `data/policy.txt` to reflect your company’s rules.  
3. **Tune Prompts** — Adjust templates in `estore_ai/tool/product_search.py` and `estore_ai/tool/policy_search.py`.

---

## 🧩 Troubleshooting

If you encounter issues:

1. Verify environment variables are properly configured.  
2. Check terminal logs for specific error messages.  
3. Confirm database and policy files exist in `data/`.  
4. Ensure dependencies are installed correctly.  
5. Use Python version 3.7 or higher.

For further help, open an issue in the GitHub repository.

---

✅ **EStore-AI** — bringing intelligence, speed, and personalization to online shopping.
