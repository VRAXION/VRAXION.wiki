# Wiki Consolidation Graph

**Purpose:** Track the bottom-up consolidation of 33 wiki pages into a minimal, authoritative set. This page is the live roadmap — updated each session as leaves get folded into hubs.

**Target end state:** HOME + 6 hub pages + Glossary + Legacy Vault = ~8-9 total pages.

---

## Target Tree

```
HOME
├── Architecture                 ← Vision, model design, scaling law
│   ├─ (absorbs Ch01 Vision & Scope)
│   ├─ (absorbs Diamond Code v3 Architecture — becomes the hub)
│   ├─ (absorbs Ch02 Architecture Overview — superseded)
│   ├─ (absorbs Ch03 Static Keyspace — superseded)
│   └─ (absorbs Scaling Protocol)
│
├── Evidence & Findings          ← What we've proven, how we prove it
│   ├─ (absorbs Proven Findings — becomes the hub)
│   ├─ (absorbs Theory of Thought — hypothesis tracker folds in)
│   ├─ (absorbs Hypotheses landing page)
│   ├─ (absorbs 3× Research Intakes — distill findings, archive raw)
│   ├─ (absorbs Diamond Code Sprint 2026-02-11)
│   └─ (absorbs Ant Ratio Frontier VRA-78)
│
├── Engineering                  ← Reproducibility, evaluation, guardrails
│   ├─ (absorbs GPU Ch01 Capacity Guardrails)
│   ├─ (absorbs Ch09 Evaluation Doctrine)
│   ├─ (absorbs Ch10 Failure Modes)
│   └─ (absorbs Ch08 Telemetry — legacy)
│
├── Governance                   ← Wiki rules, versioning, IP
│   ├─ (absorbs Wiki Policy)
│   ├─ (absorbs Versioning)
│   ├─ (absorbs Provenance / IP SOP)
│   ├─ (absorbs Wiki Consolidation — Theory Workbench Hypotheses)
│   └─ (absorbs Wiki Templates)
│
├── Roadmap & Status             ← Live progress, releases, session history
│   ├─ (absorbs Ch11 Roadmap — becomes the hub)
│   ├─ (absorbs Release Notes)
│   ├─ (absorbs Session Log Feb 8-10)
│   ├─ (absorbs Session Log Feb 14-16)
│   └─ (absorbs Session Log Feb 17)
│
├── Glossary                     ← Reference (stays as leaf)
│   └─ (absorbs Ch12 Glossary — stays standalone)
│
└── Legacy Vault                 ← Archive (stays as leaf)
    └─ (absorbs Ch13 Legacy Vault — stays standalone)
```

---

## Current Page Status

### Tier 0: Navigation (not content — will be regenerated at end)
| Page | Lines | Status | Action |
|------|-------|--------|--------|
| Home.md | 240 | ACTIVE | Rewrite last (reflects final hub structure) |
| _Sidebar.md | 53 | ACTIVE | Regenerate when hubs settle |
| _Footer.md | 9 | ACTIVE | Regenerate when hubs settle |

### Tier 1: Future Hub Pages (will grow as leaves fold in)
| Page | Lines | Target Hub | Status | Blockers |
|------|-------|-----------|--------|----------|
| Diamond-Code-v3-Architecture.md | 200+ | **Architecture** | ACTIVE | Absorb Ch01, Ch02, Ch03, Scaling Protocol |
| Proven-Findings.md | 200+ | **Evidence** | ACTIVE | Absorb ToT hypotheses, Research Intakes |
| Chapter-11---Roadmap.md | 183 | **Roadmap** | ACTIVE | Absorb Release Notes, compress Session Logs |
| *(new) Governance.md* | — | **Governance** | NOT CREATED | Create when leaf content is ready to merge |
| *(new) Engineering.md* | — | **Engineering** | NOT CREATED | Create when leaf content is ready to merge |

### Tier 2: Leaf Pages (to be consolidated into hubs)

**Ready to fold (no blockers, content is stable):**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| Versioning.md | 32 | Governance | NONE | Tiny, just merge |
| Provenance---Citation---Zenodo-and-IP-SOP-(v1).md | 67 | Governance | NONE | Standalone SOP, merge as section |
| Wiki-Templates---Theory-Workbench-Hypotheses-(v1).md | 76 | Governance | NONE | Template reference, merge as section |
| Wiki-Policy---Wiki-Is-Canonical-(v1).md | 105 | Governance | NONE | Core rules, becomes Governance intro |
| Wiki-Consolidation---Theory-Workbench-Hypotheses-(v1).md | 77 | Governance | NONE | Stage definitions, merge as section |
| Chapter-13---Legacy-Vault.md | 48 | Legacy Vault | NONE | Already the target — just clean up |
| Chapter-12---Glossary.md | 70 | Glossary | NONE | Already the target — just clean up |

