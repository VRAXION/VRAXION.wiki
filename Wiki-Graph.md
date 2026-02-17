# Wiki Consolidation Graph

**Purpose:** Track the bottom-up consolidation of wiki pages into a minimal, authoritative set. This page is the live roadmap — updated each session as leaves get folded into hubs.

**Target end state:** HOME + 5 hub pages + Glossary + Legacy Vault = ~8-9 total pages.

**Current:** 29 pages (down from 34). Wave 1 complete.

---

## Consolidation Map

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/wiki_consolidation_graph.svg" alt="VRAXION Wiki — Consolidation Graph" width="1600" />
</p>

<details>
<summary>Fallback (if the SVG doesn't render)</summary>

Raw SVG:
https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/wiki_consolidation_graph.svg

See the Target Tree and Current Page Status tables below for the same information in text form.

</details>

---

## Target Tree

```
HOME
├── Architecture                 ← Vision, model design, scaling law
│   ├─ (absorbs Ch01 Vision & Scope)
│   ├─ (absorbs Diamond Code v3 Architecture — becomes the hub)
│   ├─ [DONE] Ch02 Architecture Overview — archived, content extracted
│   ├─ [DONE] Ch03 Static Keyspace — archived, content extracted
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
│   [DONE] Created from: Wiki Policy + Versioning + Provenance + Wiki Consolidation + Wiki Templates
│
├── Roadmap & Status             ← Live progress, releases, session history
│   ├─ (absorbs Ch11 Roadmap — becomes the hub)
│   ├─ (absorbs Release Notes)
│   ├─ (absorbs Session Log Feb 8-10)
│   ├─ (absorbs Session Log Feb 14-16)
│   └─ (absorbs Session Log Feb 17)
│
├── Glossary                     ← Reference (standalone)
│   [DONE] Cleaned: 12 obsolete terms removed, 4 updated, 4 new v3 terms added
│
└── Legacy Vault                 ← Archive (standalone)
    [DONE] Updated: archive table added, Ch02/Ch03 entries recorded
```

---

## Current Page Status

### Tier 0: Navigation (regenerated Wave 1)
| Page | Lines | Status | Action |
|------|-------|--------|--------|
| Home.md | 240 | ACTIVE | Rewrite last (reflects final hub structure) |
| _Sidebar.md | 35 | UPDATED (Wave 1) | Hub-oriented navigation |
| _Footer.md | 7 | UPDATED (Wave 1) | Simplified nav links |

### Tier 1: Hub Pages
| Page | Lines | Target Hub | Status | Blockers |
|------|-------|-----------|--------|----------|
| Diamond-Code-v3-Architecture.md | 385+ | **Architecture** | ACTIVE | Absorb Ch01, Scaling Protocol |
| Proven-Findings.md | 200+ | **Evidence** | ACTIVE | Absorb ToT hypotheses, Research Intakes |
| Chapter-11---Roadmap.md | 183 | **Roadmap** | ACTIVE | Absorb Release Notes, compress Session Logs |
| Governance.md | ~230 | **Governance** | CREATED (Wave 1) | None — hub complete |
| *(new) Engineering.md* | — | **Engineering** | NOT CREATED | Create in Wave 2 |

### Tier 2: Leaf Pages

**Merged into Governance (Wave 1 — deleted):**
| Page | Status | Merged Into |
|------|--------|------------|
| ~~Wiki-Policy---Wiki-Is-Canonical-(v1).md~~ | MERGED | [[Governance]] |
| ~~Versioning.md~~ | MERGED | [[Governance]] |
| ~~Provenance---Citation---Zenodo-and-IP-SOP-(v1).md~~ | MERGED | [[Governance]] |
| ~~Wiki-Templates---Theory-Workbench-Hypotheses-(v1).md~~ | MERGED | [[Governance]] |
| ~~Wiki-Consolidation---Theory-Workbench-Hypotheses-(v1).md~~ | MERGED | [[Governance]] |

**Archived (Wave 1 — content extracted, pages are stubs):**
| Page | Status | Extracted To |
|------|--------|-------------|
| Chapter-02---Architecture-Overview.md | ARCHIVED | [[Diamond Code v3 Architecture]] (Design Principles) |
| Chapter-03---Static-Keyspace-and-router_map.md | ARCHIVED | [[Diamond Code v3 Architecture]] (Design Principles) |

**Cleaned up (Wave 1):**
| Page | Status | Notes |
|------|--------|-------|
| Chapter-12---Glossary.md | CLEANED | 12 obsolete terms removed, 4 updated for LCX, 4 new v3 terms added |
| Chapter-13---Legacy-Vault.md | CLEANED | Archive table added with Ch02/Ch03 entries |

**Ready to fold (Wave 2 — Engineering hub):**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1).md | 230 | Engineering | NONE | Core guardrails doc (all content active) |
| Chapter-09---Evaluation-(Measurement-Doctrine).md | 73 | Engineering | NONE | Measurement rules (all content active) |
| Chapter-10---Failure-Modes-(Ghost-Block).md | 58 | Engineering | NONE | Fail gates reference (all content active) |
| Chapter-08---Telemetry-(Mitosis-Logs).md | 53 | Engineering | NONE | Superseded by Grafana+InfluxDB. Extract telemetry principles |

