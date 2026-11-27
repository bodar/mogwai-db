# One name authority for labels and property keys, then intern property keys

**Status: Stage A LANDED (2026-11-26). Gate A PASSED (owner, 2026-11-26): a sane path. The Stage A
finish round landed A-f1, A-f2, A-f3, A-f5, N1–N3 (648eec92, e24da098) and merge-map-null-token
(420e020f, 6be6de05: A-w1–A-w3, A-f4, A-f6). The reuse round landed N4–N7, F-a, F-b, F-d and
`merge-map-label-seek` (b293d5c3, 45ca76bd, 27d3df31, 8f83775b, d1dc2695). Next: the round in
"Next round — pre-B1 (from the 2026-11-26 reuse round)" (P1 first), then Stage B.**

**How a gate works (owner, 2026-11-26).** A gate asks one question: is this a sane path? The numbers
(line counts, stop rules) are evidence for that judgement, not automatic stops. If the path is sane,
run more rounds on the same stage until it lands properly (follow-ups, fixes, clean-ups). Then start
the next stage. Stop only for a wrong direction.

**Source.** `docs/outstanding-work.md` §4 "Shared substrate: compiler internals": `name-interning`, then
`property-key-interning`. Background is in `docs/2026-11-25-storage-density-plan.md` S6 and Q3.
Scope: element labels (`labels`, `vertex_labels.label`, `edges.label`) and property keys
(`vertex_properties.key`, `edge_properties.key`, `vertex_property_cardinality.key`, `property_fts.pk`).
Step labels (`as()`/`select()`) are out of scope.

**Rules for every item.**
- No answer changes. No new decline. Nothing may depend on data size.
- No migration code. The project is pre-alpha. A schema change may make an old store unreadable. If an
  item makes an upgrade shim dead, delete the shim (for example `upgradePropertyFts` in `src/storage.ts`).
- **Earn its keep.** Each commit message states the net production lines and the measured effect. A
  large change for a small saving is a reason to stop and report, not a reason to land.
- Be mechanically sympathetic. A name resolves to an id inside the SQL statement, at run time, through a
  UNIQUE-index seek. Do not cache names in JS on the compile path: the edge compiles without the store.
- An unknown name resolves to no rows. It never causes an error. A write interns a name the first time
  it uses it.
- Measure with the LDBC harness in the session scratchpad `ldbc-mogwai/` (`load.ts`, `bench.ts`, data
  in `../ldbc/`). If it is gone, rebuild it as a `scripts/bench/` instrument. Get the size breakdown from
  `dbstat` grouped by `name` (`nix shell nixpkgs#sqlite -c sqlite3`). The corpus ratchets are
  `mise run sql-hygiene` and `mise run sql-plan`.

## Scout facts (verified 2026-11-26, trunk `d8a7a7d1`)

**F1. Label sites: 29 sites in 12 files, in three patterns.**
- **Resolve (name to id), 8 sites.** `labelIds` (`src/compiler/rel/build.ts`) is already the shared
  reader (`label IN (SELECT id FROM labels WHERE name IN (…))`); `BaseGraph.edgeLabelMatch` and
  `hasLabelPredicate` (`source.ts`) use it. Five hand-written copies are in `src/compiler/rel/write.ts`:
  `namedLabelIds` (`dropLabel`), the `labelId()` scalar in `endpointSeek`, `labelSeek`, the `T.label`
  probe in the mergeV candidate test, and the label filter in the mergeE candidate test. Raw SQL is in
  `directedAdjacency` (`src/services/catalog/olap/kernel.ts`). (`GraphStore.dropVertexLabels` was
  here; A5 deleted it.)
- **Intern (write), 6 sites.** `internLabels` (`write.ts`, addV/addE). Two inline copies of its upsert
  plus a lookup join (mergeV and mergeE creation paths). `GraphStore.labelId`, memoized per load by
  `BatchingLoader` (`src/bulk.ts`); GraphSON, CSV and replication `_bulk_docs` all use it.
- **Decode (id to name), about 15 sites.** `labelTable`, `vertexLabels`, `edgeLabel`
  (`src/compiler/rel/element.ts`); `labelScalar`, `labelNames` and the `has(T.label, P)` arm of
  `hasTokenPredicate` (`source.ts`); five `scanAs('labels', …)` in `src/services/catalog/schema.ts`; raw
  SQL in `formats/drain.ts`, `formats/graphson.ts`,
  `fill` in `formats/csv.ts`, and `refresh.ts`.
- **Natural home:** a new `src/compiler/rel/names.ts` (resolve a set, resolve one name, decode, intern),
  plus a pure shape recognizer in `src/rel/names.ts` (passes in `src/rel/` never import
  `src/compiler/`). A store-side twin on `GraphStore` serves the raw-SQL sites.

**F2. Storage today.** `labels(id INTEGER PRIMARY KEY, name TEXT UNIQUE)`, `vertex_labels(node,label)`
with `vl_label`, `edges.label INTEGER` with `e_out`/`e_in`/`e_label`. An unknown label on read gives an
empty `IN` set, so no rows. A write interns by `INSERT … ON CONFLICT(name) DO UPDATE SET name=name
RETURNING id`. Label order (`ORDER BY lid`, the first-label pick) is interning order; keep it.

**F3. Key sites.** About 95 references to the `key` column in `src/compiler/rel`, `src/rel` and
`src/services`, plus about 45 raw-SQL lines outside the compiler. Only `keyMembership` (`build.ts`) is
shared. About 20 filter sites hand-write `eq(col(…,'key'), compilerText(key))` or `propertyKeyExpr`.
Output sites read `key` as a name. Key-to-key joins stay correct on ids. Passes: `trigramSeek`
(`semijoin.ts`) matches the key literal through `literalEq(…, 'key')`; `seekable` refuses any subplan
in a lifted seek, so a `key = (SELECT id FROM keys …)` would silently lose the `(key, value)` seek unless
the recognizer admits the lookup; `membership`/`readsTable` treat any table-reading subquery as
data-sized.

**F4. Edge compile.** A compile never reads the store (`src/compiler/plan-cache.ts`). Labels already
resolve at run time as an uncorrelated subquery; keys use the same form. EXPLAIN (bun:sqlite, 200k rows):
`key=(SELECT id FROM keys WHERE name='age') AND value=5` seeks `vp_kv (key=? AND value=?)` in 0.07 ms;
the `IN` form seeks the same; an unknown key gives 0 rows in 0.01 ms; a range seeks
`(key=? AND value>? AND value<?)`; a correlated EXISTS seeks `vp_nk (node=? AND key=?)`. A decode is one
INTEGER PRIMARY KEY seek per row.

**F5. Size (LDBC sf0.1).** 16 vertex keys over 1.88M rows (14.8 MB of key text), 4 edge keys over 251k
rows (2.5 MB). The key is stored three times per row (table and two indexes): about 44 MB for vertices,
7.5 MB for edges, minus about 6 MB for the integers. `property_fts.pk` adds up to about 10 MB after S1.
**Expected saving: about 45–55 MB.** C0 measured 60.4 MB, 9.7% of the vacuumed store (623.9 MB); see
Stage C, C0.

## Stage A — element labels resolve in one place

