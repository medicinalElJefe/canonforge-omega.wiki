
---

# ✅ **Wiki Page 5 — 144D Core & Ω188 Overlay**

**Title:** `144D-Core-and-188-Overlay`

```md
# Ω144D Coherence Engine & Ω188 Overlay

This engine models the **stability** of a moment using a 12×12 → 144D symmetry matrix.

The system produces:

- A 144D updated state vector  
- A coherence score (0.0–1.0)  
- A regime classification  
- An Ω188 overlay for analytics and decision-making  

---

## DSSEngine (Deep System Symmetry)

Located in `dss_engine.py`.

Steps:

1. Reshape 144D vector into 12×12 grid  
2. Compute row and column means  
3. Apply coupling + damping  
4. Flatten back to 144D  
5. Calculate variance and coherence  

Regime:

- `COHERENT` — stable, aligned  
- `STABILIZING` — trending toward order  
- `DRIFT` — misalignment emerging  
- `CHAOTIC` — high volatility  

---

## EventQueue

Stores recent Omega events:

- coherence  
- variance  
- max absolute value  
- time step  

Useful for trend analysis.

---

## CoreBus

Merges internal state with external inputs.

---

## SubverseCore (Ω188 Overlay)

Builds the composite 188-state representation:

- **144 base nodes**  
- **12 domains (rows)**  
- **12 axes (columns)**  
- **20 global metrics** (coherence, drift, TIC-weighted scores, volatility, etc.)

---

## Diagram

```mermaid
graph TD

    subgraph Grid["12 x 12 Grid (144 Base Nodes)"]
        G1["State[1..144]"]
    end

    subgraph Domains["12 Domain Aggregates (Rows)"]
        D1["D1"]
        D2["D2"]
        D3["..."]
        D12["D12"]
    end

    subgraph Axes["12 Axis Aggregates (Columns)"]
        A1["A1"]
        A2["A2"]
        A3["..."]
        A12["A12"]
    end

    subgraph Globals["20 Global Metrics"]
        GCoh["Coherence"]
        GVar["Variance"]
        GMax["Max Magnitude"]
        GReg["Regime"]
        GT["TIC Truth"]
        GI["TIC Integrity"]
        GC["TIC Courage"]
        GDom["Domain Spread"]
        GAxis["Axis Spread"]
        GEng["Energy Level"]
        GDrift["Drift Index"]
        GPatt["Pattern Alignment"]
        GNoise["Noise-to-Signal"]
        GRec["Recovery Potential"]
        GVol["Volatility"]
        GExtra["Other Globals"]
    end

    Grid --> Domains
    Grid --> Axes
    Grid --> Globals
    Domains --> Globals
    Axes --> Globals
