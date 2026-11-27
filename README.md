<div align="center">

# David (`phamduythai92mta`)

### AI Engineer · RAG Systems · Python Automation · Applied Computer Vision

*Engineering end-to-end AI and automation solutions — from Retrieval-Augmented Generation (RAG) and Python workflow scripting to low-latency edge computer vision.*

[![GitHub](https://img.shields.io/badge/GitHub-phamduythai92mta-181717?style=flat&logo=github)](https://github.com/phamduythai92mta)
[![Python](https://img.shields.io/badge/Python-3.11%20Scripting%20%26%20Automation-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![RAG](https://img.shields.io/badge/AI-RAG%20%26%20LLM%20Pipelines-8B5CF6?style=flat)](https://github.com/phamduythai92mta)
[![ONNX Runtime](https://img.shields.io/badge/Inference-YOLO11%20%7C%20ONNX%20Runtime-10B981?style=flat)](https://onnxruntime.ai/)
[![FastAPI](https://img.shields.io/badge/Serving-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

</div>

---

### AI & Automation Focus

- **Retrieval-Augmented Generation (RAG) & LLM Workflows:** Building grounded Q&A and knowledge retrieval pipelines — document parsing & chunking, dense/hybrid vector search, context reranking, and deterministic prompt orchestration.
- **Python Scripting & Process Automation:** Writing clean, fault-tolerant Python scripts, CLI utilities, scheduled batch jobs, API/data pipelines, and media automation workflows that eliminate repetitive manual work.
- **Applied Computer Vision & Edge Inference:** Designing object detection pipelines, PyTorch-to-ONNX graph export & optimization, multi-threaded CPU execution, NMS post-processing, and temporal event clustering.
- **Model Productization & Serving:** Turning ML models and automation scripts into lean REST services (`FastAPI`) and zero-dependency desktop tools packaged for effortless cross-machine deployment.

---

### Featured Project

#### [PersonVision AI — Offline Video Person Detection Engine](https://github.com/phamduythai92mta/PersonVisionAI)
> Production-packaged Windows desktop application running **YOLO11n ONNX** on **ONNX Runtime** to automate human detection across large video archives with persistent history and instant timestamp playback.

**Architecture & Engineering Highlights:**
- **Lean CPU Inference:** Exported `YOLO11n` (`640×640`, opset 17, simplified) to a **10.2 MB** `.onnx` model executed via `ONNXRuntime` (`ORT_ENABLE_ALL`, `CPUExecutionProvider`), avoiding ~2 GB PyTorch runtime overhead and keeping the compressed standalone Windows bundle at **~147 MB** ([Release v1.0.0](https://github.com/phamduythai92mta/PersonVisionAI/releases/tag/v1.0.0)).
- **Automated Video Pipeline:** Adaptive frame sampling (`grab` vs. keyframe seek), filename-based duplicate skip against scan history, cross-class suppression + OpenCV `NMSBoxes`, and temporal event clustering to capture peak-confidence annotated snapshots and person close-ups.
- **Serving & Playback Stack:** Local `FastAPI` + `Uvicorn` backend with SQLite (`WAL`) portable storage, HTTP `206 Partial Content` range streaming, automated `FFmpeg` H.264 transcoding cache, and an Edge WebView2 UI.

---

### Technical Stack

| Domain | Technologies & Capabilities |
| :--- | :--- |
| **RAG & LLM Engineering** | Retrieval-Augmented Generation (RAG), Document Chunking, Embeddings, Vector Search, Hybrid Retrieval, Prompt & Workflow Orchestration |
| **Python Scripting & Automation** | Python 3.11, Batch & File Pipelines, CLI Tooling, REST API Integration, FFmpeg Media Automation, PowerShell Scripting |
| **Computer Vision & Inference** | YOLO11, ONNX, ONNX Runtime (`CPUExecutionProvider`), PyTorch, OpenCV, NumPy, Pillow |
| **Backend, Data & Packaging** | FastAPI, Uvicorn, Pydantic, SQLite (`WAL`), PyWebView (Edge WebView2), PyInstaller, `uv`, Git |

---

### Engineering Principles

1. **Automate Repetitive Work:** Replace error-prone manual operations with idempotent Python scripts, deduplication checks, and resumable batch pipelines.
2. **Optimize Before Scaling:** Prioritize model representation (ONNX export, efficient retrieval/chunking, adaptive sampling) to deliver fast execution on everyday hardware.
3. **Production-Ready Delivery:** Ship complete, documented, portable systems — from inference and backend APIs to clean user interfaces.
