
---

# ✅ **Wiki Page 7 — API Endpoints**

**Title:** `API-Endpoints`

```md
# API Endpoints (FastAPI Backend)

The Electron console communicates with the backend through these endpoints.

---

## GET /api/status

Returns:

- TIC  
- Universal Moment  
- Coherence  
- Regime  
- 144D state  
- Ω188 overlay summary  
- Latest Omega events  

---

## GET /api/patterns

Lists available MacroSequences.

Example:

```json
[
  {"id": "S_MORNING", "name": "Morning Reset", "tags": ["daily", "focus"]}
]


GET /api/events

Returns recent Omega events captured by EventQueue.

POST /api/run-pattern

Payload:

{
  "id": "S_MORNING",
  "speed": 1.0,
  "loop_repeats": 1
}


Triggers pattern execution through:

SequenceStore

MacroPlayer

MacroExecutor

HostMuscles

Returns status message.