1. **A1. Create the name authority.** Add `src/compiler/rel/names.ts`. Move `labelIds` into it as
   `nameIds(dict, args)`. Add `nameId(dict, nameExpr)` (scalar; correlated when the operand is a
   column), `nameOf(dict, idExpr)` and `withNames(dict, input, idCol)` (decode), and `internNames(dict,
   names)` (from `internLabels`). `dict` is `'labels'`; Stage C adds `'keys'`. Add `isNameLookup(plan)`
   in `src/rel/names.ts`. Acceptance: SQL byte-identical; unit tests for the recognizer.
   **Landed (3419cdb5), pure move.** `src/compiler/rel/names.ts` holds `nameIds` (was `labelIds`; it also
   takes a `string[]`, so `namedLabelIds` is deleted), `internNames` (was `internLabels`) and `dictScan`
   (replaces `LABELS_COLS` and the eight hand-built `labels` scans in `write.ts`). SQL is byte-identical;
   no baseline moved. `test/compiler/name-dict.exec.test.ts` tests the dictionary. **Remains:** nothing.
   `nameId`, `nameOf`, `withNames` and `isNameLookup` land with their first consumers (A2, A4).
   **Pre-A2 fix landed (7b71ba45), answer-changing, its own commit.** A Map-valued `mergeV`/`mergeE`
   reads a list `T.label` as several labels. It no longer refuses a batch whose drivers differ by
   `T.label`. Mechanism: `mapLabelNames` in `src/compiler/rel/write.ts` explodes the label; the creation
   path writes through `bindLabels`. **`merge-map-label-seek` landed (8f83775b).** A vertex map driver
   ranks its `T.label` as one more candidate in the one per-driver pick, and seeks through `labelSeek`
   only when the label is strictly more selective. Mechanism: `mapDrivers`/`mergeVFromMap` in
   `src/compiler/rel/write.ts` (`LABEL_PICK`; `without` reads the retained pick). Re-upsert is 37 ms at
   1k and 308 ms at 8k (8.3×; before, 321 s). No baseline moved. **Remains:** nothing.
