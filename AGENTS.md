# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Context

Bitcoin protocol library + CLI apps, written in Rust. `Application` in `docs/project_organization.png` is external — not in this repo.

## Build / Test

`secp256k1-sys` vendors `libsecp256k1`, so no system C crypto library is needed.

## Architecture Notes

### Crate roles

| Crate | Purpose |
| --- | --- |
| `utility` | Endian conversions (intrinsic-backed), hex encode/decode (`hex` crate), `shorten_string`, debug helpers |
| `crypto` | SHA-1/2/256/512, RIPEMD-160, HMAC, PBKDF2, secp256k1 ECC, OS-RNG (`getrandom`) |
| `p2p` | Wire-format primitives: CompactSize/varint, var-string, minimal `Message` envelope |
| `network` | Bitcoin P2P message types and envelope (`Header`, `Address`, `InventoryId`, `Message` enum with 22 variants, `WireMessage` with double-SHA256 checksum) |
| `equity` | Bitcoin core: addresses, keys, scripts, transactions, blocks, merkle tree, mnemonic |

## Conventions

- Prefer well-known crates over reimplementing primitives (`hmac` + `sha2`, `secp256k1`, `bs58`, `serde_json`, `getrandom`, `hex`).
- Tests: inline `#[cfg(test)] mod tests` in the crate that owns the type.

## Code Style

Standard Rust 2024 idioms. `anyhow::Result` for fallible APIs at crate boundaries; concrete error types only where callers need to discriminate. No `unsafe`. Hex via the `hex` crate, not handrolled.

## Reference Documentation

Authoritative Bitcoin protocol references — consult these before guessing protocol behavior:

- [Bitcoin developer guide](https://developer.bitcoin.org/devguide/) — narrative overview. Especially [`devguide/p2p_network.html`](https://developer.bitcoin.org/devguide/p2p_network.html) for handshake, IBD, block/tx relay, banning.
- [Bitcoin developer reference](https://developer.bitcoin.org/reference/) — wire-format details for every message and RPC.
- [`github.com/bitcoin/bips`](https://github.com/bitcoin/bips) — authoritative source for every BIP. Cite specific BIPs by number (e.g. BIP-152) and link the file in that repository when implementing one.
- Project design docs: [`docs/technical-design.md`](docs/technical-design.md), [`docs/p2p-design.md`](docs/p2p-design.md), [`docs/blockchain-plan.md`](docs/blockchain-plan.md).

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, use the graph before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. For a precise structural lookup, run a terse `file:line` command — `graphify def NAME`, `graphify callers NAME` / `graphify callees NAME` (add `--depth 3` for callers of callers), `graphify chain FROM TO`, `graphify importers FILE`, `graphify tests NAME`, or `graphify outline FILE`; `callers` already cross-checks with rg, so do not grep again to confirm. Use `graphify query "<question>"` for a broad question about how a feature spans files. Read raw files only for the lines these commands point to. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
