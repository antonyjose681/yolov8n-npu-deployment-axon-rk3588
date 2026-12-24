# NPU-Accelerated Real-Time YOLOv8n Object Detection on Vicharak AXON

**Author:** Antony Jose ([github.com/antonyjose681](https://github.com/antonyjose681) · [Portfolio](https://antonyjose681.github.io))  
**Target Platform:** Vicharak AXON AIoT SBC — Rockchip RK3588 (Quad A76 + Quad A55 | 6-TOPS NPU)  
**Presentation Theme:** Silicon Cobalt & Electric Teal *(12-Slide Technical Architecture & Evaluation Case Study)*

> End-to-end edge AI compilation and deployment of Ultralytics YOLOv8n into an INT8 640×640 RKNN binary for the Rockchip RK3588 3-core 6-TOPS NPU, offloading live RTSP camera detection from the ARM CPU.

---

## View Technical Presentation (12 Slides)

- **[Open 12-Slide Technical Case Study Directly in Browser (PDF)](https://github.com/antonyjose681/yolov8n-npu-deployment-axon-rk3588/blob/main/ANTONY_YOLOv8n_AXON_NPU_RK3588_Portfolio.pdf)** *(Recommended for instant recruiter & interviewer review)*
- **[Download Editable PowerPoint Presentation (PPTX)](https://github.com/antonyjose681/yolov8n-npu-deployment-axon-rk3588/raw/main/ANTONY_YOLOv8n_AXON_NPU_RK3588_Portfolio.pptx)** *(Includes timed speaking notes & technical interview Q&A on every slide)*

*Note: This repository publishes the technical case-study presentation deck only (no source code or raw datasets are hosted here).*

---

## Key Verified Project Highlights

| Metric / Outcome | Verified Technical Scope |
|---|---|
| **6 TOPS NPU** | 3-Core Rockchip RK3588 (2 TOPS / Core) |
| **INT8 640×640** | Compiled `modified_yolov8n_640x640.rknn` |
| **Head Stripped** | Dynamic NMS Offloaded to ARM CPU |
| **Live RTSP** | Real-Time IP Camera Video Analytics |

### Architectural Decision Summary
> Key Architectural Decision: Stripping dynamic DFL/NMS layers before ONNX export unlocks 100% static INT8 execution across the RK3588 3-Core NPU while keeping sensitive coordinate decoding accurate in FP32 on the ARM CPU.

---

## Hardware & Software Components

### Hardware & Edge Compute
- **Edge AIoT Board:** Vicharak AXON Single-Board Computer powered by Rockchip RK3588 SoC.
- **Neural Accelerator:** 3rd-Gen 3-Core NPU — **6 TOPS aggregate** (2 TOPS/core), shared memory, INT4–FP16.
- **Heterogeneous CPU:** Octa-core ARM (Quad Cortex-A76 performance + Quad Cortex-A55 efficiency cores).
- **Video & Storage:** Live IP Camera (RTSP Ethernet stream) + local SSD / MicroSD storage.

### Software Frameworks, SDKs & Protocols
- **Model & Graph:** PyTorch, Ultralytics YOLOv8n (`.pt`, 80 COCO classes), Modified ONNX (head stripped).
- **Cross-Compilation:** Rockchip **RKNN-Toolkit2** on x86_64 Linux host (INT8 quantization & calibration).
- **Edge Inference Runtime:** **RKNN-Toolkit-Lite2 (`rknnlite`)** C++ / Python runtime on AXON Linux.
- **Video Analytics:** Live RTSP decoding, `640×640` resizing, CPU anchor-free DFL box decode & IoU NMS.

---

## ATS Technical Skills & Keywords

`Edge AI Deployment` · `NPU Acceleration` · `Rockchip RK3588 (6 TOPS)` · `Vicharak AXON SBC` · `YOLOv8n Object Detection` · `ONNX Graph Optimization` · `RKNN-Toolkit2` · `RKNN-Toolkit-Lite2` · `INT8 Quantization` · `Heterogeneous Compute` · `Embedded Linux ARM64` · `RTSP Live Video Analytics` · `Computer Vision` · `C++ / Python Runtime` · `Anchor-Free NMS` · `Model Cross-Compilation`

---

### Presentation Contents (12 Slides)
1. Executive Project Overview & Key Metrics
2. Problem Statement & Engineering Motivation
3. Project Objectives, Outputs & Industry Applications
4. Dataset Architecture & Preprocessing Pipeline
5. Proposed End-to-End System Architecture & Data Flow
6. Model Architecture & Algorithmic Working Principle
7. Explainable Architectural & Baseline Comparison Matrix
8. Hardware Components, Software Stack & ATS Skills Matrix
9. Implementation, Hyperparameters & Deployment Methodology
10. Experimental Results & Empirical Performance Evaluation
11. Engineering Challenges, Solutions & Antony's Individual Contributions
12. Conclusion, Production Roadmap & Q&A
