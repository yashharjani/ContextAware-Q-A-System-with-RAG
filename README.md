# ContextAware - QnA System with RAG

## Introduction

This repository contains a simple and customizable implementation of Retrieval-Augmented Generation (RAG) 
using SQLModel, PostgreSQL with PGVector, and Cohere's embedding model. 
It accompanies the Medium blog post "Search with RAG: A Simple DIY Approach" 
offering a step-by-step guide to building your own RAG system. 

## Requirements

- Python 3.7 or higher
- PostgreSQL with PGVector extension
- Cohere API key (sign up at [Cohere](https://cohere.com/) to obtain one)

## Setup Instructions

1. Clone the repository:

   ```
   git clone https://github.com/yashharjani/ContextAware-Q-A-System-with-RAG.git
   ```

2. Install the required Python packages:

   ```
   cd ContextAware-Q-A-System-with-RAG
   pip install -r requirements.txt
   ```

3. Set up your local PostgreSQL database using docker compose:

   ```
   docker compose up -d
   ```

4. Update the `.env` file with your Cohere API key:

   ```.dotenv
   COHERE_KEY=Your_Cohere_Key
   ```

5. You're all set! Now you can start experimenting with the provided code and adapting it to your specific use case.