**Ready to fold (content superseded, distill useful bits):**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| Chapter-02---Architecture-Overview.md | 64 | Architecture | NONE | Superseded by Diamond Code v3. Check for any unique content |
| Chapter-03---Static-Keyspace-and-router_map.md | 135 | Architecture | NONE | Superseded. LCX hash replaced static keyspace |
| Chapter-08---Telemetry-(Mitosis-Logs).md | 53 | Engineering | NONE | Superseded by Grafana+InfluxDB. Distill principles |

**Needs distillation (contains findings to extract first):**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| Research-Intake---VRA-43-Deep-Web-Research-2026-02-05.md | ~50 | Evidence | Extract key findings → Proven Findings | Raw research dump |
| Research-Intake---Swarm-Scaling-Deep-Research-2026-02-05.md | ~50 | Evidence | Extract key findings → Proven Findings | Raw research dump |
| Research-Intake---Swarm-Bus-Postmortem-2026-02-05.md | ~50 | Evidence | Extract key findings → Proven Findings | Raw research dump |
| Diamond-Code---Swarm-Intelligence-Sprint-(2026-02-11).md | ~100 | Evidence | Extract findings, some already in PF | Sprint record |
| Ant-Ratio-Frontier-(VRA-78).md | ~100 | Evidence | Check if findings promoted to PF | Specific experiment |

**Needs hypothesis resolution first:**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| Theory-of-Thought.md | 200+ | Evidence | TOT-H014/H015/H016 still open. Resolve or archive before merge | Active hypothesis tracker |
| Hypotheses.md | 54 | Evidence | Landing page — merge after ToT is folded | Depends on ToT |

**Active, compress but keep:**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| Session-Log---Feb-2026-Sprint.md | 101 | Roadmap | Extract any unproven findings first | 34 sessions compressed |
| Session-Log-Feb-14-16-2026.md | 100+ | Roadmap | Extract any unproven findings first | Sprint record |
| Session-Log-Feb-17-2026.md | 100+ | Roadmap | STILL ACTIVE — don't merge yet | Current sprint |
| Chapter-01---Vision-and-Scope.md | 127 | Architecture | Content is canonical — carefully merge, keep spirit | Foundational |

**Engineering leaves (merge into Engineering hub):**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1).md | 150+ | Engineering | NONE (content is stable) | Core guardrails doc |
| Chapter-09---Evaluation-(Measurement-Doctrine).md | 74 | Engineering | NONE | Measurement rules |
| Chapter-10---Failure-Modes-(Ghost-Block).md | 59 | Engineering | NONE | Fail gates reference |
| Scaling-Protocol---Resolution-Over-Reshuffling-(v1).md | 150+ | Architecture | NONE (could also go Engineering) | Core scaling law |
| Release-Notes.md | 50 | Roadmap | Keep updating until merge | Version index |

---

## Consolidation Order (bottom-up)

**Wave 1 — Quick wins (no blockers, small pages):**
1. Create **Governance** hub from: Wiki Policy + Versioning + Provenance + Templates + Wiki Consolidation
2. Clean up **Glossary** and **Legacy Vault** (already standalone)
3. Fold Ch02, Ch03 useful bits into Diamond Code v3 → mark Ch02/Ch03 as retired

**Wave 2 — Engineering hub:**
4. Create **Engineering** hub from: GPU Ch01 + Ch09 Evaluation + Ch10 Failure Modes + Ch08 Telemetry

**Wave 3 — Evidence distillation:**
5. Distill 3× Research Intakes → extract findings into Proven Findings → archive raw pages
6. Distill Diamond Code Sprint + Ant Ratio Frontier → same treatment
7. Resolve or archive open hypotheses in Theory of Thought
8. Fold Hypotheses + Theory of Thought into **Evidence** hub (Proven Findings becomes hub)

**Wave 4 — Roadmap compression:**
9. Compress Session Logs into summary sections in **Roadmap** hub
10. Fold Release Notes into Roadmap hub

**Wave 5 — Final assembly:**
11. Fold Ch01 Vision & Scope + Scaling Protocol into **Architecture** hub
12. Rewrite **Home** to reflect final hub structure
13. Regenerate _Sidebar, _Footer, node map SVG
14. Final audit: every page should be a hub, Glossary, Legacy Vault, or Home

---

## Progress Log

| Date | Action | Pages affected | Net page count |
|------|--------|---------------|----------------|
| 2026-02-17 | Graph page created, initial audit | Wiki-Graph (new) | 33 → 34 (tracking page added) |
| | | | Target: ~9 |
