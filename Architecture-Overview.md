
---

# ✅ **Wiki Page 3 — Architecture Overview**

**Title:** `Architecture-Overview`

```md
# Architecture Overview

CanonForge Omega consists of four interacting layers:

1. **Fusion Core** — understands who you are in the moment (Domain, Role, State, Channel, TIC).
2. **Ω144D Coherence Core** — determines how stable or unstable the system is using a 12×12 symmetry grid.
3. **Pattern OS** — determines what to do next using structured, executable behavioral sequences.
4. **Console UI (Electron)** — visualizes Omega state in real time.

---

## System Architecture Diagram

```mermaid
flowchart TD

    subgraph UI["Desktop UI (Electron)"]
        Console["CanonForge Omega Console"]
    end

    subgraph API["FastAPI Backend (api/app.py)"]
        Status["/api/status"]
        Patterns["/api/patterns"]
        Events["/api/events"]
        RunPattern["/api/run-pattern"]
    end

    subgraph Fusion["Omega Fusion Core"]
        Model["OmegaPacket / Domain / State / Role / Channel"]
        TIC["TICCalculator"]
        UM["UniversalMomentCalculator"]
        SeqStore["SequenceStore"]
        Macro["MacroPlayer + MacroExecutor"]
    end

    subgraph Core144["Omega 144D Core"]
        Bus["CoreBus"]
        DSS["DSSEngine (12x12 → 144D)"]
        EQ["EventQueue"]
        Subverse["SubverseCore (188 overlay)"]
    end

    UI --> API
    API --> Fusion
    API --> Core144
    Fusion --> Core144
    Core144 --> Fusion
    Core144 --> API
