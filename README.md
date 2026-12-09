# RAG Cloud — Intelligent Book Assistant

**A Retrieval-Augmented Generation (RAG) application powered by Gemini, ChromaDB, FastAPI, React, Docker and Kubernetes.**

---

## 1. Project Overview

RAG Cloud is an intelligent question-answering application that allows users to interact with a book through a conversational chatbot.

The application uses a Retrieval-Augmented Generation (RAG) architecture to retrieve relevant passages from a document and generate contextual answers using Google's Gemini models.

Instead of generating answers only from the language model's general knowledge, the system retrieves information from the indexed book and uses this information to formulate grounded responses with source references and page numbers.

The project also includes containerization with Docker and orchestration with Kubernetes through Minikube.

### Main objectives

- Build an intelligent chatbot capable of understanding questions about a book.
- Retrieve relevant information from a PDF document.
- Generate contextual answers using Gemini.
- Provide references to the original document and page numbers.
- Maintain conversational context across successive questions.
- Reduce hallucinations by grounding answers in retrieved information.
- Deploy the application using Docker and Kubernetes.
- Preserve documents and vector database data using persistent volumes.

---

## 2. Main Features

### Intelligent RAG chatbot

- PDF document processing.
- Text extraction and chunking.
- Vector embeddings generation.
- Semantic similarity search.
- Context-aware answer generation.
- Source citations and page references.
- Conversational history management.
- Handling of questions outside the document's scope.

### Retrieval system

The retrieval component uses ChromaDB to store and search document embeddings.

The current configuration includes:

| Parameter | Value |
|---|---|
| Vector database | ChromaDB |
| Collection | `book_gemini` |
| Embedding provider | Gemini |
| Embedding model | `gemini-embedding-001` |
| Top-K retrieval | 8 |
| Chunk size | 800 |
| Chunk overlap | 120 |
| Indexed chunks | 928 |

### User interface

The React frontend provides:

- Conversational chat interface.
- User and assistant messages.
- Source references.
- Conversation history.
- Responsive desktop and mobile layout.

---

## 3. Architecture

The application follows a modular architecture composed of four main layers.

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[FastAPI Backend]
    C --> D[Embedding Service]
    D --> E[ChromaDB Vector Store]
    E --> F[Relevant Document Chunks]
    F --> G[Gemini LLM]
    G --> H[Generated Answer with Sources]
    H --> B
```

### Architecture components

**Frontend — React**

Handles the user interface and communication with the backend API.

**Backend — FastAPI**

Manages requests, document retrieval, prompt construction and answer generation.

**Embedding Service — Gemini**

Converts user queries and document chunks into vector representations.

**Vector Database — ChromaDB**

Stores document embeddings and retrieves the most relevant passages.

**LLM — Gemini**

Generates answers based on the retrieved context.

---

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API |
| React | Frontend development |
| JavaScript / TypeScript | Frontend logic |
| ChromaDB | Vector database |
| Gemini API | Embeddings and text generation |
| Docker | Application containerization |
| Docker Compose | Local multi-container deployment |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| Git / GitHub | Version control and collaboration |

---

## 5. Project Structure

The main project components are organized as follows. Exact filenames may vary according to the current repository version.

```text
rag_book_cloud-deploiement_prj/
│
├── backend/
│   ├── app/
│   │   ├── embeddings.py
│   │   ├── vectorstore.py
│   │   └── ...
│   ├── data/
│   │   └── livre.pdf
│   ├── test_search.py
│   ├── requirements.txt
│   └── ...
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── styles.css
│   │   └── ...
│   ├── package.json
│   └── ...
│
├── k8s/
│   ├── Kubernetes deployment manifests
│   └── ...
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

## 6. Installation and Local Setup

### Prerequisites

Make sure the following tools are installed:

- Python 3.10 or later, compatible with the project dependencies.
- Node.js and npm.
- Docker Desktop.
- Git.
- A Google Gemini API key.

### Clone the repository

```bash
git clone https://github.com/Marwa-abid/rag_book_cloud-deploiement_prj.git
```

Navigate to the project directory:

```bash
cd rag_book_cloud-deploiement_prj
```

### Configure environment variables

Create the required environment configuration for the backend.

Example:

```env
GEMINI_API_KEY=your_gemini_api_key
COLLECTION_NAME=book_gemini
EMBEDDING_MODEL=gemini-embedding-001
```

Use the exact variable names expected by the backend configuration.

**Security:** Never publish real API keys or credentials in GitHub. Keep `.env` and other sensitive files excluded through `.gitignore`.

