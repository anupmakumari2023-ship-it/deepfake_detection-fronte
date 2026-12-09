# 🖥️ AI Deepfake Detection System — Web Client

[![Next.js](https://img.shields.io/badge/Next.js-14.0-black?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18.2-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS_3.4-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat&logo=vercel&logoColor=white)](https://deepfake-detection-frontend.vercel.app/)
[![Backend API](https://img.shields.io/badge/Backend-deepfake__detection--backend-blue)](https://github.com/anupmakumari2023-ship-it/deepfake_detection-backend)

> **Live Demo:** [deepfake-detection-frontend.vercel.app](https://deepfake-detection-frontend.vercel.app/)  
> A modern, responsive Next.js 14 web application providing drag-and-drop media ingestion, real-time confidence visualizations, and interactive Grad-CAM explainability heatmaps for deepfake forensics.

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture & Data Flow](#-system-architecture--data-flow)
- [Folder Structure](#-folder-structure)
- [Installation & Local Setup](#-installation--local-setup)
- [Running the Application](#-running-the-application)
- [Environment Configuration](#-environment-configuration)
- [Supported Formats & Validation](#-supported-formats--validation)
- [Author & Contact](#-author--contact)

---

## 🌟 Overview

The **Deepfake Detection Frontend** provides an intuitive, high-performance interface for forensic media examination. Designed with Next.js 14 App Router and Tailwind CSS, it allows users to drag-and-drop face imagery, initiates asynchronous multipart analysis against the backend inference API, and renders granular forensic breakdowns including real/fake probability distributions and overlayable Grad-CAM decision heatmaps.

---

## 🚀 Key Features

- **Drag & Drop Media Ingestion:** Interactive upload zone with automatic validation for file format (`PNG`, `JPG`, `JPEG`, `WEBP`) and maximum size constraints (16MB).
- **Instant Client-Side Preview:** Instant FileReader preview rendering before dispatching to backend.
- **Dynamic Result Dashboard:**
  - Real vs. Fake probability meters with high/medium/low confidence color-coding.
  - Interactive Grad-CAM heatmap visualization toggle.
  - Detailed forensic report text breakdown.
  - One-click JSON diagnostic report download.
  - Web Share API integration.
- **Responsive & Accessible Design:** Glassmorphism UI with full mobile, tablet, and desktop viewport responsiveness.

---

## 💻 Technology Stack

- **Framework:** Next.js 14 (App Router)
- **Library:** React 18
- **Language:** TypeScript
- **Styling:** Tailwind CSS, PostCSS, Lucide React Icons
- **Upload Engine:** `react-dropzone`
- **HTTP Client:** Native `fetch` with FormData multipart streaming

---

## 🏗️ System Architecture & Data Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as Investigator / Reviewer
    participant UI as Next.js Client (UploadForm)
    participant API as Flask Backend (/predict)
    participant Modal as ResultDisplay Component

    User->>UI: Drops face portrait (PNG/JPG)
    UI->>UI: Validates format & file size (<16MB)
    UI-->>User: Renders client-side instant preview
    User->>UI: Clicks "Analyze Image"
    UI->>API: POST /predict (Multipart FormData)
    API-->>UI: Returns JSON (Prediction, Confidence, Probabilities, Grad-CAM Base64)
    UI->>Modal: Renders ResultDisplay
    User->>Modal: Toggles "Grad-CAM Heatmap" overlay
    Modal-->>User: Displays activation heatmap over original portrait
```

---

## 📂 Folder Structure

```
deepfake_detection-frontend/
├── public/                     # Static assets, icons, and favicons
├── src/
│   ├── app/
│   │   ├── favicon.ico
│   │   ├── globals.css         # Global Tailwind directives & glassmorphism utilities
│   │   ├── layout.tsx          # Master layout with Navbar & Footer
│   │   └── page.tsx            # Main application coordinator
│   └── components/
│       ├── Navbar.tsx          # Brand header with status indicators
│       ├── UploadForm.tsx      # Dropzone handler, size check, & API dispatch
│       └── ResultDisplay.tsx   # Authenticity meters, Grad-CAM viewer, & JSON exporter
├── .env.example                # Environment configuration template
├── .gitignore                  # Git exclusions for node_modules and .next builds
├── next.config.js              # Next.js compiler settings
├── package.json                # Project dependencies & scripts
├── tailwind.config.js          # Tailwind styling tokens
├── tsconfig.json               # TypeScript configuration
└── README.md                   # Project documentation
```

---

## 🛠️ Installation & Local Setup

### Prerequisites
- Node.js 18.0.0 or higher
- npm or yarn

### 1. Clone the Repository
```bash
git clone https://github.com/anupmakumari2023-ship-it/deepfake_detection-fronte.git
cd deepfake_detection-fronte
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment
```bash
cp .env.example .env.local
```
Set `NEXT_PUBLIC_API_URL` to point to your running backend (defaults to `http://localhost:5000` if omitted).

---

## ▶️ Running the Application

### Development Server:
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build:
```bash
npm run build
npm run start
```

---

## 📋 Supported Formats & Validation

| Parameter | Constraint |
|---|---|
| **Supported Image Types** | `.png`, `.jpg`, `.jpeg`, `.webp` |
| **Maximum File Size** | 16 MB |
| **Input Channels** | 3-Channel RGB |
| **Model Ingestion Size** | Auto-resized to $224 \times 224$ pixels |

---

## 👩‍💻 Author & Contact

**Anupma Kumari**  
*B.Tech Computer Science and Business Systems, Vellore Institute of Technology (VIT)*  
- **GitHub:** [@anupmakumari2023-ship-it](https://github.com/anupmakumari2023-ship-it)  
- **Backend API Repo:** [deepfake_detection-backend](https://github.com/anupmakumari2023-ship-it/deepfake_detection-backend)  
- **Email:** [kanupma93@gmail.com](mailto:kanupma93@gmail.com)
