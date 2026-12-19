> **Moved:** this work now lives in [franks42/clj-codegraph](https://github.com/franks42/clj-codegraph). This branch is kept only for history.

# code-expert v2: a queryable code graph for Clojure, with effect (purity) propagation

**Status:** Draft for review, v0.4 (2026-12-19). v0.4: uncommitted work as live worktree snapshots and tree-SHA checkpoints; database-access options compared (pod, bb FFI, JVM daemon). v0.3: dependencies as immutable library snapshots indexed on demand; one bb daemon owns the database (the 2025 architecture). v0.2: Datalevin only (DataScript isn't available in stock bb), multi-version snapshots, concurrency model.
**Author:** Frank Siebenlist, drafted with Claude
**Audience:** the author, Claude Code (the implementer), and other LLMs asked for a second opinion. This document is meant to stand on its own. Reviewers: see §12 for what kind of feedback is wanted.

---

## 1. Problem

AI coding agents spend a large share of their turns and tokens just finding code: grepping, opening whole files, and guessing which `foo` a call refers to. For mainstream languages there are now code-graph tools that give agents structured answers instead, such as "who calls X" or "what does X depend on". Google's open-source SpannerCG (Dec 2026, MIT, derived from CodeGraph) is a recent example. Its vendor A/B claims up to 50% fewer tokens and 65% fewer tool calls.

None of these tools support Clojure. Generic parsers like tree-sitter see Clojure as nested lists. `defn`, `ns` aliases, `defmethod`, protocols and macros that create vars all look like plain lists to them, so the semantic layer, which is the valuable part, is missing.

Clojure has an unusually good foundation for building this ourselves:

- **clj-kondo's analysis output.** It emits resolved var definitions and usages (including from-namespace, to-namespace, from-var and arity), namespace usages with aliases, locals, keywords and protocol implementations, all as EDN with row/column spans.
- **Code is data.** Forms can be parsed with locations (edamame, rewrite-clj) and stored as values.
- **Babashka + Datalog.** A fast-starting runtime plus Datalevin (an LMDB-backed Datalog database, usable from bb as a pod or as a local server) makes a small, local, scriptable service cheap to build.

## 2. Goals

1. **G1. Structured code retrieval for agents.** Answer definition, source, caller, callee, namespace-dependency and impact questions about a Clojure codebase quickly, accurately and with few tokens, through a CLI and MCP.
2. **G2. Effect (purity) analysis that propagates.** Classify each var by the side effects it can cause, directly or transitively through what it calls. Explain each classification with a "why" chain, and separate *known impure* from *unknown*.
3. **G3. Always fresh.** The index follows file edits within about a second, so agents can trust it while they edit.
4. **G4. Measurable benefit.** Every stage has success and kill criteria tested against a baseline: Claude Code with native file tools plus a REPL.
5. **G5. Persistent and multi-version.** The graph is stored durably and keeps several versions of a repo side by side (commits, tags, the dirty working tree), so agents can ask "what changed between v1.2 and HEAD" or query an older release without re-indexing.
6. **G6. A foundation for later stages.** The schema and graph should support form-level editing gated by evaluation, and possibly a database-native workflow (§10), without committing to either now.

## 3. Non-goals (for stage 1)

- No editing through the tool. Files and git stay the single source of truth.
- No UI work beyond what's needed for debugging. The earlier Mermaid viewer in this repo can stay as it is.
- No runtime tracing, REPL-state capture or "staleness of the live image" tracking. That was clj-surveyor's scope; see §4.
- No macroexpansion engine. Macros are handled through clj-kondo configuration (`:lint-as`, hooks) and declared effect annotations.
- No multi-user, server or cloud deployment. Everything is local: the service binds to 127.0.0.1 or uses stdio.

## 4. Lessons from earlier attempts (same author, 2025)

| Attempt | What it did | What went wrong / lesson |
|---|---|---|
| `scittle-nrepl-bb-dl-db` (Aug 2025) | bb nREPL + Datalevin pod + WebSocket↔nREPL bridge to a Scittle browser | Most of the effort went into transport plumbing, not the core idea. **Lesson: no transport or UI work before the core answers questions.** |
| `clj-surveyor` (Oct 2025) | Runtime-first entity graph: JVM nREPL middleware, clj-kondo, DataScript, temporal/confidence/intent entities | The design grew to over 1,700 lines with a 12-month roadmap. Three LLM reviews each *added* scope. Phase 0 stalled while verifying the clj-kondo API. **Lesson: keep scope narrow; ask reviewers to cut, not add.** |
| `code-expert` v1 (Nov 2025, this repo) | bb + Datalevin pod 0.9.27 + edamame; per-form purity heuristic; Mermaid call graph; web viewer | It worked end to end, but call edges were unresolved raw symbols (locals and `clojure.core` fns mixed in, aliases resolved by guesswork at display time). Purity was checked per form and never propagated. The MCP server task pointed at a namespace that doesn't exist. **Lesson: take resolution from clj-kondo instead of re-deriving it; propagate effects over the resolved graph; ship the agent interface first.** |

## 5. Approach overview

```
 files (src/, test/, deps)          git = source of truth
        │  watch / hash
        ▼
 ┌───────────────────────┐   per-file   ┌──────────────────────────┐
 │ clj-kondo analysis    │──────────────│ edamame (locations, form │
 │ (resolution, usages)  │              │ text, call-position walk)│
 └──────────┬────────────┘              └────────────┬─────────────┘
            └──────────────┬─────────────────────────┘
                           ▼
                ┌─────────────────────┐
                │ normalizer → facts  │  file-scoped replace
                └─────────┬───────────┘
                          ▼
                ┌─────────────────────┐     ┌───────────────────────┐
                │ Datalog store       │◀────│ effect propagation    │
                │ Datalevin (dtlv)    │     │ (SCC fixpoint, in     │
                │ one writer          │────▶│  Clojure; derived)    │
                └─────────┬───────────┘     └───────────────────────┘
                          ▼
         bb daemon (127.0.0.1 / stdio) ── CLI (EDN out) ── MCP adapter
```

A **long-running bb daemon** holds the database and watches files. A **thin bb-script CLI** returns EDN, and an **MCP adapter** exposes the same operations to agents. This copies a pattern the author already uses in `bb-nrepl-cli` and `bb-a2a-cli`.

## 6. Data model (sketch, to be refined)

Entities are keyed by stable identities so files can be re-indexed one at a time.

**Namespace**
- `:ns/name` (symbol, unique), `:ns/file`, `:ns/lang` (`:clj` / `:cljs` / `:cljc`), `:ns/doc`

**Var** (one per definition; a `.cljc` file may produce one per `:lang`)
- `:var/fqn` (symbol, unique), `:var/ns`, `:var/name`, `:var/file`, `:var/span` (`[row col end-row end-col]`)
- `:var/defined-by` (`clojure.core/defn`, `defmacro`, `defmulti`, `defprotocol`, …), `:var/private?`, `:var/macro?`
- `:var/arities` (fixed arities plus varargs minimum), `:var/doc`, `:var/source` (verbatim text, comments kept), `:var/hash`

**Usage** (one per reference site)
- `:usage/from-var` (ref, may be absent for top-level forms), `:usage/from-ns`, `:usage/to` (target FQN)
- `:usage/kind`: `:call` | `:ref` (passed as a value) | `:defmethod` | `:protocol-impl`
- `:usage/arity`, `:usage/file`, `:usage/span`

**Top-level form** (non-def forms at file root: `(comment …)`, `(do …)`, side-effecting calls)
- `:form/ns`, `:form/index` (order in the file), `:form/span`, `:form/source`, `:form/kind`

**Effects** (derived per snapshot, see §7)
- `:var/effects-local` (set of effect keywords), `:var/effects` (transitive set)
- `:var/effect-why` (for each effect, a witness: a primitive symbol or a callee FQN), `:var/effect-source` (`:inferred` | `:declared`)

**File**
- `:file/path`, `:file/hash`, `:file/indexed-at`. Re-indexing a file retracts every fact that came from it and asserts the new ones.

### 6.1 Versions: snapshots over content-addressed file versions

Git already gives every file content a hash (the blob SHA), and that's the dedupe key:

- **File version** (`:fv/blob`, unique: the git blob SHA, or `git hash-object` output for dirty files). This holds everything derived from that file's content alone: namespace, vars, usages, top-level forms, local effects. Indexing a new commit only analyzes blobs not seen before (`git ls-tree -r <commit>` → path → blob). Most commits touch a few files, so most analysis is reused.
- **Snapshot** (`:snap/repo`, `:snap/id` = commit SHA or `worktree:<path>`, `:snap/kind` `:commit` | `:worktree`, `:snap/parent`, `:snap/indexed-at`). It has entries `{path → file version}`.
- **Snapshot-level derived facts** depend on the whole graph, mainly the propagated effects and the resolved cross-file call edges. They're stored per snapshot, or computed on demand and cached for HEAD plus pinned snapshots.
- **Commit snapshots are immutable once written.** Only `:worktree` snapshots change, and each has exactly one owner (the indexer watching that worktree).

**Code under active development needs no commit or push.** Git can address uncommitted content:
- Every saved file gets its blob SHA from `git hash-object`, so file versions stay immutable even while being edited. A new save produces a new file version; the old one is kept until GC.
- **Live worktree snapshot:** one mutable pointer per worktree (path → file version), updated by the watcher on each save. Only the changed paths' entries change. Its snapshot-level derived facts (propagated effects) are recomputed on change, which takes milliseconds, and overwritten. This is safe because the worktree's indexer is its only writer.
- **Checkpoints:** an immutable snapshot of the current working state, keyed by a tree SHA computed without committing (`git add -A` into a temporary index via `GIT_INDEX_FILE`, then `git write-tree`; this includes untracked, non-ignored files). It's created on demand: at the start of an agent task, before and after an edit, when tests go green. This gives "what changed since the checkpoint" queries without touching git history. Checkpoints are pruned aggressively (keep the last N per worktree, or by age).
- **Commits** are immutable by commit SHA whether pushed or not. Pushing only matters for sharing across machines.
- **Local dependencies under development** (`:local/root`, e.g. signet → nacljc) are *not* library snapshots. They resolve to that repo's live worktree snapshot (or a checkpoint of it), so a project sees its sibling's current state. Immutable library snapshots are only for Maven-coordinate and git-SHA dependencies.
- **Retention:** keep tagged releases, `main`'s last N commits and live worktrees. Garbage-collect file versions that no snapshot references anymore.
- **Caveat:** clj-kondo resolves a file partly from knowledge of other namespaces (for example `:refer :all`, arity checks across namespaces). Facts that need that context are snapshot-level, not file-version-level. Spike S0.2 should list which ones these are.

**Dependencies are library snapshots, indexed on demand.**
- A dependency is identified by its coordinates and version: Maven `group/artifact@version` (plus the jar's SHA-256 as a guard), or a git dep's URL and SHA. Analysis covers the sources jar or the git tree.
- A library snapshot is **immutable**, like a commit snapshot. Once indexed, every project that uses that version reuses it.
- **Project snapshot = its own files + a set of library snapshots** (from the resolved classpath: `clojure -Spath` / `bb print-deps`).
- When a project snapshot is indexed, each dependency already in the database is just linked. Missing ones are queued for analysis. Until a library is done, edges into it resolve to `:unknown/external` with a `:pending` status, so queries never block on indexing.
- **Forward edges only, no stored back-pointers.** Usages live in the unit that contains the call site (a file version or a library snapshot), pointing at a target FQN. "Who uses X" is a query over the `:usage/to` index, scoped to a snapshot. So adding or changing a project never rewrites anything inside a library or another project. This avoids both write contention and cache invalidation.
- **The one cross-unit derived fact is propagated effects.** A library var's transitive effects depend on the versions of *its* dependencies, and those are chosen by the consuming project's resolution. So propagated effects are cached under a key made from the hash of the dependency closure (the lib plus resolved dep versions), and shared between projects that resolve the same closure.

### 6.2 Concurrency: many readers, one writer per snapshot

LMDB (and therefore Datalevin) serializes writes: one write transaction at a time, while readers run concurrently, each on its own consistent snapshot. That fits a design where:

- **Agents never write the graph directly in stage 1.** They change files and commits, and the indexer derives the facts. Two agents can't produce conflicting graph writes, because they don't produce graph writes at all.
- **Writers:** one indexer process per repo owns all writes. It updates the worktree snapshot(s) it watches and adds commit snapshots.
- **Readers:** any number of agents, through the CLI/MCP (and the read-only `q` escape hatch).
- **Deployment: one daemon owns the database; every client goes through it.** This was the 2025 architecture (`scittle-nrepl-bb-dl-db`). The daemon serializes writes in one queue, runs on-demand dependency indexing jobs (de-duplicated: two agents asking for the same library trigger one analysis), enforces read-only for agents in its API, and listens on a **Unix domain socket** (file-permission access control, no port) and/or 127.0.0.1. The CLI is a thin bb client; the MCP adapter is a thin stdio shim.
- **How the daemon reaches Datalevin. Spike S0.1 measures this rather than guessing:**
  - **(1) bb daemon + Datalevin pod.** Proven in 2025. Costs: every call is serialized over the pod's stdin/stdout, so chatty access patterns (many small queries, entity navigation) pay per round trip; the pod exposes only a subset of the API; transaction and query functions must be `inter-fn`/`defpodfn`; entities come back as copies, not lazy entities. Mitigation: push work into single Datalog queries and `pull` patterns, and do graph work (effect propagation) in the daemon on bulk-loaded edges.
  - **(2) bb FFI.** bb's FFI was merged in Aug 2026 and wasn't available in 2025. But Datalevin's Datalog engine and its storage encoding are Clojure/JVM code. Only the storage layer is native (`dlmdb`, an LMDB fork, plus `usearch`, used through JavaCPP/JNI). The Python binding goes through a JVM bridge for the same reason. So FFI from bb would only reach raw key-value storage, and we'd have to reimplement Datalevin's encoding and query engine. **Not viable for Datalevin.** FFI does make SQLite or DuckDB (both have bb FFI libraries) usable in-process, with recursive SQL for graph queries, but that gives up Datalog. That's a separate decision, listed as O8.
  - **(3) JVM daemon with Datalevin as a library (in-process).** Full API, no pod subset, no serialization hop, lazy entities, and clj-kondo can run in-process as a library too. JVM startup doesn't matter for a long-running daemon. Clients stay bb (fast start) over the Unix socket. Costs: JVM memory footprint, Java 21 `--add-opens` flags, and the daemon is no longer bb.
  - **(4) `dtlv serv` on 127.0.0.1, with RBAC** (daemon as the only `alter` user, agents as `view`). Full API on the server side, but a network hop plus client-side caching. A fallback only.
  - Current leaning: **(3) if S0.1 shows the pod's round-trip cost or missing API matters for the real query mix; otherwise (1).** The 2025 slowness came largely from the hop chain (browser → WebSocket → nREPL eval of code strings → bb → pod). Even with the pod, our path is two hops (CLI → daemon → pod); with (3) it's one.
  - **Not:** several independent processes opening the same database files in embedded mode. LMDB itself allows multi-process access, but Datalevin keeps per-connection state in process memory (caches, entity-id counters), and two writing processes could step on each other. Until the Datalevin docs or a test say otherwise, treat this as unsafe.
- **Stage 2 writes by agents** (form edits, effect overrides, notes) use **optimistic concurrency**. Each write carries the content hash of the version it was based on. Inside `with-transaction`, the writer re-reads the current hash and aborts if it changed, and the agent then re-reads and retries. LMDB's single writer rules out corruption; this rules out lost updates.

Open question O1: should usages be entities, or only `:var/calls` / `:var/refs` edges? Entities cost more storage but answer "show me the call sites with line numbers", which agents want for edits.

## 7. Effect (purity) analysis

### 7.1 Why it matters here

- **Agent safety.** Pure functions can be evaluated in a REPL without approval, which helps agents explore. Impure ones need care.
- **Refactoring and impact.** Moving, reordering, memoizing or caching are safe for pure code.
- **Testing.** Pure functions are the natural targets for generated property tests.
- **Later stages.** With evaluation-gated edits (§10), purity decides what a validation load is allowed to run.

### 7.2 Effects are a set, not a flag

Binary pure/impure doesn't hold up in real code. Each var gets a set of effect keywords:

| Effect | Examples (seed table, extensible) |
|---|---|
| `:io/fs` | `slurp`, `spit`, `clojure.java.io/*`, `babashka.fs` writes |
| `:io/net` | http clients, sockets |
| `:io/process` | `babashka.process/*`, `clojure.java.shell/sh` |
| `:io/console` | `println`, `print`, `prn`, `printf`, `flush`, `newline` |
| `:io/log` | `clojure.tools.logging/*`, `taoensso.timbre/*`, `taoensso.trove/*`, telemetry |
| `:state/write` | `swap!`, `reset!`, `compare-and-set!`, `vreset!`, `vswap!`, `alter`, `ref-set`, `commute`, `send`, `alter-var-root`, `set!` |
| `:state/read` | `deref`/`@` of an atom, ref or volatile (makes the result depend on time) |
| `:state/define` | `intern`, runtime `def`, `create-ns`, `remove-ns` |
| `:nondet` | `rand`, `rand-int`, `rand-nth`, `shuffle`, `random-uuid`, `System/currentTimeMillis`, `System/nanoTime`, `java.time` "now" |
| `:concurrency` | `future`, `thread`, `pmap`, `promise`/`deliver`, `core.async` puts/takes |
| `:eval` | `eval`, `load-string`, `load-file`, runtime `require` / `requiring-resolve` |
| `:unknown/java` | Java interop not on the allow-list (`Math/*` and `String` methods are allowed) |
| `:unknown/external` | a call into a library var with no analysis and no seed entry |
| `:unknown/param` | the function calls one of its own parameters or locals (higher-order) |
| `:unknown/dispatch` | a multimethod or protocol call where not all implementations are known |

**Derived views:** `:pure` = empty set. `:pure-modulo-logging` = only `:io/log` (and optionally `:io/console`). `:deterministic` = no `:state/read`, `:nondet` or I/O. `:unknown` = only `:unknown/*` effects. Views are queries, not stored labels.

### 7.3 Local effects

For each var:

- **Calls to seed primitives.** Each one adds its effect.
- **Calls or references to other vars.** These become graph edges, resolved by propagation (§7.4).
- **Calls in call position on a local or parameter.** These add `:unknown/param`. They're detected by walking the form with locations, because clj-kondo's usage data doesn't mark call position for locals. (Verify this in Spike S2.)
- **Interop.** Instance and static calls not on the allow-list add `:unknown/java`.
- **Top-level non-def forms** are not vars. They're reported separately as load-time effects of their namespace.

### 7.4 Propagation

1. Build a directed graph over vars. The edges are `:call` **and** `:ref` usages. Treating a reference as possible use over-approximates (a function stored in a map may never run), but it's sound for higher-order core functions like `(map f xs)`.
2. Compute strongly connected components (Tarjan) so that recursion and mutual recursion collapse into one node.
3. Process SCCs in reverse topological order: `effects(scc) = ⋃ local(v ∈ scc) ∪ ⋃ effects(callee scc)`.
4. For each var and effect, record one **witness**: either the primitive that introduced it, or the callee it came through. Following witnesses gives a "why" chain, such as `my.app/save-user → my.app.db/insert! → next.jdbc/execute!` (`:io/net`).
5. **Multimethods and protocols:** a call site joins the effects of every known implementation. If implementations could exist outside the analyzed code, add `:unknown/dispatch`.
6. **External libraries:** use the seed table entry if there is one. Otherwise use clj-kondo analysis of dependency jars if enabled (O4). Otherwise add `:unknown/external`.
7. **Declared effects win.** `^{:effects #{}}` metadata on a var, or an `effects.edn` override file, replaces the inferred local set and is marked `:declared`. This lets a human say "observationally pure" (for example, local transients or a memo cache) and handles library macros.

Recomputing the whole fixpoint after every file change is fine. A few thousand vars take milliseconds, and full recompute is simpler and less bug-prone than incremental updates.

### 7.5 Known weaknesses (stated so reviewers can attack them)

- **False "pure" is the dangerous error.** Sources: interop missing from the deny-list; effects hidden inside macros clj-kondo can't see through; `binding` of dynamic vars; reflection; `eval`'d strings.
- **Over-approximation makes things look less pure than they are.** References that are never called, and local atoms that never escape.
- **Laziness.** `(map println xs)` only has an effect once realized. We ignore this and report the potential effect.
- **Exceptions** are not treated as effects (configurable later).
- **`.cljc` with reader conditionals** can have different effects per platform, so effects are computed per `:lang`.

## 8. Agent interface (MCP tools / CLI subcommands)

All outputs are compact EDN or JSON with hard size limits. They report counts ("47 callers, showing 20") and accept `:limit` and `:offset`.

| Tool | Input | Output |
|---|---|---|
| `def` | FQN or unqualified name (+ ns context) | location, arities, doc, effect summary, `:source` optional |
| `source` | FQN | verbatim source of the form |
| `callers` / `callees` | FQN, depth (default 1) | FQNs with file:line, grouped by ns |
| `impact` | FQN | transitive callers by ns, including the tests that reach it |
| `ns` | ns name | ns doc, requires and aliases, public vars with one-line docs and effect views |
| `ns-deps` | ns name, direction | namespace dependency edges |
| `effects` | FQN | effect set, view labels, why-chain per effect, inferred vs declared |
| `find` | text | name and docstring search (substring or full-text) |
| `unused` | ns prefix | vars with no usages (excluding entry points and tests) |
| `q` | Datalog query | escape hatch, read-only |

Name resolution must accept what agents actually type: an unqualified name inside a namespace context, an alias-qualified name (`str/join`), or a full FQN.

## 9. Success criteria (stage 1)

Proposed targets. **These are exactly what should be revisited in review.**

| # | Criterion | How measured | Proposed target |
|---|---|---|---|
| S1 | Caller accuracy | 50 random vars across 3 repos, compared with clojure-lsp references | recall ≥ 98%, precision ≥ 98% |
| S2 | Freshness | save a file, then query | index updated ≤ 1 s for a typical file |
| S3 | Cold index | full index of the author's largest bb repo | ≤ 15 s (measure first, then set) |
| S4 | Purity soundness | hand-labeled set of ~100 vars | false-pure ≤ 2%; `:unknown` ≤ 20% |
| S5 | Agent benefit | fixed task set (10–15 tasks across 3 repos), Claude Code with vs without the tools, 3 runs each | ≥ 25% fewer tokens **and** no drop in task success |
| S6 | Tool ergonomics | transcript review | the agent picks the tools unprompted (via CLAUDE.md guidance) in ≥ 80% of relevant moments |

**Kill / rethink criteria:** if S5 shows less than 10% savings with no quality gain, stop at "useful CLI for humans" and don't build later stages on it. That result is still worth having: it would say that for compact Clojure codebases, grep plus a REPL is already close to optimal. If S4 can't get false-pure under 5%, demote purity from "safe to eval" to "advisory hint".

## 10. Later stages (context only, not designed here)

- **Stage 2: form-level edits, written through to files.** Agents replace or insert whole top-level forms by FQN. The proposed namespace is loaded in a fresh SCI context (and optionally tests are run). On success, the form is written back into the file with rewrite-clj (formatting and comments kept) and the change is recorded with per-form history. Files stay the source of truth.
- **Stage 3: database as source of truth, files exported.** This happens only if stage 2 shows a clear, measured win that is blocked by the file round-trip. The most likely case is small local models, where checked, atomic form transactions make up for a sloppier editor.

Stage 1's schema choices that keep these doors open: stable var identity, verbatim `:var/source` with spans, ordered top-level forms, and per-file provenance.

## 11. Open questions

- **O1.** Usages as entities versus plain edges (see §6).
- **O2. How the daemon reaches Datalevin:** pod (1) vs JVM in-process (3), decided by S0.1 measurements (§6.2). Datalevin doesn't keep transaction history or as-of views as far as we know, which is why versions are modeled explicitly in §6.1 (verify this).
- **O3. clj-kondo invocation.** Use the pod (`pod.borkdude.clj-kondo`) or shell out to the binary with EDN output? This affects incremental speed and the use of the cache.
- **O4. Dependencies.** Analyze dependency jars (clj-kondo `--dependencies` with cache) to cut `:unknown/external`, or keep a curated seed table? Possibly both.
- **O5. `.cljc` and ClojureScript.** Per-`:lang` var entities, or one entity with per-lang attributes?
- **O6. Pure-function auto-eval.** Should agents be allowed to evaluate `:pure` functions without approval? That depends on S4 results and on the effect lattice being right.
- **O8. Datalog vs SQL.** bb FFI makes SQLite/DuckDB usable in-process from a bb daemon. Is Datalog (rules, recursive queries, schema-free facts) worth the pod or JVM cost compared with recursive SQL CTEs? The current answer is yes (Datalog fits the fact model and the author's stack), but a reviewer could argue otherwise.
- **O7. Recursive queries.** Use Datalog recursive rules for transitive callers, or precompute closures in Clojure? Datalog rules are more elegant; Clojure is more predictable for performance.

## 12. Instructions for reviewers (other LLMs)

Please be critical. In particular:

1. **Cut scope.** What in stage 1 is unnecessary for G1–G4? Earlier reviews of a sibling design only added features, and that project stalled.
2. **Attack the effect analysis (§7).** Where will it say "pure" when the function isn't? What Clojure idioms break the propagation rules? Is the effect vocabulary right?
3. **Challenge the success criteria (§9).** Are the targets meaningful, measurable and set at the right level? Is the A/B design (S5) sound, and what would confound it?
4. **Name prior art** for Clojure specifically that this duplicates (clojure-lsp features, existing MCP servers, purity analyzers) and say what it would take to build on it instead.
5. **Answer the open questions (§11)** where you have a grounded opinion. Say how confident you are and why.

Please don't propose UI, cloud deployment or multi-user features.
