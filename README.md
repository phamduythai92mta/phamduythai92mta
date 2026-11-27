<div align="center">

# Hi, I'm David (`phamduythai92mta`) 👋

**AI & Software Engineer · Python · Computer Vision · Desktop & Web Applications**

Building practical, high-performance AI applications that bridge computer vision models and polished end-user software.

[![GitHub](https://img.shields.io/badge/GitHub-phamduythai92mta-181717?style=flat&logo=github)](https://github.com/phamduythai92mta)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![ONNX Runtime](https://img.shields.io/badge/Inference-ONNX%20Runtime-10B981?style=flat)](https://onnxruntime.ai/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

</div>

---

### About Me

- **Focus:** Applied Computer Vision, Offline AI Inference, Python Backend Architecture, and Cross-Format Desktop Applications.
- **Engineering Mindset:** I prioritize clean architecture, minimal runtime footprint, offline reliability, and intuitive UI/UX — turning raw ML models into ready-to-run software products.

---

### Featured Project

#### [PersonVision AI — Offline Video Person Detector](https://github.com/phamduythai92mta/PersonVisionAI)
> A portable Windows desktop application powered by **YOLO11n ONNX**, **ONNX Runtime**, **FastAPI**, and **Edge WebView2** for automated human detection across video archives.

- **Key Capabilities:**
  - Scans local folders recursively across `.mp4`, `.avi`, `.mov`, `.mkv`, `.wmv`, `.webm`, and more on standard CPU hardware.
  - Captures annotated full-frame snapshots + primary person close-up crops and records exact timestamps in portable **SQLite (`WAL`)** storage.
  - Built-in theater video player with **click-to-seek detection timeline markers**, HTTP `206` byte-range streaming, and automatic FFmpeg H.264 transcode caching for legacy formats.
  - Packaged into a zero-dependency **~147 MB Windows Portable distribution** (`PersonVisionAI_Portable.zip`) via PyInstaller ([Latest Release v1.0.0](https://github.com/phamduythai92mta/PersonVisionAI/releases/tag/v1.0.0)).

---

### Core Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **AI & Computer Vision** | YOLO11, ONNX Runtime, OpenCV, Pillow, NumPy |
| **Backend & Data** | Python 3.11, FastAPI, Uvicorn, SQLite (`WAL`), FFmpeg |
| **Desktop & Frontend** | PyWebView (Edge WebView2), HTML5, CSS3, Vanilla JavaScript |
| **Packaging & Tooling** | PyInstaller, `uv`, Git, GitHub CLI |

---

### Engineering Principles

- **Lightweight Delivery:** Prefer ONNX Runtime over heavy training frameworks in production binaries when targeting CPU portability.
- **Resilient Media Handling:** Combine byte-range streaming with transparent on-demand transcoding so users never hit codec walls.
- **Portable by Design:** Keep state, snapshots, and caches self-contained so applications travel cleanly across machines.
