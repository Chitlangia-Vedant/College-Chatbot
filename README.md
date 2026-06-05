# SGSITS AI Academic Assistant

[![Python 3.13](https://img.shields.io/badge/Python-3.13-blue?style=for-the-badge&logo=python)](#)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green?style=for-the-badge&logo=fastapi)](#)
[![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-red?style=for-the-badge&logo=streamlit)](#)
[![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-black?style=for-the-badge)](#)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20Database-purple?style=for-the-badge)](#)

A fully local Retrieval-Augmented Generation chatbot that answers academic queries using institutional documents, FAQ files, and website content without relying on external API providers.

## Core Features

*   **Local Inference**: Generates responses using a local Llama 3.2 model via Ollama.
*   **Vector Search**: Retrieves context using Nomic embeddings and ChromaDB.
*   **Multi-Modal Ingestion**: Parses PDFs, CSVs, and scrapes live URLs via Selenium.
*   **Persistent Storage**: Maintains vector collections and uploaded files across system reboots.
*   **Source Attribution**: Provides the exact row or URL used to generate the final response.
*   **Response Caching**: Stores previous answers in a local SQLite database to accelerate duplicate queries.

## Output Verification

![SGSITS AI Chatbot Interface](Assets\Chatbot Interface.jpeg.jpeg)

The system parses natural language questions and grounds its answers strictly in the ingested institutional data. 

**Input:**
> "NIRF ranking of SGSITS?"

**Output:**
> "NIRF Ranking: SGSITS is ranked in the 201-300 band under the Engineering category by NIRF 2024 and holds the 4th position in Madhya Pradesh."
> 
> Sources:
> * https://www.sgsits.ac.in/?ref=sitesmm
> * sgsits_faqs.csv (Row 0)
> * sgsits_faqs.csv (Row 19)
> * sgsits_faqs.csv (Row 20)
> * sgsits_faqs.csv (Row 44)
> * sgsits_faqs.csv (Row 6)

## Hardware Requirements

Running local language models and vector databases requires specific system resources. The table below outlines the hardware necessary to run the Llama 3.2 model and ChromaDB pipeline.

| Specification | Minimum Requirements | Recommended Requirements |
| :--- | :--- | :--- |
| **Operating System** | Windows 10/11, macOS (Intel/Apple Silicon), Linux (Ubuntu 20.04+) | Windows 11, macOS (M1/M2/M3), Linux |
| **System RAM** | 8 GB | 16 GB |
| **GPU VRAM** | 4 GB (NVIDIA GTX 1650 / RTX 3050 Mobile) | 6 GB to 8 GB+ (NVIDIA RTX 3060, RTX 4060) or Apple Silicon Unified Memory |
| **Storage** | 10 GB SSD | 10 GB NVMe M.2 SSD |
| **Token Generation** | 15-25 tokens per second | 30-60+ tokens per second |

### Memory Allocation
*   **Llama 3.2 (3B)**: 2.5 GB VRAM/RAM (Quantized via Ollama).
*   **Nomic-Embed-Text**: 300 MB VRAM/RAM.
*   **ChromaDB & SQLite Cache**: 500 MB RAM.
*   **Selenium Scraper**: Up to 1 GB RAM dynamically during background execution.

## System Architecture

```mermaid
flowchart TD
    A[Admin Uploads PDFs / CSV / URLs] --> B[Chunking Pipeline]
    B --> C[Generate Embeddings]
    C --> D[Store in ChromaDB]

    E[User Query] --> F[Question Reformulation]
    F --> G[Retriever MMR Search]
    G --> H[Prompt Builder]
    H --> I[Llama 3.2 via Ollama]
    I --> J[Streaming Response]
    J --> K[Source Citations]
```

### Data Persistence

The system stores data locally to maintain state across application restarts.
*   **File Storage**: Uploaded documents map to `backend/data/uploads/`.
*   **Vector Storage**: Embedded data shards map to `backend/vectorstore/`.

Users do not need to re-ingest data after restarting the application. ChromaDB reloads the existing index into memory on boot.

## Installation

**1. Clone Repository**
```bash
git clone [https://github.com/Chitlangia-Vedant/College-Chatbot.git](https://github.com/Chitlangia-Vedant/College-Chatbot.git)
cd College-Chatbot
```

**2. Create Virtual Environment**
```bash
python -m venv venv

# Windows
.\venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

**3. Install Dependencies**
```bash
pip install -r requirements.txt
```

**4. Pull Local Models**
```bash
ollama pull llama3.2
ollama pull nomic-embed-text
```

**5. Configure Environment Variables**
Create a `.env` file in the root directory.
```text
ADMIN_API_KEY=your_secure_api_key_here
```

## Quick Start

The application requires four processes to run simultaneously. Open four separate terminal windows.

**Terminal 1: LLM Runtime**
```bash
ollama serve
```

**Terminal 2: Backend API**
```bash
cd backend
uvicorn app.main:app --reload
```
The API documentation is available at `http://127.0.0.1:8000/docs`.

**Terminal 3: User Interface**
```bash
cd frontend
streamlit run streamlit_app.py
```

**Terminal 4: Admin Dashboard**
```bash
cd frontend
streamlit run admin.py
```

## Administration and Ingestion

![SGSITS AI Admin Dashboard](Assets\Admin Dashboard.jpeg.jpeg)

The admin dashboard manages the institutional knowledge base. Authorized users use the interface to upload PDF documents, CSV files, and website URLs. The backend scrapes the URLs using Selenium, chunks the text, and stores the resulting embeddings in ChromaDB. All ingestion endpoints require the `ADMIN_API_KEY`.

## Project Structure

```text
College-Chatbot/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── core/
│   │   └── services/
│   ├── data/
│   │   └── uploads/        # Persistent file storage
│   └── vectorstore/        # Persistent ChromaDB storage
├── frontend/
│   ├── streamlit_app.py    # User interface
│   └── admin.py            # Ingestion dashboard
├── requirements.txt
└── README.md
```

## Contributing

The project accepts open-source contributions. Developers can submit pull requests to add features or refine the retrieval logic. Contributors must maintain local inference parity and follow standard Python coding conventions. 

1.  Fork the repository.
2.  Create a feature branch (`git checkout -b feature/NewFeature`).
3.  Commit changes (`git commit -m 'Add NewFeature'`).
4.  Push to the branch (`git push origin feature/NewFeature`).
5.  Open a Pull Request.
