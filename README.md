# leand

A warm, token-budgeted **Lean 4 verification daemon** built in Rust—giving AI agents and proof tools sub-second incremental checks, compact diagnostics, and automatic soundness gating.

- **Incremental, not cold-start** — keeps warm `lean --server` workers pooled by `import`-header hash so editing a tactic line re-elaborates only what changed.
- **Token-budgeted output** — prunes cascading errors, noisy coercions, and irrelevant hypotheses down to a strict `max_tokens` cap.
- **Anti-cheat by default** — detects `sorry`, `admit`, `axiom`, and `native_decide`, and checks `#print axioms` on `verify`.
- **Single binary** — pure Rust + Tokio, strict timeouts, process recycling, and clean CI exit codes (`0` / `1` / `2`).

## Why `leand`?

Lean 4's kernel gives rock-solid mathematical verification, but calling `lake env lean` in an AI loop is slow and noisy: every attempt pays startup/import overhead and can dump thousands of tokens of verbose goal state.

`leand` keeps the soundness of Lean 4's kernel while giving agents a tight *edit → check → fix* loop over a tiny JSON protocol (or stdio / Unix socket).

## Commands

| Command | Purpose |
| --- | --- |
| `leand serve` | Start the warm verification daemon (Unix socket / stdio) |
| `leand check <file>` | Incrementally check a file and return pruned diagnostics |
| `leand verify <file>` | Full soundness check (no `sorry`/`native_decide`, allowed axioms only) |
| `leand bench <file>` | Compare cold `lake env lean` vs. warm `leand` latency and output tokens |

## Quickstart

### Prerequisites
- Rust (stable toolchain via [rustup](https://rustup.rs/))
- Lean 4 / `lake` (via [elan](https://github.com/leanprover/elan))

### Build from source
```bash
git clone [https://github.com/Lychan23/leand.git](https://github.com/Lychan23/leand.git)
cd leand
cargo build --release
```

### Usage
```bash
# Start a warm daemon
leand serve

# Check a Lean file with a strict 400-token diagnostic budget
leand check Proof.lean --max-tokens 400 --timeout 10 --format json

# Verify soundness (rejects sorry, admit, native_decide, and unexpected axioms)
leand verify Proof.lean

# Benchmark cold `lake env lean` vs. warm `leand`
leand bench Proof.lean
```

## Example Output (`--format json`)

```json
{
  "ok": false,
  "status": "tactic_failed",
  "elapsed_ms": 142,
  "tokens": 86,
  "error": {
    "line": 24,
    "col": 5,
    "tactic": "linarith",
    "message": "linarith failed to find a contradiction",
    "goal": "n : ℕ\nh : n > 0\n⊢ n + 1 ≥ 2"
  },
  "cheats": []
}
```

## Exit Codes

| Code | Meaning |
| --- | --- |
| `0` | Success — proof checked / verified cleanly |
| `1` | Policy or proof failure — tactic error, `sorry`, or disallowed axiom |
| `2` | Runtime error — invalid config, timeout, or missing Lean toolchain |

## Roadmap

- **v0.1.0:** Single warm `lean --server` worker, `check`, `verify`, `prune`, anti-cheat audit, and `bench`.
- **v0.2.0:** Multi-worker pool keyed by import-header hash, stateful tactic `step` API, deterministic replay tokens, and optional MCP server adapter.
- **v0.3.0:** Fast local Mathlib lemma/type-signature search.

## Status

Early development (`v0.1.0` scaffold). Interfaces and JSON schemas may change before `1.0`.

## License

[MIT](LICENSE)