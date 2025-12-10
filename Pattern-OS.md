
---

# ✅ **Wiki Page 6 — Pattern OS**

**Title:** `Pattern-OS`

```md
# Pattern OS (Executable Behavioral Sequences)

The Pattern OS transforms intention into action.

Patterns are JSON-defined sequences stored in:


Each pattern includes:

- id  
- name  
- tags  
- steps (ordered action list)  

---

## Step Types

Examples:

```json
{
  "kind": "OPEN_APP",
  "payload": { "name": "Notion" },
  "delay": 1.2
}


```mermaid
flowchart LR

    SeqStore["SequenceStore"]
    MacroPlayer["MacroPlayer"]
    Executor["MacroExecutor"]
    Muscles["HostMuscles"]
    Fusion["Fusion Event Stream"]

    SeqStore --> MacroPlayer
    MacroPlayer --> Executor
    Executor --> Muscles
    MacroPlayer --> Fusion
```