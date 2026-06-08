<div align="center">

# 🧬 BlotQuant DLM v3.0

### **End-to-End, Hardware-Agnostic Deep Learning Pipeline for Reproducible Western Blot Quantification & Authenticity Forensics**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.10+-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-ResNet--50-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

**Eliminate laboratory subjectivity. Detect scientific duplication. Generate audit-ready protein quantification reports in seconds.**

[Key Features](#-key-features) • [System Architecture](#-system-architecture) • [User Flow](#-user-flow-sequence) • [Analysis Modules](#-the-deep-learning-pipeline-10-modules) • [Quick Start](#-quick-start-guide) • [UI/UX Aesthetics](#-ui-aesthetics)

---

</div>

## 📌 Problem & Context
Western blotting is a foundational molecular biology technique used to detect specific proteins in a sample. However, manual band selection and background subtraction introduction subjective biases, causing severe reproducibility issues. Furthermore, scientific paper duplication and digital image manipulations (e.g., band cloning, copy-paste adjustments) have become a growing challenge for academic journals and research institutions.

**BlotQuant DLM** solves both problems. It provides a standardized, fully automated quantitative densitometry pipeline alongside a multi-layered image forensics engine to verify the authenticity and integrity of raw laboratory blot images before publication.

---

## 🏗️ System Architecture

The platform runs a dual-branch pipeline processing images simultaneously through a **Deep Learning Authenticity Branch** (to catch cloning and adjustments) and a **Classical CV Densitometry Branch** (to calculate band intensities).

```mermaid
graph TB
    %% Ingestion
    Input[Raw Blot Image .png/.jpg] --> Ingest[Image Loader & Normalization]
    Ingest --> Preprocess[Grayscale Conversion & Bilateral Noise Filtering]
    
    %% Parallel Processing Branches
    Preprocess --> Forensics{Forensics Branch}
    Preprocess --> Densitometry{Densitometry Branch}
    
    %% Forensics Branch
    subgraph Forensics Engine
        Forensics --> F1[ResNet-50 Patch Forensics]
        Forensics --> F2[Error Level Analysis - ELA]
        Forensics --> F3[Fast Fourier Transform - FFT Spectral Noise]
        F1 -->|Clone Detection| F_Fuse[Forensic Score Aggregator]
        F2 -->|Compression Analysis| F_Fuse
        F3 -->|Periodic Pattern Analysis| F_Fuse
    end
    
    %% Densitometry Branch
    subgraph Densitometry Engine
        Densitometry --> D1[Adaptive Thresholding & Lane Segmentation]
        D1 --> D2[Local Background Intensity Subtraction]
        D2 --> D3[Pixel Intensity Integration - Volume/Area]
        D3 --> D4[Loading Evenness & Standard Deviation Check]
    end
    
    %% Score Fusion & Scoring Engine
    F_Fuse --> ScoreEngine[Weighted Composite Verdict Engine]
    D4 --> ScoreEngine
    
    %% Output & Presentation
    ScoreEngine --> OutputJSON[JSON Persistence Layer]
    OutputJSON --> Presentation[React + Vite Web Dashboard]
    Presentation --> UI1[Interactive Neon Gauges & Scorecards]
    Presentation --> UI2[Client-Side Auto-Generated PDF Reports]
    
    style Forensics Engine fill:#111827,stroke:#c084fc,stroke-width:2px,color:#fff
    style Densitometry Engine fill:#111827,stroke:#22d3ee,stroke-width:2px,color:#fff
    style ScoreEngine fill:#1e1b4b,stroke:#f43f5e,stroke-width:2px,color:#fff
```

---

## 🔄 User Flow Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Res as Lab Researcher
    participant UI as React UI (Vite Client)
    participant API as FastAPI Backend (Uvicorn)
    participant ML as ML / CV Model Pipeline
    participant DB as JSON Data Store

    Res->>UI: Uploads Western Blot Image (.png/.jpg)
    UI->>API: POST /api/analyze (Multipart Image Payload)
    API->>API: Decode image bytes & check resolution parameters
    
    par Forensic Verification
        API->>ML: Run ResNet-50 Patch Classifier & ELA
        ML-->>API: Return copy-move probability & compression mismatch map
    and Spectral Noise Check
        API->>ML: Run Fast Fourier Transform (FFT)
        ML-->>API: Return periodic grid editing flags (FFT spectrum)
    and Band Densitometry
        API->>ML: Apply Adaptive Thresholding & Pixel Integration
        ML-->>API: Return lane profiles, band coordinates & relative densities
    end
    
    API->>API: Compute 0-100% Composite Authenticity & Quality Verdict
    API->>DB: Write analysis record to local JSON database
    API-->>UI: Return 200 OK (JSON Payload with metric arrays)
    
    UI->>UI: Render glowing Gauges, Densitometry Curves & Heatmaps
    Res->>UI: Click "EXPORT REPORT"
    UI->>UI: Compile data & print client-side PDF Lab Report
    UI-->>Res: Download PDF file
```

---

## 🧪 The Deep Learning Pipeline (10 Modules)

The platform splits calculations into ten independent modules to ensure robust, peer-review-grade analytics:

| Analysis Module | Underlying Technology | Purpose & Mathematical Mechanism |
|-----------------|-----------------------|----------------------------------|
| **Band Detection** | OpenCV Adaptive Gaussian Thresholding | Automatically identifies lanes and segments separate protein bands based on localized contrast. |
| **Densitometry** | Integrated Optical Density (IOD) | Integrates pixel intensities within the segmented boundaries: $IOD = \sum (255 - I_{pixel})$ |
| **Authenticity** | Custom Fine-Tuned ResNet-50 | Classifies regions as authentic or digitally manipulated/cloned using deep feature maps. |
| **Patch Forensics** | Local Variance Mapping | Catches copy-paste band cloning by matching local texture gradients and structural similarities (SSIM). |
| **Spectral Noise** | Fast Fourier Transform (FFT) | Converts image to the frequency domain to identify periodic pattern anomalies typical of digital brush tools. |
| **SNR Engine** | Signal-to-Noise Ratio (RMS) | Computes background cleanliness to ensure low background noise: $SNR = \frac{\mu_{band}}{\sigma_{background}}$ |
| **Loading Evenness** | Horizontal Density Profiling | Maps control protein lanes (e.g., GAPDH, Beta-Actin) to check and adjust for loading inequalities. |
| **Band Sharpness** | Tenengrad Gradient Algorithm | Evaluates focus and resolution by calculating the sum of squared Sobel gradient magnitudes. |
| **Resolution Check** | Dimension Matrix Check | Detects heavily compressed or low-resolution images that fail publishable publication parameters. |
| **Verdict Engine** | Multi-Layer Weighted Scoring | Fuses forensic, densitometric, and quality scores into a final 0-100% confidence rating. |

---

## 🎨 UI Aesthetics
BlotQuant DLM features a **Premium 3D-Inspired Dark Theme** designed to feel like a scientific space-agency dashboard:
* **Harmony Palette:** Deep indigo background (`#0b0f19`), neon cyan accents (`#00e5ff`) for data flow, and glowing purple triggers (`#d500f9`) for forensic alerts.
* **Glassmorphism Panels:** Translucent background backdrops with a fine border (`backdrop-filter: blur(16px)`).
* **Dynamic Indicators:** Neon circular progress rings and interactive coordinate heatmaps.

---

## 🚀 Quick Start Guide

You don't need complex terminal commands to start BlotQuant. We provide an automated boot script for Windows.

### Prerequisites
* **Python 3.10+** (Added to your system environment variables `PATH`)
* **Node.js 18+** (Added to your system environment variables `PATH`)

### Running the Platform
Simply double-click the **`START.bat`** file in the root directory. 
This script will automatically:
1. Initialize a Python virtual environment and install backend requirements (`requirements.txt`).
2. Install frontend dependencies in the Vite directory.
3. Boot the asynchronous FastAPI backend on `http://localhost:8001`.
4. Boot the React development server and open your default browser.

> *Note: To terminate all processes and free the ports, simply close the command terminal window created by `START.bat`.*

---

## 📁 Repository Structure
```
BlotQuant-DLM/
├── START.bat                 # One-click Windows runner
├── start.py                  # Process supervisor
├── docker-compose.yml        # Container deployment config
├── backend/                  # FastAPI Application
│   ├── app/
│   │   ├── main.py           # API Entrypoint
│   │   ├── core/             # Forensic & Densitometry algorithms
│   │   └── models/           # Local JSON databases
│   └── requirements.txt
├── frontend/                 # React UI (Vite + Tailwind CSS)
│   ├── src/
│   │   ├── components/       # Glowing gauges, PDF generator, charts
│   │   └── App.tsx
│   └── package.json
└── ml_pipeline/              # Model training notebooks & weights
```
