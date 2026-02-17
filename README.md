# First-RAG-System-From-Scratch
# Build Your First RAG System from Scratch

This project demonstrates how to build a Retrieval-Augmented Generation (RAG) system using:

- Sentence Transformers (Embeddings)
- FAISS (Vector Store)
- Hugging Face Transformers (LLM)
- LangChain Text Splitters

##  Project Overview

This notebook builds a simple RAG pipeline that:

1. Splits text into chunks
2. Converts chunks into embeddings
3. Stores embeddings in FAISS
4. Retrieves relevant chunks based on query
5. Generates an answer using a language model

##  Technologies Used

- Python
- Google Colab
- sentence-transformers
- faiss-cpu
- transformers
- langchain-text-splitters

##  How It Works

1. Custom knowledge is defined in a text block.
2. The text is split into overlapping chunks.
3. Each chunk is embedded into a vector space.
4. FAISS performs similarity search.
5. The most relevant chunks are passed to an LLM.
6. The model generates a grounded response.

##  Example Query

**Query:** What is the WFH policy?  
**Answer:** Employees follow a hybrid schedule and must be in office Tuesday to Thursday.

## 📂 Files

- `First RAG System From Scratch.ipynb`

##  Future Improvements

- Use instruction-tuned models
- Add evaluation metrics
- Deploy as API
- Add UI

---

Built as part of learning Retrieval-Augmented Generation.
