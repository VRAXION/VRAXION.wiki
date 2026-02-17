# Glossary

[![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg)](Governance) [![GUIDE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/guide.svg)](Governance)

**Stage:** Theory

Short definitions for terms used across the wiki. Each definition points to the canonical page where the term is defined or used.

## Terms (alphabetical)

**Artifacts (run bundle)**
The files required to treat a run as evidence: `run_cmd.txt`, `env.json`, `metrics.json`, `summary.md` (optional `metrics.csv`). See `## Evidence contract` on [[Home]] and [GPU Chapter 01](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1)).

**Bottleneck projection**
The learned compression layer that translates LCX read values into the model's hidden space: `Lin(D→D/10) → C19 → Lin(D/10→D/10) → C19 → Lin(D/10→D)`, modulated by zoom_gate. See [[Diamond Code v3 Architecture]].

**E0–E5 (evidence level)**
Internal shorthand for how much evidence exists for a claim: E0 (speculation) → E5 (widely replicated). See [[Hypotheses]] and [[Governance]].

**Fail gates (hard gates)**
Explicit conditions that invalidate a run: OOM, NaN/Inf, step-time explosion, heartbeat stall, VRAM guard breach. See [GPU Chapter 01](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1)) and [[Chapter 09 - Evaluation (Measurement Doctrine)]].

**LCX (Latent Context Exchange)**
The model's external hash-bucketed memory system. SimHash routing queries ~512 slots per read regardless of total slot count. Grows live via `resize_lcx()`. See [[Diamond Code v3 Architecture]].

**Load imbalance / write heat skew**
How concentrated memory access is into a small set of slots. Measured via write heat heatmaps and Score Margin in Grafana. Analogous to routing collapse but applied to LCX memory slots. See [[Diamond Code v3 Architecture]].

**M0–M4 (maturity level)**
Internal shorthand for maturity: M0 (captured) → M4 (production-stable). See [[Hypotheses]] and [[Governance]].

**Routing collapse (zoom gate saturation)**
Memory pathway becomes effectively closed — zoom_gate approaches 0 (model ignores LCX reads) or all reads converge to the same slots. Diagnose with Score Margin + zoom_gate telemetry. See [[Diamond Code v3 Architecture]].

**Score Margin (routing quality)**
Cosine similarity gap between the top-K winner slot and the first loser: `margin = cos_sim(query, slot_K) - cos_sim(query, slot_K+1)`. Higher margin = more confident slot selection. See [[Diamond Code v3 Architecture]] and [[Proven Findings]].

**Telemetry**
The measurements required to treat claims as evidence: objective scalar, stability gates, artifacts, system stats (VRAM, step-time). Primary stack: Grafana + InfluxDB. See [[Chapter 09 - Evaluation (Measurement Doctrine)]] and [[Diamond Code v3 Architecture]].

**Traffic pressure / write heat**
How unevenly workload hits the memory address space. Measured via write heat counters per slot. High skew indicates the model is over-writing a small region. See [[Diamond Code v3 Architecture]].

**Zoom gate**
Learned sigmoid gate that controls how much LCX read content is blended into the hidden state. Init at 0.0 (sigmoid=0.5, balanced). The model opens it (gate rises) when memory is useful. See [[Diamond Code v3 Architecture]].
