Financial Sentiment Classification using FinBERT, Phi-3 Mini, and Retrieval-Augmented Generation (RAG)

Overview: This project explores financial text using topic modeling and evaluates several approaches for financial sentiment classification.

The workflow includes two main components:

Exploratory Topic Modeling
Latent Dirichlet Allocation (LDA) is used to identify five latent topics within the financial text corpus. This step provides insight into the major themes present in the dataset and is separate from the sentiment classification comparison.

Sentiment Classification
Three approaches are evaluated for financial sentiment classification:
1. FinBERT: A domain-specific transformer model pretrained on financial text.
2. Phi-3 Mini: A lightweight local large language model prompted to classify financial sentiment.
3. Phi-3 Mini with Retrieval-Augmented Generation (RAG): An enhanced version of Phi-3 Mini that retrieves relevant labeled examples before performing sentiment classification.

The RAG-based approach consists of four main steps:
1. Embedding
Training sentences are embedded using SentenceTransformers with the all-MiniLM-L6-v2 model.
* Embedding dimension: 384
* Model: all-MiniLM-L6-v2

2. Indexing
The training embeddings are indexed using NearestNeighbors from Scikit-learn.

3. Retrieval
For each test query, the system retrieves the 5 nearest training examples based on L2 distance.
* Number of retrieved examples: k = 5
* Distance metric: Euclidean / L2 distance

4. Augmented Prompting
The retrieved examples are paired with their sentiment labels and inserted into the Phi-3 Mini prompt.
This allows the model to use relevant labeled examples as context when classifying each test sentence.
