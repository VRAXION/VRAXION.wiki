# Chapter 12 - Glossary

![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg) ![GUIDE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/guide.svg) ![NOTE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/note.svg)

**Stage:** Theory

Short definitions for terms used across the wiki. Each definition points to the canonical page where the term is used.

## Terms (alphabetical)

**Address (ptr_int)**  
A discrete coordinate in the stable keyspace, typically in `[0, L-1]`. See [[Chapter 03 - Static Keyspace and router_map]].

**Arc / hot arc**  
A contiguous region of addresses. A “hot arc” is an overloaded region selected deterministically for local refinement (migrate/split only that region). See [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1)).

**Artifacts (run bundle)**  
The files required to treat a run as evidence (e.g., `run_cmd.txt`, `env.json`, `metrics.json`, `summary.md`). See `## Evidence contract` on [[Home]] and [GPU Chapter 01](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1)).

**Bus / sketch (fixed-width interface)**  
A bounded global communication surface that compresses many contributors into a fixed-size representation. Collisions are the cost of compression. See [[Chapter 02 - Architecture Overview]] and [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1)).

**Coverage ceiling**  
If “one address → one expert id”, then `N > L` can waste capacity because some experts receive no addresses. See [[Chapter 03 - Static Keyspace and router_map]].

**E0–E5 (evidence level)**  
Internal shorthand for how much evidence exists for a claim: E0 (speculation) → E5 (widely replicated). See [[Hypotheses]].

**Fail gates (hard gates)**  
Explicit conditions that invalidate a run (OOM, NaN/Inf, step-time explosion, heartbeat stall, VRAM guard breach, etc.). See [GPU Chapter 01](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1)) and [[Chapter 09 - Evaluation (Measurement Doctrine)]].

**Key-move fraction**  
When membership changes, the fraction of keys/addresses whose assigned expert changes. Lower is better for stable semantics. See [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1)) and [[Chapter 03 - Static Keyspace and router_map]].

**`k` (experts per sample)**  
Active experts per sample/step. Early work commonly starts with `k=1` for clarity and determinism. See [[Chapter 02 - Architecture Overview]].

**`L` (address-space length)**  
Routed address-space length. Canonical truth is `L = len(router_map)`. See [[Chapter 03 - Static Keyspace and router_map]].

**Load imbalance / dominance / max-share**  
How concentrated routing is into a small set of experts (routing collapse symptom). Measured via max-share and entropy. See [[Chapter 03 - Static Keyspace and router_map]] and [[Chapter 09 - Evaluation (Measurement Doctrine)]].

**M0–M4 (maturity level)**  
Internal shorthand for maturity: M0 (captured) → M4 (production-stable). See [[Hypotheses]].

**Mitosis (split / fission)**  
Checkpoint-time operation: clone a parent expert into a new highest-index expert and redirect selected addresses to it. See [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1)) and [[Chapter 02 - Architecture Overview]].

**`N` (expert count)**  
Number of experts/nodes available for routing. Increasing `N` does not automatically increase resolution unless the address scheme/refinement does. See [[Chapter 02 - Architecture Overview]].

**Prune / merge**  
Checkpoint-time operation: remove only the highest-index expert and remap its addresses into a kept expert, deleting its tensors. See [[Chapter 02 - Architecture Overview]].

**`router_map`**  
Explicit mapping `address -> expert_id`. This is the anchor for stable semantics under growth. See [[Chapter 03 - Static Keyspace and router_map]].

**Routing collapse (entropy loss)**  
Router uses only a few experts; effective capacity drops. Diagnose with entropy/max-share/active-expert count. See [[Chapter 03 - Static Keyspace and router_map]].

**Telemetry**  
The measurements required to treat claims as evidence (objective scalar, stability gates, artifacts, and system stats like VRAM and step-time). See [[Chapter 09 - Evaluation (Measurement Doctrine)]] and [[Chapter 08 - Telemetry (Mitosis Logs)]].

**Traffic pressure**  
How much and how unevenly workload hits the address space (hot arcs, collisions, imbalance). See [[Chapter 02 - Architecture Overview]] and [[Chapter 03 - Static Keyspace and router_map]].

**Utilization ceiling**  
Even if `N << L`, scaling `N` fails if routing collapses to a small subset (imbalance). See [[Chapter 03 - Static Keyspace and router_map]].
