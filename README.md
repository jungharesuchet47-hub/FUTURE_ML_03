# Task 3: Customer Support Chatbot 🤖

This repository contains the official implementation of an Automated Customer Support Chatbot created for **Future Interns Machine Learning Virtual Internship**.

## 📌 Project Overview
The Customer Support Chatbot is designed to automatically handle customer queries, answer FAQs regarding order tracking, return/cancellation policies, and payments, and gracefully redirect unrecognized queries to human support.

## 🛠️ Features & NLP Techniques
- **TF-IDF Vectorization:** Converts user textual queries into numerical vectors.
- **Cosine Similarity Engine:** Matches customer questions with the highest accuracy FAQ response from the dataset.
- **Fallback Handling:** Detects low-confidence queries (< 20% similarity) and triggers a polite fallback message.

## 🧰 Tech Stack
- **Language:** Python
- **Libraries:** Scikit-Learn, Pandas, JSON
- **Environment:** Google Colab
