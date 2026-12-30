# 🧠 Embeddings in Machine Learning & Deep Learning

<p align="center">
  <img src="https://img.shields.io/badge/Topic-Embeddings-blueviolet?style=for-the-badge">
  <img src="https://img.shields.io/badge/Domain-Machine%20Learning-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Focus-NLP%20%7C%20Deep%20Learning-green?style=for-the-badge">
</p>

## 📌 Introduction

Embeddings are numerical representations of data such as words, sentences, images, and other objects.

Machine Learning and Deep Learning models cannot directly understand human language or raw information. Embeddings convert this information into numerical vectors that models can process.

They help computers understand relationships, similarities, and semantic meanings between different inputs.

**Example:**

- King and Queen have related meanings.
- Cat and Dog are semantically related.
- Car and Bicycle are related to transportation.

Embeddings represent these relationships mathematically using vectors.

<img width="920" height="615" alt="image" src="https://github.com/user-attachments/assets/e0fa4712-4328-406a-a1ea-e795866887af" />



## 🎯 Objectives

- Understand the concept of embeddings.
- Learn how words are converted into numerical vectors.
- Understand semantic similarity.
- Explore different embedding techniques.
- Learn how embeddings work in NLP.
- Understand embeddings in Large Language Models (LLMs).
- Explore real-world applications of embeddings.

---

## 📚 1. What Are Embeddings?

An embedding is a dense numerical vector that represents an object or piece of information.

Example:

```python
King  = [0.8, 0.6, 0.2, 0.9]
Queen = [0.7, 0.5, 0.3, 0.8]
Apple = [0.1, 0.9, 0.7, 0.2]
```

These values are illustrative, not actual pretrained embeddings.

Similar concepts generally have vectors that are closer together in the embedding space.

---

## 🔍 2. Types of Embeddings

### 1. Word Embeddings

Word embeddings represent individual words as numerical vectors.

Popular techniques:

- Word2Vec
- GloVe
- FastText

### 2. Sentence Embeddings

Sentence embeddings convert complete sentences into numerical vectors.

Applications:
- Semantic search
- Sentence similarity
- Text classification

### 3. Document Embeddings

Document embeddings represent entire documents using numerical vectors.

Applications:
- Document search
- Document clustering
- Information retrieval

### 4. Image Embeddings

Image embeddings convert images into numerical representations.

Applications:
- Image similarity
- Image retrieval
- Image classification

### 5. Contextual Embeddings

Contextual embeddings generate representations based on the surrounding words.

Popular models:
- BERT
- RoBERTa
- GPT

---

## ⚙️ 3. Popular Embedding Techniques

| Technique | Description |
|---|---|
| Word2Vec | Learns word relationships from surrounding words |
| GloVe | Learns word representations using global word co-occurrence statistics |
| FastText | Represents words using character n-grams |
| BERT | Generates contextual word representations |
| Sentence-BERT | Generates sentence-level embeddings |
| Transformer Embeddings | Capture contextual information using transformer architectures |

---

## 🧮 4. How Embeddings Work

The embedding process generally follows these steps:

1. Input text is provided.
2. Text is tokenized into smaller units.
3. Tokens are converted into numerical representations.
4. An embedding model generates vectors.
5. Similarity between vectors is calculated.
6. The model uses these representations for downstream tasks.

**Example:**

```text
Input:
Machine Learning is interesting.

          |
          v

Tokenization:
["Machine", "Learning", "is", "interesting"]

          |
          v

Embedding Model

          |
          v

Numerical Vectors

          |
          v

Similarity Analysis
```

---

## 📐 5. Cosine Similarity

Cosine similarity measures the similarity between two vectors.

Formula:

```text
Cosine Similarity = (A . B) / (||A|| * ||B||)
```

Where:

- A = First vector
- B = Second vector
- A . B = Dot product
- ||A|| = Magnitude of vector A
- ||B|| = Magnitude of vector B

A higher cosine similarity generally indicates greater similarity in direction.

### Python Example

