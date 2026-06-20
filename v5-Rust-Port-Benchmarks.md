# Public Rust Surface

This page describes the public Rust-facing surface at a high level. It intentionally avoids publishing private frontier package internals, raw run traces, training datasets, or review-only implementation details.

## Authority

For current code truth, use the repository:

- [README.md](https://github.com/VRAXION/VRAXION/blob/main/README.md)
- [Rust sources on main](https://github.com/VRAXION/VRAXION/tree/main)
- [Releases](https://github.com/VRAXION/VRAXION/releases)

This wiki page is an orientation layer, not an independent release manifest.

## Public Package Boundary

A public Rust release candidate should contain only the minimum audited package surface needed to build and verify the released claim.

Public release candidates should exclude:

- private GUI/monitoring tools,
- raw datasets,
- full traces and JSONL run dumps,
- private review packages,
- local machine paths,
- internal frontier notes,
- unaudited skill-store or persistence crates,
- and any artifact that cannot pass the public boundary guard.

## Expected Release Gate

A Rust public candidate should not be called release-ready until a clean export passes:

```text
cargo fmt --all -- --check
cargo test --workspace --all-features
cargo test --release --workspace --all-features
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo doc --workspace --no-deps
package boundary scan
unpacked clean-export build
```

Long-running examples or trainers must write partial progress on time cadence, not only at batch or run completion.

## Historical Rust Evidence

Older Rust pages and timeline entries describe previous public phases, including runtime preflights, curriculum gates, operator probes, and stress runs. They remain useful as an audit trail, but they should not be read as the current package contract unless the current repository README and tracked code say so.

## Claim Boundary

This page does **not** claim:

- a current public frontier runtime package is already released,
- private Rust review candidates are public artifacts,
- training data or raw traces are public,
- or that historical Rust experiments are current production APIs.

The next public Rust release should be a clean export, not a mirror of private frontier development.