2. **A2. Route the five `write.ts` resolve copies through `nameIds`/`nameId`.** Delete `namedLabelIds`.
   Acceptance: bytes the same or smaller; no `sql-plan` regression; merge, `dropLabel` and scale tests
   green. After A1.
   **Landed (6d52bf33), with A3.** `names.ts` adds `nameId` (one name's id, one UNIQUE seek).
   `endpointSeek`, `labelSeek` and the mergeV/mergeE candidate tests in `write.ts` use it. `labelSeek`
   now seeks `vertex_labels` through `vl_label`. `dropLabel` already used `nameIds` (A1). No answer change,
   no baseline move, `sql-plan` the same. Scaling 1k→8k is 5.4×–9.8×. **Remains:** nothing.
3. **A3. Route the mergeV and mergeE inline intern copies through `internNames`.** Use `RETURNING id,
   name` and delete the second lookup scan where the returned rows are enough. Acceptance: smaller SQL,
   net lines negative, `test/compiler/merge-scale.exec.test.ts` green. After A1.
   **Landed (6d52bf33), with A2.** mergeE's inline upsert and second `labels` lookup are now the relation
   form of `internNames`; the rows join its `RETURNING (id, name)` by name. mergeV already wrote through
   `bindLabels` (7b71ba45). Net production lines -6. **Remains:** nothing.
4. **A4. Route the decode sites through `nameOf`/`withNames`** (element.ts, source.ts, the five catalog
   scans). `hasTokenPredicate`'s P-over-name arm stays a join through `withNames`. Acceptance:
   byte-identical. After A1.
   **Landed (87a38aa3).** `names.ts` adds `nameOf` (one id's name, one primary-key seek) and `withNames`
   (a relation's ids decoded to `lid`/`name`). `element.ts`, `source.ts` `BaseGraph` and the five
   `services/catalog/schema.ts` scans use them; `labelTable` and `edgeLabel` are deleted. The SQL plan is
   the same; only alias numbers and `=` operand order change (corpus total -1873 bytes). No answer
   change, no baseline move. **Remains:** nothing.
5. **A5. Add store-side twins and route the raw-SQL sites.** `GraphStore.nameId`, `internName`,
   `namesOf(dict, ids)`. Route `labelId`, `dropVertexLabels`, `vertexLabels`, `labelName`, the bulk memo,
   the olap `directedAdjacency`, drain, graphson, csv `fill` and refresh. Acceptance: format, replication
   and `test/bulk.test.ts` green.
   **Landed (61a3f576), reduced scope.** It deletes the dead `GraphStore` label methods (`src/storage.ts`).
   The test graph helper (`test/support/graph.ts`) no longer uses them. The six raw-SQL label sites stay
   as they are: each is a one-line JOIN or IN, and a `names.ts` fragment adds lines. No SQL change, no
   baseline move. **Remains:** the `src/sql/names.ts` fragment (`labelIdsIn` plus the decode join) goes to
   B5. F1 no longer names the deleted methods.
6. **A6. Add a guard.** In `scripts/arch-check.ts`: only `names.ts` builds a scan of `labels`; only
   `storage.ts` names `labels` in raw SQL. One L2 test: `hasLabel('nope')`, `out('nope')`,
   `has('nope','k',v)`, `E().hasLabel('nope')`, `dropLabel('nope')` give no rows or a no-op, never an
   error. After A2–A5.
   **Landed (95f6651d), RelIR half only.** `scripts/arch-check.ts` fails the build when a file other than
   `src/compiler/rel/names.ts` builds a RelIR scan of `labels`. `test/L2-sql/unknown-label.sql.test.ts`
   tests the five unknown-label shapes. No baseline move. **Remains:** the raw-SQL half of the guard
   (`\b(FROM|JOIN|INTO)\s+labels\b`) goes to B6. The raw sites do not go through `names.ts` yet. No
   allowlist was added.

**Stage A landed (2026-11-26).** A1–A6 are on trunk (3419cdb5, 6d52bf33, 87a38aa3, 61a3f576,
95f6651d), plus the answer-changing merge fix 7b71ba45. No baseline moved except the mergeV
`sql-hygiene` bytes in 7b71ba45 (6611 → 8622, reason in that commit). A4 met "same plan, smaller SQL"
(-1873 bytes over the corpus), not "byte-identical": only alias numbers and `=` operand order changed.

**Stage A follow-ups (from review, order of value).**
- **A-f1. Close the arch-rule bypass: un-export `dictScan`.** A6's rule matches only `table: 'labels'`
  and `scanAs('labels'`. A file outside `names.ts` that calls `dictScan('labels', fresh)` passes the
  check (planted probe, exit 0). Only `names.ts` uses `dictScan`. Remove its `export`; this closes the
  hole by structure. Do it before Stage B adds `'keys'` to the same seam.
- **A-f2. Remove the `withNames` `on`-callback side channel.** `BaseGraph.hasTokenPredicate`
  (`src/compiler/rel/source.ts`) gets `valuePred`'s result by assignment inside the `on` callback. It is
  correct only because `withNames` calls `on` once, synchronously. Lower P on a name column first, or
  let `withNames` return "no predicate". No answer changes today.
- **A-f3. Document that `nameId` is NULL for an unknown name.** mergeE's `labelOk` is now
  `clabel = nameId(lbl)`, which is NULL, not FALSE, for an unknown label. It is safe in a positive ON
  clause. Add a comment at `labelOk` and in the `nameId` docstring: do not negate it. Fix the docstring
  SQL example, which names `labels` but the function takes `dict`.
- **A-f4. Add a mergeE numeric-label test.** A3 joins wanted rows (integer `5`) to the `RETURNING`
  text `'5'`. That join is the one place where affinity could drop a row. Probed correct; the test in
  `test/compiler/name-dict.exec.test.ts` covers mergeV only.
- **A-f5. Remove the `ScanHints` alias pair from the `names.ts` signatures** (`dictScan`, `nameIds`,
  `nameId`). It only keeps old alias spelling. Do it when a baseline may move for another reason.
- **A-f6. Small cleanups.** Name the `labelIsList` CASE lambda once (`labelListed`), used twice in
  `write.ts`. Fix the header comment of `test/compiler/element-id-param.exec.test.ts` (`labelIds` →
  `nameIds`).

**A-f1, A-f3, A-f5 and the A-f6 test header landed (648eec92).** `dictScan` is private to
`src/compiler/rel/names.ts`, so `tsc` rejects a bypass of the name authority. The `nameId` docstring
says the result is NULL for an unknown name and is safe only in a positive `=`; mergeE's `labelOk`
points at it. `ScanHints` is gone from the `names.ts` signatures (SQL aliases only, no baseline moved).
A new test in `test/compiler/name-dict.exec.test.ts` covers mergeE with an unknown label. **Remains:**
nothing for these items. A-f2, A-f4 and the A-f6 `labelListed` lambda are separate items.

**Item from 7b71ba45:** `merge-map-label-seek` landed (8f83775b, see A1 above). **Remains:** nothing.

**Depth gaps seen in review (pre-existing, not Stage A scope).** These decline on trunk before and after
Stage A: `label()` as a `choose`/`coalesce` arm (`g.V().coalesce(outE().label(), constant('none'))`),
`has(T.label, TextP.regex(…))`, `hasLabel(TextP.startingWith(…))`, and `hasLabel(within(…))`/
`without(…)`. Each is a row in `docs/outstanding-work.md` (F-d): `haslabel-predicate` (every
`hasLabel(P)`), `token-regex` (`regex` on `T.label`/`T.id`) and `label-arm-string-constant` (a `label()`
arm beside a string `constant()` arm).

### Next round — reuse proposals (Stage A residue, before B1)

- **N1. `labelOwners(kind, fresh, hints?)` in `names.ts`.** One builder for the (owner, label) relation:
  `vertex_labels(node, label)` for a vertex, `edges(id, label)` for an edge. Route about 10 hand-built
  scans through it: `source.ts` `hasLabelPredicate`, `hasTokenPredicate`'s `T.label` arm, `labelScalar`,
  `labelNames`, `hasAnyLabel`; `element.ts` `vertexLabels`; `write.ts` `labelSeek` and the mergeV
  candidate probe. Four `kind` ternaries go. Expect about 25–30 lines removed; SQL the same apart from
  aliases. Optional: extend A6's arch rule to `vertex_labels` read scans.
- **N2. Merge the vertex and edge arms of `labelScalar` and `labelNames`.** After N1. One path:
  `labelOwners(kind)` → `withNames` → `firstOf` ordered by `lid` (equal to the vertex arm's `label`). The
  edge arm scans `(id, label)` instead of all edge columns. Expect about 15 lines removed.
- **N3. Delete `VERTEX_LABEL_COLS` in `write.ts`.** Use `OWNED_BY.vertexLabels.cols`, which already
  declares the same columns. Do it with N1; optionally add one `labelTargets(fresh)` for the four
  write-target scans (`bindLabels`, addV, mergeV, mergeE). No SQL change.

**N1, N2, N3 and A-f2 landed (e24da098).** `labelOwners(kind, fresh, of?)` in
`src/compiler/rel/names.ts` (backed by `LABEL_OWNERS` in `build.ts`) is the one (owner, label) relation.
`labelScalar` and `labelNames` use one path for both kinds. `withNames` has no `on` callback.
`VERTEX_LABEL_COLS` is gone; the label write targets use one `ownedTarget` from `OWNED_BY`. No answer
changed. The `sql-hygiene` baseline moved for alias churn only. **Remains:** nothing.

### Stage A finish — review notes to verify (dropped as low-reach, but cheap to settle)

- **A-w1. The §3 row from `7b71ba45` says a non-string map label "becomes its text".** A boolean does
  not: `g.inject([(T.label):true,name:'n']).mergeV().label()` gives `'1'`, not `'true'` (`json_extract`
  then `CAST AS TEXT`). Make the label text follow the one value-to-text rule the rest of the system
  uses, or correct the row. Pick the smaller change; no Java emulation.
- **A-w2. A NULL label in a mergeE map matches an existing edge.** `g.inject([(T.label):null,(OUT):1,
  (IN):2]).mergeE()` matches `knows`. The constant `mergeE` path and the reference refuse a null map
  value ("mergeE() does not allow null Map values - check: label"). Make the map path agree with the
  constant path. Also check the mergeV map path for a NULL label (it may treat the map as named).
- **A-w3. A labelless vertex and the default label.** `g.inject([name:'x'],[(T.label):'vertex',name:'x'])
  .mergeV()` now creates 2 vertices; the reference gives 1 (`Vertex.DEFAULT_LABEL`). Trunk refused it
  before. Decide from the existing labelless-vertex model in `docs/limitations.md`: if a labelless
  vertex is a documented divergence, add this case to that row; otherwise fix it.

### Stage A finish — parked item (resume point)

**LANDED as `420e020f` + `6be6de05` (M0, M1 done; `CI passed`).** A-w3 is not a wrong answer: under the TinkerPop 4 multi-label default, `addV()` makes a vertex with no labels (`ElementMap.feature` `zero_label_vertex`), so 2 vertices is correct. `6be6de05` rewords the §3 row to say so.

~~**`merge-map-null-token` is BUILT but NOT LANDED.**~~ It covers A-w2, A-w3, the A-w1 docs fix, A-f4 and
the A-f6 `labelListed` lambda. The commit is `4f95f2db` on branch `wf/merge-map-null-token-1-0`
(worktree `.claude/worktrees/wf_bc503f19-1bd-8`). The builder had to report before `mise run ci`
printed a verdict. Its logs show check, lint, arch, binds, sql-hygiene and build clean, all 10 test
brackets PASS, and every L8 bracket at 0 fail. But no `CI passed` line was seen. Its base is `aa29ea83`,
so it does not include `e24da098`, which also changed `src/compiler/rel/write.ts`.

What the commit does (`src/compiler/rel/write.ts`):
- `refuseDrivers(carrier, pairPred, message, guard, fresh, withKey?)`: one LIMIT-1 guard statement over
  the carrier's map pairs. The mergeV `T.id`, mergeE `T.id` and mergeE list-label guards use it.
- `refuseNullTokens(op, carrier)`: a `T`/`Direction` key with a null value raises
  `<op>() does not allow null Map values - check: <key>`, the constant path's sentence.
- `isTokenKey(pair, t, v)` replaces the two duplicate `isToken` closures; `labelListed` is named once.
- `docs/limitations.md` §3: the non-string map label row is corrected (A-w1: an integer gives its
  digits, `true` gives `'1'`, `2.0d` gives `'2'`, a datetime gives epoch ms). A new row covers a merge
  map with no label (A-w3).
- 3 new tests in `test/compiler/name-dict.exec.test.ts`.

Plan items, in order:
- **M0. Rebase `wf/merge-map-null-token-1-0` onto trunk (`e24da098` or later) and get a CI verdict.**
  Resolve any `write.ts` conflict against `ownedTarget`/`labelOwners`. Run `mise run ci` unpiped and read
  `CI passed`. This is the only prerequisite for M1.
- **M1. Land `merge-map-null-token`.** After M0. Then A-w1, A-w2, A-w3, A-f4 and A-f6 are done.

### Stage A finish — follow-ups from review (all minor; no answer changes)

- **F-a. The `dictScan` docstring overclaims.** It says no caller outside `names.ts` reads `labels`
  directly. `src/formats/csv.ts` `fill(store, 'labels', …)` (CSV edge export) does. Say "no RelIR
  caller". The raw-SQL site itself goes to B5. Cheap; do it with the next commit that touches `names.ts`.
  **LANDED as `45ca76bd` (with N5, `CI passed`).** Mechanism: the `dictScan` docstring in `names.ts` now
  says "no RelIR caller". **Remains:** nothing for F-a (the CSV raw-SQL site is B5).
- **F-b. Physical label facts live in two compiler tables.** `LABEL_OWNERS.vertex`/`.edge`
  (`src/compiler/rel/build.ts`) repeat `OWNED_BY.vertexLabels`/`.edges` (`src/compiler/rel/write.ts`).
  Reads use the first, writes the second. A third copy is `src/sql/schema.ts`. N6 below removes the
  compiler duplicate. `src/services/catalog/schema.ts` still scans `vertex_labels` by hand; N4 removes it.
  **LANDED as `27d3df31` (with N4 + N6, `CI passed`).** Mechanism: `OWNED_BY` spreads `LABEL_OWNERS`/
  `PROPERTIES`; the catalog reads through `labelOwners`. **Remains:** nothing for F-b.
- **F-c. `labelScalar` re-reads `edges` for an edge already in scope** (`g.V().outE().label()`,
  `g.E().order().by(T.label)`): one rowid seek per row. It existed before this round and scales
  linearly (1.82 ms at 1k, 6.91 ms at 8k, 3.8×). Not a defect. **Recorded** in `docs/outstanding-work.md`
  under `label-probe-edge-col`, which has the same fix.
- **F-d. Depth gaps (pre-existing, clean declines, no wrong answer).** **LANDED as `b293d5c3`
  (`CI passed`).** Recorded in `docs/outstanding-work.md` with the list above: `haslabel-predicate`,
  `token-regex` and `label-arm-string-constant`; the F-c self-seek is under `label-probe-edge-col`.
  Mechanism: docs-only rows; no code change. **Remains:** nothing for F-d.

### Next round — reuse proposals (before B1)

- **N4. The catalog reads label rows through `labelOwners`.** `src/services/catalog/schema.ts`
  `vertexLabels`, `properties` and `edgeTriples` hand-write `scanAs('vertex_labels', …)` three times.
  Use `labelOwners('vertex', fresh)`. Then `LABEL_OWNERS` is the one place that names the physical label
  table and owner column. No column clash (the other scans already rename). One Project node less per
  scan; same rows, so no answer change.
  **LANDED as `27d3df31` (`CI passed`, no baseline moves).** Mechanism: `src/services/catalog/schema.ts`
  reads `(owner, label)` rows through `labelOwners`; `scripts/arch-check.ts` confines a `vertex_labels`
  literal to `build.ts`. **Remains:** nothing for N4.
- **N5. One `labelArray` path for both kinds.** `BaseGraph.labelArray` (`source.ts`) has a kind ternary;
  `element.ts` `vertexLabels` hard-codes `'vertex'`. Give `vertexLabels` a `kind`. An edge has one
  `labelOwners` row, so `json_group_array` gives the same one-name array; `COALESCE(…, '[]')` still covers
  a vertex with no labels. Add `ownedNames(kind, fresh, of)` = `withNames('labels', labelOwners(kind,
  fresh, of), 'label', fresh)` in `names.ts`; it replaces four written-out copies (`hasTokenPredicate`,
  `labelScalar`, `vertexLabels`, `labelArray`). Finishes N2.
  **LANDED as `45ca76bd` (`CI passed`, no baseline moves).** Mechanism: `ownedNames` in `names.ts`;
  `element.ts` `labelArrayOf(kind, owner, fresh)` serves `BaseGraph.labelArray` for both kinds.
  **Remains:** nothing for N5.
- **N6. Derive `OWNED_BY` table and owner from `LABEL_OWNERS`/`PROPERTIES`.** For example
  `vertexLabels: { ...LABEL_OWNERS.vertex, cols: [...] }`, and the same for `vertexProps`/`edgeProps`
  from `PROPERTIES`. Removes three duplicate facts (F-b); no SQL change. Leave
  `src/rel/passes/semijoin.ts` `SEEK_PROPERTIES`/`PROPERTY_OWNER` alone: `src/rel` must not import
  `src/compiler`.
  **LANDED as `27d3df31` (`CI passed`, no baseline moves).** Mechanism: `OWNED_BY` in `write.ts` spreads
  `LABEL_OWNERS.vertex` and `PROPERTIES`; `edges` stays literal (by rowid). **Remains:** nothing for N6.
- **N7. One `existsOf` (the `SELECT 1` probe) in `build.ts`.** Two private copies
  (`decorate.ts`, `boundgraph.ts`) and about 18 inline `make.project(… [['one', compilerInt(1)]])` +
  `{kind:'exists'}` sites (`source.ts` ×6, `write.ts` ×5, `map.ts` ×2, `list.ts`, `lower.ts`,
  `lower/filter.ts`). About 35–40 lines less; same SQL apart from aliases.
  **LANDED as `d1dc2695` (`CI passed`, no baseline moves).** Mechanism: `existsOf(matched, fresh,
  negated)` in `build.ts` is the one `EXISTS (SELECT 1 …)` probe; the two private copies are gone.
  **Remains:** nothing for N7.

**Needs-human questions from this round:** none.

### Next round — pre-B1 (from the 2026-11-26 reuse round)

**Deferred.**
- **F-c. An edge label read re-seeks the `edges` row already in scope.** Deferred: not a defect (linear,
  3.8× from 1k to 8k), and a local `ownScan` fix in `labelScalar`/`hasLabelPredicate` is a
  (consumer, shape) special case. Root cause: no rewrite removes a correlated scalar seek of a table
  on a rowid whose row is already in scope. The same cause gives `label-probe-edge-col`
  (`docs/outstanding-work.md` §2), so one substrate item serves both.
  - **SS1 (prerequisite, before F-c).** Add one `src/rel` pass that replaces a correlated scalar
    self-seek (`(SELECT c FROM T WHERE rowid = outer.T.rowid)`) with `outer.c`, after Calcite's
    removable self-join (`vendor/calcite/core/src/main/java/org/apache/calcite/rel/rules/LoptOptimizeJoinRule.java`,
    "removable self-join"). One rule per RelIR node kind. Acceptance: `g.V().outE().label()` and
    `g.E().order().by(T.label)` plans lose the `edges` seek; SQL bytes the same or smaller.
  - **F-c (after SS1).** Delete the per-consumer fix line in `label-probe-edge-col`; check that both
    witnesses take the pass. No resume branch (nothing was built).

**Follow-ups from review (major first; all minor, no answer changes).**
- **P1. Finish the `PROPERTIES` authority (from the N4 review, and the first reuse proposal below).**
  N4 made `PROPERTIES` the physical authority for property tables, but four sites still name the table
  by hand: `src/compiler/rel/element.ts` `vertexProps` (`table: 'vertex_properties'`, about line 136)
  and `edgeProps` (`'edge_properties'`, about line 179), and `src/services/catalog/schema.ts`
  `scanAs('vertex_properties'…)`/`scanAs('edge_properties'…)` (about lines 126 and 209). Nothing guards
  them. Route them through `PROPERTIES[kind]`, then extend the `scripts/arch-check.ts` label-table rule
  to property-table literals (`build.ts` only). Do P1 before B1: Stage B touches every one of these
  scans. `src/rel/passes/semijoin.ts` `SEEK_PROPERTIES`/`PROPERTY_OWNER` stays (clean-room boundary).
  **LANDED as `767bf29c` with R1 and R3 (`CI passed`, no answer changes, no baseline moves).**
  Mechanism: `PROPERTIES` in `src/compiler/rel/build.ts` holds each property table's columns, and
  `propertyScan`/`propertyRows` are the one scan of it. `scripts/arch-check.ts` allows a
  property-table literal only in `build.ts`. **Remains:** nothing.
- **P2. `merge-map-label-seek` cleanups.** (a) In `test/compiler/merge-scale.exec.test.ts`, move the
  describe "a map driver seeking by its label answers as by its name" above the mergeE comment block
  ("A mergeE SEARCH JOINS ITS OWN EDGE READ …"). That comment now reads as the header of the wrong
  describe. (b) The `mapEntrySeeks` doc in `src/compiler/rel/write.ts` says it seeks the "first STRING
  entry"; it seeks the picked entry (`SEEK_ORD`). Fix the wording.
  **LANDED as `268089db` (`CI passed`, test order and docs only, no baseline moves).** Mechanism: the
  map-label-seek describe now sits above the mergeE comment block, and the `mapEntrySeeks` docstring in
  `src/compiler/rel/write.ts` says it seeks the picked entry (`SEEK_ORD`). **Remains:** nothing.
- **P3. `docs/outstanding-work.md` row fixes (from the F-d review).**
  - `label-arm-string-constant`: change Reach to plausible. Add the witnesses
    `g.V().project('l').by(coalesce(outE().label(), constant('none')))`,
    `g.E().union(label(), constant('x'))`, `g.V().union(label(), constant('x')).dedup()`. Add the
    contrast `label().fold().unfold()` beside the same constant answers: the cause is the label-scalar
    column shape in the arm merge, not the host. Add the Where path `src/compiler/rel/boundgraph.ts`
    (`labelScalar`, `hasLabelPredicate`).
  - `token-regex`: the `T.id` resume is `has(T.id, within(…))`, not `T.label`. Name the cheaper label
    head: run the regex over the distinct `labels` dictionary (O(distinct labels), not O(rows)).
  - `label-probe-edge-col`: add a Where line (`src/compiler/rel/boundgraph.ts`). Point the Fix at SS1.
  - The Contents section counts are wrong (§1, §2, §3, §4). Recount at the next
    `update-outstanding-work` compaction.
  **LANDED as `cc95f59c` with P4 (`CI passed`, docs only, no baseline moves).** Mechanism: the three
  rows in `docs/outstanding-work.md` now carry the witnesses, Where paths and the SS1 Fix pointer.
  **Remains:** the Contents counts (§1–§4) are still wrong. Recount them at the next
  `update-outstanding-work` compaction. F-c says "delete the per-consumer fix line in
  `label-probe-edge-col`". That line is now gone: P3 replaced it with the SS1 pointer.
- **P4. Depth gaps seen in review (pre-existing, clean `UnsupportedTraversal`, not this plan's scope).**
  Record each as a `docs/outstanding-work.md` §3 row if it is not there yet:
  - Map drivers that come from `unfold()` of an injected list, from `project().by()` or
    `valueMap().by(unfold())`, or that sit inside `local(mergeV())`/`optional(mergeV())`; and `mergeV`
    over several traversers with `onMatch` (`RaisedByQuery`). Example:
    `g.V().hasLabel('person').project('name').by('name').mergeV()`.
  - `call('schema')` under `group().by(select('kind')).by(count())`, `order().by(select('kind'))` and
    `project(…).by(select(…))`. `filter`/`where`/`select`/`dedup`/`fold`/`union`/`count` answer.
  **LANDED as `cc95f59c` with P3 (`CI passed`, docs only).** Mechanism: §3 `R8-res` lists the
  `project()`/`valueMap()`/`unfold()` driver forms and points at `s3-write-in-child` and `o-seqguard`.
  The new §3 row `schema-map-by-key` holds the keyed `by()` over a Map row. **Remains:** nothing for P4.
- **Noted, no action.** Each vertex map driver now pays one capped `vl_label` probe (+3% to +14% at 8k,
  far under 2×; the commit names the reason). The two-unselective-criteria grid
  (`[(T.label):'l'+i%s, name:'n'+i/s]`) stays N^1.5, as on the parent commit.

**Reuse proposals.**
- **R1. One property-row scan builder (goes with P1).** `src/compiler/rel/write.ts` `PROPERTY_TABLE`
  (about line 515) re-declares the table and owner beside `OWNED_BY`, which already spreads
  `PROPERTIES`. About 14 hand-written `make.scan({ … table: spec.table … })` copies are in `write.ts`;
  the property column list is typed again in `element.ts` `vertexProps`/`edgeProps`, `source.ts`
  (`hasPropertyPredicate`, the values scan, about line 589), `modulator.ts` (about line 972) and
  `property.ts` `propCols`. Spread `PROPERTIES[kind]` into `PROPERTY_TABLE` (or move `cols` into
  `PROPERTIES` and delete `PROPERTY_TABLE`). Add `propertyRows(kind, fresh, hint?)` in `build.ts`,
  shaped like `labelOwners`. Delete the five no-op `PROPERTY_TABLE[elem === 'edge' ? 'edge' : 'vertex']`
  ternaries. Expect about 30–40 lines removed. **Check by a SQL diff:** `write.ts` declares `meta` as
  `'blob'`, `propCols` as `'json'`, and `write.ts` (about line 4912) branches on `column.type === 'json'`.
  Keep each consumer's meta type, or prove the SQL does not change.
  **LANDED as `767bf29c` with P1.** Mechanism: `PROPERTY_TABLE` and `propCols` are deleted; every
  property scan goes through `propertyScan`/`propertyRows` in `build.ts`. The SQL changes only in
  select-list column order (`meta` stays `'blob'`). **Remains:** nothing.
- **R2. `labelHits(name, fresh, of?)`.** `write.ts` `labelHits` (about line 3988) and the mergeV
  allMatch `vlMatch` (about line 5344) build the same "vertices with the label named x" relation. Give
  `labelHits` the optional owner `of`, like `labelOwners`, and use it in both. The "`nameId` is NULL
  for an unknown name" rule is then in one place. SQL the same apart from relation ids.
  **LANDED as `498dcfac` with R4 (`CI passed`, plans byte-identical, no baseline moves).** Mechanism:
  `labelHits(name, fresh, of?)` in `write.ts` passes `of` to `labelOwners`; the mergeV `vlMatch` is
  `labelHits(…, candId)`. **Remains:** nothing.
- **R3. The catalog edge-triple endpoint is `ownedNames('vertex')`.** `src/services/catalog/schema.ts`
  `endpoint` (about line 165) is `withNames('labels', labelOwners('vertex', fresh), 'label', fresh)`, the
  body of `ownedNames`. Use it. SQL unchanged. Do it with P1.
  **LANDED as `767bf29c` with P1.** Mechanism: the catalog's edge endpoint is
  `ownedNames('vertex', fresh)`. **Remains:** nothing.
- **R4. `ones(rel, fresh)` beside `existsOf` (low priority).** `write.ts` `cappedCount` (about line
  3992) builds the same `SELECT 1` projection as `build.ts` `existsOf`. Export `ones` and use it in
  both. Do NOT extend it to the bare-plan `{kind:'exists', plan}` sites or `lower/exists.ts`
  (about lines 99 and 153): they project the tail's own column on purpose.
  **LANDED as `498dcfac` with R2 (`CI passed`, no baseline moves).** Mechanism: `ones(rel, fresh)` is
  exported from `build.ts`; `existsOf` and `cappedCount` use it. **Remains:** nothing.

**Needs-human questions from the reuse round:** none.

### Next round — Stage B start (from the 2026-11-27 round)

P1–P4 and R1–R4 landed this round (`cc95f59c`, `767bf29c`, `268089db`, `498dcfac`). Stage B was not built.

**Parked: all of Stage B (B1–B6). One root cause.** Stage B's wrappers (`keyIs`/`keyEq`/`keyNameOf`/
`keyCell`) are identity while keys are TEXT. They pay off only if Stage C lands. C0 is a cheap spike whose
stop rule can cancel Stage C. After this round, `keyMembership` and `propertyKeyExpr` correctly stay (they
serve JSON-name keys and write cells), so B1+B2 delete nothing and have no standalone value. No branch
was built, so there is no resume branch.
- **C0 (prerequisite, before B1–B6). DONE 2026-11-27, no code.** The saving is 60.4 MB (9.7%).
  stop rule passed. The method and the table are in Stage C, C0. Stage B now waits only for the owner's
  go decision below.
- **B1+B2 `key-authority-filters` (after C0).** Needs the owner's answer below.
- **B3 `key-authority-outputs`, B4 `key-authority-writes` (after B1+B2).** `internKeys` lands with C2,
  not as a no-op.
- **B5 `store-name-fragments` (after C0).** Includes the A5 raw-SQL residue.
- **B6 `name-authority-guard` (after B1–B5).** Includes the raw half of A6.

**Follow-ups from review (all minor; no answer changes from this round's commits).**
- **F1 landed (802a02da).** A computed property value with no static type tag now stores a total
  `vtype`, so a range `has()` finds it. `scalarVtype` in `src/compiler/rel/write.ts` returns evidence,
  and `framedTag` writes `inferredVtype(v)` when no static tag exists. `mergedVtypeOf` in `build.ts`
  does the same for an untyped branch arm. Column tags keep their SQL. The mergeV/mergeE computed-match
  tag is `merge-computed-untyped-key` in `docs/outstanding-work.md`. **Remains:** nothing.
- **F2 + F3 landed (f6830e51).** `boundPropertyRelation` (`src/compiler/rel/property.ts`) types the
  projected `p_meta` column `'json'`. The property-table rule comment in `scripts/arch-check.ts` says it
  checks RelIR literals only; B5 owns raw q-kernel strings. **Remains:** the retype does not cover JSONB
  meta that comes from a table scan and reaches `inputRows`. That needs a `'jsonb'` SqlType, and the
  reviewer said it is not worth one without real reach. If R9 lands, it rewrites the arch-check property
  paragraph again.
- **F4. `docs/outstanding-work.md` row fixes (docs only).**
  - `R8-res`: the kept Problem sentence says record-framed `project('name').by('name').mergeV()`
    declines with `MapScopeDeferral` `'merge-own-entry'`. The user sees "no lowering covers". Reconcile
    the two sentences.
  - `schema-map-by-key`: add the witnesses `g.call('schema').dedup().by(select('kind'))` and
    `g.call('schema').groupCount().by('kind')` (both "no lowering covers"). Rename the row to a keyed
    `by()` over a Map or record row (the gap is generic: `g.inject([kind:'a']).order().by(select('kind'))`,
    `g.V().project('n').by('name').groupCount().by(select('n'))`). Drop `catalog/schema.ts` from Where.
  - The Contents counts (§1–§4) are stale (one more §3 row). Recount at the next compaction.
- **F5 + R7 landed (d5e30ad8).** `make.oneRow(id)` in `src/rel/factory.ts` is the one authority for the
  one-row `(VALUES (1))` relation. All eight sites use it, the two `leading.ts` units included (`src/rel`
  imports its own factory, so no layer exception). The `lower.ts` drain probe uses `build.ts` `ones()`.
  SQL changes only in alias names; no baseline moved. **Remains:** nothing.
**Reuse proposals (next round, before B1; none depends on C0).**
- **R5. `ELEMENTS` authority beside `PROPERTIES`.** `write.ts` `NODES_COLS` (about line 2794) and
  `EDGE_ROW_COLS` (about 4547) copy `build.ts` `NODE_COLS`/`EDGE_COLS`. About 25 hand-written
  `make.scan({table:'nodes'|'edges', …})` sites are in `write.ts`, `element.ts` and `source.ts`, plus 9
  `elem === 'edge' ? 'edges' : 'nodes'` ternaries. Add `ELEMENTS = {vertex:{table:'nodes',cols},
  edge:{table:'edges',cols}}` with `elementScan(kind, fresh, hint)` and `elementRows(kind, fresh,
  {of, where, hint})`, shaped like `propertyScan`/`propertyRows`. Add an arch-check SEAMS row for
  `nodes`/`edges` literals (`build.ts` only, in `src/compiler`). Narrow write targets (incidentEdges,
  markDirty, recordTombstones) and `BaseGraph.adjacencyEdges` keep their own columns. Expect about
  30–40 lines less; no answer change.
- **R6. One `elementWithId(elem, uid, fresh)` (after R5).** `write.ts` `withPreChecks` (about 1404),
  `elementIdGuard` (about 2981) and `endpointRowid` (about 6542) each repeat the number-or-uid filter.
  Build it on `elementRows` with `where`. About 15 lines less; SQL identical apart from ids.
- **R7. LANDED with F5 (`d5e30ad8`); see F5 + R7 above.** Original text: `oneRow` moves to `build.ts` beside `ones`. `lower.ts` `oneRow` (about 2853) is private; the
  same one-row `make.values` is hand-rolled at `lower/scoped.ts:121`, `lower/reduction.ts` (1037, 2091,
  2175) and `write.ts:1411`. Do F5 in the same commit. Leave the `src/rel/passes/leading.ts` copies
  (layer boundary).
- **R8. One `barrierCells(run, round, channel, fresh, {cval, where, hint})` reader.** `shortestpath.ts`
  `distAt`/`reconstructSources`, `decorate.ts` `decorateBinding` and `lower.ts` `lowerPairResume` each
  declare the same six-column `barrier_state` scan and `run/round/channel` filter. About 25 lines less;
  SQL and plan identical. Optional SEAMS row for `barrier_state`.
- **R9. One `PROPERTY_TABLES` fact in `src/rel`.** `semijoin.ts` `SEEK_PROPERTIES` and `PROPERTY_OWNER`
  state the same pairs twice; `build.ts` `PROPERTIES` states them a third time. Put one
  `PROPERTY_TABLES` in `src/rel` (beside `Table` in `rel.ts`); semijoin derives both maps; `PROPERTIES`
  spreads it and adds `cols`. The compiler may import `src/rel`. The arch-check exemption for
  `semijoin.ts` then goes. No SQL change.

**Needs-human questions from this round (verbatim):**
- "Stage B's identity wrappers (keyIs/keyEq/keyNameOf/keyCell) pay off only if Stage C lands, and C0 is a
  cheap no-landing spike whose stop rule can cancel Stage C. Run C0 before B1-B4? Once keyMembership and
  propertyKeyExpr correctly stay (they serve JSON-name keys and write cells), B1+B2 delete nothing, so
  they have no standalone value."
  **Answered by the C0 round (2026-11-27):** C0 ran first. Its result raises the go question below.

**Needs-human question from the C0 round (go / no-go for Stage B and Stage C), verbatim:**
- "C0 passed its stop rule: interning property keys saves 60.4 MB on LDBC sf0.1 (623.9 -> 563.5 MB
  vacuumed, 9.7%). The price is a multi-stage campaign (B1-B6, then C1-C3). It touches about 140 key
  sites and adds one intern upsert per write program that names a key. Its read latency is unmeasured
  (C3 measures it). A cheaper win exists: the same bulk load leaves 95.2 MB of freelist (15% of the
  file). VACUUM or incremental_vacuum may recover it with no schema change (docs/outstanding-work.md
  bulk-load-freelist). Do you want to start Stage B now, do the freelist item first, or stop the
  interning campaign at Stage A?"

**Gate A (owner review) — PASSED 2026-11-26.** Evidence: the A1–A6 refactors are net −20 production
lines (A1 +26, A2+A3 −6, A4 −7, A5 −31, A6 −2); A4 is −1,873 SQL bytes over the corpus; `sql-plan`
unchanged. The separate answer fix `7b71ba45` is +116 lines. Stage A is worth landing alone.

### Next round — from the 2026-11-27 follow-up round

Landed this round: F2+F3 (`f6830e51`), F5+R7 (`d5e30ad8`), F1 (`802a02da`). C0 ran and is recorded
(docs only, Stage C, C0). Stage B stays parked.

**Parked: Stage B (B1–B6) and Stage C. One root cause: the owner's go decision.** C0 passed its stop
rule, so nothing technical blocks B1. The cost/benefit question is the owner's (verbatim above). The
prerequisite is that answer, not a substrate item. If the owner picks "freelist first", the plan item is
`bulk-load-freelist` (`docs/outstanding-work.md` §2), ordered before B1. Resume point: the C0 record is
on trunk; branch `wf/c0-key-interning-spike-1-0` holds the same doc commit and has no code.

**Follow-ups from review (major first).**
- **G1. Take F1's tag completion off the READ path (major, two reviewers).** F1 made `mergedVtypeOf`
  (`src/compiler/rel/build.ts`, about line 959) emit `inferredVtype(v)` for an untyped branch arm. That
  helps one write, but every READ through `union`/`coalesce`/`choose` with an untyped arm now pays a
  per-row term and a `LIMIT -1 OFFSET 0` fence around the arm. Read answers do not change (31 probes
  byte-identical), and the consumer (`predicate.ts` per-row subject) still does
  `coalesce(vtype, inferredVtype(v))`, so the inference runs twice. Measured: `g.V().union(id(), label())`
  21.3 → 37.4 ms at 32k (1.75×); `choose(has('age'), values('age'), id()).dedup().count()` 1.65×;
  `coalesce(values('age'), id()).dedup().count()` 1.71× at 8k. Linear and under 2×, so not a blocker.
  Fix: put `mergedVtypeOf` back to NULL ("infer") for an unknown arm. In `write.ts` `resolveValueRows`'
  `typed` arm, complete a stored `vtype` column that can be partial with
  `totalTag({kind:'tag', tag: col(vtype)}, v)` (= `COALESCE(vtype, inferred(v))`). A plain stored copy
  (`property('a2', values('age'))`) stays byte-identical. Revert F1's comment edits in
  `lower/branch.ts` and `predicate.ts` with it. Witness that must stay fixed:
  `property('w', coalesce(values('age'), id()))` then `has('w', gt(-1000)).count()` = 6.
- **G2. Bound property stream: `by(key)`/`by(value)` read the wrong graph (major, wrong answer,
  pre-existing).** From the modern executor:
  `g.call("federate").with("graph","crew").with("subgraph",true).with("traversal",
  __.V().hasLabel("person").outE("develops")).V().properties("location").group().by(key).by(count())`
  returns `{age:4,name:5,null:2}`; the reference and the crew executor return `{location:11}`. The same
  wrong data shows in `groupCount().by(key)`, `project('k').by(key)`, `project('v').by(value)`,
  `group().by(value)`, `dedup().by(key).count()` (3, not 1) and `order().by(value)`. `key()`, `value()`,
  `by('startTime')` and `where(key().is(…))` are correct. Cause (probable): the by() modulator reads a
  property traverser through a correlated stored-row read by rowid (`propertyReadOf`) into the CALLING
  graph's `vertex_properties`, not the relation's own `p_key`/`p_value` columns — the bug class
  `propertyMetaBag` already avoids. Fix it in the by()-modulator read of a property traverser
  (`src/compiler/rel/property.ts`/`modulator.ts`), never as a federate special case. Add a
  `docs/outstanding-work.md` §1 row if it does not land next round.
- **G3. Regression witnesses for computed-property MATCH (minor, cheap).** F1 also fixed mergeV/mergeE
  matching against a computed property. Add to `test/compiler/computed-write-vtype.exec.test.ts`:
  `g.V().property('w', id()).iterate(); g.V().mergeV(__.project('w').by(__.values('w'))).iterate();
  g.V().count()` = 6 (trunk before F1: 12); and `g.E().property('w', id()); g.V().mergeE(__.project('w')
  .by(__.constant(7)))` matches edge 7 and creates nothing (before F1: "Out Vertex not specified").
- **G4. `transportableValues` second tag-completion authority (minor, cheap).** `write.ts` (about line
  2143) does `coalesce(vt, CASE WHEN typeof(v)='real' THEN 'double' END)`. After F1 a framed value
  row's `vt` is total, so that fallback is dead SQL on every runtime write row
  (`g.V().property('w', out().id())`). Fold it onto `totalTag(evidenceOf(…))` so one authority completes a
  tag. Do it after G1 (G1 changes which `vt` columns can be partial).
- Skipped as minor/cosmetic: F2's name-keyed per-column override in `boundPropertyRelation` (no
  observable effect; a prefixed-cols helper with type overrides only if more columns change type).
- Evidence, not a defect: F1's write scaling probe 1k → 8k is 2.8×–6.4× (linear) for every computed
  write shape; sql-hygiene clean.

**Reuse proposals (next round).**
- **R10. One `completedTag(tag, value)` in `tag.ts` (with or right after G1).** Seven sites hand-roll
  `coalesce(tag, inferredVtype(v))`: `predicate.ts` `perRowSubject` (about l.201), `valueTheta` `tagOf`
  (l.813), `sameBucket` (l.935); `lower/filter.ts` within-members tag (l.412) and `scalarMembership`
  (l.449, l.457); `list.ts` sorted-side `cls` (l.1705). Export `completedTag(tag: Expr | null, value)`
  from `tag.ts`; `totalTag`'s last line calls it. About 10 lines and 5 inline `coalesce` literals go.
  Keep the lowercase `coalesce` spelling (or diff the SQL) so the sql-hygiene baseline stays byte-stable.
- **R11. Guard presence probes use `ones()`.** `lower.ts:7058` (mergeV/E map-miss guard), `write.ts`
  `raiseOnRows` (3415), `raiseOnCreateOverride` (3602), mergeE `raiseOn` (5737) and 6115 hand-roll the
  `n = 1` projection under `limit 1` as a `raiseWhen: 'rows'` guard. Route them through `ones`; optionally
  add `presence(rel, fresh)` (= `limit 1` over `ones`) beside `existsOf` in `build.ts`. About 15 lines
  less; no answer change. Leave `write.ts:5931` `absent` (it feeds a later filter) unless that filter is
  checked first.
- **R12. Evaluate-once rows through `build.ts` `once()`.** `predicate.ts` `storedCompareOnce`
  (l.686–695), `valueTheta` (l.827), `overOperand` second arm (l.899) and `lower/filter.ts`
  `scalarMembership` (l.460–468) hand-build the one-row VALUES + scalar-project shape that `once()` owns.
  Three private `cheap` predicates duplicate `build.ts` `spelledFreely`. About 25 lines and 3 predicates
  go; SQL gets smaller (cheap operands no longer enter the row). Answers do not change; SQL text does.
  Re-record sql-hygiene only if it moves, and say so in the commit.
- **R13. `collection.ts` `memberEnvelope` tag cell via `mergedVtypeOf` (after G1).** `memberEnvelope`
  (l.678–682) repeats `mergedVtypeOf`'s rule. Decide after G1, because G1 changes what `mergedVtypeOf`
  returns for an unknown arm. Also check (refs/tests) that members never reach `memberEnvelope`
  envelope-carried; for a perRow ENVELOPE carrier the two differ (NULL vs infer).
- Still open from the previous round: F4 (docs only), R5, R6 (after R5), R8, R9.

**Needs-human questions from this round:** the C0 go / no-go question above (verbatim).

## Stage B — property keys go through the same authority, still stored as TEXT

1. **B1. Add the key half of the authority, emitting today's SQL.** `keyIs(col, keys | null)` (takes
   over `keyMembership`), `keyEq(col, name | param)` (takes over the hand-written `eq` and
   `propertyKeyExpr`), `keyNameOf(col)` and `keyCell(nameExpr)` (identity for now), `internKeys(names)`
   (no-op for now). Add `keyLiteral(expr, rel)` in `src/rel/names.ts`; use it in `trigramSeek`.
   Acceptance: byte-identical. After A1.
2. **B2. Route the about 20 filter sites through `keyIs`/`keyEq`** (`source.ts`, `property.ts`,
   `modulator.ts`, `write.ts`). Byte-identical.
3. **B3. Route the output sites through `keyNameOf`** (`vertexProps`/`edgeProps`, the property-stream
   `pk`, `catalog/schema.ts`, the `properties` group key). Byte-identical.
4. **B4. Route the write sites through `keyCell`, with an `internKeys` call at each write that names a
   key.** Key-to-key joins stay; list each with a reason in the guard allowlist. Byte-identical.
5. **B5. Route the raw-SQL key sites through store-side twins** (`bulk.ts`, `refresh.ts`,
   `fts-index.ts`, drain/csv/graphson, olap `weightKey`). After A5.
6. **B6. Add a guard.** A check in `scripts/arch-check.ts`: no `col(…, 'key')` on a property table
   outside `names.ts` and the allowlist.

**Gate B (owner review).** List every site Stage C must still touch by hand. **Stop rule:** stop and
report if more than 10 sites remain outside the authority. This is S6's "one central change" test.

## Stage C — intern property keys in storage

1. **C0. Measure first (spike, no landing).** On a copy of the LDBC store, rebuild the tables by hand
   with a `keys` table, integer `key` columns, the indexes and `pk`. Run `dbstat`. **Stop rule:** stop if
   the saving is under 30 MB.
   **Measured 2026-11-27: 60.4 MB saved, 9.7%. The stop rule passed.** No code landed.
   - **Store.** The LDBC sf0.1 bulk load (`BatchingLoader`): 327,588 vertices, 1,477,965 edges,
     1,875,496 vertex properties, 251,303 edge properties, 1,507,945 FTS rows, 19 distinct keys.
     `graph.db` after the load is 767.3 MB. `base.db` is its vacuumed copy, 623.9 MB (152,325 pages of
     4 KiB). `spike.db` is a copy of `base.db` after the SQL below, 563.5 MB (137,577 pages).
     This record replaces the earlier 669.9 MB figure. Compare only vacuumed stores: the unvacuumed file
     has 95.2 MB of freelist and partly filled pages (`docs/outstanding-work.md` `bulk-load-freelist`).
   - **Method.** Run the SQL below on a copy of `base.db`. Then run
     `SELECT name, SUM(pgsize) FROM dbstat GROUP BY name` on both files. Use the `sqlite3` CLI:
     `bun:sqlite` does not compile in `dbstat`. The table and index shapes match `src/storage.ts`.
     `vertex_property_cardinality` is empty on this store, so the spike does not rebuild it.
     ```sql
     PRAGMA journal_mode=OFF; PRAGMA synchronous=OFF;
     CREATE TABLE keys(id INTEGER PRIMARY KEY, name TEXT NOT NULL UNIQUE);
     INSERT INTO keys(name) SELECT key FROM vertex_properties UNION SELECT key FROM edge_properties UNION SELECT key FROM vertex_property_cardinality;
     CREATE TABLE vp2(id INTEGER PRIMARY KEY, node INTEGER NOT NULL REFERENCES nodes(id), key INTEGER NOT NULL, value, vtype TEXT, meta BLOB, exact TEXT);
     INSERT INTO vp2 SELECT p.id, p.node, k.id, p.value, p.vtype, p.meta, p.exact FROM vertex_properties p JOIN keys k ON k.name=p.key ORDER BY p.id;
     DROP TABLE vertex_properties; ALTER TABLE vp2 RENAME TO vertex_properties;
     CREATE INDEX vp_key_value ON vertex_properties(key, value);
     CREATE INDEX vp_node_key ON vertex_properties(node, key);
     CREATE TABLE ep2(id INTEGER PRIMARY KEY, edge INTEGER NOT NULL REFERENCES edges(id), key INTEGER NOT NULL, value, vtype TEXT, exact TEXT, UNIQUE(edge, key));
     INSERT INTO ep2 SELECT p.id, p.edge, k.id, p.value, p.vtype, p.exact FROM edge_properties p JOIN keys k ON k.name=p.key ORDER BY p.id;
     DROP TABLE edge_properties; ALTER TABLE ep2 RENAME TO edge_properties;
     CREATE INDEX ep_key_value ON edge_properties(key, value);
     CREATE TABLE f2(rowid_ INTEGER, owner_elem, pid, owner, pk, text);
     INSERT INTO f2 SELECT f.rowid, f.owner_elem, f.pid, f.owner, k.id, f.text FROM property_fts f LEFT JOIN keys k ON k.name=f.pk;
     DROP TABLE property_fts;
     CREATE VIRTUAL TABLE property_fts USING fts5(owner_elem UNINDEXED, pid UNINDEXED, owner UNINDEXED, pk UNINDEXED, text, tokenize="trigram case_sensitive 0");
     INSERT INTO property_fts(rowid, owner_elem, pid, owner, pk, text) SELECT rowid_, owner_elem, pid, owner, pk, text FROM f2;
     DROP TABLE f2;
     VACUUM;
     ```
   - **Result (`dbstat`, MB).** Every other object is unchanged.

     | Object | TEXT key | INTEGER key | Saved |
     |---|---:|---:|---:|
     | `property_fts_content` (the `pk` column) | 85.3 | 71.7 | 13.6 |
     | `vertex_properties` | 86.0 | 72.5 | 13.5 |
     | `vp_key_value` | 62.5 | 49.2 | 13.3 |
     | `vp_node_key` | 39.2 | 25.9 | 13.3 |
     | `edge_properties` | 15.2 | 12.8 | 2.4 |
     | `ep_key_value` | 12.0 | 9.7 | 2.3 |
     | `edge_properties` UNIQUE(edge, key) | 5.8 | 3.5 | 2.3 |
     | `property_fts_data`, `_idx`, `keys` | 155.4 | 155.6 | −0.2 |
     | **File** | **623.9** | **563.5** | **60.4** |

     The FTS `pk` saving (13.6 MB) is larger than F5's estimate (up to 10 MB). So the total is above
     F5's 45–55 MB.
   - **Not measured.** Read latency, write cost and bulk-load time. C3 measures them with the same
     load and `dbstat` method. C3 builds that method as a `scripts/bench/` instrument.
2. **C1. Let the passes accept the lookup form before the switch.** `seekable` and
   `readsTable`/`membership` (`semijoin.ts`) treat `isNameLookup` as a constant bounded by the query
   text. `keyLiteral` reads the name through the lookup. Prove it with unit tests on hand-built plans.
   After B6.
3. **C2. The central switch (one commit).** Schema: `keys(id INTEGER PRIMARY KEY, name TEXT NOT NULL
   UNIQUE)`; `key INTEGER NOT NULL` on `vertex_properties`, `edge_properties` and
   `vertex_property_cardinality`; `property_fts.pk` holds the key id. Update `src/sql/schema.ts` and
   `src/rel/rel.ts`. Flip the authority bodies to the lookup, decode and upsert forms; `internKeys`
   becomes one upsert per write program. Flip the store twins and the bulk memo. Delete
   `upgradePropertyFts`. Route raw test inserts through one seeding helper. Acceptance: CI green, L3
   unchanged, `sql-plan` shows no new SCAN of a property table. After C1.
4. **C3. Measure and record.** LDBC sf0.1 `dbstat` by table; the 30-query lane (30/30, p50 sum);
   bulk-load time; a write micro-lane (`addV().property()` ×1k, `mergeV` with a map). **Stop rule:**
   revert if the saving is under 30 MB, a lane query is more than 10% slower at p50, or a write lane is
   more than 15% slower.

**Gate C (owner review).** The measured saving, the line count and the write cost.

## Questions for the owner

1. **One dictionary or two?** A shared `names` table halves the schema. Two tables (`labels`, `keys`)
   keep a label listing free of keys; the code is shared through `dict`. Recommendation: two tables.
2. **Write cost.** Interning on write adds one upsert statement to each write program that names a key.
   C3 measures it. Accept it inside the stop rule?
3. **The dictionary never shrinks.** It keeps a key after its last property is dropped, as `labels`
   does. No read lists the dictionary alone, so no answer changes. Accept?
4. **Implicit order.** After C2, a group by key with no explicit order could follow key id, not key
   text. The scout found no such site (bags order by property id). The L3/L5 differentials in C2 check
   it.
