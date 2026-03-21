# Wiki Consolidation Graph

**Purpose:** Track the bottom-up consolidation of wiki pages into a minimal, authoritative set. This page is the live roadmap — updated each session as leaves get folded into hubs.

**Target end state:** HOME + primary doctrine pages + secondary reference pages + historical stubs.

**Current:** 30 pages (21 active + 9 archived stubs, down from 34). Waves 1–2 complete, Wave 3 partial.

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
│   ├─ (VRAXION Architecture (INSTNCT) is the active architecture page)
│   ├─ (Diamond Code v3 Architecture retired — historical stub only)
│   ├─ [DONE] Ch02 Architecture Overview — archived, content extracted
│   ├─ [DONE] Ch03 Static Keyspace — archived, content extracted
│   └─ (absorbs Scaling Protocol)
│
├── Evidence & Findings          ← What we've proven, how we prove it
│   ├─ (absorbs Proven Findings — becomes the hub)
│   ├─ (Theory of Thought retired — historical stub only)
│   ├─ (Hypotheses retired — historical stub only)
│   ├─ (Release Notes carries live public status + open questions)
│   ├─ (absorbs 3× Research Intakes — distill findings, archive raw)
│   ├─ (absorbs Diamond Code Sprint 2026-02-11)
│   └─ (absorbs Ant Ratio Frontier VRA-78)
│
├── Engineering                  ← Reproducibility, evaluation, guardrails
│   [DONE] Created from: GPU Ch01 + Ch09 Evaluation + Ch10 Failure Modes + Ch08 Telemetry
│   FAIL gates consolidated (single canonical list), Ch10 TODO removed, Golden Draft refs cut
│
├── Governance                   ← Wiki rules, versioning, IP
│   [DONE] Created from: Wiki Policy + Versioning + Provenance + Wiki Consolidation + Wiki Templates
│
├── Roadmap & Status             ← Live progress, timeline, releases
│   ├─ (Ch11 Roadmap retired — historical stub only)
│   ├─ (Release Notes is the live primary timeline/status surface)
│   ├─ (absorbs Session Log Feb 8-10)
│   ├─ (absorbs Session Log Feb 14-16)
│   ├─ (absorbs Session Log Feb 17)
│   └─ (absorbs Session Log Feb 22)
│
├── Glossary                     ← Reference (standalone)
│   [DONE] Cleaned: 12 obsolete terms removed, 4 updated, 4 new v3 terms added
│
└── Legacy Vault                 ← Historical stub only
    [DONE] Retired from the active browsing stack; historical links preserved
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
| SWG-v4.2-Architecture.md | current | **Architecture** | ACTIVE | None — current architecture hub |
| Diamond-Code-v3-Architecture.md | historical stub | Historical stub | RETIRED | Slug preserved; active architecture moved to INSTNCT |
| Proven-Findings.md | 200+ | **Evidence** | ACTIVE | Absorb Research Intakes only; open hypotheses now live separately |
| Chapter-11---Roadmap.md | historical stub | **Roadmap** | RETIRED | Slug preserved; live status moved to Release Notes |
| Release-Notes.md | current | **Timeline / Status** | ACTIVE | Primary public timeline and current-status page |
| Governance.md | ~230 | **Governance** | CREATED (Wave 1) | None — hub complete |
| Engineering.md | ~185 | **Engineering** | CREATED (Wave 2) | None — hub complete |
| Legacy-Vault.md | historical stub | Historical stub | RETIRED | Slug preserved; timeline/archive function moved to Release Notes |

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
| Chapter-02---Architecture-Overview.md | ARCHIVED | Historical architecture context only |
| Chapter-03---Static-Keyspace-and-router_map.md | ARCHIVED | Historical architecture context only |

**Cleaned up (Wave 1):**
| Page | Status | Notes |
|------|--------|-------|
| Glossary.md (was Chapter-12---Glossary.md) | CLEANED + RENAMED | 12 obsolete terms removed, 4 updated for LCX, 4 new v3 terms added. Renamed to match `[[Glossary]]` link target. |
| Legacy-Vault.md (was Chapter-13---Legacy-Vault.md) | CLEANED + RENAMED | Later retired to a historical stub after the timeline/archive role moved into Release Notes. |

**Merged into Engineering (Wave 2 — done):**
| Page | Status | Merged Into |
|------|--------|------------|
| ~~GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1).md~~ | MERGED | [[Engineering]] §1 (Capacity Guardrails). Golden Draft refs cut |
| ~~Chapter-09---Evaluation-(Measurement-Doctrine).md~~ | MERGED | [[Engineering]] §2 (Evaluation Doctrine) |
| ~~Chapter-10---Failure-Modes-(Ghost-Block).md~~ | MERGED | [[Engineering]] §3 (Failure Modes). FAIL gates deduplicated, TODO removed |
| ~~Chapter-08---Telemetry-(Mitosis-Logs).md~~ | MERGED | [[Engineering]] §4 (Telemetry Principles). System details discarded |