**Needs distillation (Wave 3 — Evidence):**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| Research-Intake---VRA-43-Deep-Web-Research-2026-02-05.md | ~50 | Evidence | Extract key findings → Proven Findings | Raw research dump |
| Research-Intake---Swarm-Scaling-Deep-Research-2026-02-05.md | ~50 | Evidence | Extract key findings → Proven Findings | Raw research dump |
| Research-Intake---Swarm-Bus-Postmortem-2026-02-05.md | ~50 | Evidence | Extract key findings → Proven Findings | Raw research dump |
| Diamond-Code---Swarm-Intelligence-Sprint-(2026-02-11).md | ~100 | Evidence | Extract findings, some already in PF | Sprint record |
| Ant-Ratio-Frontier-(VRA-78).md | ~100 | Evidence | Check if findings promoted to PF | Specific experiment |

**Needs hypothesis resolution (Wave 3):**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| Theory-of-Thought.md | 200+ | Evidence | TOT-H014/H015/H016 still open | Active hypothesis tracker |
| Hypotheses.md | 54 | Evidence | Depends on ToT | Landing page |

**Active, compress later (Wave 4):**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| Session-Log---Feb-2026-Sprint.md | 101 | Roadmap | Extract unproven findings first | 34 sessions compressed |
| Session-Log-Feb-14-16-2026.md | 100+ | Roadmap | Extract unproven findings first | Sprint record |
| Session-Log-Feb-17-2026.md | 100+ | Roadmap | STILL ACTIVE | Current sprint |
| Chapter-01---Vision-and-Scope.md | 127 | Architecture | Canonical — carefully merge | Foundational |
| Scaling-Protocol---Resolution-Over-Reshuffling-(v1).md | 202 | Architecture | NONE | Core scaling law |
| Release-Notes.md | 50 | Roadmap | Keep updating until merge | Version index |

---

## Consolidation Order (bottom-up)

**Wave 1 — Quick wins: COMPLETE**
1. ~~Create **Governance** hub from: Wiki Policy + Versioning + Provenance + Templates + Wiki Consolidation~~ DONE
2. ~~Clean up **Glossary** and **Legacy Vault**~~ DONE
3. ~~Fold Ch02, Ch03 useful bits into Diamond Code v3 → archive Ch02/Ch03~~ DONE

**Wave 2 — Engineering hub (next):**
4. Create **Engineering** hub from: GPU Ch01 + Ch09 Evaluation + Ch10 Failure Modes + Ch08 Telemetry

**Wave 3 — Evidence distillation:**
5. Distill 3x Research Intakes → extract findings into Proven Findings → archive raw pages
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
| 2026-02-17 | Graph page created, initial audit | Wiki-Graph (new) | 33 → 34 |
| 2026-02-17 | **Wave 1 complete:** Governance hub created (5 leaves merged), Glossary cleaned (12 obsolete terms removed, 4 v3 terms added), Ch02/Ch03 archived (content extracted to Architecture hub), Legacy Vault updated, _Sidebar/_Footer restructured | Governance.md (new), Wiki Policy (deleted), Versioning (deleted), Provenance (deleted), Wiki Templates (deleted), Wiki Consolidation (deleted), Ch02 (archived stub), Ch03 (archived stub), Glossary (cleaned), Legacy Vault (updated), Diamond Code v3 (expanded), _Sidebar (restructured), _Footer (simplified) | 34 → 29 |
| 2026-02-17 | **Adversarial audit + fix sweep:** Fixed 10+ broken links to deleted Wave 1 pages across 8 files (Home, Governance, GPU Ch01, Roadmap, Ch01 Vision, 2 Research Intakes, Workbench). Updated Diamond Code v3 Architecture (v3.1→v3.2, added Dreaming Phase Axis 4, refreshed Known Issues). Updated Proven Findings open questions (dreaming hypotheses, bottleneck validation). Expanded Glossary definitions (bottleneck projection, routing collapse, added C19 activation). Updated Governance wiki structure map (29 pages). Fixed Ch08 badge (CANONICAL→LEGACY). Updated Home Reader Map (archived/deleted targets → current hubs). | Home.md, Governance.md, GPU-Ch01, Ch11-Roadmap, Ch01-Vision, 2× Research Intakes, Workbench, Diamond-Code-v3, Proven-Findings, Glossary, Ch08-Telemetry, Wiki-Graph | 29 (no change) |
| | | | Target: ~9 |
