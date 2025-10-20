# 🧠 Offline LLM Stack — LocalAI + AnythingLLM

This project provides a **fully offline environment** to run open-source Large Language Models (LLMs) using Docker containers.  
It combines **LocalAI** for model inference and **AnythingLLM** as a beautiful web interface for chat, document Q&A, and embeddings — all running locally on your Linux machine without internet access.

---

## ⚙️ Components

### 🧩 1. LocalAI
- A lightweight, open-source alternative to OpenAI API that runs GGUF models (like **LLaMA 3**, **Mistral**, etc.) locally.
- Provides a compatible `/v1` API endpoint for AnythingLLM or other AI tools.
- No GPU or cloud required.

**Docker Image:**  
[`uzairqaiser5/localai-custom`](https://hub.docker.com/r/uzairqaiser5/localai-custom)

---

### 💬 2. AnythingLLM
- A web-based interface that connects to LocalAI and lets you chat with your offline LLM.
- Supports document uploads, embeddings, and API integrations.
- Runs entirely on your local network — ideal for air-gapped or secure environments.

**Docker Image:**  
[`uzairqaiser5/anythingllm-custom`](https://hub.docker.com/r/uzairqaiser5/anythingllm-custom)

---

## 📁 Directory Structure

Below is the recommended directory layout before running your stack:

offline-llm-stack/
│
├── docker-compose.yml
├── models/
│ └── (Place your downloaded GGUF model files here)
│
├── anythingllm_storage/
│ └── (App storage — auto created by container)
│
└── README.md


> ⚠️ **Note:**  
> The `models/` directory must contain at least one `.gguf` model (e.g., `llama-3-8b.gguf`).

---

## 🚀 Usage Instructions

### 1️⃣ Install Docker & Docker Compose
Make sure Docker is installed and running on your system.  
On Ubuntu/Debian:
```bash
sudo apt update
sudo apt install docker.io docker-compose -y

## 🚀  Create Project Folder
mkdir offline-llm-stack
cd offline-llm-stack


## Create the Docker Compose File
version: "3.8"

services:
  localai:
    image: uzairqaiser5/localai-custom:latest
    container_name: localai
    ports:
      - "8080:8080"
    volumes:
      - ./models:/models
    environment:
      - MODELS_PATH=/models
      - MODEL_NAME=llama3
      - THREADS=4
      - CONTEXT_SIZE=2048
      - LOCALAI_UI=false
    restart: unless-stopped

  anythingllm:
    image: uzairqaiser5/anythingllm-custom:latest
    container_name: anythingllm
    ports:
      - "3001:3001"
    environment:
      - OPENAI_API_KEY=sk-local-fake
      - USE_SERVER_API=true
      - CUSTOM_OPENAI_API_HOST=http://localai:8080/v1
      - STORAGE_DIR=/app/storage
    volumes:
      - ./anythingllm_storage:/app/storage
    depends_on:
      - localai
    restart: unless-stopped

## Download a GGUF Model
You need to download any compatible GGUF model and place it in the models/ directory.

Example (LLaMA 3 8B model):

cd models
wget https://huggingface.co/bartowski/Meta-Llama-3-8B-GGUF/resolve/main/Meta-Llama-3-8B.Q5_K_M.gguf

##  Start the Stack
docker-compose pull
docker-compose up -d

This will:

Pull both containers from Docker Hub

Start LocalAI on port 8080

Start AnythingLLM on port 3001

##  Access the Applications

Once running, open your browser and visit:

AnythingLLM UI: http://localhost:3001

LocalAI API Endpoint: http://localhost:8080/v1

## Notes
This stack runs entirely offline, suitable for secure or air-gapped networks.

Ensure you have enough RAM and disk space (models can be large).

For optimal performance, use models in Q4_K_M or Q5_K_M quantization..

Author

Uzair Qaiser
Cloud & DevOps Engineer

🐋 Docker Hub: uzairqaiser5

💻 GitHub: uzairqaiser5