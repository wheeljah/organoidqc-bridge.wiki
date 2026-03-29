Welcome to the organoidqc-bridge wiki!

# OrganoidQC Web

> **Browser-based organoid quality control tool**
> Pixel algorithm + OrganoID AI + real data comparison + PDF report — all in a single HTML file.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Installation & Setup](#installation--setup)
- [User Guide](#user-guide)
  - [1. Image Upload](#1-image-upload)
  - [2. Image Analysis (Pixel Algorithm)](#2-image-analysis-pixel-algorithm)
  - [3. OrganoID Bridge Connection](#3-organoId-bridge-connection)
  - [4. Real Data Comparison](#4-real-data-comparison)
  - [5. PDF Report Generation](#5-pdf-report-generation)
- [Data Format](#data-format)
- [Version History](#version-history)

---

## Overview

OrganoidQC Web is a single-file web app that analyzes organoid microscopy images directly in the browser to calculate QC (Quality Control) metrics. No server installation is required — simply open the HTML file to get started. Optionally connect to an OrganoID FastAPI server (Bridge) to run AI-based analysis alongside the pixel algorithm and compare results side by side.

**Supported Languages:** Korean / English (toggle in the top-right corner of the UI)

---

## Key Features

### 🔬 Image Analysis
| Feature | Description |
|---|---|
| **Pixel Algorithm** | Browser Canvas API-based. Instant analysis with no server required |
| **Single Organoid Detection** | Ellipse fitting to determine the position and size of the representative organoid |
| **Multi-Organoid Counting** | Brightness clustering to analyze total count and size distribution |
| **OrganoID AI (Bridge)** | Deep-learning-based analysis via local FastAPI server |
| **Algorithm Comparison** | Side-by-side comparison of pixel vs. OrganoID results with match rate |
| **Image Comparison Panel** | Visual comparison of detection results via side-by-side view or slider |

### 📊 QC Metrics
- **Size CV** — Coefficient of variation of organoid size (threshold: < 10%)
- **Viability** — Estimated viability (threshold: ≥ 70%)
- **Circularity** — Roundness score (threshold: ≥ 0.7)
- **Organoid Count** — Number of detected organoids (threshold: ≥ 1)
- **QC Score** — Composite score from the above metrics (0–100)

### 📂 Real Data Comparison
- **CSV Upload** — Upload your own experimental data as CSV and compare against current analysis results in a bar chart
- **Manual Entry** — Enter labels and values directly in the UI and accumulate records
- **Supabase Connection** — Pull reference data from a cloud DB for comparison

### 🌐 Image Sources
- Local file upload (drag & drop supported)
- Direct web URL input
- Built-in sample image (Intestine Organoid)

### 📄 PDF Report
- Instantly save QC results, comparison chart, and annotated analysis image as a PDF

---

## Installation & Setup

OrganoidQC Web requires **no installation.**

### Basic Usage (Pixel Algorithm Only)

1. Download the `OrganoidQC_vX.X.html` file from the latest release.
2. Open the file in a browser (Chrome / Firefox / Edge).
3. Upload an image and click the **🔬 Start Image Analysis** button.

> ⚠️ Safari may have limited Canvas API support. Chrome is recommended.

### OrganoID Bridge Connection (AI Analysis)

Run an OrganoID FastAPI server separately, then connect via Bridge URL to use AI analysis alongside the pixel algorithm.

```bash
# Example Bridge server setup (from the organoidqc-bridge/ directory)
cd organoidqc-bridge
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

Enter the server address in the **Bridge URL** field in the sidebar.

```
http://localhost:8000
```

When connected successfully, the status indicator turns 🟢 and the **Analyze with OrganoID** button becomes active.

> 🔒 **Security note (v5.2+):** Bridge URLs are restricted to `https://` or `localhost`. Internal network IPs (`10.x`, `192.168.x`, `172.16–31.x`) are blocked with a warning.

---

## User Guide

### 1. Image Upload

There are three ways to load an image.

**① File Upload**
- Click the upload area or drag and drop an image file.
- Supported formats: JPG, PNG, TIFF
- Maximum file size: **10MB** (v5.2+)

**② Web URL**
- Paste an image URL into the URL input field at the bottom of the sidebar and click **Load**.

**③ Sample Image**
- Click the sample button (Intestine Organoid) on screen to instantly test with the built-in image.

---

### 2. Image Analysis (Pixel Algorithm)

1. Select the tissue type from the **Organ Type** dropdown.
2. Enter the **Culture Days**.
3. Click the **🔬 Start Image Analysis** button.

Once analysis is complete, the following information is shown in the results area on the right:

- Annotated image (organoid outlines overlaid on the original)
- QC cards (Size CV / Viability / Circularity / Count / Score)
- OSI benchmark verdict table (PASS / FAIL)

---

### 3. OrganoID Bridge Connection

When a Bridge server is connected, **AI analysis runs automatically** alongside pixel analysis.

- After pixel analysis completes, the **Algorithm Performance Comparison** section is displayed.
- Organoid count, Size CV, and Circularity are compared side by side between OrganoID and the pixel algorithm.
- A match rate (Match %) and dominant algorithm verdict are shown.
- In the **Image Comparison Panel**, you can visually compare detection results from both algorithms using side-by-side or slider view.

---

### 4. Real Data Comparison

In the **Comparison Chart** section below the analysis results, you can compare against your own experimental data.

**① CSV Upload Tab**

Upload a CSV file to accumulate data locally. The CSV header must follow this exact format:

```
label,organ,size_cv,viability,marker_percent
```

Example:
```csv
label,organ,size_cv,viability,marker_percent
My Lab Day28,intestine,7.2,85,42
Ref Sample A,cortical,9.1,78,31
```

> **Download CSV Template:** Click the **Download CSV Template** button in the UI to get an empty file in the correct format.

**② Manual Entry Tab**

Enter a label, organ type, Size CV, Viability, and Marker % directly, then click **Add**. Data accumulates within the session.

**③ Supabase Tab**

Enter your Supabase project URL and Anon Key, then click **Connect** to automatically load reference data from the cloud DB.

Once data is loaded, select a comparison target from the **Reference** dropdown and click **Update Comparison Chart**.

---

### 5. PDF Report Generation

Click the **📄 Save PDF Report** button to automatically save a PDF containing:

- Annotated analysis image
- All QC card values
- OSI benchmark verdict table
- Pixel vs. reference comparison bar chart
- Analysis metadata (organ type, culture days, analysis mode)

---

## Data Format

### CSV Upload Spec

| Column | Type | Description | Example |
|---|---|---|---|
| `label` | string | Sample identifier | `My Lab Day28` |
| `organ` | string | Organ type | `intestine` / `liver` / `cortical` |
| `size_cv` | number | Size coefficient of variation (%) | `7.2` |
| `viability` | number | Viability estimate (%) | `85` |
| `marker_percent` | number | Marker expression rate (%) | `42` |

### Bridge API Response Spec (Reference)

```json
{
  "success": true,
  "result": {
    "analysis_mode": "organoID",
    "organoid_count": 12,
    "size_cv": 6.8,
    "mean_circularity": 0.83,
    "viability_proxy": 88,
    "qc_score": 91
  }
}
```

---

## Version History

| Version | Changes |
|---|---|
| **v5.3** | Added algorithm image comparison panel (side-by-side / slider), fixed bug where manual comparison table was not shown on initial load |
| **v5.2** | Security patches: XSS defense (H-1, H-2), Bridge double-call prevention (M-1), 10MB file size limit (M-2), SSRF blocking (M-3) |
| **v5.1** | Pixel algorithm improvements, enhanced multi-organoid counting |
| **v5.0** | OrganoID Bridge integration, algorithm comparison section added |
| **v3.9** | FastAPI Bridge scaffold, researcher manual modal added |
| **v3.7** | Local CSV upload, drag & drop support |

---

*OrganoidQC Web is a single-file browser app — no installation, no server required for pixel analysis.*
