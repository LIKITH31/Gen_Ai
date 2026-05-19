# 🎬 CineMatch: The Semantic Movie Recommender

CineMatch is an AI-powered movie recommendation application built with **Streamlit**, **LangChain**, **ChromaDB**, and **Google Gemini**. 

Unlike traditional keyword-based search systems, CineMatch uses **Retrieval-Augmented Generation (RAG)** to understand the semantic meaning, vibe, and plot of your query. It searches through a vector database of movies and uses the Gemini model to provide personalized, engaging recommendations based on your unique prompts.

## ✨ Features

- **Semantic Search**: Describe the exact vibe, plot, or feeling you want, and CineMatch will find the closest matches.
- **RAG Architecture**: Uses HuggingFace embeddings (`all-MiniLM-L6-v2`) to vectorize and retrieve movie plots from a local ChromaDB vector store.
- **AI Recommendations**: Leverages Google Gemini to explain *why* a movie fits your mood, offering a personalized touch.
- **Beautiful UI**: A sleek, Netflix-inspired dark mode interface built with Streamlit.

## 🛠️ Tech Stack

- **Frontend**: Streamlit
- **LLM / AI**: Google Gemini API (`gemini-1.5-flash` or `gemini-2.0-flash`)
- **Embeddings**: HuggingFace (`all-MiniLM-L6-v2`)
- **Vector Database**: ChromaDB
- **Orchestration**: LangChain

## 🚀 Getting Started

### 1. Prerequisites

Make sure you have Python 3.8+ installed. You will also need a **Google Gemini API Key**. You can get one for free from Google AI Studio.

### 2. Installation

Clone this repository and install the dependencies:

```bash
git clone https://github.com/LIKITH31/Gen_Ai.git
cd Gen_Ai/Gen_Ai-main
pip install -r requirements.txt
```

### 3. Setup the Database

Before running the application, you need to generate the mock movie dataset and ingest it into the ChromaDB vector store.

Generate the `movies.csv` file:
```bash
python data_setup.py
```

Create the vector database embeddings (this may take a moment to download the embedding model on the first run):
```bash
python ingest.py
```

### 4. Run the App

Start the Streamlit application:
```bash
streamlit run app.py
```

Once the app opens in your browser, enter your Google Gemini API Key in the sidebar, type in what you're in the mood for, and discover your next favorite movie!

## 📂 Project Structure

- `app.py`: The main Streamlit web application and LLM interaction logic.
- `data_setup.py`: Script to generate a mock dataset of movies (`movies.csv`).
- `ingest.py`: Script to convert the movie data into vector embeddings and store them in ChromaDB.
- `requirements.txt`: Python dependencies required for the project.