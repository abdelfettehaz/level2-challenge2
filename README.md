🏦 Banking FAQ Chatbot (RAG-Based)

A retrieval-based chatbot that answers predefined banking FAQs using semantic similarity.
The system does NOT generate new text — it only returns answers that already exist in the dataset.

📌 Project Overview

This chatbot:

Loads predefined banking FAQs from BankFAQs.csv

Converts FAQ questions into embeddings

Matches user queries using cosine similarity

Returns the most relevant predefined answer

Applies a similarity threshold to avoid incorrect matches

The model used for embeddings is:

Hugging Face model
sentence-transformers/all-MiniLM-L6-v2

🧠 Architecture

Load FAQ dataset

Generate embeddings for all FAQ questions

When a user asks a question:

Generate embedding for the query

Compute cosine similarity

Retrieve best match

Return stored answer if similarity ≥ threshold

Otherwise return fallback message

This ensures:

✅ No hallucinations

✅ No generative responses

✅ Controlled banking answers

📂 Project Structure
project/
│
├── BankFAQs.csv
├── bank_faq_model.pth
├── chatbot.py
└── README.md

📊 Dataset Format

BankFAQs.csv must contain:

Question	Answer
How to open an account?	You can open an account by...
What is minimum balance?	The minimum balance is...

Column names must be exactly:

Question

Answer

⚙️ Installation

Install required dependencies:

pip install pandas numpy scikit-learn sentence-transformers torch

🚀 How to Run
python chatbot.py


You will see:

Ask your banking question:


Type your question and receive the best matching predefined answer.

💾 Model Export

The model is saved as:

bank_faq_model.pth


Using:

torch.save(model, "bank_faq_model.pth")


To load later:

import torch
model = torch.load("bank_faq_model.pth")

🔒 Similarity Threshold
SIMILARITY_THRESHOLD = 0.75


If similarity is below this value, the chatbot responds:

Sorry, I cannot find a relevant answer in our FAQ database.


You may adjust this value to control strictness.

🛠 Possible Improvements

Save and reuse FAQ embeddings (.npy)

Replace cosine similarity with FAISS for large datasets

Add preprocessing (lowercase, punctuation removal)

Deploy as Flask or FastAPI service

Convert model to ONNX for faster inference

🎯 Example

User:

How can I open a bank account?


Bot:

You can open an account by visiting your nearest branch or applying online.


User:

How do I invest in crypto?


Bot:

Sorry, I cannot find a relevant answer in our FAQ database.
