# Bucket Tree — Product Requirements

PRD revision 1 · 2026-08-18. This is the revision of this document, not the
version of the board format; the format version is `version` in §8.1.

---

## 1 · Problem

Structuring work means moving many small things into categories, and
every tool makes you translate in order to do it. Outliners make you
type when you want to point. Boards make you drag between columns
somebody else chose. Documents make you scroll to see shape. When an AI
agent joins the work it gets the worst of all of them — an interface
built for eyes, scraped through a browser.

The cost is mental load. Attention goes to the tool's representation
instead of to the decision being made.

**Bucket Tree gives each audience its native interface over one shared
document.** People get a visual board and an outline they can point at.
Agents get a scripted API and structured JSON. Neither is a translation
of the other; they are two renderings of the same thing, and either can
drive it.

---

## 2 · Who it is for

**People, teams and AI agents who structure work together, with no
server holding their work.**

Bucket Tree runs entirely in the browser. There is no account, no
service that stores a board and no install. Collaboration takes two forms,
and both use one merge. The first is exchanging the work itself — a file, a
link, a commit — and having it merge cleanly when it comes back. The second
is a **live session**, when people want to work at the same moment. Their
browsers connect directly, and each one sees the others' edits and cursors
as they happen (§10, *Live co-editing*).

Three kinds of user, treated equally:

- a **person** sorting their own material, pointing and dragging;
- a **team** exchanging a board and getting their changes back without
  loss, or editing it together in a live session;
- an **AI agent** driving the page through `window.BT`, reading
  `BT.outline()` as text rather than scraping pixels.

The interface is visual; the substrate is plain JSON that all three can
read. That is not a convenience. It is why the export stays
human-readable rather than a binary format, and why the API is a
designed surface rather than whatever the interface happened to expose.

---

## 3 · What success looks like

Six criteria. Each can come out negative, and each is tied to something
observable rather than to a feeling.

| # | criterion | how it fails |
| - | --------- | ------------ |
| 1 | **Low mental load.** Each audience works in its own interface directly: a person never reads JSON to understand shape, an agent never parses a rendering to understand structure. | any task that forces either audience through the other's representation |
| 2 | **Reader comprehension.** Someone opens a board you exported and understands its structure without you explaining it. | they ask what a colour means and the artifact carries no legend |
| 3 | **Round-trip integrity.** Export, edit elsewhere, re-import: no loss, no duplicate ids, no orphaned references, no silently dropped fields. | an automated test that round-trips every declared field |
| 4 | **Agent drivability, concurrently.** An agent with no documentation drives the page from `BT.help()` alone, and several people or agents drive it at once without losing each other's work. | give a blind agent a task and count its questions; run two writers and diff the result |
| 5 | **Zero setup.** URL to first bucket: no account, no install, no build. | anything that adds a step |
| 6 | **Durability.** No data-loss event in real use. | one loss is a failure |

Criteria 3 and 4 are why the document carries merge metadata and why one
declared field schema governs serialisation. Neither is infrastructure
for its own sake; each is the mechanism for a criterion.

---

## 4 · Principles

These govern decisions this document does not anticipate.

**Speak each audience's native interface.** Visual for people,
structured for machines, over one document. A feature that makes one
audience work through the other's representation is wrong.

**Settle the document format before anything writes to it.** A format
change is cheap while nothing depends on it and expensive once
everything does.

**Guard rails, not warnings.** Where a risk is a user-facing failure,
the product prevents it or shows it. A warning in a document protects
nobody. The save panel disables an option before it can fail; the quota
bar appears on a failed write and persists until one succeeds; a merge
that discards an edit says so and offers to show what it replaced.

**Verify by effect, not by presence.** A check that could not have
failed is not a check. Watch a named value move.

**Identity is a stable uuid, never a title.** Renaming must break
nothing. This is why sorting is stable, why merge can reconcile, and why
a reference survives its target being renamed.

**No control may hide the only affordance that undoes it.** A state that
hides interface keeps its own way back, on hover if necessary.

**One glyph family per meaning.** Chevrons mean container open or
closed, and nothing else. Words carry text state. Arrows mean direction.

**Confirm proportional to irreversibility, not to scale.** Scale gets a
description; irreversibility gets a warning. A product that shouts about
reversible actions has taught you to ignore it by the time it needs to
shout.

**A general mechanism with a specific policy on top.** Collapse is
stored per panel instance; a fold made in the interface is written to
every panel of the same kind (§8.7). When the policy changes, the
mechanism does not.

**Never assume a thing is singular.** A board can show two canvases, so a
camera belongs to a canvas, not to the board. Singletons do not announce
their own obsolescence.

---

## 5 · Glossary