### Backend setup

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r backend/requirements.txt
```

Start the backend using the project's FastAPI entry point. For example, if the application entry point is `app.main:app`:

```bash
uvicorn app.main:app --reload --port 9501
```

The backend API is available at:

```text
http://localhost:9501
```

Health check:

```text
http://localhost:9501/api/health
```

### Frontend setup

Open another terminal:

```powershell
cd frontend
npm install
npm run dev
```

The frontend is available at:

```text
http://localhost:5173
```

Ensure that the frontend API configuration points to the running backend.

---

## 7. Docker Deployment

Docker is used to package the frontend and backend into independent containers.

### Start the application

From the project root:

```bash
docker compose up --build -d
```

### Check running containers

```bash
docker compose ps
```

### View backend logs

```bash
docker compose logs -f backend
```

### View frontend logs

```bash
docker compose logs -f frontend
```

### Stop the application

```bash
docker compose down
```

Docker Compose simplifies local deployment by managing the application's containers and their configuration.

---

## 8. Kubernetes Deployment with Minikube

The project is also deployed on Kubernetes using Minikube.

The Kubernetes deployment separates the frontend and backend into independent workloads.

### Kubernetes namespace

```text
rag-cloud
```

### Main Kubernetes resources

| Resource | Purpose |
|---|---|
| Backend Deployment | Runs the FastAPI application |
| Frontend Deployment | Runs the React application |
| Backend Service | Exposes the backend inside the cluster |
| Frontend Service | Exposes the frontend inside the cluster |
| book-pvc | Persistent storage for the PDF document |
| chroma-pvc | Persistent storage for ChromaDB |

### Start Minikube

```bash
minikube start
```

### Apply Kubernetes manifests

From the project root:

```bash
minikube kubectl -- apply -f k8s/ -n rag-cloud
```

This assumes the namespace already exists and the manifests are configured for it. If the namespace manifest is included, apply it first, then apply the remaining resources.

### Check deployments

```bash
minikube kubectl -- get deployments -n rag-cloud
```

### Check Pods

```bash
minikube kubectl -- get pods -n rag-cloud
```

### Check Services

```bash
minikube kubectl -- get services -n rag-cloud
```

### Check persistent volumes

```bash
minikube kubectl -- get pvc -n rag-cloud
```

Expected persistent volume claims:

| PVC | Capacity | Expected status |
|---|---:|---|
| book-pvc | 1 Gi | Bound |
| chroma-pvc | 2 Gi | Bound |

### Access the application

Forward the backend service:

```bash
minikube kubectl -- port-forward service/rag-cloud-backend 9501:9501 -n rag-cloud
```

Forward the frontend service in another terminal:

```bash
minikube kubectl -- port-forward service/rag-cloud-frontend 5173:5173 -n rag-cloud
```

Open the application:

```text
http://localhost:5173
```

Backend health check:

```text
http://localhost:9501/api/health
```

Keep both port-forward terminals running while accessing the application.

### Restart a deployment

Backend:

```bash
minikube kubectl -- rollout restart deployment/rag-cloud-backend -n rag-cloud
```

Frontend:

```bash
minikube kubectl -- rollout restart deployment/rag-cloud-frontend -n rag-cloud
```

Check rollout status:

```bash
minikube kubectl -- rollout status deployment/rag-cloud-backend -n rag-cloud
```

---

## 9. Testing and Evaluation

The application was tested through several functional scenarios.

### Functional tests

| Test | Objective |
|---|---|
| General questions | Verify document understanding |
| Section identification | Retrieve structured information |
| Conversational follow-up | Verify conversation context |
| Out-of-scope questions | Check refusal behavior |
| Specific passage retrieval | Verify page references |
| Ambiguous questions | Evaluate contextual interpretation |
| Missing information | Reduce unsupported answers |

### Retrieval evaluation

The backend includes a retrieval evaluation script:

```text
backend/test_search.py
```

It compares retrieval results for different values of K:

```python
for k in [4, 6, 8]:
    results = store.query(query_embedding, top_k=k)
```

The script displays:

- Retrieved document pages.
- Similarity scores.
- Extracted passages.

Run it from the backend environment using the project's Python import configuration:

```bash
python backend/test_search.py
```

The evaluation helps compare retrieval quality and understand the impact of the Top-K parameter.

### Backend health check

The health endpoint is:

```text
GET /api/health
```

The tested deployment returned:

```json
{
  "status": "ok",
  "chunks": 928,
  "provider": "gemini",
  "model": "gemini-3.5-flash-lite"
}
```

### Persistence test

The backend deployment was restarted using Kubernetes.

After the restart, the health endpoint continued to return:

- `status: ok`
- `chunks: 928`
- `provider: gemini`

This verified that the indexed data remained accessible after a backend Pod restart.

---

## 10. Data Persistence

Kubernetes PersistentVolumeClaims are used to preserve important application data.

**book-pvc**

Stores the source book PDF.

**chroma-pvc**

Stores ChromaDB data, including the vector database files.

The use of persistent volumes prevents application data from being tied exclusively to the lifecycle of an individual Pod.

---

## 11. Security Considerations

- Store API keys in environment variables or Kubernetes Secrets.
- Never commit real credentials to GitHub.
- Keep `.env` files excluded from version control.
- Avoid publishing database backups or sensitive local files.
- Restrict access to production credentials.
- Verify that Kubernetes manifests do not contain hardcoded secrets.

---

## 12. Future Improvements

Potential improvements include:

- Advanced retrieval evaluation.
- Hybrid search combining semantic and keyword retrieval.
- Reranking of retrieved passages.
- Improved handling of ambiguous questions.
- Automated backend and frontend tests.
- Monitoring and logging.
- Performance optimization.
- CI/CD automation.
- Deployment to a cloud Kubernetes environment.

---

## 13. Authors

**Project developed collaboratively by:**

- Zeineb Bouzerda
- Marwa Abid

Both contributors participated in the development and deployment of the RAG Cloud project.

---

## 14. Conclusion

RAG Cloud demonstrates the implementation of a complete Retrieval-Augmented Generation application, combining document processing, semantic retrieval, vector storage and large language models.

The project also demonstrates the use of modern deployment technologies through Docker and Kubernetes, with persistent storage and a modular frontend/backend architecture.

It provides a practical example of integrating Generative AI with cloud-native application deployment.

---

**Technologies:** Python · FastAPI · React · Gemini · ChromaDB · Docker · Kubernetes · Minikube