```python
from sklearn.metrics.pairwise import cosine_similarity
import numpy as np

vector1 = np.array([[0.8, 0.6, 0.2]])
vector2 = np.array([[0.7, 0.5, 0.3]])

similarity = cosine_similarity(vector1, vector2)

print("Similarity:", similarity[0][0])
```

---

## 💻 6. Python Implementation

Install the required libraries:

```bash
pip install numpy scikit-learn sentence-transformers
```

### Generate Sentence Embeddings

```python
from sentence_transformers import SentenceTransformer

# Load pretrained embedding model
model = SentenceTransformer("all-MiniLM-L6-v2")

sentences = [
    "Machine Learning is interesting",
    "Deep Learning is a part of Machine Learning",
    "I like playing cricket"
]

# Generate embeddings
embeddings = model.encode(sentences)

print("Embedding Shape:", embeddings.shape)

print(embeddings)
```

### Calculate Sentence Similarity

```python
from sklearn.metrics.pairwise import cosine_similarity

similarity = cosine_similarity(embeddings)

print(similarity)
```

---

## 🚀 7. Real-World Applications

Embeddings are widely used in:

1. Semantic Search
2. Recommendation Systems
3. Chatbots
4. Retrieval-Augmented Generation (RAG)
5. Natural Language Processing
6. Text Classification
7. Image Search
8. Document Retrieval
9. Question Answering Systems
10. Large Language Models

---

## 🧠 8. Embeddings in Generative AI

Embeddings play an important role in Generative AI applications.

In Retrieval-Augmented Generation (RAG):

1. Documents are collected.
2. Documents are divided into smaller chunks.
3. Embeddings are generated for each chunk.
4. Vectors are stored in a vector database.
5. A user submits a question.
6. The question is converted into an embedding.
7. Similar document chunks are retrieved.
8. An LLM generates an answer using the retrieved information.

Popular vector databases:

- FAISS
- ChromaDB
- Pinecone
- Weaviate
- Milvus

---

## 🛠️ 9. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| NumPy | Numerical operations |
| Scikit-learn | Similarity calculations |
| Sentence Transformers | Sentence embeddings |
| PyTorch | Deep Learning |
| Hugging Face | Pretrained models |
| FAISS | Vector similarity search |

---

## 📂 10. Repository Structure

```text
Embeddings/
│
├── README.md
│
├── notebooks/
│   ├── 01_Introduction_to_Embeddings.ipynb
│   ├── 02_Word2Vec.ipynb
│   ├── 03_GloVe.ipynb
│   ├── 04_FastText.ipynb
│   ├── 05_BERT_Embeddings.ipynb
│   ├── 06_Sentence_Embeddings.ipynb
│   └── 07_Cosine_Similarity.ipynb
│
├── src/
│   ├── word_embeddings.py
│   ├── sentence_embeddings.py
│   └── similarity.py
│
├── requirements.txt
│
└── .gitignore
```

---

## 📈 11. Learning Outcomes

After completing this topic, I will be able to:

- Understand numerical representations of text.
- Explain different embedding techniques.
- Generate word and sentence embeddings.
- Calculate cosine similarity.
- Work with pretrained embedding models.
- Understand vector databases.
- Build the foundation for semantic search and RAG applications.

---

## 📖 12. Learning Resources

- [Google Machine Learning – Embeddings](https://developers.google.com/machine-learning/crash-course/embeddings)
- [OpenAI – Embeddings Guide](https://developers.openai.com/api/docs/guides/embeddings)
- [Hugging Face Documentation](https://huggingface.co/docs)
- [Sentence Transformers Documentation](https://sbert.net/)

---

## 👨‍💻 Author

**SEELAM ANIL REDDY**

Aspiring Data Scientist | Machine Learning | Deep Learning | Python

- GitHub: https://github.com/anilreddy-043
- LinkedIn: https://www.linkedin.com/in/anil-reddy-seelam/

⭐ If you find this repository useful, consider giving it a star!

**Keep Learning | Keep Building | Keep Growing 🚀**
