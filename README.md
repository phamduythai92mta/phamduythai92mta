<div align="center">

# David (`phamduythai92mta`)

### AI Engineer · Applied Computer Vision & Production Inference Systems

*Designing end-to-end AI systems — bridging model optimization, low-latency CPU/edge inference, and production software delivery.*

[![GitHub](https://img.shields.io/badge/GitHub-phamduythai92mta-181717?style=flat&logo=github)](https://github.com/phamduythai92mta)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![ONNX Runtime](https://img.shields.io/badge/Inference-ONNX%20Runtime-10B981?style=flat)](https://onnxruntime.ai/)
[![YOLO](https://img.shields.io/badge/Vision-YOLO11%20%7C%20OpenCV-0EA5E9?style=flat)](https://docs.ultralytics.com/)
[![FastAPI](https://img.shields.io/badge/Serving-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

</div>

---

### AI Engineering Focus

- **Applied Computer Vision & Edge Inference:** Object detection pipelines, PyTorch-to-ONNX export with graph optimization, multi-threaded CPU execution, NMS post-processing, and temporal event clustering.
- **Model Productization:** Turning neural networks into lean, standalone, offline-capable software products without forcing end users to install CUDA, PyTorch, or heavy runtime dependencies.
- **Media & Video Analytics Pipelines:** Adaptive frame-stepping (`grab` vs. keyframe seek), byte-range HTTP streaming, and automated codec-aware transcoding for heterogeneous real-world video feeds.

---

### Featured AI Engineering Project

#### [PersonVision AI — Offline Video Person Detection Engine](https://github.com/phamduythai92mta/PersonVisionAI)
> Production-packaged Windows desktop application running **YOLO11n ONNX** on **ONNX Runtime** to index human appearances across large local video archives with instant timestamp playback.

**Architecture & Optimization Highlights:**
- **Lean Inference Footprint:** Exported `YOLO11n` (`640×640`, opset 17, simplified) to a **10.2 MB** `.onnx` model executed via `ONNXRuntime` (`ORT_ENABLE_ALL`, `CPUExecutionProvider`), avoiding ~2 GB PyTorch/Ultralytics runtime overhead and keeping the full standalone Windows distribution at **~147 MB** compressed ([Release v1.0.0](https://github.com/phamduythai92mta/PersonVisionAI/releases/tag/v1.0.0)).
- **Detection Pipeline:** Letterbox preprocessing via `cv2.dnn.blobFromImage`, class-0 (`person`) filtering with cross-class suppression against false positives, OpenCV C++ `NMSBoxes`, and temporal event grouping to store peak-confidence annotated snapshots + close-up person crops.
- **Serving & Playback Stack:** Local `FastAPI` + `Uvicorn` backend with SQLite (`WAL` mode) portable persistence, HTTP `206 Partial Content` range streaming, automatic `FFmpeg` H.264 transcode caching for legacy `.avi`/`.mkv`/HEVC streams, and an embedded Edge WebView2 UI.

---

### Technical Stack

| Layer | Tools & Frameworks |
| :--- | :--- |
| **Models & Inference** | YOLO11, ONNX, ONNX Runtime (`CPUExecutionProvider`), PyTorch (Export & Prototyping) |
| **Vision & Media Processing** | OpenCV, NumPy, Pillow, FFmpeg (`imageio-ffmpeg`) |
| **API Serving & Persistence** | Python 3.11, FastAPI, Uvicorn, Pydantic, SQLite (`WAL`) |
| **Client & Distribution** | PyWebView (Edge WebView2), HTML5/CSS3/JS, PyInstaller, `uv`, Git |

---

### Engineering Principles

1. **Inference Efficiency First:** Optimize model representation (ONNX export/simplification) and frame-sampling strategy before scaling hardware.
2. **Deterministic, Portable State:** Decouple data schemas and relative media artifacts from host paths so AI applications run reliably across air-gapped or migrated environments.
3. **End-to-End Ownership:** Build the complete pipeline from tensor post-processing to API streaming and responsive user inspection tools.
