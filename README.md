# Rattle Examples

[![Stars](https://img.shields.io/github/stars/problemsolver-web/rattle-examples)](https://github.com/problemsolver-web/rattle-examples/stargazers)

Learning [Rattle](https://github.com/anthropics/rattle) — Anthropic's Rust-like,
dependently-typed language for formally verified programs — in public, one
small proved program at a time.

Rattle functions carry `requires` / `ensures` contracts written in
[AnTT](https://github.com/anthropics/rattle/tree/main/antt), its proof
assistant, and the compiler only accepts a program once those contracts are
proved, with the proof carried down to the emitted x86-64 executable. In a
world where LLMs write most code, that idea matters. This repo is my way of
learning it properly: by building examples and proving things about them.

## Current state — read this first

**Setup / learning phase.** Nothing in this repo is proved yet, and I won't
claim otherwise. The Rattle toolchain bootstrap takes 4–6 hours on 12 cores
with 32 GiB of memory; my current machine doesn't meet that yet, so the first
milestone is getting a working toolchain (or an AnTT-only setup, which builds
with Cargo in ~15 minutes given enough memory) and proof-checking the
smallest example end to end. Each example below will be marked with its real
status: `planned`, `written`, or `proved` — only when the checker has
actually accepted it.

Rattle itself is a research preview: not maintained, not accepting
contributions, not security audited. This is a learning repo, not production
software.

## Roadmap

| # | Example | What it proves | Status |
|---|---------|----------------|--------|
| 1 | `hello-contracts` | A first `requires`/`ensures` pair: a clamped increment that provably stays in bounds | planned |
| 2 | `safe-divide` | Division that provably never divides by zero — the caller discharges the precondition | planned |
| 3 | `vec-at` | Bounds-check-free indexing, caller proves the index is in range (after Rattle's own `Vec::at`) | planned |
| 4 | `sorted-insert` | Inserting into a sorted list preserves sortedness | planned |
| 5 | `binary-search` | A found index provably points at the target; absence is proved, not assumed | planned |
| 6 | `bank` | A tiny account ledger: balance never goes negative, transfers conserve total funds | planned |
| 7 | `ring-buffer` | A fixed-capacity ring buffer with proved no-overflow / no-overwrite invariants | planned |
| 8 | `expr-eval` | An expression evaluator proved equal to its specification interpreter | planned |

## Notes

Learning notes live in [`notes/`](notes/) as I work through the
[Rattle guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)
and the [AnTT primer](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md).

## Links

- Rattle: https://github.com/anthropics/rattle
- My other work: [DevDeck](https://github.com/problemsolver-web/devdeck) ·
  [Dream Agent](https://github.com/problemsolver-web/dream-agent)
- X: [@_sai_mum_](https://x.com/_sai_mum_)
