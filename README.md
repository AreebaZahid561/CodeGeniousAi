# 🚀 CodeGenius AI – Multi-Agent Software Engineering Assistant

CodeGenius AI is a production-grade, AI-powered multi-agent system designed to accelerate the entire software development lifecycle. It integrates a high-performance **FastAPI** backend orchestrating intelligent **LangGraph** agents with a modern **React + Vite** frontend to deliver real-time, context-aware engineering assistance.

Powered by **Meta Llama 3** models via the ultra-fast **Groq API**, the system enables developers to generate, analyze, debug, and optimize code with sub-second latency and intelligent agentic workflows.

---

## 🌟 Key Features

*   **🤖 Multi-Agent Architecture**: Built with LangGraph to orchestrate specialized agents focusing on discrete engineering tasks (e.g., code generation, deep code analysis, intelligent debugging).
*   **⚡ Sub-Second Inference**: Harnesses Groq's high-speed LPU inference engine to stream LLaMA 3 responses instantly.
*   **🧠 Intelligent Reasoner**: Capable of tracing complex codebases, explaining control flows, and proposing robust refactoring patterns.
*   **🌐 Modern SPA Frontend**: Beautiful, responsive, React-based web dashboard designed with an intuitive developer interface.
*   **🐳 Containerized & Cloud-Ready**: Fully containerized using Docker and Docker Compose for effortless local spin-up or production orchestration.
*   **🔁 CI/CD Powered**: Equipped with GitHub Actions for automated building, linting, testing, and zero-touch continuous deployment to AWS EC2.

---


### **Backend**
*   **FastAPI**: Async API gateway for high-throughput, real-time responses.
*   **LangGraph & LangChain**: Handles stateful multi-agent workflows, state persistence, and tool invocation.
*   **SSE (Server-Sent Events)**: Streams agent thoughts and generated code live to the frontend.

### **Frontend**
*   **React (Vite)**: Fast, modern, responsive single-page application.
*   **Nginx**: Reverse proxy and production server for React static builds.

### **DevOps & Infrastructure**
*   **Docker & Docker Compose**: Simplifies deployment and orchestrates multi-container runtimes.
*   **GitHub Actions**: Powers automated CI/CD builds, Docker registry pushes, and deployment.
*   **AWS EC2**: Hosts the production backend and frontend in container environments.

---

## ⚙️ Quickstart & Local Setup

### **1. Prerequisites**
Ensure you have the following installed on your machine:
*   [Python 3.10+](https://www.python.org/downloads/)
*   [Node.js 18+](https://nodejs.org/)
*   [Docker & Docker Compose](https://www.docker.com/products/docker-desktop/) *(optional, for containerized execution)*

---

### **2. Backend Installation & Start**
1.  Navigate into the `backend` folder:
    ```bash
    cd backend
    ```
2.  Create and activate a virtual environment:
    ```bash
    python -m venv venv
    
    # On Windows:
    .\venv\Scripts\activate
    # On macOS/Linux:
    source venv/bin/activate
    ```
3.  Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```
4.  Configure your environment variables:
    *   Create a `.env` file from the example:
        ```bash
        cp .env.example .env
        ```
    *   Open `.env` and fill in your Groq API key:
        ```env
        GROQ_API_KEY=gsk_your_groq_api_key_here
        GROQ_MODEL=llama3-70b-8192
        APP_ENV=development
        CORS_ORIGINS=http://localhost:5173,http://localhost:3000
        ```
5.  Launch the FastAPI server:
    ```bash
    uvicorn main:app --reload --port 8000
    ```
    *   *The backend will be running at `http://localhost:8000`*
    *   *Interactive Swagger API documentation is available at `http://localhost:8000/docs`*

---

### **3. Frontend Installation & Start**
1.  Open a new terminal and navigate to the `frontend` folder:
    ```bash
    cd frontend
    ```
2.  Install packages:
    ```bash
    npm install
    ```
3.  Launch the Vite development server:
    ```bash
    npm run dev
    ```
    *   *The frontend application will be running live at `http://localhost:5173`*

---

## 🐳 Running with Docker Compose

Running the entire system inside Docker is simple and takes a single command:

1.  Copy the root `.env.example` to `.env` in the root project folder:
    ```bash
    cp .env.example .env
    ```
2.  Add your variables (`GROQ_API_KEY`, etc.) inside the root `.env` file.
3.  Start the multi-container environment:
    ```bash
    docker-compose up --build
    ```
4.  Once running:
    *   **Frontend Dashboard**: Access at `http://localhost`
    *   **Backend Server**: Access at `http://localhost/api` (or custom configured port)

---

## 🛰️ Continuous Integration & Deployment (CI/CD)

The repository comes pre-packaged with automatic CI/CD workflows under `.github/workflows/`:
1.  **Continuous Integration**: Automatically triggers on `push` and `pull_request` to verify builds and test backend and frontend codes.
2.  **Continuous Deployment**: Builds Docker images, pushes them to Docker Hub, and automatically SSHs into the target **AWS EC2** instance to pull the fresh images and trigger a zero-downtime container recreation using `docker-compose`.

---

## 📄 License
This project is licensed under the MIT License.