**Archived (Wave 3 partial — superseded by single-being Diamond Code v3):**
| Page | Status | Archived To |
|------|--------|-------------|
| Research-Intake---Swarm-Scaling-Deep-Research-2026-02-05.md | ARCHIVED | [[Legacy Vault]]. Invariants → Scaling Protocol |
| Research-Intake---Swarm-Bus-Postmortem-2026-02-05.md | ARCHIVED | [[Legacy Vault]]. Invariants → Scaling Protocol |
| Diamond-Code---Swarm-Intelligence-Sprint-(2026-02-11).md | ARCHIVED | [[Legacy Vault]]. sqrt(N) finding → PF-003 |

**Still active (Wave 3 — Evidence):**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| Research-Intake---VRA-43-Deep-Web-Research-2026-02-05.md | ~96 | Evidence | Partially relevant (dreaming phase adjacent) | Keep until H014-H016 resolve |
| Ant-Ratio-Frontier-(VRA-78).md | ~147 | Evidence | Live data tracker with public URLs | Keep as reference |

**Needs hypothesis resolution (Wave 3):**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| Theory-of-Thought.md | historical stub | Historical stub | None | Retired; slug preserved for backlinks |
| Hypotheses.md | historical stub | Historical stub | None | Retired; slug preserved for backlinks |

**Active, compress later (Wave 4):**
| Page | Lines | Folds Into | Blocker | Notes |
|------|-------|-----------|---------|-------|
| Session-Log---Feb-2026-Sprint.md | 101 | Roadmap | Extract unproven findings first | 34 sessions compressed |
| Session-Log-Feb-14-16-2026.md | 100+ | Roadmap | Extract unproven findings first | Sprint record |
| Session-Log-Feb-17-2026.md | 100+ | Roadmap | STILL ACTIVE | Current sprint |
| Session-Log-Feb-22-2026.md | 80+ | Roadmap | STILL ACTIVE | Plateau investigation, LCX delegation |
| Chapter-01---Vision-and-Scope.md | 127 | Historical stub | Merged into Home; slug preserved as redirect | Foundational |
| Scaling-Protocol---Resolution-Over-Reshuffling-(v1).md | 202 | Architecture | NONE | Core scaling law |
| Release-Notes.md | live tracker | Primary public timeline | None | Active public status, historical timeline, and open-question page |

---

## Consolidation Order (bottom-up)

**Wave 1 — Quick wins: COMPLETE**
1. ~~Create **Governance** hub from: Wiki Policy + Versioning + Provenance + Templates + Wiki Consolidation~~ DONE
2. ~~Clean up **Glossary** and **Legacy Vault**~~ DONE
3. ~~Retire Ch02/Ch03 into historical architecture context~~ DONE

**Wave 2 — Engineering hub: COMPLETE**
4. ~~Create **Engineering** hub from: GPU Ch01 + Ch09 Evaluation + Ch10 Failure Modes + Ch08 Telemetry~~ DONE

**Wave 3 — Evidence distillation:**
5. Distill 3x Research Intakes → extract findings into Proven Findings → archive raw pages
6. Distill Diamond Code Sprint + Ant Ratio Frontier → same treatment
7. Retire Theory of Thought into a historical stub
8. Retire Hypotheses to a historical stub and keep Release Notes as the live open-question surface

**Wave 4 — Roadmap compression:**
9. Compress Session Logs into summary sections in **Roadmap** hub
10. Keep Release Notes as the live status/timeline surface; do not fold it back into the retired roadmap page

**Wave 5 — Final assembly:**
11. Fold Ch01 Vision & Scope + Scaling Protocol into **Architecture** hub
12. Rewrite **Home** to reflect final hub structure
13. Regenerate _Sidebar, _Footer, node map SVG
14. Final audit: every active page should be current doctrine/reference or a clearly labeled historical stub

---

## Progress Log

