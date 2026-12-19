> **Moved:** this work now lives in [franks42/clj-codegraph](https://github.com/franks42/clj-codegraph). This branch is kept only for history.

# HANDOFF: code-expert v2, stage 0 (spikes) and stage 1 (read-only code graph + effects)

**For:** Claude Code on Frank's laptop
**Branch:** `v2-design`. Keep v1 code on `main` untouched; v2 code goes under `src/code_expert2/` until we decide to replace v1.
**Design:** read `docs/design/v2-architecture.md` first. This file covers *how to proceed*; the design doc covers *what and why*.
**Status:** the design is still being iterated. Do the spikes (stage 0), report back, and **stop before stage 1 milestones M3+** unless Frank says go.

---

## Ground rules

- Babashka first. Everything runs with `bb`. No JVM unless a spike proves it's needed (if so, report it and don't switch silently).
- Servers bind to **127.0.0.1** by default (never 0.0.0.0). The MCP adapter uses stdio.
- Files and git are the source of truth. Nothing in stage 1 writes to source files.
- CLI output is EDN, following the style of `bb-nrepl-cli` / `bb-a2a-cli` (Frank's repos). Look at one of them for the daemon + thin-client pattern before writing your own.
- Run `clj-kondo --lint src` after every change. v1 had a `name`-shadowing bug that this would have caught.
- Test repos for every measurement: `bb-mcp-server`, `signet`, `stroopwafel` (all under `~/Development/` — confirm paths with Frank if they aren't there).
- Keep a running `docs/design/v2-notes.md` with findings, numbers and surprises. It feeds the next design iteration.

---

## Stage 0: spikes (each ≤ ½ day; report results, don't polish)

**S0.1 Datalevin setup and concurrency.** v1 pinned pod 0.9.27 (the 2025 server used 0.9.22). Current Datalevin version is unclear (PyPI shows 0.10.18; a Nov 2026 digest mentioned 1.2.2): check, and note which version the pod supports. Pod releases have lagged. Find out:
- the newest version that loads as a bb pod (registry `'huahaiy/datalevin "<ver>"`, or a local `dtlv` binary with `(pods/load-pod "dtlv")`), and whether full-text search works through it
- whether `dtlv serv` can bind to **127.0.0.1 only** (if it can't, report it; don't expose it on 0.0.0.0)
- whether the pod can `get-conn` a `dtlv://user:pass@localhost/db` URI against a local server, and whether RBAC view-only users can query but not transact
- two or three concurrent reader processes plus one writer against the server: correctness and latency. And with the embedded pod in one daemon: does the pod serialize requests?
- transact/query timings at about 50k and about 500k datoms (several snapshots' worth)
- whether `with-transaction` works through the pod against a server (needed for the optimistic-concurrency check in design §6.2)

Priority: decide pod (option 1) vs JVM in-process (option 3), design §6.2:
- Build the same tiny daemon twice (bb + pod, and JVM Clojure + Datalevin library), both serving over a Unix socket to a bb CLI client.
- Load the same data (v1's indexed `bb-mcp-server` or a synthetic graph of about 20k vars and 100k usages).
- Measure p50/p95 latency for: `callers` depth 1 and depth 3, `def` with source, a `pull` of 50 vars, bulk-loading all edges for propagation, and a 10k-datom transaction. Also measure with 3 parallel clients.
- List every Datalevin function the design needs (full-text search, `with-transaction`, `pull`, recursive rules, aggregates, `datoms`/index ranges, transaction functions) and mark which ones the pod lacks or restricts.

`dtlv serv` is only the fallback. Don't build anything on bb FFI for Datalevin (the Datalog engine isn't native; see the design doc).

**S0.2 clj-kondo analysis inventory.** Run analysis with everything enabled on the three test repos, using both the pod and the binary with `--config '{:analysis {...all...} :output {:format :edn}}'`. Record:
- which keys are present (`:var-definitions`, `:var-usages`, `:namespace-definitions`, `:namespace-usages`, `:locals`, `:local-usages`, `:protocol-impls`, `:java-class-usages`, `:instance-invocations`, `:keywords`, …) and their fields, especially `:from-var`, `:arity`, `:defmethod`, `:lang`, and how non-call references look compared with calls
- how usages inside unknown macros, `comment` forms and `.cljc` reader conditionals show up
- timing for a full repo versus a single file, and whether the cache helps
- **does anything identify call position for locals?** (needed for `:unknown/param`)

Save one trimmed sample of the EDN output per key in `docs/design/samples/`.

**S0.3 Effect propagation prototype.** A throwaway script: take S0.2's var-usages for `bb-mcp-server`, apply the seed table from design §7.2, run SCC + fixpoint, and print each var's effect set with one why-chain. Then hand-check 20 vars and list every mistake by cause (missed interop, macro blindness, over-approximation, …). This is the most important spike, because it tests whether G2 is feasible.

**S0.4 Baseline task set.** Draft 10–15 realistic agent tasks across the test repos for the S5 A/B, for example: "what breaks if `signet.x/foo` changes its signature", "find where config is loaded and every function that reads it", "which functions in ns Y are safe to call in a REPL". Write each with a success check. **Frank reviews this list before any A/B runs.**

**Report back:** a short summary in `v2-notes.md` plus answers to O2, O3 and S2-feasibility. Then commit and push, and stop.

---

## Stage 1: milestones (only after Frank approves the spike results)

| M | Deliverable | Acceptance |
|---|---|---|
| M1 | Indexer: clj-kondo + edamame → normalized facts → store (Datalevin; content-addressed file versions keyed by git blob SHA + snapshots, per design §6.1) | full index of the 3 repos without errors; spot-check 10 vars |
| M2 | Query core + CLI: `def`, `source`, `callers`, `callees`, `ns`, `ns-deps`, `find`, `q` | S1 accuracy check against clojure-lsp references on 50 random vars |
| M3 | Effects: local effects, propagation, witnesses, `effects.edn` overrides, `effects` + `impact` commands | S4 labeled set (Frank labels about 100 vars; build a small labeling helper that prints var + source + inferred effects) |
| M4 | Daemon + file watching (worktree snapshot) + `index-commit <sha>` for commit snapshots + `diff <snap-a> <snap-b>` query + per-file re-index (retract by file, re-assert, recompute effects) | S2 ≤ 1 s; survives branch switches (many files changing at once) |
| M4b | Dependency library snapshots: resolve classpath, link already-indexed libs, queue and de-duplicate missing ones, `:pending` status (design §6.1) | a second project sharing deps indexes in a fraction of the first one's time |
| M5 | MCP adapter (stdio) + CLAUDE.md snippet telling agents when to use the tools | the tools work from Claude Code; output size limits respected |
| M6 | A/B evaluation (S5, S6) on the approved task set | a results table in `v2-notes.md`; go/kill recommendation against design §9 |

Notes:
- Effect seed table goes in `resources/effects-seed.edn`, keyed by FQN symbol. Each entry is an effect keyword set. Include the allow-list for pure interop (`Math/*`, common `String` methods).
- Var identity is the FQN symbol. For `.cljc`, include `:lang` until O5 is decided.
- Every command takes `--limit` / `--offset` and returns `{:total n :items [...]}`.
- No UI work. The v1 Mermaid viewer stays on `main`, untouched.

---

## Things to flag to Frank instead of deciding alone

- Any need for the JVM, or for a dependency that won't run in bb.
- A clj-kondo limitation that forces a second resolver.
- Datalevin pod problems that would push the store choice one way or the other.
- Any spike result that makes a success criterion in design §9 look wrong. Propose a corrected target with the data.