| term | meaning |
| ---- | ------- |
| **bucket** | the unit of content: a node with a title, body, tags and children. The data. |
| **card** | a bucket as rendered on the canvas. Bucket and card are the same thing from two sides — the document has buckets, the screen has cards. |
| **row** | a bucket as rendered in the outline: one line, indented by depth. |
| **board** | one document. Its own storage key, its own lock, its own share link. What you export. Each browser also keeps a private view document for it under a second key (§8.1). |
| **root** | a named top-level tree inside a board: `main-board-content`, `trash`, `archive`. Not a bucket — it cannot be dragged, coloured, tagged or deleted. The primary root's title is the board's title and is editable; `trash` and `archive` are named by the product and are not. |
| **rail** | a collapsed panel or root shown as a 24px named strip. Always the way back to what it hides. |
| **canvas** | the spatial view. Buckets nest visually; layout is real DOM nesting, not coordinates. |
| **outline** | the indented list view: the primary root as rows, and the other roots as rails below a visual break. A flat sequence of rows, not nested elements. |
| **panel** | a dockable surface: Outline, Canvas, References, Trash, Archive, Checkpoints. |
| **leaf** | one cell of the tiled layout, holding one or more panels as tabs. Never a bucket: a bucket with no children is a **childless bucket**. |
| **workspace** | all your boards, plus what outlives any one of them: the tag library, the layout, key bindings. |
| **replica** | one browser that has written to a document, identified by `replicaId`, used for merge. |
| **live session** | browsers editing one board at the same moment, connected directly to each other. Started by one person, joined through a link. |
| **peer** | one browser in a live session. One tab per browser takes part; peers are always different browsers. |
| **presence** | what a peer shows of itself to the others: name, colour, cursor, selection, current panel. Never saved. |
| **relay** | the small signalling service that introduces browsers to each other at the start of a live session. It never sees a board. |
| **primary root** | `main-board-content`, the root that holds the board's content. Trash and Archive are the other two roots. |
| **scope** | the bucket a Canvas or References panel is drawn from (`ui.panels.*.scope`). A canvas with no scope draws its whole root. |
| **active panel** | the one panel that has the keyboard, marked with a 2px accent. |
| **target canvas** | the canvas that a control outside any panel acts on: the active panel if it is a canvas, otherwise the canvas that was active last. The toolbar's zoom, Fit, Reset view and density, the `F` key, a click on an outline row and a share link's view items all act on it. |
| **editing** | a bucket's title or body open as a text field. In this document "focus" means only keyboard focus inside a text field or a control. |
| **stamp** | `[tick, replicaId]` on one field or definition: who wrote it, and in what order (§10, STAMP). A tick is a counter, never a time. |
| **edge** | a bucket's place: its parent and its fractional index among its siblings, written as one field under one stamp. It is the only record of a move (§10, MOVE ORDER). |
| **counter**, **rank** | (removed: replaced by the stamp. There is no per-bucket move counter. An edge's rank is its stamp, compared by LATER, §10.) |
| **fractional index** | a string key that sorts between its neighbours, so an insertion never renumbers a sibling (§10). |
| **tombstone** | a character erased during a live session, kept so later inserts can still find their place (§10). Never stored in a board. |
| **view document** | this browser's private document for one board: view state, a layout override, share toggles and a live session key (§8.1). Never merged, never sent. |
| **view slice** | the items of the sender's view state that a share link carries, chosen in *What travels* (§9.7). |
| **travelling copy** | the tag definitions a board document carries, rewritten from the workspace library on every save (§9.6). |
| **writer**, **follower** | among the windows of one browser on one board, the writer holds the board's lock and writes; a follower renders and sends intents (§10). |
| **intent** | a follower's request for an action, applied by the writer and sent back as state (§10). |
| **arrival bar** | the dismissible banner that names every non-default item a share link applied (§9.7). |
| **density lens** | the per-panel ceiling over every card's text state: Comfortable, Compact, Titles (§9.1). |
| **ribbon** | the row of per-card actions under a card's header (§9.1). |
| **chip** | a small inline label: a colour chip in a card header, a tag chip, or a reference chip in a body. |
| **legend** | the key to the active palette at the top of the Outline panel, with a count per meaning (§9.3). |
| **meaning** | one row on the board's single list: a random id, a display name and an optional icon. A bucket stores a meaning id in `render.color`. The board has one shared list of meanings (confirmed on the review call 2026-12-15, turn 209). |
| **palette** | a colour theme: it gives each meaning a colour. The board shows one palette at a time. A meaning with no colour in it shows grey (§9.5). Palettes are colour themes of the one list (confirmed on the review call 2026-12-15, turn 209). |
| **try** | a meaning with no name yet, made by `Custom…`. It is removed when no bucket uses it. Its colour stays in recent colours (§9.1). It has a random id and a display name that is still empty (confirmed on the review call 2026-12-15, turn 169). |
| **checkpoint** | a named, durable copy of one board at a moment you chose (§9.6). |
| **demo board** | the content of the first board on first run, and of a board made with *Load the demo* (§9.8). |

---

## 6 · Non-goals

- **An account, or a server that stores or reads a board.** Not now, not
  later. It is the constraint the design is built on. One small service is
  allowed: a **signalling relay** that introduces browsers to each other
  when a live session starts (§10, *Live co-editing*). It passes connection
  offers, sealed so it cannot read them, and nothing else. The board
  travels browser to browser, encrypted end to end. Without the relay the
  product works fully; only starting or joining a live session
  needs it.
- **A GitHub token.** Rejected on setup cost, not on leak risk. A user
  will do a few manual steps every time rather than one painful setup
  once.
- **A general CRDT library.** Live typing in one field uses a small
  in-house text sequence merge, for `title` and `body` only; structure keeps
  the merge in §10. Of the libraries surveyed, only Loro supports
  moving a subtree, and it is 1.51 MB gzipped, many times the size of the
  whole application, with a binary durable format that would cost the readable
  JSON export. Naming it matters: the measurement is re-runnable and the
  number will change. The in-house text merge has its own budget (§10,
  *Live co-editing*), and its per-character data never reaches the stored
  JSON.
- **A general-purpose window manager.** Panels tile; they do not float,
  and a panel cannot be popped into a window unconnected to a board.
- **Mobile as a first-class target.** Below 640px the tiling collapses
  to tabs. Touch gestures are not designed.
- **A build step.** No bundler, no transpiler, no framework. ES modules
  run natively.
- **Rich text.** Bodies are plain text with newlines preserved.
- **A migration framework.** There are no earlier boards. The board
  format starts at `version: 1`, and the loader reads that version only
  (§9.6, *A board saved by a different version*). Storage versioning is
  a stamp and a guard, not a chain of transforms.

---

## 7 · Constraints

### 7.0 · Reading this on another platform

The first target platform is a web page. The design is not tied to it. Someone
building this in Rust and GTK, or in Swift, should be able to work from
this document without inheriting assumptions they cannot honour — and
without having to guess which requirements were the product and which
were the browser.

So every passage in this document is one of two things, and the
difference is marked rather than left to be inferred.

```
 UNMARKED — the default, and nearly all of it.
   Gestures are named by intent, never by API. Data is entity,
   field and invariant. Algorithms are pseudocode with named
   operations and stated tie-breaks. States are tables. Nothing
   here needs a browser.

 MARKED "Platform constraint:" — a named platform fact forces
   this passage, and the passage is kept because the constraint
   is real. Each one names the forcing fact and says what
   replaces it elsewhere, or that it simply disappears.
```

The test for the second tier is that a reader can **name the forcing
constraint**. A passage that cannot name one is not platform-bound; it
is a platform habit, and belongs in the first tier.

Two consequences worth stating plainly. Numbers like `24px`, `640px` and
five pixels of drag threshold are UI dimensions, not platform leakage —
they survive a port unchanged, in whatever unit that platform measures
in. And **provenance is not requirement**: why a requirement exists
lives in the appendix, which an
implementor may ignore entirely.

**Section 7 is platform-bound in its entirety.**

> Platform constraint: a browser page served over HTTP, persisting to
> `localStorage`, rendering through the DOM.
> Elsewhere: every ceiling in it is re-measured against the new
> platform's own limits, and the measurement procedures in 7.3 are the
> part worth keeping — the numbers are not.

### 7.1 · Platforms

| platform | status |
| -------- | ------ |
| Chrome, desktop — Windows, Linux, macOS | supported; reference platform for `navigator.locks` and `BroadcastChannel` |
| Firefox, desktop — Windows, Linux, macOS | supported; Web Locks and pointer capture are tested on it separately |
| Safari, mobile browsers | not supported: not tested, not designed for |

Serving is over HTTP or HTTPS; GitHub Pages is the reference deployment.
Opening from `file://` is not supported: an opaque origin has no
`localStorage`, so the entire persistence layer would be unreachable.

A live session also needs WebRTC data channels and the Web Crypto API on
the supported browsers. Neither is needed for solo work, so a browser that
lacks them still runs everything except a live session.

The application ships zero runtime dependencies. The test harness may
have them. The signalling relay is not part of the application: it is a
separate small service, and the page runs without it.

### 7.2 · Payload expectations

These are **expectations, not limits**. Each number is what the current
design costs against a known platform ceiling. Adding a platform changes
the table. Exceeding a number is a signal to revisit the design or the
platform choice, not a failure of the product.

| what | ceiling | expected cost | measured |
| ---- | ------- | ------------ | -------- |
| GitHub prefill URL | ~6 KB encoded | 8 buckets 2.5 KB · 50 buckets 17 KB raw, 2.5 KB gzipped · 200 buckets 6.8 KB gzipped | yes: 302 at 6 KB, 502 at 8 KB, 414 at 12 KB |
| Share link fragment | browser and chat-client dependent | same encoding | no |
| `localStorage` per origin | ~5 MB, browser-documented | one board of a few hundred buckets, tens of KB | no, not with merge metadata |
| Application payload | none imposed | not measured | **no — measure on every build** |
| Merge metadata overhead | — | unknown; metadata is never omitted | **no — measure before the format ships** |
| Live layer: session, presence and text merge | budget 10 KB gzipped, of which the text merge 4 KB | not measured | **no — measure as part of the application payload** |

Every expectation has a surface. The save panel shows a live meter per
option and disables a row with a stated reason when a board outgrows it.
Nobody hits a ceiling and finds out afterwards.

### 7.3 · How to measure, and when

Re-run when a platform is added, or when a host changes.

```
 A · GITHUB PREFILL CEILING
   1. build github.com/<o>/<r>/new/main?filename=x.json&value=<N KB>
   2. binary-search N by HTTP status: 302 accepted, 502 or 414 rejected
   3. record the largest N returning 302

 B · SHARE-LINK FRAGMENT CEILING
   1. generate boards at 10 / 50 / 100 / 200 / 500 buckets
   2. serialise, gzip, base64, URL-encode; record each length
   3. paste each into the chat clients actually used; record where
      truncation begins
   The browser limit is not the binding one. The chat client is.

 C · localStorage HEADROOM
   1. in a fresh profile, write 1 MB blocks until setItem throws
   2. record the total and the exact error name. Chrome throws
      QuotaExceededError; older engines throw
      NS_ERROR_DOM_QUOTA_REACHED with numeric code 22. Both branches
      must be handled.

 D · MERGE METADATA OVERHEAD
   1. serialise a 200-bucket board without metadata; record bytes
   2. initialise metadata on every node; serialise again
   3. the difference is the overhead. Compare against A and B.
   If it pushes 200 buckets past the share-link ceiling, the encoding
   is revisited, not the decision.
```

### 7.4 · Board size

**500 buckets is the current expectation, not a limit.** It is the size
at which the tool must stay comfortable.

No cap is enforced and none is planned. If real use needs substantially
more and the tool becomes slow, that is a signal to change the
implementation — incremental rendering, virtualised rows, a diffing pass
— or to revisit a design constraint. It is never a signal to tell a user
their board is too big.

### 7.5 · Testing

The application's contract is with a browser, so it is tested in one.

```
 MODEL      plain Node, no DOM. create · move · remove · validate ·
            resolve · sortChildren · settleIds (new ids for colliding
            ones on paste and import) · shape (recognise a node, an
            array of nodes or a board) · roots · the
            clipboard rule · merge · the text merge, fed operations in
            every order. A property test: merge is commutative,
            associative and idempotent over random operation orders
            with repeats, the deletion rule included (three copies,
            every merge order, one board), and a wall clock set
            to any time, even days off, on any 2 of 3 replicas
            still loses no edit that a replica had seen, and changes
            no winner (STAMP). Move tests (MOVE ORDER), each run with
            the moves delivered in every order: (1) crossed moves, Dana
            drops A into B while Sam drops B into A: all replicas end
            with the same tree, no bucket in a loop, every bucket
            reachable from a root, exactly one move skipped, and the
            skipped person's notice names the other person and the
            bucket; (2) three people: Dana moves A into B, Sam moves B
            into C, Lee moves C into A, all at the same moment: all
            replicas agree, no loop, the later moves that would close
            it are skipped, nobody's bucket disappears; (3) a late
            move: a move with an old stamp arrives after three later
            moves of other buckets, including one into the moved
            bucket, and the board equals the board of the same four
            moves delivered in stamp order; (4) a move into the
            bucket's own child is skipped on every replica and writes
            nothing; (5) two people drop different buckets at the same
            spot in one parent: the same order on every replica, the
            replica id deciding; (6) no edge holds a per-bucket counter
            edge, and a file that holds one is read without it. The board hash: two
            replicas that hold the same board compute the same
            hash, and two equal stamps with different values give
            different hashes. Milliseconds, no browser.
 CONTRACT   a real headless browser. Every window.BT member —
            arguments, defaults, return shapes, throw conditions —
            driven exactly as an agent drives it.
 BEHAVIOUR  a real headless browser. Layout, the text clamp, drag,
            hover, quota, two pages in one context, screenshots, and
            two browser contexts in one live session over a local
            relay. The same session over a hostile relay that logs
            and alters every message: the peers refuse every altered
            offer, and the relay's log holds no key and no board. A
            late joiner whose operations arrive buffered and out of
            order, and a writer handover that rejoins, both converge;
            after the handover no operation is dropped as a repeat
            (new epoch). Three peers with the A-B link cut: B's
            edits reach A through C (forwarding). Two peers whose
            boards differ with equal seqs re-sync at the next
            compare (2 s while editing, 10 s idle) and agree on
            strings and character ids. No receipt message is ever
            sent and no operation is sent twice on one link while
            it stays up. A peer away for 40 s, or for 6 min, gets
            exactly the operations after its "I have" list, and
            no more; a late joiner whose log is short gets the
            whole board. A forwarded operation is sent to a
            neighbour only after a compare shows the gap. Peers whose clocks are 6 min or 3 days apart
            work exactly as peers with equal clocks. A joiner's
            newer offline title reaches the others.
```

### 7.6 · Named constants

Each constant is defined in one place in the code and in one row here.
Changing one is a decision, so a test that depends on it reads it from
that one place.

| constant | value | where it is specified |
| -------- | ----- | --------------------- |
| autosave debounce | 500 ms, trailing | §9.6 *Autosave* |
| toast lifetime | 6 s | §9.10 |
| retry after a failed write | at most once per 30 s | §9.6 *When a write fails* |
| drag threshold | 5 px | §9.2 |
| edge pan | within 60 px of the edge, 14 px per move | §9.2 |
| hover to expand during a drag | 600 ms | §9.2 |
| document undo stack | 120 entries | §9.6 *Undo* |
| layout undo stack | 20 entries | §9.4 |
| checkpoints | 10 per board | §9.6 *Checkpoints* |
| "Copied ✓" | 2 s | §9.10 |
| zoom range | 0.15 to 3 | §9.2 |
| Reset view | zoom 1, pan 24,24 | §9.2 |
| Fit inset | 48 px | §9.2 |
| canvas gutter | 64 px | §9.2 |
| rail width | 24 px | §9.4 |
| tabbed mode | below 640 px | §9.4 |
| panel minimums | Outline 180, Canvas 320, References 240, Trash 200, Archive 200, Checkpoints 200 px | §9.4 |
| outline indent | 4 + depth × 14 px | §9.3 |
| `outline()` body | 40 characters | §11 |
| named meanings | at most 12 | §9.1 |
| recent colours | at most 8 per person (confirmed on the review call 2026-12-15, turn 231) | §9.1 |
| writer heartbeat | sent every 2 s; a frozen writer after 10 s with none | §10 |
| presence | at most every 100 ms, heartbeat 2 s, fade 10 s, removed 30 s | §10 *Presence* |
| delivery | each operation sent once; no receipts, no re-send timer | §10 *What is sent* |
| compare | "I have" lists and board hash every 2 s while any operation was made or received in the last 10 s; every 10 s otherwise | §10 *What is sent* |
| session log | every operation since this browser joined, kept until it leaves | §10 *What is sent* |
| held delete | trashed by the same peer less than 10 s before | §10 *What is sent* |
| snapshot | 16 KB chunks, join timeout 20 s | §10 *What is sent* |
| live message | at most 1 MB | §10 *Security* |
| tick jump limit | 1,000,000 above `seen`, live only | §10 *Security* |
| regular expression | 200 ms per evaluation | §9.3 *Filtering* |


**An emulated renderer is not an acceptable substitute for the top two
tiers**, and this was measured rather than assumed. An emulator without
a layout engine reports every measurement as zero, which silently
inverts every rule expressed as a comparison of measured sizes — so the
tests that appear to protect the clamp, the fit and the drag threshold
all pass without ever exercising them. The evidence is in the appendix.

Testing the model tier without a renderer requires the model to be free
of the renderer. **That separation is a design constraint, not an
accident of the harness**, and it is the one line of this section that
survives on any platform: whatever draws, the rules about what a
document may contain and how it changes must be answerable without it.

---

## 8 · The document

### 8.1 · Shape

A **board** is one document with its own storage key, its own lock and
its own share link. Each browser also keeps a second, private document
for it, the view document, under a second key (below). Inside a board are
named **roots**.

```jsonc
{
  "version": 1,
  "roots": {
    "main-board-content": { /* node */ },
    "trash":              { /* node */ },
    "archive":            { /* node */ }
  },
  "meanings": [ /* … each meaning stamped: random id, name, icon */ ],
  "palettes": [ /* … a colour theme: a hex per meaning id, stamped */ ],
  "activePalette": "…",
  "tags":     [ /* … each definition stamped */ ],
  "meta":     { "activePalette": [1, "019f8c-a3e1"] },
  "deleted":  [ { "id": "019f…-e5",    // emptied from Trash, forever
                  "rank": { "tick": 12,
                            "replicaId": "019f8c-a3e1" } } ],
  "rootsOmitted": [ "trash" ]       // only in an export that left a root out
}
```

**`replicaId` is not in the board document.** It belongs to the browser,
not to the board, and is stored once per browser under
`buckettree.replica`. A loader ignores a `replicaId` in any document it
reads. The rejected alternative kept it in the board: then a
copy of the board, a file opened in another browser or a duplicated
board, carried the same `replicaId`, and two browsers writing under one id
break "one replicaId, one writer", which every stamp rule in §10 assumes.

**`deleted` is how a hard delete survives a merge.** Emptying Trash
removes the buckets and adds one entry per removed bucket to `deleted`:
its id, and the rank (the stamp) of the edge it held at that moment (§10,
MOVE ORDER). Every merge takes the union of both sides' entries and drops
every bucket the list names, wherever that bucket sits in either copy
(§10, *A deletion always wins*). Without the list, a copy made before the
empty, such as a file exported last week, would bring every emptied
bucket back on the next merge, because in that copy the bucket is not in
Trash at all. The rank does not decide whether a bucket is dropped. It
tells the merge notice whether someone had moved the bucket after the
empty without seeing it, so the notice can say so. **An id in `deleted`
is never used again**: a paste, an import as copies or a `create` that
carries such an id gets a new one (settleIds), so a stale clipboard or an
old file can bring the content back only as new buckets that the person
chose to add. The list only grows; its size lands on the share-link budget, as
part of the merge metadata overhead that §7.2 says must be measured.

View state (`ui`: selection, scope, camera, collapse, density, filter) is
**not in the board document**. It is a second document per board and per
browser, stored under its own key, `buckettree.view.<uuid>`:

```jsonc
{
  "version": 1, "board": "<uuid>",
  "ui":     { /* view state, schema §8.9 */ },
  "layout": { /* only if this board overrides the workspace layout */ },
  "share":  { /* the What travels toggles, §9.7 */ },
  "live":   { /* the session key while a live session is open, §10 */ }
}
```

The panel layout is not in `ui`: it belongs to the workspace (§9.4), and
the view document holds only a board's own override of it.

A node carries `id`, `title`, `body`, `children`, `tags`, an optional
`render`, and `meta`:

```jsonc
{
  "id": "019f8c31-…-b2",
  "title": "No direct pushes to main",
  "body": "All changes land through a pull request…",
  "tags": ["019f…-tag1"],
  "children": [],

  "render": {                    // every key omitted when default;
                                 // a cleared key keeps its stamp in
                                 // meta.render (§10, MERGE-FIELD)
    "layout":      "column",     // row | column
    "text":        "full",       // none | clamped | full
    "color":       "019f…-m1",   // a MEANING ID, never a hex
    "tintSubtree": true,
    "removedFrom": { "parentId": "…-a1", "index": 3,
                     "at": 1,
                     "promotedChildren": ["…-c3","…-d4"] }
  },

  "meta": {                      // NEVER omitted, initialised at birth
    "title":  [1, "019f8c-a3e1"],
    "body":   [3, "019f8c-a3e1"],
    "tags":   [4, "019f8c-a3e1"],   // the set, as one field
    "render": { "color": [6, "019f8c-b7f2"] },
    "edge":   { "parent": "…-a1",
                "tick": 9, "replicaId": "019f8c-a3e1",
                "index": "a0V" }   // FRACTIONAL, a string
  }
}
```

`meta` is a sibling of `render`, not inside it, so a render merge and a
field-timestamp merge cannot collide. The edge index is a fractional
**string**, so ordering cannot be quietly implemented as an integer.
`ui` lives in its own per-browser document, which makes "view state is
never merged into the board, never sent live and never undone"
structural rather than conventional: a merge, a live session and the
undo test only ever see the board document. **A share link is the board
plus an optional view slice**: the toggles in *What travels* (§9.7) pick
items of the sender's `ui`, and the recipient applies them to its own
view document, never to the board. The slice is taken from `ui` alone, so
`live` and its session key, `share` and `layout` can never travel in one.

### 8.2 · Why roots

Trash and Archive are roots rather than a flag on the node or a side
store, and the reasoning generalises to anything else that needs to
leave the board without leaving the document.

```
 A FLAG ON THE NODE — node.archived = true
   the node stays in main-board-content, so ten readers each need
   an exception: count · stats · outline · find · descendants · the
   filter · select-all · sort-at-root · the outline renderer · the
   canvas renderer. Forget one and a number is silently wrong.

 A SIDE STORE — state.trash = [ serialised subtrees ]
   the tree stays clean, but delete and restore each need new
   serialise/deserialise machinery, the store needs its own
   validation, and — decisively — it sits OUTSIDE the id space, so
   anything holding an id into it breaks.

 A RESERVED TAG — a bucket tagged "archived"
   tags classify; they do not relocate. The bucket would still be on
   the board, which is the one thing archiving is for. It is the
   option a reader arrives at independently, because the product
   ships a tag system.

 ROOTS
   two functions change (resolve, move) instead of ten readers.
   Every id stays resolvable, so "deleted" becomes a LOCATION
   rather than an ABSENCE. Absence is what breaks references; a
   location does not.
```

That last line is why a card referencing a bucket you later trash still
renders a live chip that offers to restore it.

### 8.3 · What roots change

- **`resolve(id)` returns `{node, parent, root}`.** `root` is the root
  key. `'root'`, `0` and `null` all mean the primary root.
  Prefix and tail matching search every root; an ambiguous prefix
  across roots throws the same ambiguity error it throws within one.
- **`validate()` has its own error class** for the same id appearing in two
  roots. Distinct from the within-tree duplicate, because the fix
  differs — one is a corrupt import, the other a failed restore.
- **Undo moves a bucket between roots; it never copies one back.** Undo
  writes the old state back as new stamped edits (§9.6), so undoing a
  delete is a new edge from `trash` to where the bucket was. The rejected
  alternative was an undo that restores a saved copy of the board: a
  copy that missed a root would put a node back into the primary root
  while `trash` still holds it, producing exactly the duplicate the new
  error class catches, and a restored copy carries old stamps that a
  later merge would treat as stale.
- **Counts default to the primary root.** `count()`, `stats()` and the
  status bar exclude Archive and Trash. `count('trash')` is explicit. A
  number that silently includes deleted items is the silently-wrong
  number this design keeps guarding against.
- **The filter searches the primary root**, with separate opt-in
  toggles for Archive and Trash — "find that old thing" and "find that
  deleted thing" are different intents. Matches from a non-primary root
  render with that root's glyph.
- **Export chooses roots**, as checkboxes with live sizes in the save
  panel, Archive and Trash both off by default. A root that is left out
  is still written as its node, with its uuid and no children, and its
  key is listed in `rootsOmitted`. **An omitted root carries no
  information**: a merge, a Replace and a checkpoint restore never read
  its emptiness as "remove everything in it". The rejected alternative
  left the root key out of the file. That loses the root's uuid, so a
  board opened from the file would mint a second Trash, and the next
  merge would see two.
- **Cross-root drag needs no change to the drag controller.** Drops
  call `BT.move`; `move` accepts a parent in any root; `resolve` finds
  it. The only additions are drop targets on the rails and one rule:
  never into your own subtree, regardless of root.
- **Reference repair walks every root**, so "delete this tag — used by
  7 buckets" counts archived and trashed ones and does not orphan them
  on restore.
- **Rails render below a visual break** in the outline, collapsed by
  default, with counts. They cannot be dragged, deleted, coloured or
  tagged, and no bucket can be *created* directly inside one. Existing
  buckets are *moved* into them, which is what makes the rails drop
  targets. They are not buckets and must not look like them.

#### Archive is not Trash

They are both roots and they are not interchangeable.

```
 ┌──────────────────┬───────────────────┬──────────────────────┐
 │                  │ 🗑 TRASH          │ 📦 ARCHIVE           │
 ├──────────────────┼───────────────────┼──────────────────────┤
 │ intent           │ I want this gone  │ this is DONE, keep it│
 │ how you arrive   │ delete or cut     │ an explicit action   │
 │ emptied          │ emptyTrash — the  │ NEVER automatically. │
 │                  │ only hard delete  │ Nothing prunes it.   │
 │ shape            │ flat, in the      │ a TREE you file into │
 │                  │ order things      │ — it holds structure │
 │                  │ arrived           │                      │
 │ reference chip   │ [🗑 Old rationale]│ [📦 Q2 rules]        │
 │ filter           │ own toggle, off   │ own toggle, off      │
 │ restore          │ removedFrom       │ same mechanism       │
 └──────────────────┴───────────────────┴──────────────────────┘
```

Trash accumulates chronologically and is emptied. Archive is organised
and is not: nothing removes an archived bucket except an explicit
action by a person or an agent. A bucket dragged onto the Archive rail lands at that
root's top level; filing it further is an ordinary move afterwards.

### 8.4 · Removing things

Every removal is a `move`. `emptyTrash` is one of the product's only two
irreversible actions; deleting a board is the other, and it is
irreversible for a different reason — it removes the container the undo
stack and Trash both live in. **Nothing else hard-deletes**: a checkpoint
restore and a Replace move buckets to Trash and never write `deleted`.
A merge never moves a bucket to Trash by itself; it only applies the
edges and the `deleted` entries the two copies already hold. Emptying
Trash writes one entry per removed bucket to the board's `deleted` list
(§8.1), so no merge can bring them back.

```
 BT.remove(id)       move → [trash]              reversible
 BT.cut(id)          move → [trash], + clipboard reversible
 BT.unwrap(id)       children lift one level,
                     the node → [trash] empty    reversible
 BT.archive(id)      move → [archive]            reversible
 BT.clear(root)      that root's children →      reversible
                     [trash]; defaults to the
                     primary root
 BT.emptyTrash()     HARD DELETE                 irreversible
 BT.deleteBoard(id)  HARD DELETE                 irreversible
```

**Unwrap** removes one level of grouping. It was a mode of `remove`, and
the rename is the point: it was never a delete.

```
 BEFORE                 TRASH (default)        UNWRAP
 Accepted               Accepted               Accepted
 ├─ Testing             └─ Review              ├─ Rule A  ← lifted
 │  ├─ Rule A                                  ├─ Rule B  ← lifted
 │  └─ Rule B           [trash]                └─ Review
 └─ Review              └─ Testing
                           ├─ Rule A           [trash]
                           └─ Rule B           └─ Testing ← EMPTY
```

`render.removedFrom` records `{parentId, index, at}`. **Moving a bucket
to Trash or to Archive writes it**, and `at` is when; the Trash and
Archive panels show that time in their extra column. It lets restore
return a bucket to where it came from, by one named rule:

```
 RESTORE-PLACE
   parent still exists, outside Trash → under parentId, at index,
                                       clamped to its child count
   parent gone, or itself in Trash    → appended at the end of the
                                       primary root's top level, and
                                       a toast says so: "Restored
                                       Testing to the top level: its
                                       old parent is gone."
```

Restoring from a menu and dragging out of Trash or Archive use
RESTORE-PLACE. A merge never re-homes a bucket by writing: a bucket whose
parent is absent is placed at render time (§10, MOVE ORDER,
rule 5). Unwrap also
records `promotedChildren`, so restoring can offer to re-gather them.
It lives under `render` because `render` travels on export: a trashed
subtree sent to somebody else still knows where it belonged.

### 8.5 · Moving things: cut, copy, paste

The clipboard holds two signals, and each does one job. `kind` says what
you intended; the node's location says whether the move has already
happened.

```js
copy(id) → clipboard = { kind:'copy', node: exportNode(id) }  // snapshot
cut(id)  → clipboard = { kind:'cut',  id }; move(id, TRASH)

paste(pid, i):
  kind 'copy'                     → importJSON(node)      duplicate
  kind 'cut', node gone           → [] + toast
  kind 'cut', node in trash       → move                  first paste
  kind 'cut', node in main        → importJSON(export)    later pastes
  kind 'cut', node in archive     → importJSON(export)    a copy + toast
  kind 'cut', another board       → importJSON(export)    a copy + toast
```

**Where a paste lands.** `Ctrl+V` pastes as the last child of the
selected bucket, or at the end of the target canvas's scope when nothing
is selected. That is also how a keyboard user nests a bucket: select it,
`Ctrl+X`, select the new parent, `Ctrl+V`. A paste as the next sibling was
rejected: then no key at all could put a bucket inside another.

**The clipboard belongs to the window and outlives a board switch.** A
cut pasted into a different board pastes a copy with new ids, and the
toast says where the original is: *"Pasted a copy. The original is in
Trash on 'Q3 Rules'."* A cut whose node someone has since archived also
pastes a copy, with *"The bucket you cut was archived; pasted a copy."*
Copy and cut also write the subtree as JSON to the system clipboard, so
an agent or another application can read it. A paste whose system
clipboard holds a valid node or array of nodes, and no clipboard of the
window's own, goes through `importJSON`. No paste may read as data
loss.

| you did | node sits in | paste does |
| ------- | ------------ | ---------- |
| cut from the board | trash | **move out** |
| cut, paste, paste | main | duplicate |
| cut from Trash | trash | move out |
| copy from the board | main | duplicate |
| copy from Trash | trash | duplicate, original stays in Trash |
| cut, empty Trash, paste | gone | `[]` + toast |
| cut, then someone archived it | archive | a copy, toast; the original stays in Archive |
| cut on board A, paste on board B | another board | a copy, toast; the original stays in A's Trash |

```
 REJECTED — clipboard holds JSON only
   paste sees the ids still present in the document (in Trash),
   collides, regenerates → you asked to MOVE and got a COPY, with
   the original stranded in Trash.

 REJECTED — move if it exists
   cut-paste moves; pasting again MOVES IT AGAIN. Never duplicates.

 REJECTED — clipboard holds an operation and rewrites itself
   correct results, but paste mutates the clipboard invisibly — a
   read with a hidden write inside it — and copy re-reads the live
   node, so edits between copy and paste leak in.

 REJECTED — location only, no kind
   cannot tell cut from copy once both point at something in Trash,
   which copy-from-Trash requires.
```

The location check asks the document where the node is rather than
consulting a flag the clipboard maintains. A flag can drift out of sync
with reality; a query cannot, because it is reality. The snapshot on
copy is what keeps a clipboard behaving like a clipboard: what you
pasted is what you copied, not what the original has since become.

Without this, cut is a data-loss path. A cut that held the subtree only
in memory and deleted it from the document would lose it on refresh:
autosave makes the deletion durable within half a second, and a refresh
clears memory and the undo stack.

### 8.6 · The field schema

One declared allowlist governs serialisation. Adding a field is one
edit, and a field absent from the list is a **validation error**, not a
silent deletion.

Every field this document defines — `text`, `color`, `tintSubtree`,
`removedFrom`, `tags`, `meta` — survives an export and re-import, and
validation never reports success on a document that lost a field.

**`update()`'s render patch is a merge, not a replacement.**

```
 update(id, { render: { color: 'accept' } })
   MERGE. Only `color` changes; everything else survives.
 update(id, { render: { color: null } })
   clears ONE field. Others survive.
 update(id, { render: null })
   clears every render key.
```

One table governs every field `update` accepts. Each clear is a stamped
write (§10, MERGE-FIELD), never an omission.

| field | key absent | `null` | `""` or `[]` | a value |
| ----- | ---------- | ------ | ------------ | ------- |
| `title`, `body` | leave it alone | leave it alone | clear it | set it |
| `tags` | leave it alone | leave it alone | `[]` clears the set | set the whole set |
| `render` | leave it alone | clear every key | not allowed | merge the patch, key by key |
| a key inside `render` | leave it alone | clear that key | not allowed | set it |

`null` means "no instruction" for `title`, `body` and `tags`, because a
value of `""` or `[]` already says "clear". Inside `render` a key has no
empty value of its own, so `null` is how a key is cleared, and
`render: null` clears them all. `""` and `[]` for `render` or one of its
keys throw.

The rejected alternative was replacement. With five render fields it is a
data-loss path: changing a colour would delete the layout, the text
state, the subtree tint and the restore position, with `validate()`
returning success. It also disagreed with `setLayout`, which merges —
two functions, one field, opposite semantics.

No user gesture clears the whole object. Choosing "none" in the colour
picker clears one field; `render: null` exists for the API and for
import repair.

### 8.7 · Collapse across views

Collapse is **view state**: it lives in the viewer's view document (§8.1),
never in the board. It is **stored per panel instance**, so that a panel
can fold on its own when a caller asks for that. The API addresses it by
panel **kind**, or by one panel's instance id when a caller names one,
and `VIEWS` is an enumeration rather than a magic string:

```js
BT.VIEWS = Object.freeze({ CANVAS: 'canvas', OUTLINE: 'outline' });
// views: a list of kinds, or of panel instance ids such as 'pnl-04'
BT.collapse(id, views = [BT.VIEWS.CANVAS])
BT.expand  (id, views = [BT.VIEWS.CANVAS])
BT.toggleCollapse(id, views = [BT.VIEWS.CANVAS])
BT.isCollapsed(id, view = BT.VIEWS.CANVAS)   // single, not a list
```

A list re-opens the question a magic string hid: which view decides the
direction of a toggle? **The first element of the list is the
reference.**

```
 toggle(id, ['canvas','outline'])   canvas decides,  both are written
 toggle(id, ['outline','canvas'])   outline decides, both are written

 ┌──────────┬─────────┬───────────────┬─────────────────────┐
 │ canvas   │ outline │ toggle(c,o)   │ result              │
 ├──────────┼─────────┼───────────────┼─────────────────────┤
 │ collapsed│collapsed│ → EXPAND both │ both expanded       │
 │ collapsed│expanded │ → EXPAND both │ both expanded  SYNC │
 │ expanded │collapsed│ → COLLAPSE    │ both collapsed SYNC │
 │ expanded │expanded │ → COLLAPSE    │ both collapsed      │
 └──────────┴─────────┴───────────────┴─────────────────────┘
```

The two middle rows are the point: a multi-view toggle does not flip
each view independently, it **forces agreement**, using the first listed
view as the reference. An explicit third `reference` argument was
rejected — it would be `views[0]` in essentially every call. Flipping
each view independently was rejected because a disagreeing pair simply
swaps, which is almost never wanted.

The keyboard does not use a multi-view toggle. Space, ← and → fold in
the active panel's kind only (the rule below). Over a multi-selection,
Space uses a conservative rule: if any member is expanded, it collapses
all of them. Pressing the key twice therefore always gives all-collapsed
then all-expanded.

**The rule, stated once.** Collapse is stored per panel instance. A fold
made in the interface, by a chevron, Space, ← or →, is written to every
panel of the kind it was made in: in a canvas, to every canvas panel; in
an outline, to every Outline panel. Canvas folds and outline folds stay
independent of each other. Folding one panel alone is possible only
through the API, by naming that panel's instance id in `views`. So a
future panel that wants its own folding needs no change to the schema,
only a call that names it. The rejected alternative folded each panel on
its own from the interface. Then two canvases of one board show one
bucket open in one and shut in the other, and a drag between them can
lose sight of its target.

### 8.8 · Identity

Ids are UUIDv7 with a monotonic counter in `rand_a`. Plain v7 is not
sort-stable within a millisecond, and sorting by creation is a plain
string sort over ids, so the counter is load-bearing rather than
decorative. The generator tolerates a backwards clock by reusing the
last millisecond, and rolls a counter overflow into the next one.

Cards display the **last six** hex characters, because v7 heads are
near-identical for nodes created seconds apart. Every id-taking call
also accepts that tail, a unique prefix, and the literal `'root'`.
`createdAt` is derived by decoding the id; there is no timestamp field.

An ambiguous short id resolves to `null` rather than to the first match,
and every id-taking call turns that into an error. Silently picking one
of two candidates would corrupt the wrong bucket.

**The root is a real node with a real uuid**, so "top level" means
"child of the primary root" and move, delete and detach have one code
path. **The three root uuids are minted once, when the board is created,
and never change.** The primary root's uuid is the board's id (§9.8);
the Trash and Archive uuids travel with every copy, even when the root
itself is omitted from an export (§8.3).

**A root is a node structurally and not a bucket behaviourally.** It
satisfies the node schema in full — including `tags`, which is required
of every node — and it holds `[]` there permanently. The schema is not
narrowed for it, because a second node shape would cost every reader and
every walk a branch in order to express one refusal. Instead the refusal
is a rule the verbs enforce: **`tag`, `color`, `move`, `duplicate` and
`remove` all throw on a root**, and the surfaces never offer them. A
root carries the field and can never be given a value in it.

### 8.9 · The schema

```jsonc
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://dgxsparklabs.github.io/bucket-tree/schema/v1.json",
  "title": "Bucket Tree board",
  "type": "object",
  "required": ["version","roots","meanings","palettes",
               "activePalette","tags","meta","deleted"],
  "additionalProperties": false,
  "properties": {
    "version":       { "const": 1 },
    "roots": {
      "type": "object",
      "required": ["main-board-content","trash","archive"],
      "additionalProperties": false,
      "properties": {
        "main-board-content": { "$ref": "#/$defs/node" },
        "trash":              { "$ref": "#/$defs/node" },
        "archive":            { "$ref": "#/$defs/node" } }
    },
    "rootsOmitted":  { "type":"array", "uniqueItems":true,
                       "items":{ "enum":["trash","archive"] } },
    "meanings":      { "type":"array", "items":{"$ref":"#/$defs/meaning"} },
    "palettes":      { "type":"array", "items":{"$ref":"#/$defs/palette"} },
    "activePalette": { "$ref": "#/$defs/uuid" },
    "tags":          { "type":"array", "items":{"$ref":"#/$defs/tag"} },
    "meta":          { "type":"object", "required":["activePalette"],
                       "additionalProperties": false,
                       "properties": {
                         "activePalette": { "$ref":"#/$defs/stamp" } } },
    "deleted":       { "type":"array",
                       "items":{ "type":"object",
                                 "required":["id","rank"],
                                 "additionalProperties": false,
                                 "properties": {
                                   "id":   { "$ref":"#/$defs/uuid" },
                                   "rank": { "$ref":"#/$defs/rank" } } } }
  },
  "$defs": {
    "uuid":      { "type":"string",
                   "pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$" },
    "replicaId": { "type":"string", "minLength":1 },
    "rank": {
      "type":"object", "required":["tick","replicaId"],
      "additionalProperties": false,
      "properties": {
        "tick":        { "type":"integer","minimum":0 },
        "replicaId": { "$ref":"#/$defs/replicaId" } } },
    "stamp": {
      "type":"array", "minItems":2, "maxItems":2,
      "prefixItems":[{ "type":"integer","minimum":0 },
                     { "$ref":"#/$defs/replicaId" }]
    },
    "node": {
      "type":"object",
      "required":["id","title","body","children","tags","meta"],
      "additionalProperties": false,
      "properties": {
        "id":       { "$ref":"#/$defs/uuid" },
        "title":    { "type":"string" },
        "body":     { "type":"string" },
        "children": { "type":"array", "items":{"$ref":"#/$defs/node"} },
        "tags":     { "type":"array", "uniqueItems":true,
                      "items":{"$ref":"#/$defs/uuid"} },
        "render":   { "$ref":"#/$defs/render" },
        "meta":     { "$ref":"#/$defs/meta" }
      }
    },
    "render": {
      "type":"object", "additionalProperties": false,
      "properties": {
        "layout":      { "enum":["row","column"] },
        "text":        { "enum":["none","clamped","full"] },
        "color":       { "type":"string",
                         "$comment":"a meaning id, never a hex; Custom… makes a try, a meaning with no name" },
        "tintSubtree": { "type":"boolean" },
        "removedFrom": {
          "type":"object",
          "required":["parentId","index","at"],
          "additionalProperties": false,
          "properties": {
            "parentId": { "$ref":"#/$defs/uuid" },
            "index":    { "type":"integer","minimum":0 },
            "at":       { "type":"integer","minimum":0 },
            "promotedChildren": { "type":"array",
                                  "items":{"$ref":"#/$defs/uuid"} }
          }
        }
      }
    },
    "meta": {
      "type":"object", "required":["title","body","tags","edge"],
      "additionalProperties": false,
      "properties": {
        "title":  { "$ref":"#/$defs/stamp" },
        "body":   { "$ref":"#/$defs/stamp" },
        "tags":   { "$ref":"#/$defs/stamp" },
        "render": { "type":"object",
                    "additionalProperties":{ "$ref":"#/$defs/stamp" } },
        "edge": {
          "type":"object",
          "required":["parent","tick","replicaId","index"],
          "additionalProperties": false,
          "properties": {
            "parent":    { "oneOf":[{"$ref":"#/$defs/uuid"},
                                    {"type":"null"}] },
            "tick":        { "type":"integer","minimum":0 },
            "replicaId": { "$ref":"#/$defs/replicaId" },
            "index":     { "type":"string","minLength":1 }
          }
        }
      }
    },
    "meaning": {
      "type":"object",
      "required":["id","stamp"],
      "additionalProperties": false,
      "properties": {
        "id":   { "$ref":"#/$defs/uuid", "$comment":"random, never made from the name or a colour" },
        "name": { "type":"string", "$comment":"absent on a try, a meaning with no name yet" },
        "icon": { "type":"string","maxLength":16,
                  "$comment":"0 to 2 grapheme clusters; the screen counts graphemes, maxLength is a byte-safety cap in UTF-16 units" },
        "stamp":   { "$ref":"#/$defs/stamp" },   // name, icon, removed, movedTo
        "removed": { "type":"boolean" },
        "movedTo": { "$ref":"#/$defs/uuid",
                     "$comment":"set with removed: the meaning its buckets were moved to" }
      }
    },
    "palette": {
      "type":"object",
      "required":["id","name","colours","stamp"],
      "additionalProperties": false,
      "properties": {
        "id":   { "$ref":"#/$defs/uuid" },
        "name": { "type":"string" },
        "stamp":   { "$ref":"#/$defs/stamp" },   // the name
        "removed": { "type":"boolean" },
        "colours": { "type":"array", "$comment":"a colour theme: a meaning with no row here shows grey", "items": {
          "type":"object",
          "required":["meaning","hex","stamp"],
          "additionalProperties": false,
          "properties": {
            "meaning": { "$ref":"#/$defs/uuid" },
            "hex":     { "type":"string","pattern":"^#[0-9a-fA-F]{6}$" },
            "stamp":   { "$ref":"#/$defs/stamp" }
          }}}
      }
    },
    "tag": {
      "type":"object",
      "required":["id","label","parent","stamp"],
      "additionalProperties": false,
      "properties": {
        "id":     { "$ref":"#/$defs/uuid" },
        "label":  { "type":"string" },
        "parent": { "oneOf":[{"$ref":"#/$defs/uuid"},{"type":"null"}] },
        "color":  { "type":"string","pattern":"^#[0-9a-fA-F]{6}$" },
        "stamp":   { "$ref":"#/$defs/stamp" },     // label, parent, color, removed, remappedTo
        "removed": { "type":"boolean" },
        "remappedTo": { "$ref":"#/$defs/uuid",
                        "$comment":"set with removed: the tag its buckets were remapped to" }
      }
    },
    "ui": {
      "type":"object", "additionalProperties": false,
      "properties": {
        "panels": {
          "type":"object",
          "additionalProperties": {
            "type":"object",
            "$comment":"keyed by panel instance id; the kind is in the workspace roster",
            "properties": {
              "collapsed": { "type":"array",
                             "items":{"$ref":"#/$defs/uuid"} },
              "camera":    { "type":"object", "properties": {
                               "zoom":{"type":"number","minimum":0.15,
                                       "maximum":3},
                               "panX":{"type":"number"},
                               "panY":{"type":"number"}}},
              "density":   { "enum":["comfortable","compact","titles"] },
              "scope":     { "$ref":"#/$defs/uuid" },
              "direction": { "enum":["outgoing","incoming","both"] },
              "depth":     { "type":"integer","minimum":1 },
              "scroll":    { "type":"number","minimum":0 },
              "rails":     { "type":"object", "additionalProperties": false,
                             "properties": {
                               "trash":   { "enum":["collapsed","expanded"] },
                               "archive": { "enum":["collapsed","expanded"] } } },
              "filterMode":{ "enum":["inherit","none"] }
            }
          }
        },
        "filter":    { "$ref":"#/$defs/filter" },
        "selection": { "type":"array", "items":{"$ref":"#/$defs/uuid"} }
      }
    },
    "filter": {
      "type":"object", "additionalProperties": false,
      "properties": {
        "text":   { "type":"string" },
        "color":  { "type":"array", "uniqueItems":true,
                    "items":{"type":"string"} },
        "tag":    { "type":"array", "uniqueItems":true,
                    "items":{"$ref":"#/$defs/uuid"} },
        "includeChildTags": { "type":"boolean" },
        "roots":  { "type":"array", "uniqueItems":true, "minItems":1,
                    "items":{"type":"string"} },
        "regex":         { "type":"boolean" },
        "caseSensitive": { "type":"boolean" },
        "scope":         { "enum":["both","title","body"] },
        "hideNonMatching": { "type":"boolean" },
        "active":        { "type":"boolean" }
      }
    },
    "layoutNode": { "oneOf":[{"$ref":"#/$defs/split"},
                             {"$ref":"#/$defs/leaf"}] },
    "split": {
      "type":"object",
      "required":["dir","ratio","children"], "additionalProperties": false,
      "properties": {
        "dir":   { "enum":["v","h"] },
        "ratio": { "type":"number","exclusiveMinimum":0,
                   "exclusiveMaximum":1 },
        "children": { "type":"array","minItems":2,"maxItems":2,
                      "items":{"$ref":"#/$defs/layoutNode"} }
      }
    },
    "leaf": {
      "type":"object",
      "required":["panels","active"], "additionalProperties": false,
      "properties": {
        "panels":   { "type":"array","minItems":1,
                      "items":{"type":"string"} },
        "active":   { "type":"integer","minimum":0 },
        "detached": { "type":"boolean" }
      }
    }
  }
}
```

**View state is keyed by panel instance, never by view kind.** A board
can hold two canvas panels scoped to different subtrees, and each needs
its own camera, its own scope and its own density. Collapse is stored per
instance too, and the interface writes a fold to every panel of a kind
(§8.7). One shared camera would make the two-canvas layout pointless.

**`ui`, `filter`, `layoutNode`, `split` and `leaf` are not referenced by
the board.** The board schema keeps them in `$defs` because the view
document (§8.1) and the workspace layout use them; the board document
validates without them.

**Every other stored document has a schema too.** They sit in the same
`$defs`, so one file validates everything the product writes. Each one
is `additionalProperties: false`, as the board is, so a field a document
does not declare is a validation error rather than a silent loss.

```jsonc
{ // added to "$defs" above
  "viewDocument": {                      // buckettree.view.<uuid>
    "type":"object", "required":["version","board","ui"],
    "additionalProperties": false,
    "properties": {
      "version": { "const": 1 },
      "board":   { "$ref":"#/$defs/uuid" },
      "ui":      { "$ref":"#/$defs/ui" },
      "layout":  { "$ref":"#/$defs/layoutNode" },  // a board override
      "share":   { "$ref":"#/$defs/share" },
      "live":    { "$ref":"#/$defs/live" } } },
  "share": {                             // the What travels toggles
    "type":"object", "additionalProperties": false,
    "properties": {
      "collapse": {"type":"boolean"}, "density": {"type":"boolean"},
      "filter":   {"type":"boolean"}, "scope":   {"type":"boolean"},
      "camera":   {"type":"boolean"}, "archive": {"type":"boolean"},
      "trash":    {"type":"boolean"} } },
  "live": {                              // only while a session is open
    "type":"object", "required":["room","key"],
    "additionalProperties": false,
    "properties": { "room": {"type":"string"}, "key": {"type":"string"} } },
  "viewSlice": {                         // beside the board in a share link
    "type":"object", "additionalProperties": false,
    "properties": {
      "collapsed": { "type":"array", "items":{"$ref":"#/$defs/uuid"} },
      "density":   { "enum":["comfortable","compact","titles"] },
      "filter":    { "$ref":"#/$defs/filter" },
      "scope":     { "$ref":"#/$defs/uuid" },
      "camera":    { "$ref":"#/$defs/worldRect" } } },
  "worldRect": {                         // world units, not pixels
    "type":"object", "required":["x","y","w","h"],
    "additionalProperties": false,
    "properties": { "x":{"type":"number"}, "y":{"type":"number"},
                    "w":{"type":"number","exclusiveMinimum":0},
                    "h":{"type":"number","exclusiveMinimum":0} } },
  "workspace": {                         // buckettree.workspace
    "type":"object",
    "required":["version","tags",
                "layout","panels","namedLayouts","bindings","meta"],
    "additionalProperties": false,
    "properties": {
      "version":        { "const": 1 },
      "panels":         { "type":"object",   // the roster: instance id → kind
                          "additionalProperties": { "$ref":"#/$defs/panelKind" } },
      "meta":           { "type":"object", "additionalProperties": false,
                          "required":["layout"],
                          "properties": {
                            "layout":         { "$ref":"#/$defs/stamp" },  // layout and panels
                            "currentBoard":   { "$ref":"#/$defs/stamp" },
                            "presenceName":   { "$ref":"#/$defs/stamp" } } },
      "tags":           { "type":"array","items":{"$ref":"#/$defs/tag"} },
      "layout":         { "$ref":"#/$defs/layoutNode" },
      "namedLayouts":   { "type":"array","items":{"$ref":"#/$defs/namedLayout"} },
      "bindings":       { "type":"array","items":{"$ref":"#/$defs/binding"} },
      "currentBoard":   { "$ref":"#/$defs/uuid" },
      "presenceName":   { "type":"string" } } },
  "panelKind": { "enum":["canvas","outline","references",
                          "trash","archive","checkpoints"] },
  "namedLayout": {
    "type":"object", "required":["id","name","layout","stamp"],
    "additionalProperties": false,
    "properties": { "id": {"$ref":"#/$defs/uuid"}, "name": {"type":"string"},
                    "layout": {"$ref":"#/$defs/layoutNode"},
                    "stamp": {"$ref":"#/$defs/stamp"},
                    "removed": {"type":"boolean"} } },
  "binding": {                           // only actions the user rebound
    "type":"object", "required":["action","chord","stamp"],
    "additionalProperties": false,
    "properties": { "action": {"type":"string"},
                    "chord":  {"oneOf":[{"type":"string"},{"type":"null"}]},
                    "stamp":  {"$ref":"#/$defs/stamp"} } },  // null = unassigned
  "index": {                             // buckettree.index
    "type":"object", "required":["version","boards"],
    "additionalProperties": false,
    "properties": { "version": { "const": 1 },
                    "boards":  { "type":"array",
                                 "items":{"$ref":"#/$defs/indexEntry"} } } },
  "indexEntry": {
    "type":"object", "required":["id","title","updated","count","lastWrite"],
    "additionalProperties": false,
    "properties": { "id": {"$ref":"#/$defs/uuid"}, "title": {"type":"string"},
                    "updated": {"type":"integer","minimum":0},
                    "count": {"type":"integer","minimum":0},
                    "lastWrite": {"enum":["ok","failed"]},
                    "unreadable": {"type":"boolean"} } },
  "checkpoint": {                        // buckettree.ckpt.<board>.<n>
    "type":"object", "required":["version","board","name","at","document"],
    "additionalProperties": false,
    "properties": { "version": { "const": 1 },
                    "board": {"$ref":"#/$defs/uuid"},
                    "name":  {"type":"string"},
                    "at":    {"type":"integer","minimum":0},
                    "cause": {"type":"string"},   // set on an automatic one
                    "document": { "$ref":"#" } } } // a whole board document
}
```

`filter` and `activePalette` are deliberately single. One query object
rendered by all of a person's views is the design, and it is that
person's: the filter is view state, so each viewer has their own.
Classification is a property of the document rather than of a view, so
`activePalette` is one per board. `selection` is an ordered set shared
across one person's panels, because it is the keyboard cursor.

**In the filter, an absent key and an empty one mean the same thing:
that criterion is not constraining.** They are treated identically
rather than distinguished, so a query cannot arrive in a state where an
empty array quietly matches nothing and empties the board. `roots`
carries at least one entry when present, defaulting to the primary root
alone; the same rule cannot apply to it, because searching no roots is
not a neutral query but an empty one.

A **detached** leaf renders in its own window and leaves the tiling
flow. Docking back sets it false. One layout tree, no separate registry
of windows.

---

## 9 · Surfaces

Each surface below is specified with every state it has, including the
ones that are easy to forget: empty, first run, error, zero results,
overflow, and disabled-with-a-reason.

### 9.0 · What a screen is made of

Read this before any other part of section 9. Everything below is either
a **panel** or something drawn **inside** one, and knowing which resolves
most questions about where a control lives.

```
 WORKSPACE          your boards, and what outlives any one of them:
                    the tag library, key bindings, the
                    layout, the panel roster
   └─ BOARD         one document · one storage key · one lock
                    (+ this browser's view document, own key)
        └─ LAYOUT   a tree of splits, ending in leaves
             └─ LEAF        one rectangle, one or more panels as tabs
                  └─ PANEL  ONE INSTANCE of one panel kind
                       └─ the surfaces in 9.1 … 9.11
```

**A panel is a renderer bound to a root or to a scope inside one.** That
single sentence is what makes the roster coherent: a second canvas is
not a special case, it is a second renderer over the same root with its
own scope, and a Trash panel is the same renderer bound to a different
root.

```
 kind          renders                          how many
 ─────────────────────────────────────────────────────────────
 Canvas        a root, spatially, from a scope   ≥ 1, always
 Outline       the primary root as rows,         0 or more
               the other roots as rails
 References    one bucket's link neighbourhood   0 or more
 Trash         the trash root alone              0 or more
 Archive       the archive root alone            0 or more
 Checkpoints   the board's saved checkpoints     0 or more
```

Only Canvas is required, and only because a layout with nothing in it
showing the document is not a layout. Everything else may be closed, and
closing the last one of a kind is allowed.

**Checkpoints is the one kind that is not a renderer over a root.** It
lists saved states of the whole board, which is history rather than
content, and it is a panel because it wants the same tiling, tabbing and
popout every other list gets — not because it fits the sentence above.
It is the roster's one deliberate exception and is marked as such so
that nobody later "fixes" it into a root it is not.

#### The Outline panel owns the legend and the filter bar

There is no separate sidebar: the Outline panel is that place, and there
is no second concept. It stacks three things in a fixed order, and that
order is the design:

```
 ┌────────────────────────────────┐
 │ ⠿ OUTLINE                  ⋮   │  panel header, like any other
 ├────────────────────────────────┤
 │ LEGEND — Working palette   ✎   │  ① what the colours mean
 ├────────────────────────────────┤
 │ 🔍 [                    ]  ⚙   │  ② the query, and its readout
 ├────────────────────────────────┤
 │ ▾ 📥 Inbox                12   │  ③ the tree, and below a
 │ …                              │     visual break, the rails
 │ ▸ 🗑 Trash                  2   │     for the non-primary roots
 └────────────────────────────────┘
```

They are bundled rather than made independently dockable because they
are read together: the legend is the key to the colours in the tree
beneath it, and the filter is the thing that changes what that tree
shows. Splitting them would let a user put the key on one side of the
screen and the thing it explains on the other. Should they ever need to
separate, the legend becomes a fourth panel kind and this section is
where that is recorded — but it is one panel, deliberately.

**Two Outline panels are legal and each keeps its own scroll and its own
rail states.** A fold made in either one is written to both, as it is for
two canvases (§8.7). They share the legend's counts
and the filter query, because the counts belong to the board and the
query belongs to the viewer, not to one panel. This is the same rule that governs two canvases, stated once here
rather than twice.

#### Roots appear twice, and that is the design

The Outline shows Archive and Trash as **rails** at its foot. The panel
roster also offers Archive and Trash as **panels**. Both are true, and
the difference is scope:

```
 AS A RAIL IN THE OUTLINE     one line, a count, expand in place.
                              Answers "is there anything in there".
                              Always present, even at zero.
 AS ITS OWN PANEL             the root rendered alone, with room to
                              sort, select and restore in bulk.
                              Opened when you are working IN it.
```

A rail is a doorway; a panel is the room. Removing the rail would hide
the roots until a user knew to go looking, and removing the panel would
force real recovery work through a one-line strip at the bottom of a
list. Opening the panel does not remove the rail.

#### What a panel never does

- **It never owns the document.** Two panels showing one bucket show one
  bucket; there is no per-panel copy and no reconciliation between them.
- **It never owns the selection.** Selection belongs to the viewer and is
  shared by every one of their panels, because it is the keyboard's
  cursor. Each person in a live session has their own.
- **It never owns the filter query.** One query object, several
  renderers, and any surface that changes it changes it for all of them.
- **It does own its camera, its density, its scope and its stored
  collapse set**, all keyed by panel instance; the interface writes a
  fold to every panel of a kind (§8.7). That is what makes two canvases
  on one board worth having.

### 9.1 · The card

```
┌──────────────────────────────────────────────────────────────┐
│ ⋮⋮ [🚫] a68abe  Rejected                     4    ▾    ✕     │
├──────────────────────────────────────────────────────────────┤
│ ＋child │ ⧉ dup │ Sort ▾ │ Flow: row │ Text: 3 lines         │
├──────────────────────────────────────────────────────────────┤
│ Rules that were considered and turned down. Kept for…        │
│ more                                                         │
├──────────────────────────────────────────────────────────────┤
│  ┌────────────────────────┐  ┌────────────────────────┐      │
│  │ ⋮⋮[⚠️] 3f9c11 Needs ex.│  │ ⋮⋮[ ] 77aa02 No ration.│      │
│  ├────────────────────────┤  ├────────────────────────┤      │
│  │ Rejected until someone │  │ No reason was given …  │      │
│  └────────────────────────┘  └────────────────────────┘      │
└──────────────────────────────────────────────────────────────┘
```

The header carries the grip, the colour chip, the short id, the title,
the child count, the collapse chevron and delete. The ribbon underneath
carries the per-card actions.

**The colour chip lives in the header, not the ribbon, and it is both
the indicator and the control.** Clicking it opens the colour picker.
The ribbon hides when a card's effective text state is `none` — which
happens at Titles density, or on any single card set to `none` — so a
colour control living there would vanish, leaving no way to recolour a
card you can see, which the rule about controls hiding their own
affordances forbids. At Compact the ceiling is `clamped`, so the ribbon
remains. In the header it is visible at every density on
every card. The child-count badge renders only when the bucket has
children, so a card with children shows seven header elements and a
childless bucket shows six.

Picture: [colour chip](ui-mocks/colour-chip/)

An uncoloured card renders an **empty slot of the same width**, so
titles stay aligned down a column. Emoji are variable width and render
differently per platform, so the glyph sits in a fixed-width slot,
centred. This is a requirement rather than a styling detail: without it
alignment breaks and the cause looks like a styling accident.

#### The colour picker

Picture: [colour menu](ui-mocks/colour-menu/)

The chip opens a popover next to the colour dot that was clicked
(confirmed on the review call 2026-12-15, turn 177). It shows the **meanings of the
board**, each in the colour of the shown palette. The grid shows named
meanings only, at most twelve. The screen refuses a thirteenth with *"A
board holds 12 named meanings at most."* Keys 1–9 apply the first nine
meanings in list order. Key 0 clears the colour. The popover does not switch palettes.
That is done from the *Board palette* button on the board header (§9.5).

```
 ┌─────────────────────────────────────────┐
 │  Inbox        key 1                     │  the board's meanings, with
 │  ✕ Rejected   key 2                     │  keys 1-9, each with its
 │  ✓ Accepted   key 3                     │  name — the name is not
 │  ■ Blocked    key 4                     │  a tooltip
 ├─────────────────────────────────────────┤
 │  Not saved yet        Name colours…     │  tries in use now
 │  ⬛ no name · used on bucket Hotfix  Name it… │
 │  ⬛ no name · used on 3 buckets      Name it… │
 ├─────────────────────────────────────────┤
 │  + Custom…                              │  try any colour
 │  None                         key 0     │  clears the colour
 └─────────────────────────────────────────┘
   ↑↓ move · Enter apply · Esc close
```

Names are shown rather than hovered. A colour *means* something, and a
grid of unlabelled squares asks the user to remember which. The section name *Not saved
yet* and the row wording *no name · used on bucket Hotfix* are rules (confirmed on the review call 2026-12-15, turn 223). *Name colours…* shows only when tries exist.

**A try is a meaning with no name yet.** `Custom…` lets a person try any
colour on a bucket. The try is a hidden draft meaning with a random id and a
display name that is still empty, and the bucket stores that id
(confirmed on the review call 2026-12-15, turn 169). The try stays on the bucket until the person
names it (confirmed on the review call 2026-12-15, turn 129). A try that no bucket uses any more is removed
from *Not saved yet*. Its colour stays in *Recent colours*
(confirmed on the review call 2026-12-15, turn 200).

**Recent colours are per person.** The workspace keeps them for each person, at most eight
(confirmed on the review call 2026-12-15, turn 231).

**An empty colour box shows a `+`.** A meaning with no colour in the shown palette has an empty
colour box. The box holds a clickable `+`, not a *Pick a colour* button (confirmed on the review call 2026-12-15, turn 229). Clicking it opens the colour picker for that meaning in the shown palette.

Picture: [empty colour box](ui-mocks/empty-colour-box/)

**After Save,** the dialog closes and the board shows the named meanings and the merged buckets. The flow is agreed (confirmed on the review call 2026-12-15, turn 225). The layout of the screen is still to be refined (§12).

Picture: [board after Save](ui-mocks/name-colours-dialog/after-save-board.svg)

**The custom colour dialog** has a picker, a hex field, a preview and
*Recent colours*, with *Cancel* and *Apply*
(confirmed on the review call 2026-12-15, turns 177 and 190). The preview is the bucket card.

Picture: [custom colour dialog](ui-mocks/custom-colour-dialog/)

```
┌── Custom colour on bucket: Hotfix ──────── ✕ ──┐
│  [ colour picker ]        Hex  [ #31a253 ]      │
│                           Preview  [ card: Hotfix ] │
│  Recent colours  ⬛ ⬛ ⬛ ⬛                       │
│ ┌─ blue box ────────────────────────────────┐   │
│ │ ⬛ yours        ⬛ meaning: Accepted       │   │
│ │ Almost the same as 'Accepted'.            │   │
│ │ [ Use Accepted ]   [ Keep mine ]          │   │
│ └───────────────────────────────────────────┘   │
│                           [ Cancel ]  [ Apply ] │
└─────────────────────────────────────────────────┘

 When the pick is exactly a saved colour, the blue box reads instead:
 │ ⬛ This is exactly 'Accepted'.                  │
 │ Same colour code as the saved meaning           │
 │ (palette: Working).                             │
 │ [ Use Accepted ]   [ Keep mine ]                │
```

The blue box sits inside the dialog under *Recent colours*. It shows for both
cases, exact and very close, and **always asks**
(confirmed on the review call 2026-12-15, turn 164). *Use <name>* puts that meaning on the bucket and makes no try.
*Keep mine* makes a try with the picked colour. The box compares the pick
with the colours of the meanings in the shown palette. It compares with the tries of other
people too, because tries are shared. A very close try of a co-editor gets the same offer
(confirmed on the review call 2026-12-15, turn 189).

**How close is "very close" (confirmed on the review call 2026-12-15, turn 217).** The default is CIEDE2000 below 2.
The limit is a configuration value, and the distance formula is replaceable (confirmed on the review call 2026-12-15, turn 216). The product
can swap it: CIEDE2000 is the default and OKLab is the alternative. CSS Color 4 states that one just noticeable
difference is 2
([CSS Color 4](https://www.w3.org/TR/css-color-4/)). A colour cleanup
that merged near-duplicates used 2 as the limit
([dev.to](https://dev.to/dcwither/consolidating-colors-in-a-legacy-web-project-17n1)).
A second tool used 2.0 for its token check
([Plumb issue 112](https://github.com/aram-devdocs/plumb/issues/112),
the page was not opened). CIEDE2000 is the formula that CIE recommends for
small differences
([CIE 217:2016](https://cie.co.at/publications/recommended-method-evaluating-performance-colour-difference-formulae)).
Our own script matches the published test pairs
([Sharma, Wu and Dalal](https://hajim.rochester.edu/ece/sites/gsharma/ciede2000/)).
Example: #2e9e4f against #31a253 scores 1.30, so it is very close. #2e9e4f
against #3fb86a scores 7.93, so it is not. The OKLab alternative
uses 0.02, the value CSS Color 4 uses as one just noticeable
difference ([CSS Color 4 §14.2](https://www.w3.org/TR/css-color-4/)).
The research is in `colour_distance_research.md`.

**Name colours… is one dialog, with no steps.** The person ticks look-alike tries, names each
row, merges, and saves once. Nothing is ticked by default. Look-alike tries are grouped, for
example *"These 3 greens look alike"*. Each group has a button, *Make the ticked ones one colour*.
The dialog offers a merge only for look-alike tries that are **ticked**
(confirmed on the review call 2026-12-15, turn 169). The merged meaning keeps the green the person picks.
The dialog lists the most-used green first and selects it, and the person may pick another
(confirmed on the review call 2026-12-15, turn 196). Each merged row has *Undo merge*.
The dialog ends with *Back* and *Save*. The buckets of every merged try then store the one meaning.
A named meaning gets its colour in the shown palette only. Other palettes
show grey for it until someone gives it a colour there (confirmed on the review call 2026-12-15, turn 209).

Picture: [Name colours dialog](ui-mocks/name-colours-dialog/)

```
┌── Name colours ─────────────────────────── ✕ ──┐
│ ⬛ #8e44ad  on 1 bucket   Name [ experiment ]    │
│ ┌─ These 3 greens look alike ─────────────────┐ │
│ │ ☑ ⬛ #2e9e4f  on 3 buckets                   │ │
│ │ ☑ ⬛ #31a253  on 1 bucket                    │ │
│ │ ☐ ⬛ #3fb86a  on 2 buckets                   │ │
│ │ [ Make the ticked ones one colour ]         │ │
│ └─────────────────────────────────────────────┘ │
│ Result after the merge:                          │
│ ⬛ 2 greens → 1  on 4 buckets   Name [ done ]    │
│    Undo merge                                    │
│ ⬛ #3fb86a  on 2 buckets        Name [ review ]  │
│                              [ Back ]  [ Save ]  │
└──────────────────────────────────────────────────┘
```

The kept colour is #2e9e4f, the one on the most buckets. The lighter green, #3fb86a, was
not ticked, so it stays its own meaning, here *review*.

**Merge suggestions** use CIEDE2000 below 3 by default (confirmed on the review call 2026-12-15, turn 217). The limit is a configuration value, and the formula is replaceable like the one above. They are suggestions only,
and the person confirms. The basis is the default of 3 in
[stylelint's no-indistinguishable-colors rule](https://app.unpkg.com/stylelint@6.7.1/files/src/rules/no-indistinguishable-colors/README.md)
and [grunt-colorguard](https://github.com/elliottwilliams/grunt-colorguard).
Small swatches hide differences, so the net is a little wider than the
"very close" limit. The OKLab alternative uses 0.03.

**Every colour action is one undo step.** Custom…, Use, Keep mine, naming,
merging and deleting a meaning each undo with one Ctrl+Z
(confirmed on the review call 2026-12-15, turn 189).

**With a multi-selection** the picker is the same popover, opened from
the card menu's `Colour 6…`. Its title names the count, a meaning used by
every member is ticked, one used by some is marked as partial, and
choosing applies to all. This is the tag picker's behaviour and the same
reading applies — except that a bucket carries exactly one colour, so
there is no toggling off by re-choosing. `None` is how a colour is
removed.

#### Text state

`render.text` is one of `none`, `clamped` or `full`, defaulting to
`clamped` and omitted from the document when default. The ribbon control
is a cycling button whose label names the **current** state — `Text:
none`, `Text: 3 lines`, `Text: full` — matching `Flow: row` and every
other stateful label in the product. Clicking advances; shift-clicking
reverses.

```
  Text: none            Text: 3 lines          Text: full
  ┌──────────────┐      ┌──────────────┐       ┌──────────────┐
  │ ⋮⋮[🚫] Ttl ▾ │      │ ⋮⋮[🚫] Ttl ▾ │       │ ⋮⋮[🚫] Ttl ▾ │
  └──────────────┘      ├──────────────┤       ├──────────────┤
                        │ ribbon…      │       │ ribbon…      │
   ribbon hidden;       ├──────────────┤       ├──────────────┤
   HOVER reveals it     │ three lines  │       │ all of it,   │
                        │ of body, cl… │       │ however long │
                        │ more         │       │ less         │
                        └──────────────┘       └──────────────┘
```

An inline shortcut sits under the body and toggles only between
`clamped` and `full`, reading **`more`** and **`less`** as words. It
cannot reach `none`; only the ribbon control and the density lens can.
It is present in both states, so it is never the control that hides
itself.

A label naming the **next** state rather than the current one was
rejected: a card would read "Show 3 lines" while showing full text,
which is the ambiguity the glyph-family rule exists to prevent. A
three-position segmented control was rejected for costing three ribbon
slots on every card at every density, in a ribbon that already holds
five.

The inline `more` / `less` shortcut appears only when the body actually
overflows. The ribbon `Text:` control is always present when the ribbon
is, so a short card can still be set to `Text: none`.
`clampPass()` measures `scrollHeight > clientHeight + 1` after every
render and after every edit blur; it does not guess from text length.
The one-pixel tolerance absorbs sub-pixel line-height rounding. The
clamp is lifted while the body has focus and restored on blur, because
you cannot edit text you cannot see.

**A text-state change from someone else never clamps a field you have
open.** Text state is content (`render.text`), so in a live session
another person's `less`, `Text: none` or `Set all cards to` reaches your
copy at once (§10, *Live co-editing*). It is applied to the document, but
a card whose title or body you are editing keeps its text shown until
you blur it, and then takes the new state. The rejected alternative was
to keep text state out of the live stream, as folds are; but text state is
part of the board and travels in every file, so a live session that
withheld it would disagree with the file it saves.

All card-scoped CSS uses **child** combinators — `> .body-wrap > .body`,
`> .body-wrap > .more`. Buckets nest, so a card's body is a descendant
of every ancestor card: a descendant combinator lets an unexpanded
parent re-clamp its expanded child, and lets a clamped parent reveal a
stray `more` on every card beneath it.

```
 ┌─ Accepted (not expanded) ────────────┐
 │ ┌─ Rule A (EXPANDED by the user) ──┐ │  a descendant rule
 │ │ still clamped, because Accepted's │ │  makes the parent win
 │ │ rule reaches down into it         │ │  by proximity
 │ └──────────────────────────────────┘ │
 └──────────────────────────────────────┘
```

**Acceptance.** Expanding a card shows `less`, and it returns the card
to clamped. Expanding a nested card while its parent is clamped leaves
it expanded. Clamping a parent puts no control on any descendant. A body
short enough not to overflow shows no control at all.

> Platform constraint: cascading style rules select through arbitrary
> nesting depth, so a rule written for a card also matches every card
> inside it.
> Elsewhere: the four acceptance statements are the requirement and they
> carry over unchanged. The combinator rule disappears on any platform
> where a widget's styling does not leak into the widgets it contains —
> but the failure it prevents is worth knowing about, because it is
> invisible until a bucket is nested.

#### Escape, and the layers it resolves against

**Escape closes the modal from anywhere inside it, including the
textarea, discarding unsaved content without confirmation.** A modal is
a transient surface whose content is either pasted or generated, so
there is nothing to protect. This applies to every mode the modal
serves: the export text, and the paste route of *Open a file*. Focus inside an
editable field does not stop Escape from reaching the modal.

That makes Escape ambiguous, because the product has several things it
could reasonably mean. **Escape resolves against the topmost layer
first:**

```
 1  a modal              close it
 2  a popover or picker  close it — the colour picker, the tag
                         picker, the panel picker, a recording chord
 3  a drag in flight     cancel it
 4  a text field         commit and leave
 5  the board            clear the selection
```

The rule is written down now rather than when it breaks, because the
product is growing layers: three pickers and a chord recorder are all
specified here, and each of them would otherwise have to invent its own
answer.

#### Collapse

The header chevron hides `> .children-area` and nothing else. The body
and ribbon obey `render.text` and the density lens independently.

A collapsed card therefore keeps its header, ribbon and three lines of
body, about 135px against a title bar's 34px. Collapsing twenty cards
buys roughly 2,700px rather than 680px. This is accepted deliberately:
collapse means "this bucket's contents are folded" and nothing else, and
**density** is what makes a crowded board scannable. Two orthogonal
ideas, neither overloaded.

#### Density

A segmented control in the view cluster sets a ceiling over every card
in the target canvas (§5). Density is stored per panel, so a second canvas
keeps its own.

```
 │ … │ ⊖ 100% ⊕ │ Fit │ View: [Comfortable|Compact|Titles] │

 Comfortable → ceiling `full`      each card draws
 Compact     → ceiling `clamped`   min(its own setting, the ceiling)
 Titles      → ceiling `none`
```

Because it is a minimum over an ordered scale, three card values against
three ceilings produce three outcomes rather than nine; multiplied by
collapse, the entire rendered space is six forms. Comfortable is the
identity value, so it means "you are seeing what the cards are actually
set to."

When the lens is not Comfortable the control stays visibly lit with a
dot beside it. A lens that silently changes what you see produces the
same impression as data loss.

#### Setting many cards at once

`Set all cards to → No text / 3 lines / Full text` is a **menu verb**,
not a toolbar control.

```
 THE VERB — in the toolbar's ⋯ menu, stating its scope
 ┌────────────────────────────┐
 │ Set all cards to      ▸    │──┬─ Full text
 │ ────────────────────       │  ├─ 3 lines
 │ Keyboard…             ?    │  └─ No text
 └────────────────────────────┘
   the submenu names STATES, never "toggle" or "cycle" —
   a verb that overwrites 84 cards says which value it writes
```

A control that sits in a toolbar and shows a current value reads as a
mode — reversible, costless, try it and see. A single click that
overwrites 84 cards is a verb, and putting a verb where the eye expects
a mode is the hazard. It sits one level down in the overflow menu for
the same reason: reaching it is deliberate.

It goes on the undo stack as one entry and reports its scope in a toast:
*"Set 84 cards to No text  [Undo]."* No confirmation dialog; the toast
plus undo is sufficient and it does not block an agent driving the page.
In a live session the verb reaches every peer, and a card someone is
typing in stays open until they blur it (*Text state*, above).

Scope is stated by the surface rather than inferred. The **toolbar**
verb always means every card in the primary root; cards in Trash and
Archive are not touched. The **card menu** verb always
means the current selection and puts the count in its own label — *"Set
text of 6…"*. Neither silently respects the filter: a board filtered to
6 of 84 must not have a menu item meaning 6 in one place and 84 in
another.

The toast counts cards **in scope**, not cards changed. Setting
everything to `clamped` clears the key (a stamped clear) rather than writing a value, so a
changed-count would under-report the work the undo entry reverses.

#### The card menu

```
 SINGLE SELECTION           MULTI-SELECTION
 ┌──────────────────────┐   ┌──────────────────────┐
 │ + child              │   │ + child          ✕   │
 │ Duplicate            │   │ Duplicate 6          │
 │ ──────────────────   │   │ ──────────────────   │
 │ Unwrap        ⇧⌦     │   │ Unwrap           ✕   │
 │ Colour…              │   │ Colour 6…            │
 │ Tag…                 │   │ Tag 6…               │
 │ Archive       ⌃⇧A    │   │ Archive 6            │
 │ ──────────────────   │   │ ──────────────────   │
 │ Move to Trash  ⌦     │   │ Move 6 to Trash      │
 └──────────────────────┘   └──────────────────────┘
```

**The card menu opens** on a right-click on a card or an outline row,
and with the ContextMenu key or `Shift+F10` on the selection. Over a
multi-selection it opens the multi-selection form. These are the
platform conventions, and they add no element to the card header.

Every verb carries its count, so an action cannot be taken without its
scale under the cursor. `+ child` and `Unwrap` are single-target verbs
and grey with "one bucket at a time" rather than disappearing.

### 9.2 · The canvas

Buckets nest as real DOM nesting; there are no coordinates and no layout
engine of the product's own. Zoom and pan are one CSS transform on a
wrapper.

**Navigation.** Plain wheel pans vertically. Shift with the wheel maps
vertical movement to horizontal pan. Ctrl or Cmd with the wheel zooms
about the cursor, re-solving pan so the point under the pointer stays
pinned. The listener is non-passive and always prevents default, so the
page itself never scrolls. The toolbar's zoom, Fit and Reset view act on
the target canvas (§5). Zoom is clamped to 0.15–3 in every path, and
the toolbar buttons **disable** at both limits rather than silently
doing nothing.

Panning starts on the middle button anywhere, or the left button on
empty background, never on a card. "Reset view" means zoom 1 at pan
24,24 — the boot defaults — not the origin. "Fit" insets by 48px and
does nothing when the canvas measures zero.

**Panning never changes the selection.**

```
 GESTURE                          SELECTION
 click empty background           → cleared
 drag empty background < 5px      → cleared (it was a click)
 drag empty background ≥ 5px      → PRESERVED — pan is a camera
 middle-drag anywhere             → preserved
 click a card                     → that card
 drag a card < 5px                → that card
 drag a card ≥ 5px                → a move
```

One threshold, five pixels, governs both surfaces. A camera gesture must
not change what is selected; otherwise scrolling to look at something
costs you your work.

#### Scoping a canvas to a subtree

A canvas panel draws a root **from a scope**. With no scope it draws the
whole root; with one, it draws that bucket's subtree and nothing else.
This is what two canvases are for — one holding the source, one holding
the destination, and a drag between them that would otherwise be a
scroll, a fold and a hope.

Scope is per panel instance, so scoping one canvas never moves another.

```
 IN     ⋮ menu → Scope here · or double-click a card's background ·
        or drag a bucket onto another canvas panel's header
 BACK   click any crumb · or the board's own name, the first crumb ·
        or ⋮ menu → Scope → Whole board
```

The third gesture drags a **bucket**, not a panel, so it does not
collide with the header drag that moves a panel: what is being carried
decides what the header means, and a header can never receive both at
once.

Double-click is the discoverable one and the card background is the only
part of a card with no other double-click meaning — the title and body
open for editing, and the chevron and chips have their own single-click
verbs.

The header states the scope, because a canvas showing a subtree and a
canvas showing a small board are otherwise identical:

```
 ┌──────────────────────────────────────────────────────┐
 │ ⠿ CANVAS · Q3 Rules › Accepted › Testing         ⋮   │
 │            └─ crumbs: click any level to go there     │
 ├──────────────────────────────────────────────────────┤
 │   3 of 84 buckets shown                              │
```

The crumb trail is the way back rather than a separate Back control: a
back button would need a history, and a history of camera positions is
a thing users cannot predict. Crumbs state where you are and where you
can go in the same six characters. The count is stated because "3 of 84"
and "3 buckets" are different facts and only one of them is reassuring.

**A scoped canvas is a view, not a mode.** Creating a bucket in it
creates a child of the scope bucket. Filtering it filters the whole board and
dims what does not match, exactly as an unscoped canvas does — the
readout then reads *"2 of 3 shown here · 6 of 84 on the board"*, because
a filter that appears to match nothing while matching six things
elsewhere is the "my data is gone" failure again. Undo is not scoped:
one stack per board. An undo that reaches outside the scope still
applies, and it shows what it reverts first, as every undo does (§9.6):
the canvas widens its scope to the nearest ancestor that holds the
change. The new scope is a view change and never enters the stack.

**If the scope bucket is trashed**, the panel follows it rather than
clearing, exactly as the References panel does:

```
 ┌──────────────────────────────────────────────────────┐
 │ ⠿ CANVAS · 🗑 Trash › Testing                     ⋮  │
 │ ⚠ This bucket is in Trash. Its 3 buckets are here    │
 │   with it.  [ Restore it ]  [ Whole board ]          │
 └──────────────────────────────────────────────────────┘
```

Clearing the scope instead would silently swap a three-bucket view for
an eighty-four-bucket one at the moment the user is least expecting it,
and would lose the place they were working. **If the scope bucket is
destroyed outright** — the one path that does that is emptying Trash —
the panel falls back to the whole board and says so once, in a toast,
because there is nothing left to follow.

A scope that names a bucket in a **different root** from the panel's own
is legal and is how the Trash case above renders: the panel binds to the
root its scope lives in.

This rule is verified by one assertion in a real browser. Pointer
capture on the viewport makes the target of the synthesised click
ambiguous between the canvas and the viewport, so a DOM emulator cannot
check it.

> Platform constraint: pointer capture retargets the click synthesised
> at the end of a drag, so the event's target does not identify what was
> pressed.
> Elsewhere: the rule above still holds and is still worth one test; the
> reason it needs a real browser disappears on any platform that reports
> press and release against the same node.

**Dragging.** A drag begins only from the card header, on the left
button, and is suppressed when the press lands on a button, the id chip
or editable text — otherwise the ribbon's buttons become drag handles
and a title cannot be selected. A press becomes a drag only after five
pixels of movement; below that it selects. The drop index is decided by
the midpoint of each sibling along the container's own axis, with the
dragged card excluded from the measurement. A drop into the dragged node
or its own subtree yields no target at all, so no indicator is drawn and
releasing does nothing. A rejected move surfaces as a toast carrying the
thrown message.

**The drop indicator shows the landing place before release** — an
accent bar drawn at the insertion point inside the real container, plus
an accent outline on the container that would receive the drop. Both
together, because the bar alone says where among these and the outline
alone says which container; the question is always both at once.

Within 60px of a viewport edge a drag pans the board 14px per pointer
move, and hovering a collapsed card for 600ms expands it. Both exist for
the same reason: without them, a target that is off-screen or folded
cannot be reached at all without abandoning the drag. Both views do
this.

#### Building a selection, and moving it

Multi-select then bulk-move is the throughput feature: it is the
difference between sorting a hundred rules one at a time and sorting
them in six gestures. Three pointer gestures build a selection, and they
are named by intent because every platform spells them differently.

```
 PLAIN CLICK        replaces the selection with this bucket, and
                    sets the anchor here
 TOGGLE-CLICK       adds this bucket, or removes it if already in;
                    the rest of the selection is untouched, and
                    the anchor moves here
 RANGE-CLICK        extends from the anchor to this bucket, along
                    the visible reading order; the anchor stays
 DRAG ANY MEMBER    moves the whole selection in one gesture
```

The anchor is the last bucket a plain or toggle click landed on, so a
range can be re-extended repeatedly from one end without rebuilding it.
Reading order is the flattened visible order — the same order the arrow
keys walk, skipping what is collapsed — so the canvas and the outline
agree about what "everything between these two" means. Range-clicking
across a collapsed container takes the container and not its hidden
children: what you could not see, you did not select.

`Select all N` and the keyboard's extend do the same thing to the same
set. There is one selection.

**Where a multi-selection lands.** The drop resolver answers for one
parent and one index, and a selection of six needs that answer to be
unambiguous.

```
 1  DISCARD any member whose ancestor is also in the selection.
    Moving a parent already moves its children; moving both would
    ask a bucket to be in two places. The survivors are the
    selection's TOP MEMBERS.
 2  REFUSE the whole drop if the target parent is inside any
    surviving member's subtree, and say so. Partial application
    would leave the user with half a move and no way to name what
    happened.
 3  INSERT the survivors at the resolved index, contiguously, in
    the order they appear in the CURRENT document, not the order
    they were clicked.
 4  ONE undo entry, whatever the count.
```

Document order rather than click order is the one that needs stating.
Click order is invisible by the time of the drop — nothing on screen
records it — so a result ordered by it cannot be predicted or checked.
Document order is on the screen the whole time.

The toast names the scale and the destination: *"Moved 6 buckets into
Accepted [ Undo ]."* Where step 1 discarded members, it says so —
*"Moved 4 buckets into Accepted · 2 moved with their parents"* — because
a count that silently shrinks from six to four reads as a bug.

Escape during a drag cancels it: the ghost is removed, the indicator
cleared, nothing moves and the selection is untouched.

**States.**

```
 EMPTY BOARD
 ┌──────────────────────────────────────────────────────┐
 │            No buckets yet.                           │
 │            [ + Bucket ]   or press N                 │
 │      ⓘ 12 buckets are in 🗑 Trash                     │ ← only when
 └──────────────────────────────────────────────────────┘   non-empty
```

The Trash line is the difference between "empty" and "you emptied it",
and it is one click from recovery.

**Everything filtered out.** The canvas does not go blank. Non-matches
dim and keep their place; the filter bar reports no matches. A board
that empties on a typo reads as data loss.

**Content off-screen.** Pan is unclamped, so it is possible to pan into
emptiness with the whole board off to one side and nothing on screen
saying so. A Fit affordance fades in when the viewport intersects no
card, and fades out otherwise. Edge counters showing "◀ 84" were
considered and rejected as permanent chrome for an occasional problem; a
minimap was rejected outright. This costs one hit test and does nothing
when you are not lost.

An empty children area reads "empty — drop buckets here", which is also
what gives an empty bucket a droppable target. The 64px padding around
the canvas is functional rather than decorative: the canvas is
shrink-to-fit, and without the gutter a full board leaves no background
to drop onto, so a card can never be returned to the top level.

### 9.3 · The Outline panel

```
┌────────────────────────────────────┐
│ LEGEND — Working palette      ✎    │
├────────────────────────────────────┤
│  [📥 Inbox 12] [✅ Accepted 8]     │
│  [🚫 Rejected 4] [⚠️ Needs ex. 3]  │
│  [🧪 Testing 3]  [⬜ none 57]      │
├────────────────────────────────────┤
│ 🔍 [ push              ]  ⚙        │
│ text "push" AND colour (🚫)        │
│ 84 → 6 match      [Select 6][Clear]│
├────────────────────────────────────┤
│ ▾ 📥  Inbox                   12   │
│    •  ⬜ Rule A                    │
│ ▾ ✅  Accepted                 8   │
│    ▾ 🧪  Testing               3   │
│       • ✅ Rule: fail first        │
│ ▾ 🚫  Rejected                 4   │
├────────────────────────────────────┤
│ ▸ 📦  Archive                 41   │
│ ▸ 🗑  Trash                    2   │
└────────────────────────────────────┘
```

The outline is a flat list of absolutely-indented rows, indented
`4 + depth × 14` pixels, not nested elements. A collapsed row omits its
descendants from the DOM entirely, unlike a collapsed card, which stays
and hides through CSS. Clicking a row selects the bucket **and** moves
the target canvas (§5) to it; clicking the chevron only folds the row.

An uncoloured row renders a blank glyph slot of the same width as a
coloured one, so titles stay aligned down the outline exactly as they do
down a column of cards.

Below a visual break sit the non-primary roots, collapsed by default,
present even at zero and greyed. Their position is therefore learned
before it is needed.

#### The Trash, Archive and Checkpoints panels

These three are in the panel roster, so they are specified here rather
than left as entries in a picker.

**Trash and Archive are the Outline renderer bound to one root.** They
are the same rows, the same chevrons, the same drag behaviour — which is
the reason they are cheap enough to exist. What differs is the header
and one column.

```
 ┌─ ⠿ TRASH ──────────────────────────────── ⋮ ─┐
 │ 2 buckets · 210 KB      [ Empty Trash ]      │
 ├──────────────────────────────────────────────┤
 │ ▾ 🗑 Testing              3    12 Aug 14:20  │
 │      • Rule A                                │
 │      • Rule B                                │
 │ ▾ 🗑 Old rationale        0    11 Aug 09:04  │
 └──────────────────────────────────────────────┘
   the extra column is WHEN IT WAS REMOVED — the only
   question anyone opens this panel to answer
```

Archive is the same panel with `[ Empty Trash ]` absent, because
**Archive has no bulk destruction**: it is where things go to be kept.
Its extra column is when it was archived (`removedFrom.at`).

Both accept drops from a canvas or an outline, which is the bulk route
in. Dragging out of either panel onto a place is a plain move to that
place. Choosing *Restore* places the bucket by RESTORE-PLACE (§8.4), the
same rule every restore follows. Selection is shared with every other panel, so *"select six in
Trash, drag them back"* needs no new mechanism.

**Checkpoints is a panel, not a dialog.** It lists saved states of the
whole board, so it is history rather than content, and it is the roster's
one entry that is not a renderer over a root. It is a panel because
restoring a checkpoint is a thing you do while looking at the board you
are about to replace, and a modal covers exactly that.

Its full specification is in *Persistence*, where the rest of the
save-and-restore behaviour lives; only its container is decided here.

**All three are closable and none is required.** Closing the Trash panel
does not empty it, and the rail in this outline remains the way back —
which is the reason the rails are never removed when a panel exists.

#### The legend

The legend is three things at once — a key, a dashboard and a control —
which is why it sits at the top, where it is read before the tree.

```
 ① IDLE            chips neutral, counts live
 ② CLICK 🚫        chip lights; the query gains colour is 🚫
                   84 → 4 match
 ③ CLICK ⚠️ TOO    OR within one criterion kind
                   colour (🚫 OR ⚠️) · 84 → 7 match
 ④ TYPE "push"     AND across kinds
                   text "push" AND colour (🚫 OR ⚠️) · 84 → 2
 ⑤ CLICK 🚫 AGAIN  toggles off; the query updates live
 ⑥ REACTIVE        filtering by colour from any other surface
                   lights the chip too — one query object,
                   one truth
```

The `✎` opens the board meanings screen (§9.5). Counts are per bucket, and because a
bucket carries one colour they sum to the board's total.

#### Filtering

One query object, rendered by every view. The criteria combine with
faceted-search semantics that people already know: **different kinds of
criteria combine with AND, multiple values within one kind combine with
OR.** The active query renders as a plain sentence generated from the
query object, so it cannot drift from what is applied.

```
 ┌────────────────────────────────┐
 │ Search in…                     │
 │  ☑ the board                   │
 │  ☐ 📦 Archive                  │
 │  ☐ 🗑 Trash                    │
 ├────────────────────────────────┤
 │ Match                          │
 │  ☐ regular expression          │
 │  ☐ case sensitive              │
 │ Scope                          │
 │  ◉ titles and body             │
 │  ○ titles only                 │
 │  ○ body only                   │
 └────────────────────────────────┘
```

Archive and Trash have separate toggles because "find that old thing"
and "find that deleted thing" are different intents. Matches from a
non-primary root render with that root's glyph, so a result is never
ambiguous about where it lives.

**What plain text matches.** The whole query, spaces included, is one
literal substring, matched without regard to case by Unicode lower case,
with no folding of accents. *Case sensitive* turns the case rule off.
The query also matches ids: a query of three or more hex characters
matches ids by prefix or tail as well as text, and a leading `#` makes it
an id-only match, so a partial uuid finds its bucket. Regular expression
mode uses the platform's regular expressions with the Unicode flag.

**There are exactly three criterion kinds**, and tags are the third.
Naming them closes the grammar, so a fourth cannot be added by accident
without deciding how it combines.

```
 kind    values                 within a kind   set by
 ────────────────────────────────────────────────────────────────
 text    one string             —               the search box
 colour  meaning ids            OR              legend chips
 tag     tag ids                OR              the tag picker
 ────────────────────────────────────────────────────────────────
 across kinds: AND
```

So *"push"* AND colour in (🚫, ⚠️) AND tag in (Review, security) reads
as the sentence the filter bar renders, and each kind can be cleared
independently.

Tags carry one thing the other two do not: **reach**. A tag has
children, and *include child tags* decides whether selecting `Review`
matches only buckets tagged `Review` or also those tagged `Design` and
`Code` beneath it. It is one setting for the whole tag criterion rather
than one per tag — a per-tag reach would produce queries nobody can read
back, and the picker already shows the difference between a ticked
parent and a covering one.

Reach expands the criterion's value set before matching, so it changes
what the OR runs over and nothing else. That keeps the grammar at three
kinds and one combination rule, rather than making tags a special case:

```
 include child tags OFF   tag in (Review)
 include child tags ON    tag in (Review, Design, Code)
```

A tag deleted while it is in the query drops out of the query, and the
filter bar says so once — *"tag 'security' was deleted; the filter
now reads …"* — rather than silently returning more results than the
sentence on screen claims.

On the canvas, non-matches **dim and keep their place** rather than
hiding, with an explicit "hide non-matching" toggle for when density
matters more. In a tree, context is information: a rule matching
"secret" means something different under Accepted than under Rejected.
An ancestor of a match renders in a muted pass-through style distinct
from both match and non-match — hiding it would filter a result out of
existence by filtering for it.

Two consequences follow. **Dimmed cards remain valid drop targets**,
because "filter to six rules, drag them into a category" is the primary
workflow and filtering must not break sorting. And **a match inside a
collapsed container auto-expands the path to it**, with the pre-filter
collapse state restored when the filter clears; otherwise filtering
silently destroys the folding you set up.

An unparseable regular expression keeps the last valid result set on
screen, tints the input border and prints the parse error underneath.
**A regular expression runs off the page's main thread, with a 200 ms
limit per evaluation.** On timeout the filter keeps the last result set
and prints *"pattern too slow"*. A pattern comes from the person typing,
or from a shared link's filter, and one slow pattern must not freeze the
page.
Rendering "0 matches" for a pattern still being typed is
indistinguishable from a pattern that genuinely matches nothing, and it
makes a user think their data is gone.

**Selecting matches.** A button sits beside Clear, always present so its
position can be learned, disabled with a stated reason when no filter is
active.

```
 ① NOTHING TYPED
 │ 🔍 [                    ]  ⚙  84 buckets              │
 │                            ( Select — filter first )  │

 ② TYPING
 │ 84 buckets → 6 match, in 3 categories                 │
 │                             [ Select 6 ]  [ Clear ]   │

 ③ CLICKED
 │ 6 selected           [ Deselect ]  [ Clear filter ]   │

 ④ ACT — drag any one, all 6 move. Bulk verbs read
    "Tag 6…", "Colour 6…", "Move 6 to…"

 ⑤ CLEAR THE FILTER — THE SELECTION SURVIVES
 │ 🔍 [                    ]  ⚙  84 buckets              │
 │ 6 selected                        [ Deselect ]        │

 ZERO RESULTS
 │ 84 buckets → no matches            [ Clear ]          │
 │                          ( Select — no matches )      │
    the canvas does not dim; dimming 84 cards for a typo
    is punishment
```

Step ⑤ is the point of the feature: query, select, drop the query, then
work with the set in full context. The count lives in the button's own
label, so the number is under the cursor before the click — the rule
about stating a count before acting, made structural instead of
advisory. `Enter` in the filter box does the same thing, and
`Shift+Enter` adds matches to an existing selection.

A menu item was rejected as two clicks for the primary workflow. A bare
keybinding was rejected because it cannot show a count before it acts,
only confirm one afterwards.

#### Tags

Tags are a flat array with parent pointers; nodes carry `tags: [id]`.
The tag tree is an index into the document rather than the document, so
it is looked up by id constantly while rendering chips, and reparenting
a tag is a single field write. Nesting it would make every chip render a
tree walk.

```
 THE PICKER — T on a selection, or + on the card's tag row
 ┌────────────────────────────────────┐
 │ 🔍 [ rev                        ]  │
 ├────────────────────────────────────┤
 │ ☑ Review                           │
 │    ☑ Design                        │
 │    ☐ Code                          │
 │ ☐ security                         │
 ├────────────────────────────────────┤
 │ + Create "rev"                     │ ← only when nothing
 └────────────────────────────────────┘   matches exactly

 OVER A MULTI-SELECTION — tri-state across the set
 │ ☑ Review          on all 6         │
 │ ▣ security        on 4 of 6        │ ← click applies to all 6,
 │ ☐ needs-example   on none          │   again removes from all 6
```

Over a multi-selection this is exactly Gmail's label menu, which is why
it needs no explaining: the behaviour is already learned.

Ticking a parent is a **selection shortcut**: it ticks the children and
you can untick one. Matching reach is a **separate axis**, an "include
child tags" checkbox in the filter, and the two modes look different so
you can always tell which one is active.

```
 include child tags: ☐ OFF     include child tags: ☑ ON
 │ ☑ Review          │         │ ☑ Review          │
 │    ☑ Design       │         │    ◦ Design       │
 │    ☑ Code         │         │    ◦ Code         │
  ticking Review TICKED         ticking Review COVERS them.
  its children; untick one:     ◦ is not a tick and cannot be
 │ ▣ Review          │          unticked — the match reaches
 │    ☐ Design       │          down by meaning, not by
 │    ☑ Code         │          selection
```

`▣` is indeterminate and is a **readout, not a control**. It means
"something below me is ticked and I am not", and it is reached by
ticking a descendant. Making it part of a click cycle is a common
mistake and genuinely confusing, because a user cannot predict what a
third click will produce.

A tag may carry a small colour (`color`, one hex, stamped with the tag)
so a long list of chips stays scannable. The
card's colour still comes from the palette and remains single-valued,
and the picker says so, or people will reasonably expect tagging to
recolour cards.

Deleting a tag in use states the count and offers remove-from-those or
remap. **The count walks every root of every board in this browser**, so
it includes archived and trashed buckets and the other boards that use
the library's tag, and the dialog names them: *"used by 7 buckets on 3
boards"*. Remove and Remap are recorded in the library, on the
definition itself: `removed: true` under a new stamp, and for a remap
`remappedTo`, the tag that replaces it, under the same stamp. A DEF
operation carries both. The current board
applies them at once as stamped edits, in one undo entry; every other
board applies them as stamped edits the next time it is opened: it
reads `remappedTo` and rewrites each reference to the removed tag to
that tag, or removes the reference when there is none. A meaning
deleted with *Move them to…* records `movedTo` (a meaning id) the same way. One
owner means one blast radius: a count over one board would orphan the
tag on the others with no warning. Deleting a tag with children offers to promote them to the
deleted tag's parent or delete the subtree, defaulting to promote. A
bucket referencing an unknown tag renders a pale chip showing the raw id
with create, remap and drop.

With no tags yet the picker reads *"No tags. Type a name and press
Create."* Searching a deep tree flattens it, scrolls, and shows each hit
with its parent path — *"Design ← Review"*.

**First run.** The legend renders empty rather than vanishing, so its
position is learned before it holds anything, and the rails are present
at zero.

```
┌────────────────────────────────────┐
│ LEGEND — Working palette      ✎    │
│  no colours used yet               │
├────────────────────────────────────┤
│ 🔍 [                     ]  ⚙      │
│ 8 buckets                          │
├────────────────────────────────────┤
│ ▾ 📥  Inbox — unsorted        3    │
│ ▾ ✅  Accepted                 3    │
│ ▾ 🚫  Rejected                 2    │
├────────────────────────────────────┤
│ ▸ 📦  Archive                  0    │
│ ▸ 🗑  Trash                    0    │
└────────────────────────────────────┘
```

#### Dragging between views

The outline and the canvas are two renderers of one document and they
feel connected: every surface is both a drag source and a drop target.

```
 ┌──────────────┬───────────────────────┐
 │  OUTLINE  ◄──┼──►    CANVAS          │
 │      ▲       │        ▲              │
 │      └───────┼────────┘              │
 ├──────────────┤                       │
 │ ▸ 📦 Archive │  drag INTO and OUT OF │
 │ ▸ 🗑 Trash   │◄─ the rails            │
 └──────────────┴───────────────────────┘

 One drag controller, four resolvers:
   canvas   → spatial, the midpoint of siblings
   outline  → indent-only, depth from pointer x
   rails    → append to that root
   detached → the same three, in another window
 All four funnel into one apply-drop calling BT.move.
 Neither view gets its own move logic.
```

The outline's drop model is **indent-only**: every drop lands between
two rows, and depth comes from horizontal position, clamped to the legal
range for that gap. There is no drop-onto-a-row.

```
 ┌───────────────────────────────────────────────┐
 │ ▾ Inbox                                       │
 │───────────────────────────────────────────────│  gap
 │   • Rule A                                    │
 │───────────────────────────────────────────────│  gap
 │ ▾ Accepted                                    │
 └───────────────────────────────────────────────┘

   To put X inside Inbox, drop in the gap below it and
   push right until the line indents.

 legal depths in the gap after a row at depth 3: 1 to 4
   pointer x    depth   resulting parent
      8px         1       root
     22px         2       Accepted
     36px         3       Testing
     50px         4       Rule C  (becomes its first child)

 depth = clamp( round((x − 8) / 14) + 1,
                the lowest legal depth, the highest legal depth )
   x is the pointer's distance from the row's content left edge;
   14 is the indent step, as in the row indent 4 + depth × 14
```

A three-band model — before, into, after — was considered and rejected:
it matches the canvas gesture, but it spends 40% of every row on "into",
so within that band you cannot express "put it between these two", and
re-sequencing is more common in an outline than re-parenting.

The compensation for asking the user to aim is a **live hint beside the
insertion line** naming the outcome — *"→ into Testing, position 2"* —
read from the value the resolver already returns. Filing into a folded
bucket stays reachable, because the maximum legal depth in the gap below
a row is that row's depth plus one, and hovering it expands it anyway.

The resolver takes rows as a parameter rather than reading the DOM,
which makes it a pure function testable without a browser. Its riskiest
part is the depth-to-parent translation, particularly the off-by-one
between "last child of X" and "next sibling of X" at the end of a
subtree.

### 9.4 · Panels and layout

A layout is a **tree of splits**. Every node is a split or a leaf, and a
leaf holds one or more panels as tabs.

```
 SPLIT = { dir:'v'|'h', ratio:0..1, children:[node,node] }
 LEAF  = { panels:['pnl-04'], active:0, detached:false }
         panels holds panel INSTANCE ids, not kinds, so two
         canvas panels are distinguishable. The kind of each
         instance is in the workspace's panel roster
         (`panels: { 'pnl-04': 'canvas' }`), so any layout can be
         drawn for any board, also one never opened. A board's
         view document keeps only that board's state of each
         panel (camera, scope, density, collapse), and an
         instance with no entry there starts from the defaults.
         Opening a panel adds it to the roster; a per-board
         override names instances from the same roster.

 split(v, 0.22)
 ├── leaf [ Outline ]
 └── split(v, 0.72)
     ├── leaf [ Canvas ]
     └── split(h, 0.55)
         ├── leaf [ References ]
         └── leaf [ Trash | Archive ]     ← two panels, tabbed
```

```
 ┌────────┬───────────────────────┬─────────────┐
 │Outline │        Canvas         │ References  │
 │        │                       ├─────────────┤
 │        │                       │Trash│Archive│
 └────────┴───────────────────────┴─────────────┘

 ┌────────┬───────────────────────────────────────┐
 │Outline │            Canvas  (A)                │
 │        ├───────────────────────────────────────┤
 │        │            Canvas  (B)                │
 └────────┴───────────────────────────────────────┘
   two canvases of one board, scoped to different
   subtrees — what a fixed layout can never give you,
   and what "drag this from over there to over here"
   needs
```

**Four invariants.** Every leaf holds at least one panel; hiding the
last one collapses the leaf and its parent split, which is what prevents
empty rectangles. At least one canvas must remain. Layout is view state,
kept per workspace (not in a board's `ui`), and never travels in a share
link — the recipient's screen is not yours. Named layouts are user data, editable and
exportable like palettes.

**Operating it.** Everything is reachable by mouse.

```
 RESIZE       drag the divider · double-click resets to 50/50
 HIDE/SHOW    the ⋮ panel menu · or click the collapsed rail
 SPLIT        drag a panel header onto a leaf's EDGE
 TAB          drag a panel header onto a leaf's MIDDLE
 ZOOM A PANE  double-click its header · or ⋮ → Zoom
 LAYOUTS      the Layouts menu
 POPOUT       ⋮ → Open in a new window · or drag past the edge
```

```
 ① THE ACTIVE PANEL IS VISIBLE
 ┌────────┬───────────────────────┬═════════════┐
 │Outline │        Canvas         ║ References  ║ ← 2px accent
 └────────┴───────────────────────┴═════════════┘

 ② DIVIDERS ANNOUNCE THEMSELVES
 ┌────────┬┃──────────────────────┬─────────────┐
            ▲ 4px hit area, col-resize cursor, the line
              thickens; double-click resets this split

 ③ DRAGGING A PANEL HEADER LIGHTS THE TARGETS
 │        │  ┌───────────────┐    │ ▒▒▒▒▒▒▒▒▒▒▒ │ ← whole leaf
 │        │  │ ⠿ References  │    │ ▒▒ drop ▒▒▒ │   = TAB with it
   an EDGE instead SPLITS:
   ┌─────────────┐        ┌─────────────┐
   │▒▒▒▒│        │        │▒▒▒▒▒▒▒▒▒▒▒▒▒│
   │left│  Canvas│        ├─────────────┤
   └─────────────┘        └─────────────┘

 ④ ZOOM SAYS IT IS TEMPORARY
 ┌───────────────────────────────────────────────┐
 │ ⤢ References — zoomed · double-click to       │ a maximised
 │   restore                                     │ pane can never
 ├───────────────────────────────────────────────┤ be mistaken for
 │              References                       │ a lost layout
 └───────────────────────────────────────────────┘

 ⑤ THE PANEL PICKER
 ┌────────────────────────────┐  ┌────────────────────────────┐
 │ Open a panel here          │  │  ▸ Outline     (open →)    │
 │  ▸ Outline        (open →) │  │  ▸ References  (open →)    │
 │  ▸ References              │  │  ▸ Canvas      + a second  │
 │  ▸ Trash                   │  │  ⓘ All panels are open.    │
 │  ▸ Archive                 │  │    Choosing one moves it   │
 │  ▸ Checkpoints             │  │    here.                   │
 │  ▸ Canvas         (2 open) │  └────────────────────────────┘
 └────────────────────────────┘   nothing is ever hidden

 ⑥ NAMED LAYOUTS
 ┌────────────────────────────────────────┐
 │ Layouts                          ✎     │
 │  1  Sorting              ●             │
 │  2  Reviewing                          │
 │  3  Wide (2 canvases)                  │
 │  ────────────────────────────          │
 │  Save current as…                      │
 │  ☐ Remember this layout for "Q3 Rules" │
 └────────────────────────────────────────┘
```

**Layout undo is a separate stack** of twenty, against the document
stack's hundred and twenty, holding splits, closes,
resizes, panel moves, tabbing, zoom and named-layout application. It
never touches the document and document undo never touches it. One
shared stack would mean that reorganising twenty cards and then closing
a pane by accident costs you the cards to get the pane back.

```
 ┌──────────────────────────────────────────────┐
 │ Closed "References"              [ Undo ]    │
 └──────────────────────────────────────────────┘
   six seconds, the same toast system as delete
```

Layout undo is among the layout actions that ship unassigned, so this
toast is **the** route to it rather than a convenience beside a chord —
which is why it is load-bearing and why the button is not decoration. No
control may hide the only affordance that undoes it. The Layouts menu
carries `Reset layout`.

**Sizing.** Each panel has a minimum — Outline 180px, Canvas 320px,
References 240px. The divider resists at the minimum, showing a 2px
accent line so the resistance reads as deliberate; about 40px further
and the panel snaps to a 24px named rail. Clicking the rail restores
the panel to **its last size**, not to a default or a minimum, so
railing something is always exactly undoable.
A hard stop was rejected because a panel could then never be got fully
out of the way; no minimum at all was rejected because a 2px pane is
unrecoverable except by resetting.

**Responsive behaviour is a strategy, not a set of constants.**

```js
const FIT_STRATEGIES = {
  'proportional-then-rail': {          // the default
    minimums: { outline:180, canvas:320, references:240,
                trash:200, archive:200, checkpoints:200 },
    divider: 4, rail: 24,
    tabbedBelow: 640,
    railOrder: 'least-recently-active',
    protect: ['canvas'],
  },
  'canvas-priority': { /* side panels rail sooner */ },
  'tabbed-always':   { tabbedBelow: Infinity },
  'fixed':           { /* no responsive behaviour */ },
};

fit(availableWidth, panels, strategy) → { visible[], railed[], mode }
```

The ladder is derived rather than written down, which makes it a pure
function testable in the model layer with no browser:

```
 all three   180 + 4 + 320 + 4 + 240  =  748px
 canvas+refs       320 + 4 + 240      =  564px
 canvas+2 rails    320 + 24 + 24      =  368px

 ≥ 748    all three, proportional
 748–564  rail the least-recently-active side panel
 564–368  rail both; the canvas holds its minimum
 < 640    tabbed mode overrides everything above
```

Ratios are preserved while everything fits, panels rail in
least-recently-active order once they cannot, and widening restores
them automatically — the layout is deferred, never destroyed. Letting
the canvas absorb the loss while side panels keep their pixel width was
rejected as backwards: it squeezes the product to protect the furniture.

Below 640px the tiling is replaced by a single tabbed panel.

```
 TABBED MODE — one panel visible, the rest as tabs
 ┌──────────────────────────────────────┐
 │ Canvas │ Outline │ Refs │ Trash      │ ← tab bar, one tab
 ├──────────────────────────────────────┤   per panel INSTANCE
 │                                      │   in the split tree
 │              Canvas                  │
 │                                      │
 └──────────────────────────────────────┘
   the tab bar is the ONLY chrome tabbed mode adds
```

This is a **presentation mode, not a different layout**: the split tree
is untouched, so widening restores exactly what you had. Every panel
instance in the tree gets a tab, including a second canvas, which is why
the tab bar is labelled by instance rather than by kind. Stacking panels
vertically was rejected because a board needs vertical space more than
anything else, and refusing to render below a minimum width was rejected
as hostile.

Between 640px and 368px the geometry still permits canvas-plus-two-rails
and tabbed mode wins anyway. Rails are for "I want this out of the way";
tabbed is for "this window is too small for tiling". 640 is a judgement
rather than arithmetic, and it is labelled as one.

**Transitions.** Crossing 640px is instant rather than animated: an
animated re-layout during a window resize is a stutter, and the user is
already watching the window move. The active panel becomes the active
tab, or the canvas does if the active panel was railed. Widening
restores the active panel to whichever panel was the active tab.

**Layout and boards.** One layout serves the workspace by default, so
switching boards changes only what the panels contain and the screen
never rearranges under you. A per-board override exists behind the
explicit checkbox in the Layouts menu, so a rearrangement is never a
surprise. The override is saved in that board's view document
(`layout`, §8.1), so it stays in this browser like the workspace layout.

**Saving a layout while a pane is zoomed** saves the arrangement
beneath, and says so in the dialog rather than doing it silently. A
layout with one visible pane is not a layout, and refusing to save until
the pane is unzoomed is needless friction for a state the product can
simply read through.

**A leaf naming a panel this build does not have** renders *"Panel
'timeline' is not available in this version [ Choose another ]"* rather
than collapsing. Silently dropping a leaf reshapes a layout the user
built. The same reasoning rules out the two alternatives for a panel
whose *content* becomes invalid — clearing its scope loses where you
were, and freezing the last good render shows something that is no
longer true.

### 9.5 · Dialogs

#### Board meanings

A meaning is one row on the board's single list (confirmed on the review call 2026-12-15, turn 209). Each row has a name, an
optional icon, and the colour that the shown palette gives it. A palette
is only a colour theme: it gives each meaning a colour. The screen is named *Board meanings*.
It opens from the legend's `✎` and from the colour picker. It has add a meaning, icon and colour
(confirmed on the review call 2026-12-15, turn 179). The screen has no palette switch.
Switching is from the *Board palette* button on the board header, with new palette screens (confirmed on the review call 2026-12-15, turn 211).

Picture: [board meanings](ui-mocks/board-meanings/)

```
┌── Board meanings ───────────────────────────── ✕ ──┐
│  icon   meaning              colour in Working  used │
│  ⋮⋮ ·   Inbox            ✎   ⬛                 12  🗑│
│  ⋮⋮ ✕   Rejected         ✎   ⬛                  4  🗑│
│  ⋮⋮ ✓   Accepted         ✎   ⬛                  8  🗑│
│  ⋮⋮ ■   Blocked          ✎   ⬛                  2  🗑│
│  ⋮⋮ !   Urgent           ✎   ⬛                  1  🗑│
│  [ + Add meaning ]                                  │
│  ⓘ Colour is never the only signal — the name      │
│    and icon carry it too.                           │
└─────────────────────────────────────────────────────┘

 + ADD MEANING, NEXT TO THE BUTTON      THE BIN, NEXT TO THE BIN
 ┌─────────────────────────────────┐    ┌───────────────────────────────┐
 │ Add meaning                  ✕  │    │ Delete 'Blocked'?          ✕  │
 │ Name [ Waiting ]  Icon [ ○ ]    │    │ 2 buckets use it.             │
 │ Colour [ ⬚ ]                    │    │ All palettes lose it.         │
 │ Colour goes into palette:       │    │ ◉ Move them to [ Rejected ▾ ] │
 │ Working. Others: grey until     │    │ ○ Leave them with no colour   │
 │ picked.                         │    │        [ Cancel ] [ Delete ]  │
 │            [ Cancel ]  [ Add ]  │    └───────────────────────────────┘
 └─────────────────────────────────┘
```

On this screen `✎` renames a meaning, and every palette follows. `⋮⋮` drags a row to reorder it,
and the order sets keys 1–9. The swatch edits the colour in the shown palette.
The *Add meaning* pop-up has Name, Icon and Colour. It reads *"Colour goes into palette: Working.
Others: grey until picked."* It ends with *Cancel* and *Add*
(confirmed on the review call 2026-12-15, turn 179). Every pop-up on this screen opens next to the
button that was clicked.

Picture: [add meaning pop-up](ui-mocks/add-meaning-popup/)

**A meaning's id is random, never made from its name or its colour.**
Adding a meaning mints an id once. A rename or a recolour never changes
it. Two people who add *Reject* at the same moment get two meanings,
never one id with two meanings. A bucket stores one meaning id and never
a hex. The data behind the screen is a random id, a display name and an optional icon per meaning, and one colour per meaning in each palette (confirmed on the review call 2026-12-15, turn 189).

Recolouring a meaning in the shown palette recolours every bucket that
uses it, at once. Colours carry meaning, the legend counts them, and
"select all red" becomes possible. Raw colour on each bucket gives none
of that. Renaming *Rejected* to *Declined* touches one row.

**A palette is a colour theme (confirmed on the review call 2026-12-15, turn 209).** The board
shows one palette at a time. Palettes, meanings and tries are shared
through live co-editing, like any other part of the board
(confirmed on the review call 2026-12-15, turn 189). A meaning with no colour in the shown palette shows
grey, and its row shows an empty cell instead of a swatch. Switching the
palette recolours the whole board for everyone (confirmed on the review call 2026-12-15, turn 211).
The person switches from the *Board palette* button on the board header (confirmed on the review call 2026-12-15, turn 211).

Picture: [palette switcher](ui-mocks/palette-switcher/)

**Co-editors see no special screens.** Palettes and tries are shared state. When someone switches the board palette, a notice appears with *Undo*. This is agreed "for now" (confirmed on the review call 2026-12-15, turn 219). Where notices appear and what they say is still open (§12).

Picture: [palette switch notice](ui-mocks/palette-switch-notice/)

**Same colour on two meanings in one palette.** The screen warns with a
mark on both rows. It never blocks the change
(confirmed on the review call 2026-12-15, turn 189).

**Deleting a meaning.** The bin sits on each row.
A pop-up opens next to the bin that was clicked (confirmed on the review call 2026-12-15, turn 212). It reads *"Delete 'Blocked'? 2 buckets use it.
All palettes lose it."* The person picks *Move them to* with a meaning list, or *Leave them with
no colour*. The buttons are *Cancel* and *Delete*. The usage count walks every
root of this board, Trash and Archive included. An unused meaning deletes without
confirmation.

Picture: [delete meaning pop-up](ui-mocks/delete-meaning-popup/)

**Every action on this screen is one undo step**, and Ctrl+Z covers it
(confirmed on the review call 2026-12-15, turn 189).

**States.** One palette always exists. The last palette cannot be
deleted. A board with no meanings reads *"No meanings yet."* Two meanings
sharing an icon is allowed but flagged. Text colour is derived from the
hex by luminance, and a pairing that would be unreadable shows a warning.
A new board starts with the ready meanings *Inbox*, *Rejected* and *Accepted*, and one starter palette (confirmed on the review call 2026-12-15, turn 215). Colour
is never the only signal: the name and the icon carry it too.

#### Opening a file, and merging

```
┌── Open "rules-export.json" ──────────────────── ✕ ──┐
│  41 buckets in this file.                           │
│  38 of them are already on this board.              │
│                                                     │
│   ◉ Merge — update those 38, add the 3 new ones     │
│   ○ Add as copies — 41 new buckets with new ids     │
│   ○ Skip existing — add the 3, leave the 38 alone   │
│                                                     │
│  ▾ What merge would change (38)                     │
│     Rule: fail first        title differs           │
│     No direct pushes        body differs            │
│     Review                  moved to Accepted       │
│     … 35 more                                       │
│                                                     │
│  ☑ Snapshot the board first                         │
│                       [ Cancel ]   [ Merge ]        │
└─────────────────────────────────────────────────────┘
```

The collision count is shown **before** you choose. Regenerating ids on
collision is right for pasting a foreign subtree and exactly wrong for a
document coming home: with UUIDv7 a collision essentially cannot happen
by accident, so in practice it means *this is the same node, seen
again*, and re-identifying it converts a merge into a duplication that
compounds on every round trip.

That is why paste and merge are **two entry points with opposite
collision rules** rather than one function with a mode flag deciding
between them. **`mergeJSON` has no option that picks a side.** Stamps
decide every field and a tie has a symmetric rule (§10, MERGE-FIELD), so
merging A into B and B into A give the same board. The rejected
alternative, an `onConflict: 'theirs' | 'mine'` option, made the result
depend on who merged. No option can turn a merge back into a paste
either. A parameter makes the dangerous behaviour reachable by a default
argument, a forwarded options object, or a caller who did not read the
contract.

**States.** With no collisions the radio group collapses to *"41 new
buckets. [ Add ]"*. With every bucket colliding it reads *"Every bucket
in this file is already here. Merge will update 41."* A parse failure
renders inline and keeps what you pasted. An unrecognised shape says
what was expected: a node, an array of nodes, or a board.

#### Destructive actions

```
 TIER 1 · REVERSIBLE, SMALL — no dialog at all
   delete a bucket · unwrap · archive · cut
   → a toast with [ Undo ], and it is also in Trash, so it
     survives a refresh. A dialog here guards nothing.

 TIER 2 · REVERSIBLE, LARGE — a dialog because of SCALE
 ┌──────────────────────────────────────────────────────┐
 │ Move all 84 buckets to Trash?                        │
 │ You can restore them from 🗑 Trash. They are not      │
 │ deleted until you empty it.                          │
 │        [ Download first ]  [ Cancel ]  [ Move ]      │
 └──────────────────────────────────────────────────────┘
   The confirm button is an ORDINARY button, because the
   action is ordinary now. A checkpoint restore and a Replace
   use this tier too: they move buckets to Trash (§9.6).

 TIER 3 · IRREVERSIBLE — the only two in the product
 ┌──────────────────────────────────────────────────────┐
 │ ⚠ Permanently delete 84 buckets from Trash?          │
 │ This cannot be undone. Undo does not reach here and  │
 │ there is no second copy.                             │
 │        [ Download first ]  [ Cancel ]  [ Delete ]    │
 └──────────────────────────────────────────────────────┘
   emptyTrash and deleteBoard. Danger styling belongs here
   and nowhere else: if everything is red, red means nothing.
```

#### Sorting

```
 ┌── Sort ▾ ───────────────────┐
 │  A → Z            title asc │
 │  Z → A            title desc│
 │  Oldest first   created asc │
 │  Newest first  created desc │
 │  Most children children desc│
 │  ─────────────────────────  │
 │  ☐ Include sub-buckets      │
 └─────────────────────────────┘
```

Titles compare with the platform's locale collator, at base sensitivity
and with numeric order, so *Rule 9* sorts before *Rule 10*. Empty titles
sort last in both directions. *Most children* counts direct children.
Sorting by creation is a plain string sort over ids, which is why the id
generator's monotonic counter matters. `sortChildren` sorts ascending
unless told otherwise, which is why "Most children" is the one menu
entry that must carry an explicit direction. Ties are **stable**: equal keys
keep their existing order, so sorting twice by the same key is a no-op
and never shuffles. The checkbox applies the same key and direction to
every descendant in one undo entry.

The filter is ignored deliberately, and the menu says so. Sorting
reorders a container's children; sorting only the matching ones would
interleave them among the rest in an order nobody asked for.

With fewer than two children the menu is **disabled with a reason**
rather than absent, so its position stays learnable.

**Two people sorting one container at once** each write one edge per
child, and each child resolves on its own by its stamp (MOVE ORDER), so the result
can mix the two orders. That is stated rather than hidden: the merge
raises one notice for the container, *"Dana and you sorted Accepted at
the same time; the order mixes both.  [ Sort again ]"*, never one toast
per bucket. The rejected alternative grouped a sort's edges so that one
whole sort wins. It adds a field to every edge for a case that needs two
people sorting one container in the same second.

#### Restoring from Trash

```
 ┌──────────────────────────────────┐
 │ Restore "Testing"                │
 │  ( ) empty                       │
 │  (•) with its 2 former children  │
 │      [ Rule A ]  [ Rule B ]      │
 │  ⓘ Rule B has since moved to     │
 │    Accepted → Review             │
 └──────────────────────────────────┘
```

Dragging a bucket out of the Trash rail is a plain move, and the offer
arrives afterwards as a toast — *"Restored Testing. 2 buckets were
unwrapped out of it. [ Bring them back ]"* — with a hint on the drag
ghost so the toast is never a surprise. A modal at the end of a gesture
is jarring and confirms nothing, since the drop already happened.
`removedFrom` is therefore cleared when the offer is resolved or
expires, not on the move itself.

### 9.6 · Persistence

#### Autosave

Every mutation triggers a save, debounced 500ms trailing. Below about
300ms a fast typist causes a serialisation per word; above about a
second, a refresh after a quick edit loses it. The interval is a named
constant in one place. **When the page is hidden or closed, a pending
save is written at once**, without waiting for the debounce, so a reload
inside the half second keeps the edit.

Any view-state change (collapse, camera, selection, scope, density, the
filter, the share toggles, a layout override) must trigger a save of the
view document (`buckettree.view.<uuid>`), and text-state changes and
model mutations a save of the board document, so a refresh restores both.
`BT.saveNow()` forces a write and resolves, so a test never sleeps for the
debounce.

```
 buckettree.board.<uuid>       the document
 buckettree.view.<uuid>        this browser's view of it — never
                               merged into the board
 buckettree.replica            this browser's replicaId — never in a
                               board, a file or a link
 buckettree.index              one entry per board — below
 buckettree.ckpt.<board>.<n>   checkpoints
 buckettree.workspace          everything that outlives a board
```

**The index carries exactly what the switcher draws**, and nothing that
must be recomputed to draw it. A switcher that opened three documents to
list three rows would make switching cost more than editing.

The index key holds `{ version, boards: [ entry … ] }` (schema in §8.9),
one entry per board:

```
 id        the board's root uuid — the key into board.<uuid>
 title     the root node's title, COPIED, and rewritten on rename
 updated   epoch ms, last successful write
 count     buckets in the primary root, excluding Archive and Trash
 lastWrite "ok" | "failed" — set when a write throws, cleared when
           one succeeds, so a board that failed can be marked
           without opening it
 unreadable set when the stored board could not be read (§9.6),
           so the switcher lists it as "Unreadable board"
```

`title` and `count` are copies and can therefore go stale. That is
accepted deliberately: they are rewritten on every successful save of
that board, so the only way to see a stale one is a board whose last
write failed — which is exactly the board already carrying a warning.
*Held by another window* is **not** in the index, because it is live
state that a stored value would strand as a permanent lie after a crash.
It is answered by asking for the lock at the moment the switcher opens.
The lock is per browser. A board open in a live session in another browser
is not "held": each peer holds its own copy under its own lock (§10,
*Live co-editing*). For the same reason, "in a live session" is not in the
index either; the switcher asks the tab that holds the lock.

**The workspace key holds what is not a board**: the tag library, the
layout tree and any named layouts, the key bindings, and the name you show in a live session
(`presenceName`). It has a key of its own because otherwise each of
those would be forced into one board, and the other boards would inherit
or lose them.

```
 buckettree.workspace  { tags,
                         layout, namedLayouts, bindings,
                         currentBoard, presenceName }
```

It is written on the same debounce as a board and read once at boot,
before any board. **The workspace key and the index each have their own
lock**, separate from every board's lock, and each write is
read-merge-write: read the stored value, merge it entry by entry, then
write. Workspace entries merge by their stamps: each tag,
named layout and binding by its own, and the layout
with its panel roster, `currentBoard` and `presenceName` each by its
stamp in the workspace `meta`. Index entries keep, per
board, the entry with the later `updated`. Two tabs on two boards that
rename one tag within the same half second therefore both keep their
edit. The rejected alternative wrote the whole key from memory, and the
last tab to write silently undid the other's rename.

**Which palette is active belongs to the board** (`activePalette`, §8.9),
because classification is a property of the document. Changing the shown
palette writes the board's `activePalette` only, as a stamped
edit (confirmed on the review call 2026-12-15, turn 211). A new board starts with one starter palette (confirmed on the review call 2026-12-15, turn 215). A board arriving from a file may carry embedded copies
of tags; those merge into the workspace library entry by entry, by each
entry's stamp (§10), rather than replacing it, since one document must not
redefine everything else you own. Its meanings and palettes stay with that
board.

**One owner: the library.** In your browser the workspace library is the
truth for every tag. Meanings and palettes are board state, shared live
with every co-editor of the board. A bucket stores tag **ids** and a
meaning **id**, never a name, so a rename made anywhere is a library
edit, and every board that uses the id shows the new name at once. The
board document's `tags` are a **travelling copy** of
every definition the board has ever used, removed ones included (as
`removed: true` under their stamp), merged with the library entry by entry, by stamp, on every
save. So a file or a link opened in a browser without your library still
shows them, and a tag removed here cannot come back from an older copy
of the board: the removal travels with it. On open, a definition the
library lacks is added to it, with a toast that names the count (*"Added
4 tags from this board to your tags."*), and one it already has is
merged by its stamp, so the newer rename wins on either side. There is
no board-only tag: a second tag store would break the one-owner rule.
**A DEF operation from a live session is a library edit** in each
receiving browser, so a peer's rename of a tag shows on your other boards
that use it. That is the one-owner rule applied live: a tag is one thing
in your browser. **A removal from another browser is the exception, and
it is the owner's to confirm.** A removal or move of a tag
that arrives from another browser, live or in a file, is applied
to this board's references as stamped edits, so every copy of this board
converges. Your library keeps the definition, so your other boards keep
using it, and a toast says: *"Sam removed the tag 'urgent' on this
board. 2 of your other boards still use it. [ Remove it everywhere ]"*.
The board's travelling copy keeps the removal under its stamp, and a
save merges the library's entry with it by stamp rather than overwriting
it, so the removal still travels. The other choice applies a removal
from a peer to the whole library, as a rename is: then Sam's dialog
counts only Sam's browser, and your other boards change with no count
shown to anyone, so it must at least show you the count in the same
toast. **Deleting the active palette** of a board, here or by a peer,
makes that board fall back to its first remaining palette, written as a
stamped edit of `activePalette`. The last palette still
cannot be deleted. The
rejected alternative, boards owning their own tags, would make renaming
*urgent* on one board leave it unchanged on every other.

**There is no success indicator.** A "Saved" mark appearing every half
second is noise, and an always-green indicator carries no information.
The only persistence surface is the failure one; success is the absence
of a warning.

#### Undo — what enters it, and what happens at a board switch

The document stack holds a hundred and twenty entries and lives in
memory. It is **per board**, and it does not survive a refresh.

**What enters the stack** is decided by one test: *did this change what
a save would write to `board.<uuid>`?* If yes it is undoable; if no it
is not. The test decides, and the table applies it to every verb this
document defines; a new verb is added to the table by the same test.
**Every tag and palette edit made while this board is open enters its
stack**, also an edit of a definition this board has never used. The
test alone would miss that case, because the travelling copy holds only
the definitions the board uses (§9.6, *One owner*), so the rule is
stated rather than derived. Undoing one writes
the library back with a new stamp, so it reaches every board that uses
that definition, as the edit did.

```
 ENTERS THE STACK                     DOES NOT
 create · paste · duplicate · import  selection, and its order
 a title or body edit, one entry      scope, camera, zoom, pan
   per sitting (below)                collapse (§8.7)
 remove · cut · unwrap · archive      the density lens
 restore · [ Bring them back ]        which panel is active
 move · reorder · sort                opening a menu or a popover
 colour · tag · tint subtree          a filter query, and its results
 text state: Text:, more / less,      panel splits, tabs, rails, zoom
   Set all cards to                   switching boards
 Flow (setLayout)                     a failed save, and its retry
 board rename                         a checkpoint being taken
 colour edits: recolour, rename,    the merges a live session runs
   add, delete, name a try, merge       on joining and on reconnecting
   tries, switch the palette          emptying Trash — see below
 tag definitions: create, rename,     deleting a board
   reparent, delete, remap
 a merge of a file or link you chose
 Replace · checkpoint restore
 clear · setState
 the merge notice's [ Restore ]
```

Two of those need their reason on the record. **Collapse, camera,
selection and the other view state are not undoable, and the test above
already says so**: they are saved to the view document, not to
`board.<uuid>`, so no exception is needed. They are how you look at the
board, and an undo that scrolls the view instead of reverting the edit
you meant is the most annoying possible outcome of pressing it. They are
written so a refresh restores your view, not so a stack can walk them.

**An undo shows what it reverts.** Each entry records where its edit
happened: the bucket ids it touched and the panel it was made in. When
undo or redo applies an entry whose buckets are off screen or collapsed
away, the view first moves to show them, then the change is applied.
That move is a view change, so it is saved to the view document and
never enters the stack itself.

**Emptying Trash does not enter the stack — it empties it.** The
buckets are gone, so every entry that named one is a promise the product
cannot keep, and an entry that reverts to a bucket that no longer exists
is worse than no entry. Both irreversible actions behave this way, and
it is what makes their dialogs honest when they say undo does not reach
them: it is a statement about the stack, not just about the verb.

**Text enters the document as you type.** Each change to a title or a
body is written to the model at once and saved on the normal debounce;
only the undo entry waits. A tab that crashes mid-paragraph keeps
everything up to the last save. The rejected alternative updated the
model on blur, and a crash before blur lost the whole paragraph.

Typing does not push an entry per keystroke. One entry is pushed on
blur, holding the field's value as it was when editing began, so a
paragraph rewritten in one sitting reverts in one press. Inside the open
field, `Ctrl+Z` and `Ctrl+Shift+Z` undo and redo this sitting's typing
only (§9.11).

**Undo never rewinds; it writes.** An entry records the values and edges
its gesture replaced. Undo writes them back as **new edits with fresh
stamps**, and redo does the same with the values the gesture wrote. A
move back is a new edge with a new stamp, later than any seen. Undoing a
create, a paste, a duplicate or an import moves what it made to Trash,
because every removal is a move (§8.4); redo moves it back. **A bucket
that now holds someone else's work is skipped**: one that another
replica has written a field of, or created or moved a bucket into, since
this entry was pushed. It
stays, the toast names it, and the rest of the entry applies. Without
that rule, Sam's undo of creating *Ideas* would take the five buckets
Dana had since put under it to Trash. This is one rule, alone or in a
live session. The rejected alternative was an undo
that puts back a saved copy of the board. Alone it looks the same, but
the copy carries old stamps: the next merge would treat the undone state
as older than an edit it replaced, and in a live session it would undo
other people's work along with yours.

**Only your own gestures enter the stack.** `import · merge` in the table
means a file or a link you chose to merge. The merges a live session runs
when you join and when you reconnect are not gestures, and they never push
an entry. **Starting or joining a live session clears the stack**, for the
reason a board switch does (below): the joining merge can change the board
under every entry. **An undo reverts a field only if it still holds
what you wrote**, which means its stamp is still **the one this entry
installed**. For an edit, that is the stamp your gesture made. That holds
alone as well as in a session, because a merged file can change a field
under an entry just as a peer can.

**Undo of a merge** uses the same test with what the merge left. A merge
must install the file's own stamps to converge, so no field it changed
carries a stamp of yours. Its entry therefore records, for every field
and edge it changed, the stamp it left in place and the value it
replaced, and for every bucket it added, the stamps and edge that
bucket arrived with. Undo writes the replaced values back as new stamped
edits where the field still holds the recorded stamp, moves an added
bucket to Trash unless it has been written or had a bucket moved into it
since the merge, and names what it skipped. The rejected reading tested
for "the stamp your gesture made", which a merge never makes, so Ctrl+Z
after a merge skipped everything. So your undo never
removes someone else's work. The full rules are in §10, *Undo with
several people*.

**A board switch clears the stack.** The alternative — keeping a stack
per board and restoring it on return — was rejected on a specific
failure: the board can change underneath a retained stack, through a
merge, another window, a peer in a live session, or a checkpoint
restore, and an entry recorded against a state that no longer exists
reverts to something the user never saw. A stack that is sometimes valid is worse than no stack,
because there is nothing on screen distinguishing the two.

So the switch is a boundary and says so. Where the outgoing board has
undoable history, the switcher offers a checkpoint before leaving —
*"Switching clears undo for 'Q3 Rules'. [ Snapshot it first ]"* — shown
once per page load rather than every switch, because a warning on every
switch is one nobody reads. Checkpoints exist precisely to be the thing
that crosses this boundary; undo is not asked to be durable, and the two
are not competing for the same job.

Layout undo is separate in every direction: its own stack of twenty, it
survives a board switch because the layout does, and it never touches
the document.

#### Checkpoints

Autosave makes going back harder, not easier. Undo is in memory and dies
on refresh, while storage marches forward continuously — so after a
reload there is a current state, no undo, and no earlier state. A
checkpoint is a named, manual, durable copy of one board at a moment you
chose.

```
┌─ ⠿ CHECKPOINTS — Q3 Rules ───────────────────── ⋮ ──┐
│  [ + Snapshot now ]              3 of 10 · 640 KB    │
├──────────────────────────────────────────────────────┤
│  before the big reorg                                │
│  84 buckets · 312 KB · 2 hours ago                   │
│                            [ Restore ]  [ ✕ ]        │
│  after Ana's import                                  │
│  91 buckets · 198 KB · Tuesday 14:20                 │
│                            [ Restore ]  [ ✕ ]        │
└──────────────────────────────────────────────────────┘

 RESTORE — a dialog because of scale; nothing is deleted
 ┌────────────────────────────────────────────────┐
 │ Restore "before the big reorg"?                │
 │ The board becomes 84 buckets as of 2 hours ago.│
 │ 7 buckets made since then will move to Trash.  │
 │ ☑ Snapshot the current board first             │
 │              [ Cancel ]  [ Restore ]           │
 └────────────────────────────────────────────────┘
```

**A restore deletes nothing.** Buckets made since the checkpoint move to
Trash, and the restore is one undo entry, so Ctrl+Z puts the board back.
The snapshot checkbox is the second way back, and the only one after a
refresh, because undo does not survive one. Restore is therefore a tier-2
action (§9.5): a dialog because of scale, an ordinary button, no danger
styling.

**A restore names what it did, in two notices.**

```
 TO THE PERSON WHO RESTORED — a toast
   Restored 'before the big reorg'. 7 buckets moved to Trash. [ Undo ]
 TO EVERY OTHER PEER IN A LIVE SESSION — a notice
   Dana restored 'before the big reorg'. 3 of your buckets are in
   Trash. [ Show them ]
```

*[ Undo ]* applies the restore's undo entry, as Ctrl+Z does. *[ Show
them ]* opens the Trash panel filtered to the buckets of that person
that the restore moved there. Both notices are view-only: they are never
saved and never undone, like every toast (§9.10). The peer's notice
counts only that peer's own buckets, because those are the ones the
person did not see go.

**A restore is written as edits, not as a copy.** Every field and edge
that differs from the checkpoint gets the checkpoint's value back as a new
stamped edit. Buckets made since the checkpoint move to Trash as ordinary
moves, with `removedFrom` set, so restoring one from Trash puts it back
where it was. A bucket that was in Trash in the checkpoint goes back to
Trash. Written this way, a restore in a live session reaches every peer
and they all reach the same board; a copy written over the stored board
would carry old stamps, and the next merge with any peer would undo the
restore. **A restore skips every id in `deleted`**: a bucket that the
checkpoint holds but that was emptied from Trash since then stays gone,
and the dialog counts it: *"3 buckets in the checkpoint were permanently
deleted since then and stay gone."* Writing it back would give it a
fresh edge under an id that every copy drops (§10, *A deletion always
wins*), so the restore would show a bucket that the next merge removes.
Replace and `setState` follow the same rule. In a live session the dialog adds
one line: *"This changes the board for everyone in the session. Buckets
others made since then will move to Trash."* The rejected alternative
removed the newer buckets with a hard delete. Then the snapshot taken
first could not bring them back, because their ids were deleted for
good, and restore became a third irreversible action.

Exporting a file is a multi-step act producing an artifact to name, file
and find again; a checkpoint is one click and lives where you work.
Deeper undo would not do it either, because undo is linear and cannot
express "the state I was happy with on Tuesday".

**States.** With none yet: *"No snapshots. A snapshot is a named copy
that survives a refresh — undo does not."* At the cap of ten per board,
snapshotting names the one it will remove rather than silently evicting
it. With storage full the button disables and points at freeing space.

**A checkpoint holds the board document only**, with its meanings, palettes and travelling tags
and no view state: how you looked at the board is not
what you go back to. A snapshot you take is named *"Snapshot <date>
<time>"*, and the name can be edited in place. An automatic snapshot, from
the *Snapshot first* box of a restore, a merge or a Replace, or from the
board switch offer, is named for its cause: *"Before merge of
rules-export.json"*. Restoring re-adds missing tags to
the library, as opening a file does; a reference that is still missing
raises the standard dangling-reference banner.

#### When a write fails

```
 ┌──────────────────────────────────────────────────────────┐
 │ ⚠ Autosave failed — browser storage is full.             │
 │   Your work exists only in this tab.                     │
 │              [ Download a backup ]  [ Free up space ]    │
 └──────────────────────────────────────────────────────────┘
```

Persistent, not a toast, and **not dismissible** — dismissing a warning
about unsaved work is a way to lose work quietly. In-memory state is
never discarded: the write failed, the document did not.

Both error spellings are handled. Modern engines throw
`QuotaExceededError`; older ones throw `NS_ERROR_DOM_QUOTA_REACHED` with
numeric code 22. Neither is assumed.

**The trigger is a thrown write, not a threshold.** Usage can sit at 40%
and still fail on one large write, so `navigator.storage.estimate()`
supplies only the headline figure inside the dialog and never decides
when the bar appears.

Retrying happens on the next explicit user action and at most once every
thirty seconds, rather than on every debounce tick. The bar disappears
the moment a write succeeds.

```
 armed       no bar; writes are succeeding
 failed      the bar is up, backoff running
 recovering  a retry is in flight — the bar DIMS. No spinner:
             a spinner on a persistent warning reads as progress
             toward something the user cannot influence
 resolved    the bar is removed, and there is no success toast
```

```
 ┌──────────────────────────────────────────────────────────┐
 │ Free up space                        3.9 MB of ~5 MB     │
 │  ▸ Checkpoints            6 · 1.8 MB    [ Review ]       │
 │  ▸ Other boards           3 · 1.1 MB    [ Review ]       │
 │  ▸ This board                 890 KB                     │
 │  ⓘ Emptying Trash frees 210 KB          [ Empty Trash ]  │
 └──────────────────────────────────────────────────────────┘
```

The dialog lists whatever is reclaimable at the time. Where checkpoints
or other boards do not yet exist it offers Trash and a download; it
gains rows as things to reclaim appear, and it is never a dead button.

> Platform constraint: a shared per-origin store of roughly 5 MB, with
> no reservation and no warning before a write throws — and two spellings
> of the error, only one of which any given engine uses.
> Elsewhere: on a platform writing to its own file, the ceiling is the
> disk and this whole surface disappears — but the shape survives any
> store that can refuse a write. What generalises is the rule underneath
> it: **the trigger is a failed write, never a threshold**, in-memory
> state is never discarded on a failed save, and the warning persists
> until a write succeeds rather than appearing once. A quota that is
> shared with other documents is what makes "free up space" list *other
> boards*; a private store would list only this one.

#### A board saved by a different version

```
 ┌──────────────────────────────────────────────────────────┐
 │ This board is from a newer version of the app (format 2, │
 │ this app reads format 1). You can look and download, not │
 │ edit.                     [ Download it ]   [ Close ]    │
 └──────────────────────────────────────────────────────────┘
```

The comparison reads the **raw stored JSON's version before the loader
touches it**, so a document that this build cannot validate is still
recognised as newer rather than as broken. The version exists as one
exported constant rather than being written in three places.

**One rule covers every stored document**: the board, its view document,
its checkpoints, the workspace and the index. A document with a higher
version is read only as far as this build understands it, writes to it
are disarmed, and a bar says so: *"Some of your settings were saved by a
newer version of the app. This version will not change them."* A
read-merge-write of the workspace with a higher version is therefore
never done, so its newer fields are never dropped. A live peer with a
different format is refused at HELLO with the reason (§10, *What is
sent*).

**A board with a higher version opens read-only, and autosave is
disarmed for it.** It has fields this build does not know. Validation
would refuse it, and a write would drop those fields, which is the same
failure as a failed read causing a write. *Download it* yields the stored
bytes untouched. *Close* returns to the previous board. A version lower
than 1 does not exist, so this build defines no route for one; a later
version of the product defines how it reads this one. The rejected
alternative, *Open it anyway* as an editable board, writes the board back
without the fields it did not understand.

The index carries its own `version` (the index entry in §8.9). Its blast radius is every board
rather than one. An index that cannot be read at version 1 or lower is
rebuilt by scanning board keys, in memory, and nothing is discarded. An
index with a higher version is not rebuilt over: it is read only, under
the rule above, so a newer build's index is never overwritten.

#### A board that cannot be read

```
 JSON.parse throws            → corrupt
 parses, not an object        → corrupt
 an object with no version    → corrupt
 a version higher than 1      → read-only (above)
 valid shape, fails validate  → structurally broken

 ┌──────────────────────────────────────────────────────────┐
 │ This board's saved data could not be read.               │
 │ The raw text has been kept. Nothing has been overwritten.│
 │  [ Copy the raw text ]  [ Start fresh ]  [ Try again ]   │
 └──────────────────────────────────────────────────────────┘
```

**Autosave is disarmed until the user chooses.** Without that rule the
application boots a demo, autosave fires half a second later, and a
recoverable board is overwritten by the demo. Failing to read must never
cause a write.

*Start fresh* creates a new board with a new root uuid **under a new
key**. The unreadable value stays under its own key until the user
deletes it. The switcher lists it as *"Unreadable board"* with
[ Copy the raw text ] and [ Delete ], and nothing writes to that key
automatically. The raw text is the only copy of the user's work; a fresh
board that reused the key would overwrite it half a second later.

### 9.7 · Saving and sharing

```
┌── Save & share ──────────────────────────────────────────┐
│  Download file                            [ Download ]   │
│  Readable JSON, any size.                                │
│                                                          │
│  Commit to repo                           [ Open ▸  ]    │
│  Opens GitHub with the file filled in; you press Commit. │
│  ▓▓▓▓▓░░░░░░░░░░░  2.5 KB of 6 KB                        │
│                                                          │
│  Commit compressed                        [ Open ▸  ]    │
│  Same, but squeezed so bigger boards fit. The file in    │
│  the repo becomes an unreadable blob — no diffs, and     │
│  only this app can open it.                              │
│  ▓░░░░░░░░░░░░░░░  1.2 KB of 6 KB                        │
│                                                          │
│  Share link                               [ Copy    ]    │
│  A URL carrying the whole board. No account needed.      │
│  ▓▓░░░░░░░░░░░░░░  2.5 KB                                │
│  ┌────────────────────────────────────────────────────┐  │
│  │ What travels                                       │  │
│  │  ☑ Collapse state      ☑ Density                   │  │
│  │  ☑ Filter              ☐ Scope of my canvas        │  │
│  │  ☐ Camera — the area you're looking at, refitted   │  │
│  │      to their screen                               │  │
│  │  ☐ 📦 Archive (41 buckets, 12 KB)                  │  │
│  │  ☐ 🗑 Trash (2 buckets, 4 KB)                      │  │
│  │  ⓘ Remembered for this board                       │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  Live session                             [ Start ▸ ]    │
│  Edit together, now. People join through a link. Needs   │
│  the relay to start; the board never passes through it.  │
│  Everyone who joins gets the whole board, Trash and      │
│  Archive included.                                       │
│                                                          │
│  Open a file                              [ Choose… ]    │
│  …or drop a .json anywhere on the page.                  │
└──────────────────────────────────────────────────────────┘
```

All the save paths ship together, presented with their trade-offs at the
point of choice. Where several options are legitimate, the product shows
them and the user picks; it does not choose on their behalf and hide the
rest.

**No GitHub token, ever** — not opt-in, not behind an advanced setting;
the reason is in §6. Reading a public gist or a raw file needs no token
at all, so the asymmetry is entirely on the write side.

**The meter is the argument.** "Limited by URL length" is abstract and
needs a sentence every time; "2.5 KB of 6 KB" is concrete and moves as
the board grows, so the constraint teaches itself. Over the ceiling the
bar turns red, the button disables, and the row reads *"Too big for a
URL — use Download."* One row keeps its warning permanently — the
compressed commit — because its cost is not size-dependent and so cannot
be made conditional.

> Platform constraint: a whole board travels inside a URL fragment, and
> the binding ceiling is not the browser's — it is whichever chat client
> the link is pasted into, each truncating at its own undocumented
> length. The GitHub prefill endpoint's ~6 KB is measured; the fragment
> ceiling is not, and is not knowable in general.
> Elsewhere: a platform with a real transport sends the document and the
> meter disappears with the ceiling. What survives is the rule that
> earned it — **a path that cannot carry this board disables itself and
> says why, before the user commits to it**, rather than failing at the
> far end where the failure is someone else's error page.

**What travels is a set of toggles, not a decision made for you**, and
the choices are remembered per board in this browser's view document
(`share`, §8.1) rather than in the board. They describe the act of sharing, not the board; if they
travelled, a recipient would inherit your sharing preferences.

**Camera means a stored world-space rectangle refitted to the
recipient's viewport**, never raw zoom and pan. Their screen is not your
screen, so "this region, at this framing" survives and "pixel 24,24"
does not. The slice carries `{x, y, w, h}` in world units: the rectangle
the sender's target canvas shows (`worldRect`, §8.9). The recipient sets
zoom to the smaller of its viewport's width over `w` and height over
`h`, clamped to 0.15–3, and pans so the rectangle's centre sits at the
viewport's centre. The result is written to its own `ui` camera as
`zoom`, `panX` and `panY`.

A link that arrives with anything non-default shows a dismissible bar
naming every difference — *"Shared view: filtered to 6 of 84 · 12
collapsed · view set to Compact  [ Show everything ]"* — which is what
stops a filtered link reading as data loss.

#### Where a sender's view lands on a recipient's panels

The sender has a layout; the recipient has a different one, and
**layout never travels**. So the arriving view state has to be applied
to panels that are not the ones it was recorded on, and the rule is one
sentence: **each travelling item is applied to the recipient's panel of
the kind that owns it, and to that panel only.**

```
 item          owned by      applied to
 ────────────────────────────────────────────────────────────
 collapse      the viewer    every one of the recipient's panels
 filter        the viewer    the one query object, so every view
 density       a panel       the recipient's target canvas
 scope         a panel       the recipient's target canvas
 camera        a panel       the recipient's target canvas
 palette       the board      the board's shown palette: board state, not a
                             view item; whether a link carries it is open
```

The target canvas (§5) is the target rather than all of them, because a
sender framing one region meant *look here*, and applying that to two
canvases would destroy the reason the recipient had two. Where the
recipient has no panel of the owning kind — a link carrying a scope
arriving at a layout with the canvas closed, which the invariants make
impossible for canvas but not for anything else — the item is dropped,
and the arrival bar names it as dropped rather than staying silent.

**A key the sender switched off does not arrive as a default; it does
not arrive at all**, and the recipient's own value for it is left
exactly as it was. This is the distinction that matters: switching off
*camera* means "I am not telling you where to look", not "look at the
origin". A recipient reading a shared link keeps their own zoom.

Collapse is the one item applied to every panel. It is still view state:
a fold belongs to the person who made it, is saved in their view document
(§8.1) and is never merged into the board, never sent live and never
undone. A link
carries the sender's folds as a suggestion, applied to all of the
recipient's panels, because a fold says "this part is not the point"
about the board rather than about one canvas. `[ Show everything ]`
takes it back. The arrival bar counts it, because twelve collapsed
containers on a board you have never seen is indistinguishable from a
board with twelve fewer buckets.

**Why a fold is never shared live.** In a live session (§10, *Live
co-editing*), a fold that travelled would hide a card from someone while
they type in it. Each person folds their own view. Presence shows where
the others are, not what they folded. Text state is different: it is
content, so it does travel live, and the clamp rule in §9.1 (*Text state*)
keeps it from hiding a field someone has open.

`[ Show everything ]` clears every arrived item at once — filter,
collapse, density, scope and camera — and restores the recipient's own
values rather than product defaults. Those values are kept in memory
when the link is applied, not stored, so a refresh ends the offer and
the bar says so: *"After a refresh this view is yours to change; Show
everything is gone."* It is one button because a recipient who wants out of
a shared view wants out of all of it, and offering six checkboxes at
that moment asks them to understand a system they have not yet seen.

**States.** Meters update live. Rows that cannot apply to a destination
are shown greyed with a one-line reason rather than removed, because a
panel whose rows move between destinations is two panels wearing one
name: every view row (collapse, filter, density, scope, camera) greys
out for files and commits — *"not saved in files — a file carries the
board; how you look at it stays in your browser."* A file is the board
document alone (§8.1), so a view slice has nowhere to go in one. The
Archive and Trash rows stay live for every destination, because they
choose what of the board is sent. Copying reads
*"Copied ✓"* in place for two seconds. In an insecure context the copy
falls back to selecting the text and telling you to press Ctrl+C.

**Opening a file** has three routes into one loader: a picker, a drop
anywhere on the page, and pasting JSON into the modal.

```
 DRAGGING A FILE OVER THE PAGE
 ╭──────────────────────────────────────────────╮
 │            📄  rules-export.json             │
 │                Drop to open                  │
 │     ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄       │
 │      hold  ⇧ Shift  to open as a new board   │
 ╰──────────────────────────────────────────────╯
```

The overlay names the file and nothing about its content, because a
page cannot read a file during a drag. **After the drop, the content
decides the route:**

```
 a board document for this board     → the merge dialog (§9.5)
 a board document that is a copy of  → the merge dialog, with the line
   this board: another root uuid,      "This file is a copy of this
   and more than half of its bucket    board." Its roots merge by
   ids are on this board               role (§10)
 a board document for another board  → "You already have this board"
                                       (below), without Replace, or
                                       a new board if it is not in
                                       the index
 a node, or an array of nodes        → the merge dialog; new buckets
                                       land as the last children of
                                       the selected bucket, or of the
                                       primary root
 Shift held at drop time             → any shape opens as a new board
```

The copy rule comes before the other-board rule. A copy made in this
browser is in the index too, so without it a fork's file would go to the
fork, and a fork could never merge back. The merge dialog adds *"To merge
it into 'Q3 Rules (copy)' instead, open that board first."* when the copy
is in the index.

Shift swaps the overlay live, and a setting flips which is the default;
the overlay always names both, so the setting never leaves you guessing.
**Replacing the current board is never reachable by drag** — a
destructive act should not be one slip of a modifier away — and stays an
explicit action with its own confirmation. So the *"You already have
this board"* dialog that a drop opens has two options, Merge and Open as
a separate board, and one line: *"To replace the board, use Open a
file…"*. The picker and a share link show all three.

```
 NOT JSON — the overlay refuses in place
 ╭──────────────────────────────────────────────╮
 │            📄  notes.pdf                     │
 │      Only .json files can be opened          │
 ╰──────────────────────────────────────────────╯
   overlay turns neutral, the drop is refused, and there
   is NO error modal — a rejected drag is a miss, not a
   mistake, and a modal is punishment for a miss
```

A file that is not JSON turns the overlay neutral and refuses the drop,
naming the file so it is clear which one was refused.
Multiple files read *"One file at a time."* A drop while a modal is open
is refused and the modal keeps focus.

### 9.8 · Boards

```
 ┌────────────────────────────────────────────────────────────┐
 │ 📋 Q3 Rules ▾ │ + Bucket │ + Child │ ↶ ↷ │ … │ 84 buckets │
 └────────────────────────────────────────────────────────────┘

 + Bucket, N   a new sibling after the selection, or the last
               child of the target canvas's scope when nothing is
               selected; its title opens for editing, empty
 + Child       the last child of the selection; disabled with
               "Select a bucket first" when nothing is selected

 ┌──────────────────────────────────────┐
 │ 🔍 [                              ]  │
 ├──────────────────────────────────────┤
 │ ● Q3 Rules              84   2m ago  │
 │   Onboarding notes      31   Tuesday │
 │   Scratch               3    12 Aug  │
 ├──────────────────────────────────────┤
 │ + New board                          │
 │   Load the demo                      │
 │ ⇱ Open a file…                       │
 └──────────────────────────────────────┘
```

Sorted by last touched. The search filters **boards**, not buckets — a
different scope, so a different box.

**+ New board** creates an empty board titled *"Untitled board"*,
switches to it, and opens its title in the board bar for editing. It
shows the empty-board state (§9.2). **Load the demo** sits below it and
creates a new board with the demo content; it never replaces a board,
so it needs no dialog. The demo's content is the owner's call and is not
fixed here.

A board's title **is** its root node's title: renaming it in the
switcher and editing the root are one field on two surfaces.

**Deleting a board is the one delete that Trash cannot hold**, because
Trash lives inside a board. Every other destructive action is
reversible; this one cannot be, since the container of the undo stack is
the thing being removed.

```
 ┌────────────────────────────────────────────┐
 │ Delete "Scratch"?                          │
 │ 3 buckets, and 2 more in its Trash.        │
 │ This cannot be undone — undo is per-board   │
 │ and dies with the board.                    │
 │       [ Download it first ]  [ Delete ]    │
 └────────────────────────────────────────────┘
```

The dialog states the reason rather than only the consequence, and
counts what is in the board's own Trash separately, because a user who
deleted three buckets this morning is entitled to know they go too.
`Download it first` is offered rather than required. Deleting removes
the board key, its view key, its checkpoints and its index entry, and it
leaves any live session first; a stray key would cost quota that every
other board shares. Duplicating mints a
new root uuid and therefore a new identity, copying everything including
Trash and Archive. **Bucket ids, stamps and `deleted` are kept**; only the
root uuid is new. References keep working, because they are stored by id
(§9.9). A file from the copy dropped on the original goes to the merge
dialog as *a copy of this board* (§9.7, *Opening a file*), reports its
buckets as already on this board, and merges its roots by role (§10).
That is how a fork merges back.

**A board's id is its root node's uuid, minted once and held.** Minting
it lazily produces a different board on every cold boot, and with
per-board storage keys that means an orphaned blob per reload —
accumulating toward exactly the quota exhaustion the failure path exists
to catch. Loading a document whose root id differs is a **board switch**
rather than an edit, and says so.

```
 ┌──────────────────────────────────────────────────────┐
 │ You already have this board.                         │
 │ "Q3 Rules" — 84 buckets, last opened 2 hours ago.    │
 │ The file has 91 buckets, saved Tuesday.              │
 │   ◉ Merge into the board you have                    │
 │   ○ Open as a separate board (a new identity)        │
 │   ○ Replace the board you have                       │
 └──────────────────────────────────────────────────────┘
```

Opening as a separate board mints a new root uuid, so the two are
genuinely different documents from then on. As for a duplicate, bucket
ids are kept. The option says so, because
a user choosing it is forking.

**Replace is written as edits, as a checkpoint restore is** (§9.6): every
field and edge takes the incoming value as a new stamped edit, and buckets
the incoming board lacks move to Trash. A bucket already in Trash stays
there. The incoming `deleted` entries are added to yours, and a bucket
that either list names is skipped and counted, as in a checkpoint restore
(§9.6). Replace deletes nothing that is not already deleted, and it is
one undo entry.

**Replace changes only the roots the incoming document carries.** A root
listed in its `rootsOmitted` (§8.3) is left exactly as it is. So
replacing from a file or a link made with the default *What travels*
settings, Archive and Trash unticked, keeps your whole Archive and your
Trash. The dialog names the roots that will change and the count that
moves to Trash: *"Replaces the board. Archive and Trash are not in the
file and stay as they are. 6 buckets will move to Trash."* The rejected
alternative read a missing root as an empty one, and a default export
then emptied your Archive.

The result on screen is the same as overwriting the stored board. The difference shows in a
live session, where the replace reaches every peer, and on the next merge
with any older copy, which cannot bring the replaced values back.

#### Booting with a share link

A share link carries a whole board in the URL, so it arrives **before
any board has been opened** — earlier than every other import path, and
the only one that can decide what you are looking at rather than adding
to it. It is resolved in a fixed order, and the order is the design.

```
 1  DECODE. Unreadable, truncated or a version we cannot read →
    the fragment is IGNORED, the workspace opens as usual, and a
    bar says the link could not be read and offers the raw text.
    A failed link must never cost you the board you already had.
 2  READ THE ROOT UUID from the decoded document.
 3  IS THAT BOARD ALREADY IN THE INDEX?
      no  → open it as a NEW BOARD, without asking
      yes → ASK, with the same three options the file path uses
 4  APPLY the link's view slice to the recipient's own view
    document and panels, by the rule above. It never reaches
    the board.
 5  DO NOT WRITE the fragment's board over the stored one until
    step 3 has been answered.
```

**A link for a board you do not have opens without a prompt.** There is
nothing to lose and nothing to choose, and a dialog in front of a link
someone sent you is a toll booth. It is written to storage immediately,
like any new board, so a refresh does not depend on the URL surviving.

**A link for a board you already have always asks**, because the three
outcomes are genuinely different and none of them is safe to guess.
Merge is the default for the same reason it is on the file path: a
document coming home is the common case.

```
 ┌──────────────────────────────────────────────────────┐
 │ This link is a copy of "Q3 Rules".                   │
 │ Yours: 84 buckets, edited 2 hours ago.               │
 │ The link: 91 buckets.                                │
 │   ◉ Merge into the board you have                    │
 │   ○ Open as a separate board (a new identity)        │
 │   ○ Replace the board you have                       │
 │  ⓘ Nothing is written until you choose.              │
 └──────────────────────────────────────────────────────┘
```

That last line is load-bearing: it is the difference between a dialog
the user reads and one they dismiss. Replace is offered here but not on
a file **drop**, because a drop is a gesture that can slip and a pasted
link is an act of intent — though it is still never the default.

**The fragment is cleared from the URL once resolved**, whichever option
was taken. Leaving it would mean a refresh re-asks a question already
answered, and a bookmark of the current URL would silently carry a whole
board inside it long after the board had moved on. What was applied is
recoverable from the arrival bar until dismissed, not from the address.

The first-run path and the share-link path can coincide — a link is a
perfectly ordinary way to meet this product for the first time. When
they do, the link wins: the demo board is not created, because seeding a
demo alongside a board someone sent you answers a question nobody asked.

**States.** With one board the switcher still renders, so the control
never appears or disappears. There is no "no boards" state: a board is
created and written at first run. A board that failed its last write
shows a warning beside its name. A board held open by another window
of this browser is marked *"open in another window"*. Opening it here,
from the switcher or from its URL in a new tab, opens this tab as a
**follower** of that board (§10) with the green *connected* dot. A page
cannot reliably bring another tab to the front, so it does not try. A board in a live session shows the
people in it beside its name; other browsers never mark it as held,
because each peer edits its own copy.

#### First run, end to end

```
 ① OPEN THE URL — nothing in storage
    a board is created and WRITTEN immediately, seeded from the
    demo. The demo is not a special state; it is the content of
    your first board. Its root uuid is minted once and written to
    the index. The console prints a banner naming BT.help(),
    BT.outline() and BT.getState().

 ② WHAT YOU SEE
    the legend renders empty rather than vanishing; the rails are
    present at zero; the layout is one split of outline and canvas;
    density is Comfortable, the identity value, with no dot.

 ③ FIRST EDIT
    typing updates the document at once without re-rendering
    the card; autosave fires 500ms after the last keystroke.
    Blur pushes one undo entry.
    Nothing is announced.

 ④ REFRESH
    the board loads. Zoom, pan, per-panel collapse and text state
    all restore. THE ACTIVE FILTER DOES NOT — a board that loads
    filtered, hiding most of its content, is indistinguishable
    from data loss, and that is the worst possible first
    impression for a feature whose promise is "your work is still
    here". The query restores with `active: false`: the box shows
    the kept text in grey with "Enter to apply", nothing dims, and
    Enter in the box applies it. After that, Enter selects the
    matches, as in §9.3.

 ⑤ WHAT AN AGENT SEES INSTEAD
    BT.help() for the API, BT.outline() for the tree as indented
    text, and the data-* attributes listed in §11 for structure
    readable without eval. The same
    document. Neither rendering is a translation of the other.
```

Treating the demo as content rather than as a mode avoids defining what
counts as a "first mutation" — a definition that has to answer whether
collapsing, panning or expanding body text qualifies, and every wrong
answer produces "I did something and it wasn't saved."

### 9.9 · References

A bucket's body can reference another bucket by its short id, written
`[[a68abe]]` or `[[a68abe|the example]]`.

```
 you type "[["      ┌──────────────────────────────┐
                    │ 🚫 Rejected           a68abe │
                    │ ✅ Accepted           55ee19 │
                    │ ⚠️ Needs example      3f9c11 │
                    └──────────────────────────────┘
 you type "[[rev"   filters by title or by id, using the same
                    matcher as the filter, so one behaviour is
                    learned once
 Enter              inserts [[a68abe]]
 Tab                inserts [[a68abe|Rejected]] with the label
                    selected, ready to retype
```

**References are stored as text**, and links are parsed at render time.
The body is the source of truth. Because ids are stable and titles are
not, renaming a bucket leaves every reference to it working — the
reference never held the title. The resolver accepts a unique prefix, so
`[[a68]]` works when unambiguous and the syntax is forgiving to type.

While editing, the body shows the raw text; while reading, it shows
chips. The source is always reachable without a mode.

```
 live       [🚫 Rejected]     glyph plus the LIVE title
 no colour  [Rejected]        no glyph, no reserved slot — inline
                              text, not a column
 trashed    [🗑 Rejected]     muted; clicking offers RESTORE
 archived   [📦 Q2 rules]     muted; clicking jumps to it
 unknown    [? 019f…]         pale and dotted; create, remap, drop
 self       [↻ this bucket]   legal, rendered plainly
 ambiguous  matches two → renders as unknown with "matches 2
            buckets", and the repair offers both. It never picks
            one.
```

A reference into Trash or Archive still resolves, because those are
locations rather than absences. Deleting a bucket therefore does not
break every bucket that mentions it.

Outline rows show titles only, never chips: a row is one line and
embedded chips would break the indent column.

```
┌── REFERENCES ────────────────────────────────────────────┐
│ scope  [ 🚫 Rejected  a68abe        ]   ⌖ centre on card │
│ show   (•) outgoing  ( ) incoming  ( ) both              │
│ depth  [ 3 ▾ ]        filter [ inherit from Outline ▾ ]  │
├──────────────────────────────────────────────────────────┤
│ 🚫 Rejected                                              │
│ ├─→ ⚠️  Needs example              3f9c11                │
│ │   ├─→ 🧪 Testing                 77aa02                │
│ │   │   └─→ ✅ Rule: fail first    0b41de                │
│ │   └─→ 🚫 Rejected                a68abe   ↩ cycle      │
│ ├─→ 📥 Inbox                       19ff03                │
│ │   └─ … 4 more (depth limit)              [ expand ]    │
│ └─→ 🗑 Old rationale               8c2b77   in Trash     │
│                                                          │
│ ── incoming, 2 ─────────────────────────────────────     │
│ ←─ ✅ Accepted                     55ee19                │
│ ←─ 🧪 Testing                      77aa02                │
├──────────────────────────────────────────────────────────┤
│ 9 nodes · 11 edges · 1 cycle    [ Select all 9 ]         │
└──────────────────────────────────────────────────────────┘
```

**A tree from a scope, not a graph.** A tree has a reading order and a
root; a force-directed graph has neither, which is why it looks
impressive and answers nothing. Cycles are marked and stopped rather
than drawn as loops. Depth is a control, so the view cannot explode.
Direction is a toggle, so "what does this depend on" and "what depends
on this" are two readings of one panel rather than two features. It
shares the one filter concept as a third renderer. And `Select all N`
feeds multi-selection, so a reference set becomes a batch you can move —
which a graph view can never do.

**States.**

```
 NO SCOPE CHOSEN
 ┌──────────────────────────────────────────────┐
 │ scope  [ none                             ]  │
 ├──────────────────────────────────────────────┤
 │   Select a bucket to see what it links to    │
 │   and what links to it.                      │
 │   Write [[a68abe]] in a body to make a link. │ ← teaches the
 └──────────────────────────────────────────────┘   syntax at the
                                                    moment it is
 SCOPED, NOTHING TO SHOW                            relevant
 ┌──────────────────────────────────────────────┐
 │ 🚫 Rejected                                  │
 │   No outgoing references.                    │
 │   ── incoming, none ──────────────────────   │ ← the section
 └──────────────────────────────────────────────┘   stays, empty

 SCOPED TO A BUCKET SINCE TRASHED — it follows
 ┌──────────────────────────────────────────────┐
 │ scope  [ 🗑 Old rationale   8c2b77         ]  │
 │ ⚠ This bucket is in Trash.                   │
 │   [ Restore it ]   [ Scope to another ]     │
 ├──────────────────────────────────────────────┤
 │ 🗑 Old rationale                             │
 │ ├─→ ⚠️  Needs example        (still live)    │
 │ └─→ 📥 Inbox                 (still live)    │
 └──────────────────────────────────────────────┘
```

The empty incoming section stays rather than collapsing, because a
missing section and a section with nothing in it are different claims.
The panel **follows** a scope into Trash rather than clearing it —
clearing loses where you were, and the references beneath still resolve,
which is the whole point of Trash being a root rather than an absence.

### 9.10 · System feedback

Seven surfaces, and a rule for which to use. Without one, every author
picks whichever is nearest to hand and the product drifts.

```
 ┌──────────────┬─────────────┬──────────────┬───────────────┐
 │ surface      │ lifetime    │ dismissible  │ use when      │
 ├──────────────┼─────────────┼──────────────┼───────────────┤
 │ TOAST        │ 6s          │ auto         │ something     │
 │              │             │              │ HAPPENED and  │
 │              │             │              │ may need      │
 │              │             │              │ undoing       │
 │ PERSISTENT   │ until the   │ NO           │ something is  │
 │ BAR          │ condition   │              │ WRONG and     │
 │              │ clears      │              │ still wrong   │
 │ DISMISSIBLE  │ until       │ yes          │ this view is  │
 │ BANNER       │ dismissed   │              │ NOT DEFAULT   │
 │              │             │              │ and you did   │
 │              │             │              │ not set it    │
 │ INLINE ERROR │ until fixed │ n/a          │ THIS INPUT is │
 │              │             │              │ wrong         │
 │ DISABLED +   │ while the   │ n/a          │ you CANNOT do │
 │ REASON       │ condition   │              │ this, and why │
 │ DRAG HINT    │ the gesture │ n/a          │ what WILL     │
 │              │             │              │ happen if you │
 │              │             │              │ let go        │
 │ STATUS BAR   │ always      │ n/a          │ ambient facts │
 └──────────────┴─────────────┴──────────────┴───────────────┘
```

The distinction between a toast and a bar is not severity but **tense**.
A toast is past tense — *"Deleted a68abe +3"* — the thing is done, here
is your undo. A bar is present tense — *"Autosave failed; your work
exists only in this tab"* — the condition is still true. That is why the
quota bar cannot be dismissed and the delete toast must expire:
dismissing a present-tense warning does not change the present.

**One toast slot.** A new toast replaces the old and restarts the timer.
Queueing them means reading the third while the first one's undo has
already expired.

**Success is silent.** There is no "Saved" and no "Copied to clipboard"
toast; the Copy button reads *"Copied ✓"* in place for two seconds
instead. Feedback belongs on the control you touched.

**Every disabled control carries its reason** — *"Select — filter
first"*, *"Too big for a URL — use Download"*, *"one bucket at a time"*.
A disabled control with no reason is a bug report waiting to be filed.

```
 TOASTS
   Deleted <short> +N                       [ Undo ]
   Unwrapped <short> — N buckets moved up   [ Undo ]
   Restored <short> — N were unwrapped out  [ Bring them back ]
   Archived <short>                         [ Undo ]
   Set N cards to <state>                   [ Undo ]
   Colour → <meaning name>                  [ Undo ]
   Sorted <short> by <key>                  [ Undo ]
   Inserted N buckets — M ids regenerated (collision)
   Added N tags from this board to your tags
   State replaced — N buckets               [ Undo ]
   Closed "<panel>"                         [ Undo ]
   Copied <full uuid>   ·   Cut / Copied <short>
   The bucket you cut was permanently deleted.
   Select a bucket first  ·  Nothing to undo / redo
   This window now owns the board
 PERSISTENT BARS
   ⚠ Autosave failed — browser storage is full…
   ⚠ This board's saved data could not be read…
   ● The window that owns this board is not answering
 DISMISSIBLE BANNERS
   Shared view: filtered to 6 of 84 · 12 collapsed · view set
     to Compact                          [ Show everything ]
   2 buckets show grey: 'Rejected' has no colour in this palette
     [ Switch palette ]   (the empty colour box holds a +, §9.1)
```

The status bar reports bucket count, maximum depth and the selected
short id.

### 9.11 · Keyboard

Three contexts, resolved in order: **text field**, then the **active
panel**, then **global**.

A text field always wins and owns everything except three keys —
`Escape` to commit and leave, `Tab` to move from title to body, and
`Ctrl+Enter`. Everything else inside a text field belongs to the text
field, absolutely.

**A title is one line.** `Enter` in a title moves to the body, as `Tab`
does; in a body it inserts a newline. A newline pasted or imported into
a title becomes a space, because the outline and `outline()` need one
line per bucket. A title has no length limit: a card wraps a long title,
and an outline row cuts it with an ellipsis. A title may be empty; the
card shows a grey *Untitled* placeholder, which is never stored.

**`Ctrl+Z` inside a bucket's text field is the product's text undo, not
the platform's.** It undoes and redoes this sitting's typing, by the rule
of text undo (§10, *Undo with several people*): your own characters
only. The platform's native field undo would also remove characters that
other people typed into the field during a live session.

**That rule is about a bucket's own title and body.** A field inside a
modal is not one: it belongs to the modal, which is a higher layer, so
`Escape` there closes the modal rather than committing a bucket. The two
readings never collide, because a modal's field never edits a bucket —
it holds pasted or generated text with nothing to commit to. Layer order
decides first, and the text-field rule applies within whatever layer
won.

`Ctrl+Enter` means one thing in both contexts: *"I'm done with this one,
give me the next one."* In a text field it commits, creates a sibling
and starts editing it; on the board it creates a sibling and starts
editing. Held down it is a fast capture loop.

The active panel owns navigation and its own verbs. Global bindings are
a small fixed set that work from anywhere.

```
 GLOBAL
   Tab / Shift+Tab   next / previous panel
   /                 focus the filter
   A / Shift+A       select filter matches / add them to the selection
   Ctrl+Z / Ctrl+Shift+Z   undo / redo
   ?                 the keyboard overlay

 BOARD
   ↑ ↓               previous / next bucket in reading order, which
                     skips what is collapsed (§9.2)
   ← →               collapse, or go to the parent / expand, or go
                     to the first child
   Home / End        first / last sibling
   Shift+↑ ↓         extend the selection
   Enter             edit the title      Shift+Enter  edit the body
   Ctrl+Enter        new sibling, editing it
   N                 new bucket, as + Bucket (below)
   Ctrl+X Ctrl+C Ctrl+V   cut / copy / paste (§8.5)
   Ctrl+D            duplicate
   C                 the colour picker on the selection
   T                 the tag picker on the selection
   Delete            move to Trash       Shift+Delete unwrap
   Ctrl+Shift+A      archive
   Space             collapse or expand the selection's children,
                     in the active panel's kind (§8.7)
   1–9 / 0           apply meaning N / clear the colour
   F                 centre the target canvas on the selection
   Escape            clear the selection
```

**The active panel is not the selection.** Moving between panels changes where
keystrokes go and nothing else: what is selected, what is scrolled to
and what is being edited are all untouched. This is the same guarantee
panning carries, for the same reason — a navigation gesture that
silently changes your selection costs you work.

**Panels are moved between with `Tab`**, which is the web's own standard
for moving between regions, with arrows navigating within one — the
composite-widget pattern that assistive technology already expects. It
needs no reserved chord, works on every platform, and cannot collide
with anything.

Two other context models were considered. **One global model, where
panels own no keys**, fails because the arrow keys can then only mean
one thing, so navigating the outline and navigating the board cannot
both use them. **A modal prefix key that switches which panel owns the
keyboard**, tmux-style, fails on the product's own rule about modes and
verbs: a mode that looks like a shortcut is the hazard that put the
set-all verb in a menu rather than a toolbar.

Layout actions — split, zoom a pane, hide a panel, layout undo, named
layouts — are **defined but unassigned**. A two-modifier namespace for
them was designed and abandoned: `Ctrl+Alt+Arrow` rotates the display on
Windows with Intel graphics, switches Spaces on macOS and switches
workspaces on GNOME and KDE, and `Ctrl+Alt+<letter>` **is** AltGr on
every European keyboard layout, so the page never receives the event.
None of that is detectable at runtime; the key simply does nothing.
`Alt+Shift+Arrow` is the least contested alternative on all three
platforms and is what the rebind interface should suggest first.

An action is therefore defined in the binding map so it can be listed,
searched, documented and bound, and a default is a separate thing that
most layout actions ship without. **Every verb in this document is an
action in the map**, with a default key or marked unassigned; none is
left out. Unassigned besides the layout actions: restore, sort, *Set all
cards to*, *Snapshot now*, Empty Trash, *Scope here*, *Whole board*,
Flow and the `Text:` cycle. Each of them works by mouse. An unassigned binding cannot conflict
with anything, and every layout action is reachable by mouse.

`Ctrl+A` stays unbound so text selection keeps working. `Ctrl+E` is
avoided because Chrome takes it. `Ctrl+X`, `Ctrl+C` and `Ctrl+V` are intercepted
only when the board is the active panel and no text range is selected, so copying
text out of a card still works.

> Platform constraint: a hosted page never sees chords the host claimed
> first, and cannot enumerate them — `Ctrl+T` and `Ctrl+E` simply never
> arrive, and `Ctrl+Alt+<letter>` is AltGr on European layouts, so the
> key press produces a character instead of an event. None of this is
> detectable at runtime; the binding just does nothing.
> Elsewhere: the specific chords change and most of the collisions
> vanish, since an application that owns its window sees its own keys.
> Two things survive the port. **An action is defined in the binding map
> whether or not it has a default**, so it can be listed, searched and
> bound — and every layout action stays reachable by mouse, which is
> what makes shipping them unassigned tolerable rather than a gap.

Making the board the active panel with nothing selected selects the first top-level
bucket, which is how a keyboard-only user gets a first selection at all.

```
┌── Keyboard ───────────────────────────────────── ✕ ──┐
│ [ 🔍 filter…                    ]     [ Assign keys… ]│
├───────────────────────────────────────────────────────┤
│ THIS PANEL — Outline                                  │
│   ↑ ↓        previous / next row                      │
│   ← →        collapse · expand                        │
│   Enter      edit the title                           │
│                                                       │
│ ANYWHERE                                              │
│   Tab ⇧Tab   next / previous panel                    │
│   /          focus the filter                         │
│   A          select all filter matches                │
│   Ctrl+Z     undo        Ctrl+Shift+Z  redo           │
│   ?          this overlay                             │
│                                                       │
│ IN A TEXT FIELD — only three are ours                 │
│   Escape     commit and leave                         │
│   Tab        title → body                             │
│   Ctrl+Enter done here, give me the next one          │
│                                                       │
│ AVAILABLE, NOT ASSIGNED                               │
│   split · zoom pane · hide panel · layout undo ·       │
│   named layouts 1–9 · restore · sort · Snapshot now ·  │
│   Empty Trash · Scope here · Flow · Text: cycle        │
│   ⓘ All of these work by mouse. [ Assign keys… ]      │
└───────────────────────────────────────────────────────┘
```

The overlay is generated from the same binding map that registers the
handlers, so it cannot go stale, and it opens **scoped to the active
panel** — "what do my keys do right now" is one keypress away. The
*Available, not assigned* section is what makes the empty defaults
honest: without it a user sees a short list and concludes there is no
keyboard support.

```
┌── KEYBOARD ─────────────────────────────────────── ✕ ──┐
│ [ 🔍 filter actions…            ]   [ Reset all ]      │
├────────────────────────────────────────────────────────┤
│ ▾ BOARD                                                │
│   new bucket                       N             ⟲ ✎  │
│   duplicate                        Ctrl+D        ⟲ ✎  │
│   move to Trash                    Delete        ⟲ ✎  │
│   unwrap                           Shift+Delete  ⟲ ✎  │
│   archive                          Ctrl+Shift+A  ⟲ ✎  │
│   restore · sort · Set all cards to · Snapshot now ·   │
│   Empty Trash · Scope here · Whole board · Flow ·      │
│   Text: cycle                      — unassigned  ⟲ ✎  │
│ ▾ GLOBAL                                               │
│   select all filter matches        A             ⟲ ✎  │
│ ▾ PANELS & LAYOUT                                      │
│   next / previous panel            Tab / ⇧Tab    ⟲ ✎  │
│   split vertical                   — unassigned  ⟲ ✎  │
│   zoom pane                        — unassigned  ⟲ ✎  │
├────────────────────────────────────────────────────────┤
│ ✎ = record · ⟲ = restore default (dim when default)    │
└────────────────────────────────────────────────────────┘

 RECORDING          press ✎ then a chord; Esc cancels
 CONFLICT           "Ctrl+D is already 'duplicate' in BOARD.
                     [ Use it here and unbind duplicate ] [ Cancel ]"
 RESERVED           "Ctrl+T opens a browser tab and never reaches
                     the page. Pick another combination."
```

Conflicts are shown and resolved explicitly, never silently.
Browser-reserved chords are refused **with the reason**. A rebound
action shows a lit restore arrow, so what you changed is always visible.
Bindings are user data, travelling with an export if you tick them, and
`Reset all` is one click.

---

## 10 · Merging

Three channels need different mechanisms, and they are not alternatives.

```
 SAME ORIGIN, LIVE      two tabs · a popped-out panel · a second
                        window
   coordination is AVAILABLE — the windows can talk

 DIFFERENT ORIGIN,      a file you emailed · a share link edited
 ASYNCHRONOUS           and sent back · a repo commit · a
                        colleague's copy six hours later
   coordination does NOT EXIST — no lock, no channel, no common
   ancestor

 DIFFERENT BROWSERS,    a live session: several people on one
 LIVE                   board at the same moment
   a CHANNEL exists, a shared lock does NOT — each browser holds
   its own copy, and operations arrive late, twice or out of order
```

The third channel adds no new merge. It runs the second channel's merge
continuously, on small pieces instead of whole documents (*Live
co-editing*, below).

The literature does not divide into CRDT and not-CRDT. It divides by
**what the merge function is allowed to read**, and that decides
everything here. Approaches that read an operation log, or a channel
that says which operations were concurrent, are correct and proven and
unusable for a file that arrives six hours later, because their input
does not exist at that moment. Truncating the log does not rescue them:
the published truncation rule needs a known set of replicas, monotonic
per-replica clocks and ordered links between every pair, and a static
page has none of the three.

Approaches that read **per-node metadata carried inside the document**
need no log, no server, no causal delivery and no base snapshot. That is
the family available here, and it is why every node carries `meta`. The
same property is what lets a live session run without a server that holds
the board: each operation carries its own metadata, so a peer can merge it
on arrival, in any order, with nothing else to consult. (An operation for
a bucket that has not arrived yet waits for it; *Delivery*, in *Live
co-editing*.) The relay a live
session uses only introduces browsers; the merge never reads it.

**The document format comes first, and the live-window mechanism is
designed against it.** The format is what persists, what travels and
what every channel shares; a coordination layer built first would make
correctness depend on there being one writer, and then the metadata that
permits several would arrive and make that layer redundant.

**What merging gives, stated precisely.**

| | |
| --- | --- |
| structural convergence | guaranteed. No lost subtrees, no cycles, no unreachable nodes |
| two people edit different fields | both survive |
| two people edit the same title | one edit is discarded. The result is a real title a human typed, and the merge says what it replaced |
| two people type in the same title or body at once, in a live session | both survive, character by character (*Live co-editing*) |
| move against move | resolved **deterministically**, not **correctly**. Moves apply in stamp order, and a move that would put a bucket inside itself is skipped on every copy, because no tree has B inside A and A inside B at once (MOVE ORDER) |

That last row is the honest limit and the product states it rather than
letting "we merge" imply more than it delivers. The skip is
**deterministic and the same on every copy**, and the person whose move
was skipped is told (MOVE ORDER). A bucket is never left unreachable. The
alternative was measured: the
common flat-map workaround for Yjs, given two
concurrent cycle-forming moves, reported successful convergence with
three of four nodes unreachable from the root and nothing thrown. The
board simply rendered empty.

### The merge function, precisely

Two replicas that disagree about any rule below will diverge, so this is
the part of the document that is a specification rather than a
description. It reads only the two documents. No log, no base, no clock
sync.

**A stamp is `[tick, replicaId]`.** `tick` is a whole number that only
counts; `replicaId` is the writing replica's id. A replica makes every new
stamp with one rule: each edit's stamp is one more than the highest tick
this browser has seen.

```
 STAMP()                         -- a new stamp for a local write
   seen ← the highest tick in any stamp this replica has read or
          written: loaded, merged, received live, or its own
   tick ← seen + 1
   return [tick, this replicaId]
```

This is a counter-only stamp, the same approach as Automerge and Yjs
([Automerge, *Conflicts*](https://automerge.org/docs/reference/documents/conflicts/):
the winner is decided by the operation's id, "not a wall clock time";
[Yjs internals](https://github.com/yjs/yjs/blob/main/INTERNALS.md): ids are a
client and a counter). It has the one property this merge needs: **a write
made after seeing another write always outranks it, and the time on any
computer never changes who wins.** The merge only needs some total order
that every replica computes the same way
([Kleppmann et al., *A highly-available move operation for replicated trees*](https://martin.kleppmann.com/papers/move-op.pdf)).
`seen` lives in memory and is rebuilt on load from the highest `tick` in
the workspace and in every document this tab has loaded, so it needs no
storage of its own. The workspace counts because a tag edit is
a library edit: a rename made on a board with high ticks must still
outrank the library's last rename. Every stamp in the product comes from
STAMP(): fields, definitions, `activePalette`, edges and the characters of
the text merge.

**Wall time is for display only.** The words "edited 2 min ago" use the
time on the computer that shows them. No rule in this document reads a
wall-clock time to choose a winner, to refuse an operation or to refuse
a person.

```
 LATER(a, b)                       -- total order over stamps
   if a.tick ≠ b.tick → the greater tick
   if a.tick = b.tick → the greater replicaId, compared as a
                        byte string, not as a number
```

The tie-break is arbitrary and that is the point: it must be **total,
deterministic, and identical on both sides**, so that two replicas
resolving the same tie reach the same answer without talking. Comparing
as bytes rather than numerically matters because a replicaId is a
string; numeric comparison would order `"10"` before `"9"` on one side
and not the other if either ever coerced.

Clocks are not read at all. The rejected alternatives used wall time:
the raw wall clock, then a hybrid of wall time and a counter. Both let a
computer whose clock is far ahead win every conflict it touches until real
time catches up: Dana's clock is three days fast, she sets a colour,
Sam changes it a minute later after seeing hers, and with the raw wall
clock her value wins on every peer with no notice. With the hybrid, her
far-ahead time is carried into every concurrent conflict she is part of. With a counter, Sam's edit
carries a higher tick than anything he had seen, so it wins. Between two
writes that did not see each other, the higher tick wins, and a tie goes
to the greater replicaId. That costs at most one edit, and the merge
notice names it. Structure is protected by the move order below.

**Fields merge independently.** Each of `title`, `body`, `tags` and each
key of `render` carries its own stamp, so two people editing different
fields of one bucket both keep their edit. `tags` is one field: the set
of tags on a bucket is written and merged whole, so tagging and untagging
the same bucket at once keeps one person's set.

```
 MERGE-FIELD(mine, theirs, field)
   a side HAS the field when it holds a STAMP for it. A value is
   not needed: a cleared field keeps its stamp (below).
   only one side has a stamp      → that side, its value or its clear
   both have one, stamps differ   → the side whose stamp LATER
   equal stamps, values differ    → the greater value, compared as the
                                    bytes of its canonical JSON; a
                                    clear sorts lowest
```

**Every rule is symmetric**, so MERGE-FIELD(a, b) and MERGE-FIELD(b, a)
give the same result, and two peers that merge each other's copies reach
the same board. Equal stamps with different values cannot come from two
correct replicas, because STAMP() never reuses a `tick` for one replica; the
rule exists so that a hand-edited file still converges. A field with a
stamp on neither side does not occur: every bucket is stamped for
`title`, `body` and `tags` when it is born (§8.9 requires the stamps). The
rejected alternative, "theirs" on a tie, is asymmetric: in a live session
each peer keeps the other's value, so the two copies swap and never
converge.

**A clear is a stamped write, never an omission.** Clearing a `render`
key (choosing *None* in the colour picker, setting text back to
`clamped`, resolving a restore offer) removes the value from `render` and
writes a new stamp for that key in `meta.render`. That stamp, with no
value beside it, is the clear. Clearing `title` or `body` writes `""`, and
clearing `tags` writes `[]`, each under a new stamp. A merge compares
stamps, so a cleared colour stays cleared against an older copy that still
holds it. The rejected alternative dropped the key and its stamp
together. Then "absent" meant both "never set" and "cleared", and the
older copy's colour came back on the next merge.

**Definitions merge the same way.** Each palette (its name and each of its colours), each meaning
(by its `id`) and each tag definition (by its `id`) carries one stamp,
and `activePalette` carries one in the board's top-level `meta`. Each is
merged by MERGE-FIELD as one unit. Removing a meaning or a tag writes
`removed: true` under a new stamp rather than dropping it, so a copy that
still has it cannot bring it back on the next merge.

**A deletion always wins.** The merged `deleted` is the union of both
sides' entries; for one id, the entry with the later `rank` (stamp) is kept.
After edges and fields are merged, every bucket that an entry names is
dropped from the result, wherever it sits: in Trash, outside it, or in
an old copy that never saw it trashed. The result therefore depends only
on the union of the entries, so the merge stays commutative, associative
and idempotent, and the property test in §7.5 covers it.

The cost is named, not silent. A bucket that someone restored from Trash
or rewrote while offline, before they saw the empty, is dropped too. Its
edge then outranks the entry's `rank`, and that is how the merge notice
knows to say so: *"'Review' was restored by Sam before he saw the
empty, and is now deleted. [ Download it ]"* (*After a merge*, below).
The download is that copy's last content, so the work can be added back
as new buckets.

The rejected alternative kept a bucket whose edge outranked the entry, so
an offline restore survived. It made the result depend on the order in
which copies meet. Dana empties Trash with X in it, Sam retitles X in
Trash offline, and Lee restores X offline. Dana's copy merged with Sam's
drops X and Sam's title; adding Lee's copy brings X back with Lee's older
title. Sam's copy merged with Lee's keeps Sam's title; adding Dana's
keeps it. Two orders, two boards, and no copy can tell. The choice
between the two is the owner's to confirm (*Open questions*, below).

A bucket whose parent was dropped this way, because someone moved or
created it under a bucket that was emptied meanwhile, has an edge whose
parent is absent. MOVE ORDER (rule 5, below) places it, and the merge
notice names it.

**An edge is one field with one stamp.** A bucket's parent and its
position among siblings are one fact — moving a bucket to a new parent at
a new position is one act, and splitting it would let a merge invent a
placement neither person made. The edge carries a stamp from STAMP(), the
board-wide counter above, like every other write. **There is no counter
kept for each bucket.** The old rule counted moves bucket by bucket, so a
move of A and a move of B could not be compared with each other, and a
cycle needs exactly that comparison.

```
 edge = { parent, index, tick, replicaId }     -- the stamp is
                                                  [tick, replicaId]
 RANK(edge) = its stamp, compared by LATER (above)
```

**Rank is not time**: an edge with a higher tick can be older by the wall
clock. A move made after seeing someone else's move always outranks it,
whatever the two clocks say. Two moves that did not see each other are
ordered by tick, then by replicaId, and every copy gets the same order.
This one order covers moves of different buckets as well as moves of one
bucket. For two moves of one bucket, the later stamp is the move that
stays.

**`index` is a fractional index**: a string that sorts between its
neighbours, so an insertion never renumbers a sibling and therefore
never turns one insertion into an edit of every bucket after it.

```
 ALPHABET  0-9 A-Z a-z, in that order, compared byte by byte.
           62 digits. A key is one or more of them.
 ORDER     plain byte-string comparison, with a SHORTER key
           sorting BEFORE a longer key that shares its prefix.
 GENERATE(before, after) -> a key strictly between them
   before absent → treat as the lowest bound
   after  absent → treat as the highest bound
   walk both keys digit by digit while they agree;
   at the first position where a digit can sit strictly between,
   emit it and stop;
   if none can, copy the shared prefix, then extend and recurse
   into the gap that opening a new position creates.
 NEVER emit a trailing "0" — the lowest digit. A key ending in
   the lowest digit leaves no room below itself at the next
   position, so the generator would eventually be unable to
   insert before it.
```

Two replicas inserting concurrently at the same place can generate the
**same** key. That is legal and expected, and it is why the sort is
`(index, then replicaId of the edge's stamp, then id)` rather than `index`
alone. The replica id is the first tiebreak, so two people who drop a
bucket at the same spot see the same order on every copy. The last
tiebreak is the bucket's uuid, which is unique by construction, so
sibling order is total on both sides without any coordination.

**Equal keys are rebalanced when someone inserts between them.**
GENERATE needs `before` lower than `after`. When the gap a drop names
lies between two siblings with equal keys, or `before` is not lower than
`after` for any other reason, the writer first re-keys the right-hand
sibling, and every later sibling with that same key, to fresh keys
strictly between `before` and the next strictly greater key (or the
highest bound). Each re-key is a new edge for that sibling, with the same
parent, and a new stamp from STAMP(), written by
the same gesture and in the same undo entry. Then GENERATE runs between
`before` and the re-keyed sibling. The drop indicator showed the drop as
legal, and this keeps it legal. **A re-key is an ordinary edge write.** It changes only the sibling's
`index`, but it carries a stamp like any move. If its stamp is later
than a concurrent move of that sibling, the re-key stays and that move is
replaced, and the person who made the move gets the normal "replaced
yours" notice (*Conflicts people can see*, §10). The earlier rule kept a
re-key from ever outranking a move by reusing the bucket's move counter;
that counter is gone (*Open questions*, §10, asks for a better guard). The
The
rejected alternative, a replica-unique suffix on every key, prevents
equal keys but lengthens every key on every board, to fix a case that
needs two people inserting at one spot at one moment.

**MOVE ORDER: every copy applies moves in stamp order, and a move that
would put a bucket inside itself is skipped.** A merge can meet A moved
into B by one person and B moved into A by another, because each move was
legal where it was made. Applied both ways, A is inside B inside A and
both buckets leave the board. The rule that prevents it is the one the
literature proves for replicated trees
([Kleppmann et al., *A highly-available move operation for replicated trees*, 2021](https://martin.kleppmann.com/papers/move-op.pdf)):

```
 1  Every move has a stamp (one STAMP() per move, one stamp for the
    parent and the position together). Every copy sorts the moves
    it knows by LATER, oldest first, and applies them in that
    order. The same moves in any arrival order give the same board.
 2  A move that arrives late, with a stamp older than moves the
    copy has already applied, is placed by order: the copy undoes the
    later moves, applies the late one, and applies the later ones
    again. The person sees the final board, not the steps.
 3  A move is SKIPPED, with no effect, when its new parent is the
    bucket itself or one of the bucket's own descendants, as the
    board stands at that point in the order. Every copy checks the
    same point in the same order, so every copy skips the same
    moves. Of two moves that clash, the one with the earlier stamp
    stays and the later one is skipped.
 4  A skipped move leaves the bucket where the move before it put
    it. The skipped move writes nothing that another copy keeps.
 5  An edge whose parent id is absent from the board is read as
    a child of the primary root's top level, sorted by (index,
    replicaId, id) like any sibling. Nothing is written. This covers a
    parent emptied from Trash, a parent that only another copy has,
    and the top of a node file. The merge notice names such
    buckets: "2 buckets lost their parent and are at the top level".
    The next move of the bucket writes a real edge.
```

A move from a file or a share link is one move per bucket: the bucket's
edge, with its stamp. A live session also keeps the moves it has seen, so
rule 2 can undo and apply them again. A copy that has only a file knows
one edge per bucket, so a skipped edge has no earlier place to fall back
to; until the open question on this is answered, such a bucket is placed
at the top level of the primary root, with the notice of rule 5.

**What the person sees.** The person whose move was skipped sees the
bucket where the shared board has it now, and a notice says why, naming
the other person and the bucket:

```
 ┌──────────────────────────────────────────────────────────────┐
 │ Your move of 'A' was not done: Sam moved 'B' into 'A' at the │
 │ same moment.                                                 │
 └──────────────────────────────────────────────────────────────┘
```

It is a toast with the usual lifetime (§9.10), and for a skip found in
a merge it is one row of *What the merge replaced*. It has no button. The
existing buttons do not fit: *[ Move it back ]* and *[ Restore ]* would
repeat the same move, and the same move is skipped again while B is
inside A. Once B has been moved out, the person drags A again. The notice
says "at the same moment" only when the two moves did not see each other;
when the other move came first, it says *"… because 'B' is already inside
'A'."* The notice never says "after", because the order is by stamp, not
by time.

Because a skipped move writes nothing that stays, there is no repair
pass: the next move of the bucket writes a new edge with a later stamp
and is judged on its own.

**A copy of this board merges by role.** When a board document from a
copy of this board is merged (a duplicate or a separate board made
from it, §9.8), the copy's three roots are read as this board's three
roots, by role: its primary root as this primary root, its Trash as this
Trash, its Archive as this Archive. Every other edge is merged as it is.
Without this, every top-level bucket of the copy would name a root that
this board does not have.

**Every read uses the rendered tree.** `parent`, `ancestors`, `depth`,
`path`, `outline`, `count`, the filter and the never-into-your-own-subtree
check all read the tree as rendered, after the move order has been
applied. A hand-edited file can hold a cycle that no replica made; it is
the same case, and the same order skips the move that closes it. A walk
over the stored edges could loop forever on a cycle.

### After a merge, the user is told what it cost

A merge that discards an edit and says nothing is indistinguishable from
one that lost it. Every merge that discarded anything raises a notice.

```
 ┌──────────────────────────────────────────────────────────┐
 │ 2 edits from another copy replaced yours   [ see them ]  │
 └──────────────────────────────────────────────────────────┘
```

`[ see them ]` opens a list of exactly what was replaced — one row per
field or edge, naming the bucket, what your side held, and what replaced
it. Each row offers to put your version back, which is an ordinary edit
with a new stamp rather than a rollback, so it needs no special
machinery and merges normally in turn.

```
 ┌── What the merge replaced ───────────────────── ✕ ──┐
 │ Rule: fail first        title                       │
 │   yours   "Fail fast, then fix"                     │
 │   kept    "Fail first, then fix"        [ Restore ] │
 │ ─────────────────────────────────────────────────   │
 │ Review                  moved                       │
 │   yours   under Accepted                            │
 │   kept    under Rejected                [ Restore ] │
 └─────────────────────────────────────────────────────┘
```

The notice also names **buckets that were permanently deleted on
another copy**: *"3 buckets were permanently deleted on another copy.
1 of them was outside your Trash.  [ Download them ]"*. They are gone
from your copy too, so the notice offers their last content as a file,
taken from your side before the merge. The second sentence appears when
any of them sat outside your Trash, or had an edge that outranks its
entry (*A deletion always wins*, above), because those are the ones a
person did not expect to lose.

The notice counts **only what was replaced or removed**, never what was added or
what merged cleanly — a count that included clean merges would be large,
uninformative and quickly ignored. It persists until dismissed rather
than timing out, because a toast that expires while you are reading a
diff is a toast that failed. The list is kept until the next merge, and
it is not written to the document: it describes an event between two
documents rather than a property of either.

Nothing here is a conflict *dialog*. The merge does not block waiting
for a decision, because the common case is a document coming home with
nothing contested, and a modal on every merge would make the feature
something people avoid.

Two cheaper designs were rejected. **Letting every window write, with
last-write-wins**, produces silent loss whenever two windows overlap,
which is the failure this product designs against everywhere else — and
it is the design a future implementer under schedule pressure will
propose. **Making popped-out panels read-only** removes the problem by
removing the feature: a References panel that cannot restore a bucket
from Trash is a worse panel than one docked.

**Within one origin, one window writes at a time.** A popped-out panel
is a view, not a replica. In a live session that writer is also the
browser's only peer (*Live co-editing*, below).

```
 ┌─ WINDOW A  ★ writer ─────────┐   ┌─ WINDOW B  follower ────┐
 │  Outline │ Canvas            │   │  References             │
 │  owns the document           │   │  renders from the       │
 └──────────────┬───────────────┘   └───────────┬─────────────┘
                └──── BroadcastChannel ─────────┘
                      navigator.locks · localStorage is durable
```

A follower's action is broadcast as an intent, applied by the writer,
and broadcast back as state. **The undo stack lives with the writer.** A
follower's `Ctrl+Z` is sent as an intent too, and applies the writer's
stack. When the writer changes, the stack is cleared, as at a board
switch, because the new writer never saw the old entries.

**When the writer's window closes, the handoff is automatic.** The lock
releases, the next waiting window gets it at once, and that window says
*"This window now owns the board."* The grey state below appears only
when the lock is still held but the writer has sent no heartbeat for
10 s, which means a frozen tab. The writer sends one every 2 s on the
BroadcastChannel. Then *Take ownership* asks: *"The other
window may have changes from the last 10 seconds that are not saved.
Take over?"*, and takes the lock from it (`navigator.locks` with
`steal`). **A taken-over tab stops at once.** When its lock is stolen,
its lock request is rejected; it then writes nothing more, closes its
live channels and becomes a follower. **Taking ownership also mints a
new `replicaId`** for this browser (`buckettree.replica`), before the
first write. The frozen tab may have made stamps that it sent to peers
but never saved, and the new writer cannot see them, so under the old
id it could make the same stamp for a different value. A new id makes
that impossible. The rejected fix started `seen` a fixed window ahead
of the stored board, which fails whenever the frozen tab's `seen` was
pushed further ahead by a peer. The old id stays in the stamps it
already made, and the next session's name map learns the new one from
presence. **Ownership is never taken silently**, because a window that
silently becomes the writer silently becomes responsible for your data.

The lock is for **atomicity, not exclusivity**. Two windows on one
origin share one storage key, so read-merge-write must be atomic or one
clobbers the other in between. It is a transaction boundary rather than
a coordination protocol, which is a much smaller thing than leader
election.

> Platform constraint: several windows of one page share one store and
> one namespace, with a message bus between them and an advisory lock
> over them, and any of those windows can be closed by the host at any
> moment.
> Elsewhere: an application that owns its process usually has one
> window and none of this exists. What survives wherever two views can
> outlive each other is the shape: **one writer at a time, a follower
> sends intents rather than writing, and ownership is never transferred
> silently** — because a view that silently becomes responsible for the
> data is a view whose crash silently loses it.

**A link opened in a follower** (a share link or a session link) is sent
to the writer as an intent, because only the writer can write a board or
join a session. The writer resolves it by the fixed order of that link
kind, and any dialog it needs, such as the three-option question, is
shown in the tab that opened the link, whose choice goes back as an
intent.

Selecting a bucket in a popped-out panel may or may not move the main
window's canvas to it, controlled by a per-window *follow selection*
toggle — sometimes two windows should look at different things.

```
 ┌─ Bucket Tree — References ──────────────── ─ □ ✕ ─┐
 │ ● connected to "Q3 Rules"      [ ⇲ dock back ]    │
 └───────────────────────────────────────────────────┘
   ● green  connected to a writer
   ● amber  this window IS the writer
   ● grey   the writer is not answering (no heartbeat for 10 s)
            [ Take ownership ]  [ Dock back ]
            content stays visible and dimmed rather than blanking
```

### Live co-editing

Several people edit one board at the same moment, each in their own
browser. Each one sees the others' edits as they happen, along with
their cursors and selections. This is the third channel in the table at
the top of this section. It adds one new piece, a character-level merge
inside a text field. Everything else is the merge already specified above,
run continuously.

**No server holds the board, and the session does not need one to run.**
Each peer keeps its own full copy under its own storage key and lock, and
saves it exactly as it does alone. Leaving a session, closing the tab or
losing the network leaves you with a complete board. The alternative, a
host or a server holding the one true copy, was rejected on the constraint
in §6. It would also make the host's crash everyone's data loss.

#### The session

A board owner opens a live session from *Save & share* and copies its
link. Anyone who opens the link joins. Browsers connect to each other over
WebRTC data channels, every peer to every other peer.

```
          ┌──────────── relay ────────────┐
          │ passes sealed connection      │   used only to START
          │ offers; sees no board, no key │   or to JOIN
          └──────┬───────────────┬────────┘
     offer/answer│               │offer/answer
          ┌──────┴─────┐   ┌─────┴──────┐
          │  BROWSER A │◀─▶│  BROWSER B │   data channels,
          │  own copy  │   │  own copy  │   browser to browser,
          └──────┬─────┘   └─────┬──────┘   encrypted end to end
                 └──────▶◀───────┘
                    ┌────┴───────┐
                    │  BROWSER C │
                    │  own copy  │
                    └────────────┘
```

**The relay only introduces browsers.** A joining browser posts a
connection offer to the relay under a room name. The relay hands it to the
peers already in that room and passes their answers back. After that, all
traffic goes directly between browsers, and the relay has no further part.
The offers are sealed with the session key (see *Security*), so the relay
carries bytes it cannot read or change.

**Every peer connects to every other peer.** The rejected alternative was
a star through the owner. In a star, the owner closing the tab ends the
session for everyone, and the owner's upload carries everyone's traffic. A
full mesh costs one connection per pair, which grows fast with the number
of people. This design expects a small group at one board. The real
ceiling is not measured and is an open question below.

**The session lives as long as any peer is in it.** The owner who started
it has no special role after the start. When the owner leaves, the others
go on.

**A session is one board, so switching boards leaves it.** Opening another
board in the writer tab, or deleting the board in the session, first
leaves the session, then switches. The next board shows a bar: *"You left
the live session on 'Q3 Rules'. Open its link again to rejoin."*
Leaving removes the session key (*What is sent*, below), so a rejoin
needs the link, as for anyone else. Deleting the board removes only your
copy; the others keep theirs and go on. The rejected alternative was to
stay connected in the background. The page would then keep merging edits
into a board you cannot see, and an undo stack is per board, so nothing
on screen would show what changed.

**When the relay is down, a session cannot start, and nobody new can join.**
Peers already connected stay connected, because their channels do not go
through the relay. A peer that drops cannot reconnect until the relay is
back; meanwhile it keeps editing its own copy, and it merges on return
(*Offline and back*, below). Solo work never touches the relay, so it is
unaffected. The *Start* button says why it is disabled, the same way the
save panel does for a path that cannot carry a board:

```
 Live session                                  [ Start ▸ ]  (disabled)
 Can't reach the relay right now. Your board is fine; only
 starting a session needs it.                  [ Try again ]
```

> Platform constraint: two browsers cannot open a direct connection
> without first swapping offers through a third party, and WebRTC is the
> only browser API for a direct connection.
> Elsewhere: a native application can use any peer-to-peer transport and
> any way of exchanging addresses. What survives is the shape: **the
> introducer never holds the board, the session runs without it once
> started, and solo work never needs it.**

#### What is sent

**The same operations the merge already understands**, and nothing else
about the board:

```
 FIELD   { bucket, field, value?, stamp: [tick, replicaId] }
         each key of render, and tags (the whole set). No value
         means a clear (§10, MERGE-FIELD). Title and body travel
         as TEXT, never as FIELD (below)
 EDGE    { bucket, edge: { parent, tick, replicaId, index },
           node? }
         create · move · reorder · trash · restore · archive. A
         create carries `node`: the new bucket's fields and stamps,
         with no children. A bucket is born only this way
 DEF     { list, id, value, stamp: [tick, replicaId] }
         one palette (its name or one colour of it), one meaning, one tag
         definition, or activePalette; removal is removed: true
 DELETE  { entries: [ { id, rank } … ] }
         emptying Trash, and nothing else; adds the entries to
         deleted
 TEXT    character inserts and erases inside title or body:
         typing, and every whole-value write (below)
```

A receiving peer applies each one with MERGE-FIELD, or for an EDGE by MOVE ORDER (stamp order, a late move placed by undo and redo, a move into itself skipped), or for
DELETE by adding the entries to `deleted` and applying the deletion rule
(*A deletion always wins*, above), exactly as if
it had come inside a file. Those rules are order-free and repeat-safe: an
operation that arrives twice, or after a newer one, changes nothing. The
result never depends on the order of arrival. But every operation must
arrive, so the channel follows these delivery rules:

```
 DELIVERY
 1 RELIABLE, IN ORDER PER SENDER, SENT ONCE. Data channels are opened
   reliable and ordered. Each operation is sent once to every peer
   this browser is linked to, and carries [replicaId, epoch, seq].
   There are no per-operation receipts and no re-send timer: while a
   channel is up, the channel itself re-sends what a bad network
   loses.
   epoch is 16 random bytes, new each time this browser joins or
   rejoins the session, a refresh and a writer handover included.
   seq counts up by one per operation sent in that epoch, from 1.
   A sender is the pair (replicaId, epoch); every rule below that
   says "per sender" means that pair.
 2 (removed: replaced by rule 7. Receipts within 500 ms and a
   re-send after 2 s are gone; what to send after a break is read
   from the "I have" lists.)
 3 BUFFER WHAT CANNOT BE PLACED YET. An operation that names a bucket
   or a character this peer does not have waits in a pending buffer,
   and is applied when that bucket or character arrives. FIELD, TEXT
   and a move never create a bucket by themselves. An operation that
   still waits after one compare period (rule 5) makes this browser
   ask the sender for a re-sync.
 4 FORWARD ON GAP. A peer forwards an operation to a neighbour only
   when a compare (rule 5) shows that the neighbour lacks it. So one
   failed pair link does not cut a peer off, and an operation is not
   sent again to a neighbour that already has it. Repeats are
   harmless.
 5 COMPARE. Per link, the two browsers swap their "I have" lists
   (rule 7) and one board hash (below): every 2 s while anyone in
   the session is editing, and every 10 s when nobody is. "Anyone is
   editing" means that this browser has made or received an
   operation in the last 10 s. A gap between the lists is filled by
   rule 7. A hash that still differs when the lists agree starts a
   re-sync (below). An operation still pending after a re-sync names
   something no peer has; it is dropped and counted (Security).
 6 RECONNECT. When a pair link opens or comes back, and on a join, a
   refresh and a writer change, the two browsers first swap "I have"
   lists (rule 7), and only then send live operations on it.
 7 SESSION LOG AND "I HAVE". Each browser keeps a session log: every
   operation it has made or received since it joined, indexed by
   (replicaId, epoch, seq). It keeps the log until it leaves the
   session. An "I have" list holds, per sender, the highest seq the
   browser holds with no gap before it. Given the other side's list,
   a browser sends exactly the operations after those seqs, from its
   log, and nothing else. If its log does not go back far enough, as
   for a browser that joined later and holds only a snapshot of
   what came before, it sends the whole board and starts a re-sync
   (below) instead.
```

**Where these rules come from.** The "I have" swap on connecting is the
sync handshake of Yjs, where each side sends a state vector and gets back
what it lacks
([Yjs sync protocol](https://github.com/yjs/y-protocols/blob/master/PROTOCOL.md);
[Yjs internals](https://github.com/yjs/yjs/blob/main/INTERNALS.md)), as in
the browser mesh [y-webrtc](https://github.com/yjs/y-webrtc), which sends
every update once over the data channel and uses no receipt. The
periodic compare is the repair that Demers and others call anti-entropy:
direct delivery first, and two peers comparing what they hold as the
backup ([Demers et al., 1987, *Epidemic Algorithms for Replicated
Database Maintenance*](https://ftp.mirrorservice.org/sites/www.bitsavers.org/pdf/xerox/parc/techReports/CSL-89-1_Epidemic_Algorithms_for_Replicated_Database_Maintenance.pdf)).
The board hash is the end-to-end check: it finds a fault that no
delivery layer can see.

**A re-sync** is the repair for two copies that disagree. The two peers
swap their board documents and merge them by the merge in this section,
**with no question**: it is not a join. They also swap the character
sequences (*Text typed by two people at once*, below) of every field
whose stamp differs between them, and each side merges the two
sequences as sets of characters, where an erase wins over the same
character not erased. Then both sides hold the same strings and the
same character ids, so later TEXT operations still find their
neighbours. Anything the re-sync replaced raises the normal merge
notice.

**The board hash** is SHA-256 over the canonical JSON (keys sorted, no
whitespace, UTF-8) of four sorted lists: every field as `[bucket id,
field name, stamp, SHA-256 of the value's canonical JSON]`, every edge
as `[bucket id, parent, tick, replicaId, index]`, every
`deleted` entry, and every definition as `[list, id, stamp, SHA-256 of
its value]`. It includes the value hashes because two equal stamps with
different values would otherwise hash the same. Two builds that compute
it differently re-sync at every compare forever, so the input is part of the
requirement.

**Every new link starts with HELLO.** When a pair link opens, each side
sends `{ format }` first: the board format version (§9.6, *A board saved
by a different version*). A link whose formats differ is closed, and the
joiner sees *"Dana's browser runs a different version of the app
(format 2). Update the page to join."* The time on a computer is never
sent and never checked, so a wrong clock cannot stop anyone from joining.

Presence is the one exception: it goes on its own unordered, unreliable
channel, because a late presence update is useless (*Presence*, below).
When a pair link is missing, both peers show *"not connected to Dana"*
beside her name; her edits still arrive through rule 4.

**Trash is the honest path to a hard delete, not a guard.** A correct
peer names in a DELETE only the buckets in its own Trash, so every hard
delete from a correct peer passed through Trash first, where every copy
could see it and anyone could restore it. The merge itself does not
check this (*A deletion always wins*, above). A buggy or hostile peer
with the link can send a move to Trash for every bucket and then a
DELETE that names them all. Signed operations would close that, and they
are an open question (*Open questions*, below). Until then, one receiver-side check limits
the damage:

```
 HELD DELETE  a live DELETE is held, not applied, when it names a
              bucket that this browser has outside Trash, or a
              bucket that the same peer moved to Trash less than
              10 s before. The receiver sees a bar:
              "Sam's browser asked to permanently delete 40
              buckets it moved to Trash 2 seconds ago.
              [ Download them ]  [ Apply ]  [ Leave the session ]"
              While it is held, this browser applies nothing more
              from that sender and starts no re-sync, so the hold
              cannot be undone behind the person's back. Leave the
              session keeps this copy as it is.
```

The rejected alternative claimed that the in-Trash condition stopped a
hostile peer. It did not: the peer only needed to send the move first.
**Live editing is the existing merge, run continuously**, over a
delivery layer whose only job is that every operation arrives. One
rejected alternative was a separate live protocol whose ordering decided
the result. It would be a second definition of "what the board is" that
could disagree with the first. The other trusted the channel with no
repair: one lost operation, an operation for a
bucket whose create had not arrived, or one failed pair link in the mesh
left two peers different for the rest of the session, with nothing to
detect it. A third was a receipt for every operation with a re-send
after 2 s. Over a channel that already re-sends, it only added
duplicates, and it could not say what to send after a break; the "I have"
lists do.

Stamps behave better live than on exchange. A peer sees the other
moves as they happen, so "one more than the highest tick seen" almost
always outranks the move just made by someone else. Two moves are
ordered by tick, then replicaId, only when neither person had seen the
other's move. Those are the moves MOVE ORDER can skip: a pair that
cross, A into B and B into A, is the case it exists for.

**A late joiner gets a full snapshot, then the stream.** The joiner asks
any one peer for its whole board document, the same document a file
would carry, Trash and Archive included: a peer needs the whole board to
merge into, so the root toggles of *What travels* (§9.7) do not apply.
The *Start* row says so. With the document come the **live character
sequences** of every field that has character data in this session
(*Text typed by two people at once*, below), tombstones included. Without
them, a buffered TEXT operation names a character id that the joiner's
plain string does not have, and it could not be placed. The joiner
buffers operations from the other peers until the snapshot is merged,
then applies the buffer by the delivery rules above.

**The snapshot carries the sender's "I have" list**, so the joiner knows
which operations the snapshot already holds and asks only for those after
it. A first join is a reconnect with an empty list.

**The snapshot travels in chunks.** It is sent in chunks of 16 KB, each
with a sequence number and the total, then reassembled and validated
before it is merged, because a data channel does not carry one large
message reliably in every browser. A join that has no complete snapshot
after 20 s shows *"Could not get the board from the session.
[ Try again ]"* and writes nothing.

**A rejoin never asks.** A browser whose view document for this board
already holds this session's key (`live`, below) is rejoining: after a
refresh, a dropped network or a writer handover. It merges the
snapshot with no question, under a new epoch (DELIVERY rule 1), swaps
"I have" lists (rule 7), and sends back what beats the snapshot (below). The question that follows is
only for a first join from a link.

**A first joiner who already has this board is asked first** (the same
root uuid). The dialog is the three-option one a share link uses for a
board you have (§9.8), worded for a session: *Merge into the board you
have* (the default), *Keep mine as a separate board, and join with
theirs*, and *Replace mine with theirs*. Nothing is written until you
choose.

```
 KEEP MINE AS A SEPARATE BOARD
   mine gets a new root uuid, in one step: its board document,
   its view document, its checkpoints and its index entry are
   re-keyed to the new uuid. Bucket ids are kept, as for a
   duplicate (§9.8). The session's board is then written under
   the session's uuid from the snapshot, with the snapshot's
   own stamps, and nothing is sent back. The session board must
   keep its uuid, because every peer names it.
 REPLACE MINE WITH THEIRS
   take a checkpoint of mine ("Before joining <session>"), then
   adopt the snapshot with its own stamps. Nothing is sent back,
   and the buckets only I had stay in that checkpoint, not in
   anyone's Trash. A Replace written as new stamped edits
   (§9.8) was rejected here: in a session it would send the whole
   board to every peer as my newer edits, every peer's undo would
   then fail its stamp test, and my private buckets would appear
   in everyone's Trash.
``` The
rejected alternative was a silent merge on joining. It would treat a
session link differently from a share link for the same board, and the
three outcomes are just as different here. After a merge, anything that
merge replaced raises the normal *what the merge replaced* notice,
because those are edits the joiner did not see happen. **The joiner then
sends back what beats the snapshot**: the buckets, fields, edges and
definitions whose stamps are later than the snapshot's. So the
others receive whatever the joiner edited alone, and merge it by the
same rules. A joiner with nothing newer sends nothing.

`title` and `body` need one more step, because they never travel as
FIELD in a session. The joiner starts each of these fields from the
**snapshot's** character sequence, the one the snapshot sent or the
one derived from the snapshot's stamp, never from its own. Where its
own value was newer and won the merge, it then writes that value as a
whole-value write against the snapshot's sequence: TEXT operations
that every peer can place. So the joiner's newer title reaches the
session, and every character it types next names ids the others have.
The rejected reading took the diff against the joiner's own merged
value, which is empty, so nothing was sent; and it derived ids from the
joiner's own stamp, which no other peer has. A rejoin after this browser
compacted its characters (it left, then came back) follows the same
rule. The rejected
alternative sent the whole merged document back to every peer, a
broadcast of the full board for every join.

**One tab per browser takes part, and peers are other browsers.** The tab
that holds the board's lock (`navigator.locks`, above) is the browser's
only peer. Other tabs and popped-out panels of that browser stay
followers: they send intents to the writer, as outside a session, and the
writer sends the resulting operations to the session. If the writer tab
closes, the lock passes to another tab of the same browser. That tab
announces that it now owns the board, then rejoins the session: no
question, a new epoch, and a send-back of what its stored board holds
that the snapshot lacks (*A rejoin never asks*, above). A writer change
is never silent.

Two tabs of one browser cannot be two peers, because they share one
`replicaId`. Two writers with one `replicaId` could make two different
stamps that tie, and the tie-break by `replicaId` would then have
nothing to break on. Keeping one writer per browser keeps "one replicaId,
one writer" true, which every stamp rule above assumes.

The session key is kept in this browser's view document for the board
(`live`, §8.1) while the session is open, so a refresh rejoins without the
link. It is removed when you leave. A file carries only the board, and a
share link's view slice is taken from `ui` alone (§8.1), so the key never
travels with a share link or a file.

#### Presence

Each peer sends what it is doing, live: its name, its colour, the buckets
it has selected, the bucket and field it is editing, its caret and text
selection inside that field, and the panel it is working in.

```
 ┌─ Review ─────────────────────────────── ●Dana ●Sam ─┐
 │ All changes land through a pull re▌quest            │
 │                                   └ Dana            │
 │ ┃Sam is selecting this bucket                       │
 └─────────────────────────────────────────────────────┘
```

**Presence is one message, and it says where the editing field is.**

```
 PRESENCE { name, colour,
            selection: [ bucket ids ],      from ui.selection
            panel:     its kind (the roster) and its scope bucket
                       (ui.panels)
            editing:   { bucket, field: title | body,
                         caret: <char id>, anchor: <char id> }
                       or absent when nothing is open }
```

Selection and panel are read from the sender's view state (§8.1).
`editing` is not view state and is not in the view document: it is the
field the sender has open right now, and it exists only in this message.
A panel's scope (`ui.panels.*.scope`) is a different thing: the bucket a canvas is drawn from. A
receiver holds other people's
presence in memory only. Presence is **never saved**: it is not written to
the board document or to the receiver's view document. It is **never
merged**, because it is not board state. It is **never undone**: it is not
in `board.<uuid>`, so the undo test in §9.6 already excludes it. This
follows from the split in §8.1 and needs no exception.

Presence is lossy by design. A lost presence update is replaced by the
next one, so it is sent without a retry. It is sent at most every 100 ms
while the peer is active, with a heartbeat every 2 s. A peer that has
sent nothing for 10 s fades, and after 30 s it is removed from the list.
Its edits stay; only its presence goes.

**A caret is placed by character id, not by offset.** An offset goes wrong
as soon as someone types earlier in the field. A character id (below)
keeps the caret in place while text around it changes.

**Names and colours belong to people, not to the board.** You type your
name once, and the workspace keeps it for every session (`presenceName`,
§9.6). Each peer gets a
colour from a separate presence palette, never from the board's palette,
because a board colour carries a meaning (a meaning such as Rejected).
A person in the colour of "rejected" would read as a statement about the
bucket. Colour is never the only signal (§9.5): the name is always
shown next to it.

**Each peer keeps a name map for the session**: `replicaId` to the last
name it saw in that peer's presence. A message about an edit names its
author from this map, even after the author has left. A `replicaId` with
no name in the map is shown as *another person*. A stamp holds a
`replicaId`, never a name, so without the map a reconnect merge could not
say who replaced what. The map is kept in memory only, like presence.

#### Text typed by two people at once in one field

On exchange, a field is last-writer-wins by stamp. One person's words are
discarded, and the merge says so. Live, that would discard someone's
typing every few seconds while they watch, so **`title` and `body` get a
character-level merge during a session**. Other fields stay
last-writer-wins: a colour, a tag or a layout has no "both at once".

**A whole-value write to `title` or `body` during a session becomes
character operations.** An API call (`setTitle`, `setBody`, `update`),
an undo, a file merge, a checkpoint restore, a Replace and a merge-notice
*Restore* all write a field as a whole value. During a session the writer
turns that value into TEXT operations against the field's current
characters: it keeps the common prefix and suffix of the current text and
the new value, erases the characters between them, and inserts the new
ones in their place. It never sends FIELD for `title` or `body` during a
session. Someone typing outside the replaced range keeps every character;
characters typed inside it at that moment stay next to the new text, as
in *Delete under a typist* below. The rejected alternative let a FIELD
write reset the character sequence under a new stamp. That drops whatever
another peer typed in the same instant, and leaves each peer with
different character ids.

```
 CHAR    { id: [replicaId, counter], after: <char id | START>,
           ch, deleted: false }
         every insert and erase is sent with a tick from STAMP(),
         as a field stamp is

 INSERT  new char with a fresh id, placed after its left neighbour
         as the typist saw it
 ERASE   set deleted: true. The char stays as a TOMBSTONE, so an
         insert that names it as a neighbour still finds its place.
         (Not the DELETE operation above, which removes buckets.)
 ORDER   chars with the same `after` are sorted by id, HIGHER
         counter first, then the greater replicaId as bytes. Then
         read the result depth-first from START.
 counter one more than the highest counter seen in this field,
         derived ids included: the same "outrank what you have
         seen" rule every stamp uses
 CHARACTER one Unicode code point. A caret never sits inside a
         grapheme, so nobody can type between the code points of
         one emoji or one accented letter
```

**Text that existed before the session needs no metadata.** Its characters
get ids that every peer derives in the same way:

```
 DERIVED ID of the character at position p (1, 2, 3 …) of a field
 whose stamp is [tick, r]:
   id     = [ "pre:" + tick + ":" + r, p ]
   after  = the derived id at p − 1, or START for p = 1
```

The derived id fits the `[replicaId, counter]` shape, so ORDER needs no
second case. Every peer holding the same field value with the same stamp
derives the same ids without sending them. Because a new character's
counter is higher than every derived position, a character typed after
position p sorts before the character at p + 1, which is where the typist
put it. Only characters typed during the session carry metadata.

**The stored JSON stays readable.** A save writes the field as a plain
string, as outside a session, so a file exported in the middle of a session
merges normally elsewhere. The stamp it writes is **the same on every
peer**: `[tick, replicaId]` of the LATER of all the field's character
operations. Two peers that have applied the same operations therefore hold
the same value under the same stamp, which is what the derived ids above
need in the next session. The rejected alternative, a fresh stamp from
each saving peer, gives every peer a different stamp for one text.

The per-character data lives in memory for the session only. **It is
compacted only when this browser leaves the session**, never while it
is in it. Then each field's characters become a plain string, the
tombstones are dropped, and the stamp is the one above. The rejected
alternative compacted a field when the last person stopped editing it.
That drops tombstones that are still needed: an insert from a peer whose
operation is late still names one as its neighbour, a peer that is
offline still sends operations that do, and text undo names the
characters it erased. Nothing about characters ever reaches
`board.<uuid>`, a share link or a file. The rejected alternative
was to store character metadata in the document. That would cost the
readable export, which is the reason §6 rejects a CRDT library.

**The size budget.** The text merge is in-house because only two fields
need it, and it must cost little: a budget of 4 KB gzipped for the text
merge, and 10 KB gzipped for the whole live layer (§7.2). Memory per character typed in a session is not
measured yet. Going over the budget is a signal to revisit the design, as
in §7.2.

The edge cases, each with what the person sees:

```
 SAME SPOT       Dana and Sam both type after "pull ".
                 Both inserts name the same left neighbour; ORDER
                 sorts them by id. Each person's next char names
                 their OWN previous char as its neighbour, so each
                 word stays whole: "pull <Dana's><Sam's>" or "pull
                 <Sam's><Dana's>", never letters mixed together. Every
                 peer shows the same one, because ORDER reads only ids.

 DELETE UNDER    Dana deletes a sentence while Sam types inside it.
 A TYPIST        Dana's chars become tombstones; Sam's new chars
                 still find their neighbours among the tombstones.
                 Result: the sentence is gone, and Sam's new words
                 remain where it was. Nobody's NEW work is lost.

 OFFLINE AND     Sam's network drops; Sam keeps typing.
 BACK            Sam's chars wait in memory. On reconnect, Sam's
                 browser sends them, and the other peers send what
                 they typed meanwhile. Both sides merge by the same
                 rules, and the field converges with both texts.
                 If Sam refreshed while offline, the char data is
                 gone and only the plain string is left. The field
                 then merges by stamp, as on exchange: one version
                 wins, and the what-the-merge-replaced notice
                 offers the other back with [ Restore ].
```

The last case is the honest limit of the text merge. Character merge needs
both sides' character data, and that data is deliberately never saved. The
fallback is the exchange merge, which loses one version but never in
silence.

#### Undo with several people

Undo in §9.6 already writes new stamped edits rather than rewinding, so
it needs no second mechanism here. With several people it keeps one
promise: undo must never remove someone else's work. The rules hold
alone too, where a merged file plays the part of another person:

```
 OWN STACK     each person's stack holds only that person's own
               gestures. Others' edits never enter it.
 REVERT        undo writes the old value back as a NEW edit with a
               fresh stamp, as alone (§9.6). It is an ordinary
               operation and is sent to everyone. History is never
               rewound.
 CLEARED       starting or joining a session clears the stack, and
               the merges on joining and on reconnecting never push
               an entry (§9.6).
 STILL YOURS?  a field is reverted only if its stamp is still the
               one this entry installed: the stamp this person's
               gesture wrote, or for a merge the stamp the merge
               left (§9.6). Otherwise it is SKIPPED, and the person
               is told who changed it.
 CREATES       undoing a create skips a bucket that now holds
               someone else's work (§9.6), and names it.
 MOVES         a move is undone by a new move back, with a new
               stamp later than any seen, and only if the bucket's edge is
               still the one this person wrote. Otherwise skipped.
 REDO          the same rules: it applies only where the stamp is
               still the one the undo wrote.
 VIEW FIRST    undo first moves your view to what it reverts (§9.6),
               then applies it.
```

```
 ┌──────────────────────────────────────────────────────────┐
 │ Undid colour on Review. Title not undone: Dana has       │
 │ changed it since.                           [ show it ]  │
 └──────────────────────────────────────────────────────────┘
```

**The test is the stamp, not the value and not the time.** "Is this
still what I wrote" is answered from the current board alone: the field's
stamp is still the one my entry installed. Comparing values was rejected: if
Dana sets the same colour after Sam, or changes it and changes it back,
the value matches, and Sam's undo would overwrite her deliberate edit.
"Did anybody touch it since" would need a history that the design keeps
out on purpose. An entry that
touches several fields reverts the ones that are still yours and names the
ones it skipped, so a partial undo is never presented as a whole one.

The rejected alternative was one shared stack for the whole session. Then
Ctrl+Z would undo whatever the last person did. On a shared board, that
is someone else's edit, made somewhere you are not looking.

**Text undo works on your own characters only.** A text entry is pushed on
blur, as outside a session, and records the characters you inserted and deleted in
that sitting. Undo deletes your inserted characters that still exist, and
puts back the characters you deleted as new inserts in the same place.
Other people's characters in between are untouched. A revive of a
tombstone was rejected: if two people deleted the same word, one person's
undo must not cancel the other person's delete. **After this browser leaves
the session**, the characters are compacted (above) and the entry can no
longer name them. Text undo then falls back to the stamp test: the entry
reverts the whole field only if the field's stamp is still the one your
last character operation made, and is otherwise skipped and named, like
any other field.

**Emptying Trash by any peer empties the matching part of every stack.**
It is sent as one DELETE operation (*What is sent*, above), which removes
the buckets on every copy and adds the entries to `deleted`, so no peer
and no later merge brings them back. On each peer, entries that name those
buckets are dropped, and their owner is told once. This is the rule in
§9.6, applied to several stacks.

**The Empty Trash dialog names other people's work in Trash.** In a
session, a bucket in Trash can hold edits someone made after it was
trashed (*Trash under an editor*, below). Before the hard delete, the
dialog adds one line per person who edited a bucket in Trash during this
session: *"Sam edited 'Review' in Trash during this session."* It also
adds one line per bucket another person moved to Trash during this
session: *"Dana moved 'Spec' to Trash 20 seconds ago."* A bucket trashed
by mistake a moment earlier is the one most likely to be wanted back. The
dialog is the tier-3 one in §9.5; only these lines are added.

#### Conflicts people can see

Live, most conflicts are visible as they happen, so the merge notice is
not raised for each operation. It is raised only for what a person could
not have seen: the snapshot merge on joining or rejoining, the merge
after reconnecting, and a re-sync. What is left are the cases where a person's own action is
overruled while they watch:

```
 TWO MOVES OF    The later stamp wins (MOVE ORDER). The loser
 ONE BUCKET      sees the bucket move to the winner's place, and a
                 toast says "Sam's move of Review to Rejected
                 replaced yours  [ Move it back ]". Moving it back is
                 a new move with a later stamp, so it is sent like
                 any other. The toast never says "after": the order is
                 by stamp, not by time.

 TRASH UNDER     Dana moves a bucket to Trash while Sam edits inside
 AN EDITOR       it. The trash is a move (an edge); Sam's edit is a
                 field. They merge independently, so Sam's edit lands
                 in the bucket in Trash. Sam's open field stays open
                 and a bar says "Dana moved this to Trash. Your edits
                 are kept there. [ Restore it ]".

 NEW WORK UNDER  Sam adds Rule C under Testing while Dana moves
 A TRASHED       Testing to Trash, or unwraps it. Rule C goes with
 BUCKET          Testing. Sam's field is closed, so a toast tells
                 him: "Dana moved Testing to Trash; Rule C went with
                 it.  [ Restore Testing ]". Restoring a bucket, and
                 [ Bring them back ], include every child it holds
                 now, also those added after it was trashed.

 A CYCLE         Dana moves A into B while Sam moves B into A.
                 Each move was legal where it was made. Every copy
                 applies the two in stamp order (MOVE ORDER): the
                 earlier one stays, the later one is skipped, and no
                 bucket becomes unreachable. The person whose move
                 was skipped sees the bucket where the board has it
                 and a notice: "Your move of 'A' was not done: Sam
                 moved 'B' into 'A' at the same moment."
```

```
 EMPTY TRASH     Dana empties Trash while Sam types in a bucket that
 UNDER A TYPIST  is in Trash. When Sam's browser applies the DELETE,
                 it first copies what it is about to remove, then
                 closes Sam's open field and shows a bar: "Dana
                 emptied Trash; 'Review' was deleted. Your last
                 edits are in the download. [ Download it ]". The
                 characters Sam typed after that moment name a bucket
                 that no copy has; they are dropped with the field
                 and counted, not buffered. Every receiver of the
                 DELETE gets the same offer for what it removed, so
                 nobody loses a copy without being told.
```

Toasts from one remote gesture are combined: a person who moved six
buckets causes one toast, never six. The toast and the bar follow the
surface rule in §9.10. A toast is for
something that happened and may need undoing; a bar is for a condition
that is still true, such as editing a bucket that is now in Trash.

#### Security

**Only people with the link can join.** The link carries the session key in
the URL fragment:

```
 https://…/#live=<room>.<key>
                 └─ never sent to any server: a browser does not
                    send the fragment with a request
```

The relay sees only the room name, and the room name is a one-way hash of
the key, so the relay cannot work back to the key. Each connection offer is
encrypted and signed with the key before it reaches the relay. The offer
contains the fingerprint that WebRTC uses to encrypt the channel, so
sealing the offer means the relay cannot put itself in the middle. The
channel that results is encrypted end to end between holders of the link.
The rejected alternative was unsealed offers with the board encrypted a
second time on the channel. That protects the board but leaves the relay
able to impersonate a peer.

```
 THE PRIMITIVES — all in the platform's own crypto library
 key      32 random bytes from a secure random source, base64url
          in the link
 room     base64url( SHA-256( "bt-room" ‖ key ) )
 seal     AES-256-GCM, with a key from HKDF-SHA-256(key, info
          "bt-offer") and a random 96-bit nonce per message. GCM's
          tag is the integrity that "signed" means above. ICE
          candidates are sealed too
 relay    a WebSocket; JSON messages { type: join | offer | answer
          | ice | leave, room, from, to, sealed } and no other field
 STUN     the servers come from one configuration constant
```

Two builds that pick different primitives cannot talk to each other, so
the primitives are part of the requirement, not a choice left to a
builder.

**Opening a session link** is resolved in a fixed order, like a share
link (§9.8, *Booting with a share link*):

```
 1 READ the fragment #live=<room>.<key>, then remove it from the
   address at once, so a bookmark or a refresh never carries it.
 2 KEY ALREADY HELD. A board's view document holds this key (`live`):
   open that board and rejoin, with no question.
 3 RELAY DOWN. Open the board you had, or the first-run board, and
   show a bar: "Can't reach the relay to join the session.
   [ Try again ]". Nothing is written.
 4 JOIN. Get the snapshot (What is sent). Its root uuid decides the
   rest, as a share link's does: a board you do not have opens as a
   new board without asking; a board you have asks the three-option
   question.
 5 FIRST RUN. With nothing in storage, the session's board is the
   first board, and the demo is not created.
 A URL that holds both a board fragment and live=: live= wins, and a
 bar says the board in the link was not opened.
```

**Everything that arrives is untrusted**: a file, a share link, a pasted
text and every live operation. Every string from them is rendered as
text, never as markup. Every incoming document and operation is checked
against the schema (§8.9) before it is applied; one that fails is dropped
and counted in the status bar: *"1 change from Sam was refused."* A live
message is at most 1 MB. A live stamp or edge `tick` more than 1,000,000
above `seen` is refused, so one faulty browser cannot push every later
tick towards the largest exact integer. The limit is a proposal (see the
open questions of *Live co-editing*). **A file or a share link is never
refused for its ticks.** It opens whatever its ticks are.
A tick above
2^53 − 1 is refused, because it cannot be compared exactly. A shared link
is a way in for injected script, and these checks are where it stops.

**Anyone with the link can edit.** The link is the permission, as a share
link is. Forwarding it gives edit access, and there is no way yet to
take that back from one person, except to end the session and start a new
one with a new link. Names are typed by each person and are not checked.

#### Open questions

- **Read-only links.** Whether a session can hand out a link that lets a
  person watch without editing, and how a peer enforces it when every peer
  holds a full copy.
- **Taking access back** from one person without ending the session for
  everyone.
- **Signed operations.** Whether each peer signs its operations, so that
  a receiver can refuse a hard delete or a flood of moves that no person
  made. Until then a hostile peer with the link can empty a board on
  every copy, and the held-delete check above only slows it down.
- **Networks where a direct connection fails.** A TURN relay would carry
  the encrypted channel through a server. The server could not read it,
  but it would still carry the board. Whether that is acceptable under §6
  is not decided.
- **Group size.** The full mesh is not measured: at how many people does
  it slow down, and what replaces it then.
- **Memory per character** typed in a session, before the 4 KB budget is
  tested against real typing.
- **How long "editing" lasts.** The compare runs every 2 s until 10 s
  after the last operation, then every 10 s. The 10 s is a proposal; it is not measured against real sessions.
- **How far a live tick may jump.** A tick more than 1,000,000 above the
  highest one this browser has seen is refused, so one faulty browser
  cannot push every later tick to the largest exact integer. The number
  is a proposal, not a measured value. Whether to refuse or to accept and
  warn is not decided.
- **Who runs the relay,** and how a team can point the page at its own.
- **Agents in a session.** Whether an agent driving `window.BT` in its own
  browser joins as a peer with its own presence.
- **A skipped move in a file merge (owner to confirm).** A file keeps
  one edge per bucket, so when a bucket's only known edge is skipped
  there is no earlier place to return it to. This document puts it at the
  top level of the primary root with a notice. The other choice keeps each
  bucket's previous edge in the document, which makes every board larger
  and lands on the share-link budget (§7.2).
- **A re-key against a concurrent move.** With one stamp per edge, a
  re-key of a sibling can replace someone's concurrent move of that
  sibling. This document accepts that and names it in the notice. The
  open point is whether a re-key should carry a lower rank than a move.
- **Who is named in a skipped-move notice** when more than one other
  person's move caused the skip: this document names the one whose move
  stays and is earliest in the order.
- **A delete against an offline restore (owner to confirm).** This
  document takes *a delete always wins* (above): every id in `deleted`
  is dropped wherever it sits, the merge is associative, and an offline
  restore loses with the *[ Download them ]* notice. The other choice
  keeps an offline restore. Its rule would be: in the edge merge, a
  `deleted` entry counts as one more edge `(parent = trash, rank)`; the
  bucket is dropped when that edge is later, by stamp, than every real
  edge, wherever the real edge sits, and kept when a real edge outranks
  it. That still stops an old copy from bringing an emptied bucket back,
  but three copies merged in two orders can give two boards. The
  property test would then leave that case out, and a merge would raise
  a notice when a restored bucket comes back without fields that were
  merged into it earlier.

---

## 11 · The API

`window.BT` is a designed public surface. The product's claim is that
agents are a first-class audience, so the contract is documented here
rather than living only inside the implementation.

**Universal rules.** Any `id` or `parentId` argument is resolved,
accepting a full uuid, a unique tail, a unique prefix, or `'root'`,
`null`, `0` for the primary root. An unresolvable or ambiguous id throws
`No such node: <arg> (<context>)`. `exists`, `get` and `resolveId` are
the only id-taking members that never throw. An `ids` argument takes one
id or an array, and a verb applied to an array is one undo entry, as the
same gesture in the interface is. Everything returned is a deep copy.

**In a follower tab** (§10, *Within one origin, one window writes at a
time*), `window.BT` keeps the same signatures. A write is sent to the
writer as an intent. A member that returns a new id (`create`,
`duplicate`, `paste`, `importJSON`, `createTag`, `addMeaning` and the
rest) mints the ids itself and sends them in the intent; the writer
accepts them unless they collide, which with UUIDv7 does not happen by
accident, so the id is returned at once and is the real one. Reads
answer from the last state the writer broadcast, so a read straight
after a write can be stale; `saveNow()` in a follower resolves after the
writer has applied every intent sent before it, saved, and broadcast
the result. A write the writer refuses rejects that promise with the
writer's error.

```
 IDENTITY   version · ROOT_ID · VIEWS · uuid7() · shortId(id) ·
            resolveId(id) → id or null · createdAt(id) → Date
 READ       getState() · get(id) · exists(id) · parent(id) · depth(id) ·
            count(root = 'main-board-content') · children(id) ·
            descendants(id, from, to) · ancestors(id, from, to) ·
            path(id) · resolve(id) → {node, parent, root} ·
            find(query, {fields}) · outline(id, maxBody) ·
            stats(root = 'main-board-content') →
              {buckets, maxDepth, byColor: {meaningId: n}, byTag: {id: n}} ·
            validate() → {ok, errors: [{code, id?, message}]} · help()
 WRITE      create({title, body, render, parentId, index}) → id ·
            update(id, {title, body, tags, render}) · setTitle(id, s) ·
            setBody(id, s) · color(ids, meaningId | null) · tag(ids, tagId) ·
            untag(ids, tagId) · setTags(ids, tagIds) ·
            setText(ids, 'none'|'clamped'|'full') ·
            setAllText(state)                 the toolbar verb, §9.1 ·
            tint(ids, on) · remove(ids) · unwrap(id) · archive(ids) ·
            restore(id, {withChildren = true}) · duplicate(ids) → ids ·
            customColor(ids, hex, {use?})    Custom…: sets a try (a meaning
                                     with no name yet) or, with `use`, the
                                     chosen saved meaning ·
            clear(root = 'main-board-content') ·
            emptyTrash({dryRun = false}) →
              {removed: ids, othersWork: [{id, who, what}]}
 MOVE       move(ids, parentId, index?) → [{id, parent, index}] ·
            reorder(id, index)               within its own parent ·
            detach(id)          to the end of the primary root's top
                                level · sortChildren(id, key, dir,
                                {deep = false})
 ROOTS      roots() → {main, trash, archive} ids · rootOf(id) → root key
 IO         exportNode(id) · importJSON(json, parentId?, index?,
              {onCollision: 'copy' | 'skip' = 'copy'}) → ids ·
            mergeJSON(json) → {replaced: [...]} ·
            lastImport → {ids, regenerated, at} or null ·
            setState(doc) · toJSON(pretty?, {archive, trash})
 HISTORY    undo() · redo() · cut(ids) · copy(ids) ·
            paste(parentId?, index?) → ids
 VIEW       select(ids, {mode: 'replace'|'toggle'|'range'}) ·
            selected() · collapse(id, views) · expand(id, views) ·
            toggleCollapse(id, views) · collapseAll · expandAll ·
            isCollapsed(id, view) · setLayout(ids, 'row'|'column') ·
            getLayout(id) · toggleLayout(id) · setZoom · zoomBy · pan ·
            resetView · fitView · scope(id | null, panelId?) ·
            setDensity('comfortable'|'compact'|'titles', panelId?) ·
            zoomPanel(panelId | null) ·
            dropTargetAt(x, y, excludeId?)
            The camera calls and scope act on the target canvas unless
            a panelId is given.
 TAGS       tags() · createTag({label, parent?, color?}) → id ·
            renameTag(id, label) · reparentTag(id, parent) ·
            setTagColor(id, hex | null) ·
            deleteTag(id, {then: 'remove'|'remap', to?,
                           children: 'promote'|'delete'}) ·
            tagUsage(id) → {buckets, boards}
 MEANINGS   meanings() · addMeaning({name?, icon?}) → id ·
            renameMeaning(id, name) · setMeaningIcon(id, icon) ·
            nameTries(ids: [{id, name}], merge?: {keep, ids}) ·
            deleteMeaning(id, {then: 'clear'|'move', to?}) ·
            colorUsage(id) → {buckets}
 PALETTES   palettes() · activePalette() · setActivePalette(id) ·
            createPalette(name) → id · renamePalette(id, name) ·
            duplicatePalette(id) → id · deletePalette(id) ·
            setColour(paletteId, meaningId, hex | null)
 FILTER     getFilter() · setFilter(query) · clearFilter() ·
            matches() → ids · selectMatches({add = false})
 CHECKPOINTS checkpoints() → [{n, name, at, buckets, bytes, cause?}] ·
            snapshot(name?) → n · renameCheckpoint(n, name) ·
            restoreCheckpoint(n, {snapshotFirst = true}) ·
            deleteCheckpoint(n)
 SHARE      shareLink({collapse, density, filter, scope, camera,
                       archive, trash}) → {url, bytes, fits} ·
            exportFile({archive, trash, pretty}) → string; toJSON is
              an alias with the same result
 LIVE       live.start() → link ·
            live.join(link, {name, onExisting: 'merge'|'separate'|
                             'replace'}) · onExisting answers the
              first-join question; without it the dialog is shown ·
            live.leave() · live.status() →
              'off'|'starting'|'joining'|'in'|'relay-down' ·
            live.peers() → [{name, replicaId, connected}]
 LAYOUT     panelLayout() · setPanelLayout(tree) ·
            openPanel(kind, {beside?}) → panelId · closePanel(panelId) ·
            namedLayouts() · saveLayout(name) · applyLayout(name) ·
            layoutUndo() · layoutRedo() ·
            setBoardLayoutOverride(on)   the per-board layout box
 KEYS       bindings() → [{action, chord}] ·
            bind(action, chord | null)   null = unassigned ·
            resetBindings()
 BOARDS     boards() · currentBoard() ·
            openBoard(json | id, {onExisting: 'merge'|'separate'|
                                  'replace'}) ·
            createBoard({title = 'Untitled board'}) → id ·
            renameBoard(id, title) · duplicateBoard(id) → id ·
            loadDemo() → id · deleteBoard(id)
 EVENTS     onChange(fn) → unsubscribe. fn receives
            {kind, ids, source: 'local'|'live'|'merge'|'undo'}.
            One kind per verb: create · update · remove · cut · unwrap ·
            archive · restore · move · reorder · sort · duplicate ·
            import · merge · replace · restoreCheckpoint · setState ·
            clear · emptyTrash · color · tag · text · tint · layout ·
            select · undo · redo · board · palette · tagDef · filter ·
            panelLayout · live · collapse · scope · camera · density ·
            checkpoint · bindings. A throwing listener is caught and
            logged so it cannot break a mutation.
 TEST SEAM  saveNow() → a promise that resolves after the write ·
            settleRaster() → a promise that resolves after layout and
            the clamp pass have run
```

**Argument validation throws rather than degrading.** Every call that
takes a value, `setLayout`, `sortChildren` and the zoom calls included,
throws on an unknown or non-numeric argument instead of producing a
broken result.

`create` with `parentId` **absent** targets the current selection, or
the primary root when nothing is selected; with `parentId` **present**
it is resolved, so an explicit `null` means the root. Creating, moving
or importing into a collapsed bucket expands it, or the thing you just
made lands inside a folded card and appears to have vanished.

`emptyTrash()` returns what it removed and, in `othersWork`, the same
lines the dialog shows about other people's work in Trash (§10, *The
Empty Trash dialog*). With `{dryRun: true}` it removes nothing and
returns the same answer, so an agent can read the warnings first.
`emptyTrash` purges the emptied ids from the collapse sets and the
selection in this browser's view document. `remove` purges nothing: a
bucket in Trash keeps its folds, so restoring it brings them back. Text
state needs no purge: it is `render.text` on the node itself.
Every `index` argument clamps rather than validating: an index out of
range appends, and a fraction floors.

`setState(doc)` validates `doc`, then applies it as a Replace (§9.8):
stamped edits, the buckets `doc` lacks move to Trash, and an id in
either `deleted` list is skipped and counted. If `doc`'s
root id differs from the current board, it throws `setState: different
board, use openBoard`. It is one undo entry. An overwrite with the
document's old stamps was rejected: every other whole-board write is
edits, and one exception would break the merge.

**`help()` returns the contract as text**: every member of this section
with its signature, one line on what it does, what it returns and when it
throws. It is generated from the same table the members are registered
from, so it cannot go stale. It ends with the `outline()` format below
and three short examples: read the tree, move a bucket, merge a file.
Criterion 4 (§3) is measured against it.

**`outline(id, maxBody)` is the agent's rendering of the tree**, and its
format is part of the contract rather than a debug convenience. It
defaults to the primary root and to 40 characters of body.

```
 [19ff03] Q3 Rules
   - [a68abe] Rejected  — Rules that were considered and…
     - [3f9c11] Needs example  — Rejected until someone…
     - [77aa02] No rationale
   - [55ee19] Accepted

 two spaces per level · "- " on every line below the root ·
 [short] then the title · "  — " then the body, whitespace
 collapsed to single spaces and truncated to maxBody with an
 ellipsis · the body and its dash are omitted entirely when
 the body is empty
```

Indentation is the only structural signal, so the two-space step and the
omission rule are load-bearing: a body that wrapped, or a dash present
with nothing after it, would make depth unparseable. This is the text
half of the product's claim that neither rendering is a translation of
the other.

**The rendered tree is part of the contract.** Cards carry `data-id`,
`data-short`, `data-depth` and `data-layout`; every children area
carries `data-parent`; the root element carries `data-board`. Together
they make structure readable without evaluating anything. A short id
beginning with a digit must be quoted in a CSS attribute selector.

> Platform constraint: the view is an inspectable tree that an outside
> process can query without the application's cooperation, which is what
> makes annotating it worth doing at all.
> Elsewhere: the attributes disappear, and the requirement behind them
> does not — **an agent must be able to read the structure without
> evaluating anything and without scraping pixels.** On a platform with
> an accessibility tree, that tree carries the same facts; on one
> with neither, `outline()` is the whole answer and carries more weight.

`dropTargetAt` answers "what would a drop here do" through the same code
path a live drag uses, so an agent can aim before it acts.

---

## 12 · Open questions

- **Accessibility beyond colour.** Focus rings, ARIA roles on the
  outline — it is a tree widget and `role="tree"` is a real expectation
  — and reduced motion. Colour is already never the only signal.
- **Touch and mobile.** The tabbed fallback below 640px answers part of
  it. Gestures are not designed, and the ribbon reveal on a compacted
  card depends on hover, which has no touch equivalent.
- **Internationalisation.**
- **The merge conflict surface** beyond showing what was discarded.
- **Render cost at scale.** Unmeasured at 500 buckets with autosave
  running.
- **Merge metadata overhead**, which must be measured before the format
  ships, because it lands directly on the share-link budget.
- **Live co-editing** has its own open questions, listed at the end of
  its section in §10.

### Open questions (colour round)

The owner decided the other colour questions on the review call of 2026-12-15. They are rules above.
Two items stay open.

1. **Notices.** Where a notice appears and what it says. This is settled later, in a deep dive on
   notices and notifications.
2. **The board after Save.** The flow is agreed. The screen layout is refined later.

---

## Appendix A · Provenance

**An implementor may ignore this appendix entirely.** Nothing in it is a
requirement. It records the design reasons behind certain requirements.
It is kept because a requirement whose reason is lost is a requirement
someone eventually optimises away.

### A.1 · Why an emulated renderer was rejected

Measured against jsdom 30.0.1, and the reason the testing tiers are
shaped as they are.

```
 classic <script>          loaded
 <script type="module">    NOT loaded — a module build cannot boot
 scrollHeight              0        no layout engine
 clientHeight              0        no layout engine
```

With both measurements zero, the clamp check `scrollHeight >
clientHeight + 1` evaluates as `0 > 1` — always false. The clamp is
therefore never applied under emulation, so a test of the clamp control
is **structurally invisible** to the suite written to protect it. The
assertion runs, passes, and proves nothing.

Fit fails the same way from the other direction: it does nothing when
the canvas measures zero, so that is the only branch a test can reach.
And two pages in one context cannot be expressed at all, so nothing
about concurrent editing is testable.

The general lesson, which is a requirement and lives in *Testing*: a
test that cannot come out differently is not a test. This appendix is
the evidence for it.

### A.2 · Behaviours whose reason is a stylesheet

- **Child combinators for card-scoped rules.** Buckets nest, so a
  descendant selector reaches into every card inside a card. The
  requirement is the four acceptance statements in *The card*; this is
  why they are stated at all.
- **The drop indicator's form** — for example a 3px accent bar inserted
  into the real container, plus a dashed accent border on that container.
  These values are examples, not requirements. The
  requirement is that a drop's landing place is shown before release;
  the thickness is not.
- **The canvas gutter** — the 64px padding is functional. The canvas is
  shrink-to-fit, so without it a full board offers no background to drop
  onto and a card can never return to the top level. The requirement is
  the reachability, not the number.
