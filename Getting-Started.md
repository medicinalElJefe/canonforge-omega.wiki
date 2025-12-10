# Getting Started

This guide helps you install and run the CanonForge Omega prototype locally.

---

## 1. Prerequisites

You will need:

- Python **3.10+**
- Node.js + npm (for Electron desktop console)
- Git (optional)
- macOS / Windows / Linux supported

---

## 2. Clone the Repository

```bash
git clone https://github.com/medicinalElJefe/canonforge-omega.git
cd canonforge-omega

## 3. Install Python Dependencies

pip install -e .

## 4. Run the Backend (FastAPI)

uvicorn api.app:app --reload

Backend now runs on:

http://127.0.0.1:8000/


/api/status — current Omega state

/api/events — rolling Omega events

/api/patterns — available patterns

/api/run-pattern — execute behavior/

## 5. Run the Desktop Console (Electron)

Open a second terminal:

cd desktop_ui/electron
npm install
npm start


You will see:

TIC panel

12×12 coherence grid

Pattern listing

Omega events stream

6. Run the 144D Engine Example
python examples/omega144_example.py


Example output:

1 0.95 COHERENT
2 0.93 COHERENT
3 0.90 STABILIZING


This confirms the Ω144D engine is functioning.


