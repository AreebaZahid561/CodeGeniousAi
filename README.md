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

This project is licensed under the MIT License.
