
---

# ✅ **Wiki Page 4 — Fusion Core**

**Title:** `Fusion-Core`

```md
# Fusion Core (omega_fusion_core)

The Fusion Core represents the **cognitive model** of CanonForge Omega.

It describes the moment using:

- **Domain** — context of action  
- **StateKind** — cognitive, somatic, system  
- **RoleKind** — how the actor is operating  
- **Channel** — source of the action  
- **Tags** — semantic markers  
- **Payload** — arbitrary data for interpretation  

Everything funnels into the **OmegaPacket**, the atom of meaning.

---

## OmegaPacket

Defined in `core/model.py`:

```python
@dataclass
class OmegaPacket:
    timestamp: datetime | None
    domain: Domain
    state: StateKind
    role: RoleKind
    channel: Channel
    tags: List[str] = field(default_factory=list)
    payload: Dict[str, Any] = field(default_factory=dict)
