# D10 Release Readiness Gate

Status date: 2026-04-30

This page records the current D10 gate between the validated H384 beta.8 research checkpoint and any future release-ready / high-H AI claim.

## Current Verdict

```text
D10R_V2_PROJECTION_READOUT_BLOCKED
```

Meaning:

- `seed2042_improved_generalist_v1` still shows a real positive signal under the Rust-compatible D9/D10 evaluator.
- The signal is not release-ready because repeated `state_shuffle` controls can create stronger false positives than the real task.
- D10s wiring-prior search, H512, and H8192 scaling remain blocked until the projection/readout path is redesigned or the control artifact is eliminated.

## Evidence Snapshot

Run root:

```text
output/phase_d10_release_ready_autopilot_20260430/
```

Autopilot queue:

```text
preflight                         PASS
D10r_v2_state_shuffle_smoke        D10R_V2_PROJECTION_READOUT_BLOCKED
D10r_v2_state_shuffle_main         D10R_V2_PROJECTION_READOUT_BLOCKED
D10s_wiring_prior_smoke            NOT RUN; gated behind D10r-v2 pass
```

Main D10r-v2 setup:

```text
eval_len:        1000
eval_seeds:      970001..970016
control_repeats: 8
max_charge:      7  # Rust-compatible D9 evaluator semantics
controls:
  random_label
  random_bigram
  unigram_decoy
  projection_shuffle
  projection_reinit
  time_shuffle
  state_shuffle_00..07
  no_network_random_state_00..07
```

Beta.8 positive control:

```text
real_mo_delta_mean:      +0.0144964868
real_mo_delta_ci_low:    +0.0144082475
worst-control selectivity: -0.1479398210
median-control selectivity: +0.0157786566
failed controls:
  state_shuffle_00
  state_shuffle_01
  state_shuffle_02
  state_shuffle_03
  state_shuffle_04
  state_shuffle_05
  state_shuffle_06
  state_shuffle_07
```

Interpretation:

- The average/median behavior still says beta.8 has a real useful signal.
- The worst-case adversarial behavior says the readout/projection layer is too permissive.
- Raw MO deltas are not sufficient evidence, because negative/control checkpoints can also show large raw deltas while failing selectivity.

## What Is Blocked

Blocked until D10r-v2 is fixed:

- D10s wiring-prior promotion claims
- H512 pilot claims
- H8192 sparse high-H proof claims
- Any “release-ready AI” claim

Not blocked:

- Projection/readout redesign
- Better adversarial evaluator design
- Offline analysis of D10r-v2 failure modes
- Documentation and issue tracking

## Next Engineering Target

```text
D10r-v3 Projection / Readout Redesign
```

Minimum target:

- State-shuffled output must not beat the real task.
- No-network/random-state controls must not create positive generalist evidence.
- Beta.8 real signal must remain positive under Rust-compatible semantics.
- Negative H384 checkpoints must fail hardened selectivity.

## Global Plan Map

```text
[1] H384 beta.8 generalist
    DONE

[2] Causal mechanism
    DONE: edge + threshold co-adaptation

[3] Seed replication
    DONE: D10b no broad replication

[4] Evaluator hardening
    CURRENT BLOCKER:
    projection/readout state-shuffle false positive
        |
        |-- D10r-v3 fixes blocker
        |      v
        |   D10s H384 wiring-prior sweep
        |      v
        |   H512 pilot
        |      v
        |   H8192 sparse proof
        |      v
        |   release-ready AI candidate
        |
        '-- blocker persists
               v
            no high-H scaling claim
            redesign projection/readout/eval
```

## Canonical Repo References

- `docs/research/PHASE_D10R_HARDENED_EVAL_PRELIMINARY.md`
- `docs/research/PHASE_D10_RELEASE_READY_AUTOPILOT.md`
- `tools/_scratch/d10r_hardened_eval.py`
- `tools/_scratch/d10_release_ready_autopilot.py`
- `tools/_scratch/d10s_wiring_prior_sweep.py`

