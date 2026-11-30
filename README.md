# Mr. AI's Studio Classroom 👨‍🏫🍎

An interactive, responsive Streamlit-based AI study assistant built around a vintage **"Stationery School Teacher"** aesthetic. Students can upload textbooks in PDF, DOCX, or TXT format, ask questions based on selected lesson pages, study key concepts, and take AI-generated MCQ quizzes graded by their virtual teacher, **Mr. AI**.

The application uses Retrieval-Augmented Generation (RAG), local LLM inference, and vector-based document retrieval to provide textbook-grounded learning.

---

## 🧱 System Architecture & RAG Pipeline

![RAG Pipeline Architecture](rag_architecture.png)

The application follows a RAG pipeline:

1. **Document Loading:** Extracts text from uploaded PDF, DOCX, and TXT files.
2. **Text Processing:** Splits extracted content into smaller chunks.
3. **Embedding Generation:** Converts text chunks into vector embeddings using Hugging Face.
4. **Vector Storage:** Stores embeddings in ChromaDB.
5. **Semantic Retrieval:** Retrieves relevant textbook chunks based on the student's question.
6. **LLM Response:** Uses Ollama with a locally hosted language model to generate context-aware answers.

---

## 🌟 Key Features

### 1. Stationery School Teacher Aesthetic

- **Wood-Framed Chalkboards:** School-themed titles and instructions.
- **Lined Notebook Paper:** Custom typography using Playfair Display and Comfortaa.
- **Red Ink Stamps:** Quiz reports with grades ranging from A+ to F.
- **Interactive Classroom Chat:** Teacher and student-style chat interface.
- **Custom CSS:** Consistent styling and high-contrast colors across the application.

### 2. Textbook-Based Question Answering (RAG)

- Upload PDF, DOCX, and TXT textbooks.
- Ask questions using the content of selected lesson pages.
- Uses semantic search to retrieve relevant textbook sections.
- Generates answers grounded in retrieved document content.
- Designed to avoid answering questions unsupported by the uploaded textbook.

### 3. Academic MCQ Pop Quizzes

- Generates quizzes from uploaded textbook content.
- Creates questions based on sampled textbook sections.
- Provides automated grading and scoring.
- Displays correct answers and explanations after submission.
- Delivers personalized feedback from Mr. AI.

### 4. Document Processing & Retrieval

- Supports PDF, DOCX, and TXT document formats.
- Uses configurable page selection for large PDF textbooks.
- Applies document chunking and embedding generation before retrieval.
- Uses ChromaDB to store and retrieve document vectors.

### 5. Local LLM & Privacy-Oriented Inference

- Uses Ollama to run a language model locally.
- Integrates Hugging Face sentence-transformer embeddings.
- Reduces dependence on external LLM API calls.
- Supports local inference through the configured Ollama model.

### 6. Dockerized Application

- Containerized the Streamlit application using Docker.
- Configured Docker Compose for application startup and service management.
- Connected the containerized application to Ollama running on the host machine.
- Published the Docker image to Docker Hub for distribution.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend / UI | Streamlit, HTML, CSS |
| Programming | Python |
| RAG Framework | LangChain |
| LLM Runtime | Ollama |
| Language Model | Qwen 2.5 (1.5B) |
| Embeddings | Hugging Face, all-MiniLM-L6-v2 |
| Vector Database | ChromaDB |
| Document Processing | PyMuPDF, python-docx |
| Containerization | Docker, Docker Compose |

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/SumitMathpal/AI_Smart_Class.git
cd AI_Smart_Class
```

### 2. Install Dependencies

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Install the required packages:

```bash
pip install -r requirements.txt
```

### 3. Install and Configure Ollama

Install Ollama from:

https://ollama.com/

Download the configured model:

```bash
ollama pull qwen2.5:1.5b
```

Make sure Ollama is running before starting the application.

### 4. Run the Application

```bash
streamlit run app.py
```

Open the application:

```text
http://localhost:8501
```

---

## 🐳 Run with Docker

Docker and Docker Compose can be used to run the application in a container.

### 1. Pull the Docker Image

```bash
docker pull sumitmathpal/ai-smart-classroom:v1
```

### 2. Start Ollama on the Host Machine

Install Ollama and download the required model:

```bash
ollama pull qwen2.5:1.5b
```

Ensure the Ollama service is accessible to the Docker container.

### 3. Run the Container

```bash
docker run -d -p 8501:8501 \
  -e OLLAMA_HOST=http://host.docker.internal:11434 \
  sumitmathpal/ai-smart-classroom:v1
```

Open:

```text
http://localhost:8501
```

**Note:** Ollama and the required model run separately from the application container. The Docker image contains the Streamlit application, not the Ollama model itself.

---

## 📂 Project Structure

```text
AI_Smart_Class/
│
├── app.py
├── create_database.py
├── main.py
├── rag_architecture.png
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
│
├── Document_loaders/
├── .streamlit/
└── Chroma_db_hf/
```

---

## 🔮 Future Improvements

- Improve retrieval accuracy and response evaluation.
- Add support for more document formats.
- Optimize embedding and retrieval performance for larger textbooks.
- Deploy the application to a cloud hosting platform.
- Add persistent user accounts and learning progress tracking.

---

### 🎒 "No talking, keep your eyes on your own paper, and let's get studying!"