| Date | Action | Pages affected | Net page count |
|------|--------|---------------|----------------|
| 2026-02-17 | Graph page created, initial audit | Wiki-Graph (new) | 33 → 34 |
| 2026-02-17 | **Wave 1 complete:** Governance hub created (5 leaves merged), Glossary cleaned (12 obsolete terms removed, 4 v3 terms added), Ch02/Ch03 archived (content extracted to Architecture hub), Legacy Vault updated, _Sidebar/_Footer restructured | Governance.md (new), Wiki Policy (deleted), Versioning (deleted), Provenance (deleted), Wiki Templates (deleted), Wiki Consolidation (deleted), Ch02 (archived stub), Ch03 (archived stub), Glossary (cleaned), Legacy Vault (updated), Diamond Code v3 (expanded), _Sidebar (restructured), _Footer (simplified) | 34 → 29 |
| 2026-02-17 | **Adversarial audit + fix sweep:** Fixed 10+ broken links to deleted Wave 1 pages across 8 files (Home, Governance, GPU Ch01, Roadmap, Ch01 Vision, 2 Research Intakes, Workbench). Updated Diamond Code v3 Architecture (v3.1→v3.2, added Dreaming Phase Axis 4, refreshed Known Issues). Updated Proven Findings open questions (dreaming hypotheses, bottleneck validation). Expanded Glossary definitions (bottleneck projection, routing collapse, added C19 activation). Updated Governance wiki structure map (29 pages). Fixed Ch08 badge (CANONICAL→LEGACY). Updated Home Reader Map (archived/deleted targets → current hubs). | Home.md, Governance.md, GPU-Ch01, Ch11-Roadmap, Ch01-Vision, 2× Research Intakes, Workbench, Diamond-Code-v3, Proven-Findings, Glossary, Ch08-Telemetry, Wiki-Graph | 29 (no change) |
| 2026-02-17 | **Wave 2 complete:** Engineering hub created (4 leaves merged). GPU Ch01, Ch09, Ch10, Ch08 archived as stubs. FAIL gates consolidated into single canonical table. Ch10 TODO removed. Ch08 legacy system details discarded, principles extracted. Golden Draft tool refs + VRA-35 verification cut from GPU Ch01. 22 cross-references updated across 10 files (Home, Sidebar, Footer, Glossary, ToT, Ch01, Release Notes, Governance, Roadmap, Wiki-Graph). 4 Legacy Vault entries added. Terminology + Limitations sections added for peer review readiness. | Engineering.md (new), GPU-Ch01 (archived stub), Ch09 (archived stub), Ch10 (archived stub), Ch08 (archived stub), Home.md, _Sidebar.md, _Footer.md, Glossary, Theory-of-Thought, Ch01 Vision, Release-Notes, Governance, Roadmap, Legacy Vault, Wiki-Graph | 29 → 30 (24 active + 6 stubs) |
| 2026-02-17 | **Wave 3 partial + critical fixes:** Renamed Glossary.md and Legacy-Vault.md (was Chapter-12/13 prefix — fixed broken `[[Glossary]]` and `[[Legacy Vault]]` links). Archived 3 superseded pages (2× swarm research intakes, 1× pre-v3 sprint record) as stubs pointing to Legacy Vault. Updated Hypotheses.md intake links. Updated cross-refs in Roadmap, Release Notes. 3 new Legacy Vault entries added. | Glossary.md (renamed), Legacy-Vault.md (renamed), 3× Research/Sprint pages (archived stubs), Hypotheses.md, Legacy-Vault.md, Ch11-Roadmap, Release-Notes, Wiki-Graph | 30 (21 active + 9 stubs) |
| 2026-02-17 | **Literature landscape research:** Deep web research (30+ papers, 2020-2026) positioning VRAXION against published work. Added Related Work & Landscape section to Diamond Code v3 Architecture (7 subsections: external memory, periodic activations, looped reasoning, memory bottleneck, dreaming, scaling, reasoning systems). Added literature context to Proven Findings (PF-004, PF-005, PF-006). Expanded Theory-of-Thought references (30+ papers organized by topic) and added published context to TOT-H001 and TOT-H014. | Diamond-Code-v3-Architecture.md, Proven-Findings.md, Theory-of-Thought.md | 30 (no change) |
| 2026-02-17 | **Predictive Coding integration:** Added §8 "Predictive Coding & Iterative Inference" to Architecture Related Work (Rao & Ballard 1999, Friston 2005, Whittington & Bogacz 2017, Millidge et al. 2022). 6-row structural parallel table mapping PC principles to VRAXION analogs (iterative relaxation→think-ticks, local computation→detached writes, full prediction→no-residual, free-running→consolidation dreaming). Added PC context to TOT-H001 (PC-backprop equivalence explains why tt>1 from random init hurts). Updated Proven Findings landscape context (no-residual gains PC theoretical backing). | Diamond-Code-v3-Architecture.md, Theory-of-Thought.md, Proven-Findings.md, Wiki-Graph.md | 30 (no change) |
| 2026-02-21 (late) | TOT-H022 E1→E2 (6 sleep cycles validated), TOT-H023 E0→E2 (zoom gate -4.0 stable). PF-016 + PF-017 added to Proven Findings. Session log appended. Active pages: 21. No structural changes this session. | Theory-of-Thought.md, Proven-Findings.md, Session-Log-Feb-21-2026.md, Wiki-Graph.md | 30 (no change) |
| 2026-02-22 | PF-018 + PF-019 added. Radius irrelevant (PF-018). Depth=2 = +4.4% acc, 3.7x byte_acc (PF-019). Diamond Code committed (L0 guard, spike cooldown). Overnight chain running (depth=4, D=4000). GPU at step 972, stable. | Proven-Findings.md, Wiki-Graph.md | 30 (no change) |
| 2026-02-22 | Session-Log-Feb-22-2026 created. Plateau investigation session — radius/seq_len/tt=2 hypotheses eliminated, LCX delegation discovered. GPU training paused at step 2210. | Session-Log-Feb-22-2026.md, Wiki-Graph.md, Theory-of-Thought.md | 31 (new session log) |
| | | | Target: ~9 |
