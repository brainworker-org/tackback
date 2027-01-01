# Changelog

All notable changes to `@brainworker/tackback` are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/), and the project uses [SemVer](https://semver.org/)
(pre-1.0: the public **JavaScript** API may still change before 1.0).

## [Unreleased]

Extension points for a host that puts its own content into Tackback's Pane, for example a proposed
rewrite with buttons to apply or dismiss it. Every new option is off unless you pass it.

### Added

- `panel.openAnchor(anchor, position)` opens an indexed block or range from host code.
- `anchorLabel`, `badgeText` and `commentLabel` let the host label anchors, badges and comments.
- `mountPaneExtension(container, { anchor, getComments })` adds host content to the Pane, with an
  optional cleanup function.
- `altEnter` lets Alt/Option+Enter commit, next to Cmd/Ctrl+Enter.
- `awaitReply(anchor)` can mark a thread as one that expects no reply.
- `documentBarPopup` and `documentSnapshot` make the DocumentBar open the floating Pane.
- `core.updateComment(id, { anchor })` is now a typed, validated way to re-anchor a comment.

### Changed

- Right-clicking a block or phrase that already has a thread opens that thread. It used to open an
  empty composer.
- An `author` object with a `name` is displayed by that name. `id` remains the identity.
- Cmd/Ctrl+Enter no longer commits while an input method is still composing.
- `updateComment` throws `INVALID_ANCHOR` for a malformed `anchor` in the patch instead of storing it.

## [0.9.11] — 2026-08-16

**Zoom was never part of how a badge worked out where to sit, and the answer to "which viewport?"
differed in three places.** Now there is one calculation, and it holds while you pinch. Nothing moved:
every badge lands exactly where it did before.

### Fixed

- **Badges stay where they belong while you pinch to zoom.** Every visual-viewport event — and a pinch
  emits a stream of them — used to reach `recalculateAnchors()`, which removed every badge and mark on
  the page and built them again. A pinch changes no layout: the boxes are where they were, and the
  browser carries absolutely positioned overlays along with the content they sit in. Measured on a
  phone, one gesture cost 65 rebuild cycles and moved the badge-to-anchor offset by zero pixels. The
  work is gone; the position it produced is unchanged.

  The document bar still listens, and that difference is the point: it is `position: fixed`, so a pinch
  does not carry it, and a software keyboard shrinks the visual viewport underneath it. It needs
  telling. Anchors do not.

- **A badge that sits past the right edge no longer asks the page to redraw itself.** Overflowing is
  allowed — an anchor near the edge of a narrow screen is a real place for a badge to be. What was not
  allowed is what came next: the overflow changed the layer's box, the box woke the observer, and the
  observer rebuilt the badge that caused it.

### Changed

- **Every badge's position now comes from one calculation.** A block or range badge was placed from the
  difference of two client rects; a region badge from a normalized rect scaled against its surface.
  Same property names, different frames of reference, and nothing in the code said which was which.
  Both now go through the same two steps — which corner of the anchor the badge hangs from, and whose
  coordinate space the answer is in — and a frame of reference travels with the numbers, so resolving a
  point against an origin measured against something else raises instead of quietly landing 100px off.
  **No badge moves**: the numbers are pinned by a characterization test taken from 0.9.10.

- **`REQ-109` says what it always meant about region overlays.** The clause required every anchor visual
  to be a child of the overlay root, which a region's box and badge have never been — they are children
  of the surface they are bound to, because a surface may carry its own scale and coordinate system (a
  PDF page) and the annotation has to follow it. The specification was the part that was wrong. It now
  describes the three kinds separately, by which element owns the coordinate space, and a mark is
  correctly no longer described as an overlay at all: it is a class on the host's own element, or a CSS
  highlight, which is not a node.

### Tests

461, from 450. New: the placement characterization, the two judgment conditions REQ-109 actually
states, and a properties ledger — `test/PROPERTIES.md` — that names, for each behaviour this library
is expected to hold, the test that would notice if it stopped. One row in it is marked unheld, with
the reason, rather than left to look covered.

## [0.9.10] — 2026-08-12

**Two of these you can see; the rest are things that were already written down and not quite true.**
Nothing renamed, nothing removed, no new options.

### Fixed

- **A comment on a phrase that crossed an emoji was never sent, and never said so.** The quote a range
  anchor stores keeps a little text either side of the selection to tell repeated phrases apart, and it
  cut that text by character count — which is not the same as by character. A cut landing in the middle
  of an emoji kept half of one, and half a character is something a strict UTF-8 encoder at the other
  end of a send refuses. Locally nothing complained: the JSON was well-formed, the send simply did not
  happen. Eight comments on one page were sitting in a browser nobody could see them from.

  Every edge of a selector is now rounded to a whole character, and the rounding **shrinks** — a quote
  never grows to cover something you did not select. Text without emoji is byte for byte what it was.
  Comments already stored this way still resolve: the quote no longer matches, and the stored offsets
  take over.

- **A stored document that cannot be read no longer stops the page.** `Tackback.mount()` used to throw
  when the default adapter found something unparseable under its key — no instance, no marks, no error
  event to react to, from one corrupt value. It now does what it always said it did: reports
  `STORAGE_LOAD_FAILED` on the `error` event and starts with an empty document.

  The unreadable bytes are **kept**. They are moved to `tackback:broken:<document>:<when>` before the
  report, so "cannot be read" does not also mean "gone" and the next save does not write over the only
  copy. Three are kept per document, oldest dropped first; one document's trouble never evicts
  another's; a new record always sorts after the ones already kept — including past the tenth in one
  millisecond, where a plain decimal suffix would have sorted `-10` before `-2` and thrown the newest
  away — so two landing in the same instant neither overwrite each other nor push the newer one out; and
  the copy is written before anything is evicted, so storage refusing the write (a quota, typically)
  costs you the new record rather than an old one. Whatever the adapter threw is reported as `STORAGE_LOAD_FAILED`
  with the original as `cause` — an adapter's own choice of code does not become a route this library
  says is impossible. Nothing about this is a promise to build on: it is what the default adapter does
  with a record it cannot parse, and the contract remains the error event.

- **The document bar and the panel no longer crowd each other on a narrow window.** Two things were
  wrong. The panel is shrink-to-fit and one of its children is a sentence, so its width was the length
  of that sentence — about 400px where its buttons need 200 — and the bar reserves the panel's measured
  width, so half the bottom of a narrow window was reserved for a hint. The hint now wraps and the
  panel is capped: measured, 424px to 224px, and the bar keeps its place beside the panel down to a
  viewport ~200px narrower than before.

  The second is that the reservation is a MEASUREMENT, and it was only ever taken on a window resize or
  a scroll. A label switching language, a count reaching two digits, a webfont arriving after mount —
  each changes the panel's width with no resize and no scroll, and the bar kept the right edge it had
  computed for a panel that no longer existed. The panel's own box is watched now.

- **The unread mark's ink is now black on a light screen too.** It followed the base before — white on
  light, black on dark — and white was the weaker half of that pair everywhere: 2.7:1 against the light
  orange where black reads 7.7:1.

- **A display that cannot say what is visible is reported as an adapter failure, always.** If the
  display's own error was a `TackbackError` — an anchor in what it returned that this build cannot use —
  that code was passed through, so `INVALID_ANCHOR` could arrive on the `error` event. That code means
  "the anchor **you** gave me is unusable" and nobody had given anything. It is `ADAPTER_FAILED` now,
  with the display's error kept as `cause`, which is what the same failure already looked like when you
  asked for `visibleThreads()` directly.

### Changed

- **Each palette now has its own unread fill.** The mark used to be the same orange under every
  palette, which put it close to one of the speaker colours in some of them. The fill is chosen per
  palette and per light/dark base now; the default palette keeps the orange it has always had. **The
  pulse is unchanged and shared** — two seconds, everywhere, and still absent for a reader who has asked
  their system for less movement. `--tb-unread` remains a token: your override still wins.

- **Four statements in `## Errors` and `## What an import may not do` now match the code.** These were
  written in 0.9.9 and describe behaviour that has not changed — the sentences were wrong, not the
  library:
  - `ADAPTER_FAILED` is also emitted for a storage adapter offering half the reading-progress pair.
  - `IMPORT_ENTRY_DROPPED` is one per **fault**, not per entry (a refused utterance takes its replies
    with it, and they are counted in `dropped` without being blamed), and it happens on a `replace`
    that goes through as well as on a `merge` and a restore.
  - A `replace` refused whole reports **once**, as `IMPORT_REPLACE_REJECTED`; its result is zeros apart
    from `dropped`, which is not zero and is the useful part.
  - Refusals have **three** kinds, not two: `tombstone` joins `identity` and `anchor`, and a `replace`
    carrying only buried rows goes through rather than failing.
- Two rules in the refusal table are stated more exactly: R1 is about not being an object, and R11
  covers a reply claiming the id of an utterance as well as of another reply.

### Tests

- 436, from 410. The new ones fix what the four statements above say, the set-aside behaviour, the
  selector rounding, the per-palette fill, and — for the first time — **the gesture that opens a pane on
  plain prose**: it happens on the right button's release, not on `contextmenu`, and that decision had
  been checked only by hand.

## [0.9.9] — 2026-08-11

**Almost everything in this release is a rename or a removal**, and nothing was added. Two changes are
visible without reading any code: the document bar has lost its cancel button, and the Pane's Japanese
cancel now reads 閉じる. Both are described below.

Past those two: if you have never written CSS against Tackback's classes, never overridden a token, and
never called `setAnchorAttention`, there is nothing here for you to do.

If you have, the tables below are the whole of it.

### Removed

`setAnchorAttention()`, `hasAttention()`, the `attention:change` event, the `--tb-attention` token and
the `.tb-attn` class are gone.

Attention was a flag with no meaning of its own: you raised it, Tackback painted the anchor orange, and
what it meant was yours. In practice it meant one thing — unread — and since 0.9.7 unread has a real
mechanism that answers to reading. Keeping both left two marks, two colours, and only one of them
cleared by looking at the thread.

**If you were using attention to mean unread**, you can delete your wiring: `unreadCount`,
`unreadThreads` and `unread:change` already track and paint it, and the mark clears when the reader
actually reads. **If you were using it to mean something else**, you now need your own class and your
own colour — Tackback no longer offers a general-purpose "look at this" tint.

The document bar's cancel button is gone.

It only ever cleared the draft. The bar does not close — nothing closes it, and committing never
dismissed it either — so the whole effect of pressing it was to throw away what had been typed, under a
word that does not offer to. A button that does almost nothing is not worth the place it takes.

**The Pane keeps its close button.** A Pane really does close, and that is what the button is for.

### Renamed — API and settings

| Before | After |
|---|---|
| `panel.toggleDocumentLane()` | `panel.toggleDocumentBar()` |
| `controls.docLane` | `controls.docBar` |

### Renamed — CSS tokens

| Before | After |
|---|---|
| `--tb-pin-bg` / `--tb-pin-fg` | `--tb-badge-bg` / `--tb-badge-fg` |
| `--tb-popup-bg` / `--tb-popup-fg` | `--tb-pane-bg` / `--tb-pane-fg` |
| `--tb-lane-left` / `--tb-lane-right` / `--tb-lane-lift` | `--tb-docbar-left` / `--tb-docbar-right` / `--tb-docbar-lift` |
| `--tb-panel-reserve` | `--tb-console-reserve` |
| `--tb-attention` | *removed* |

### Renamed — CSS classes

| Before | After |
|---|---|
| `.tb-pin` | `.tb-badge.tb-floating` |
| `.tb-popup` | `.tb-pane` |
| `.tb-existing` | `.tb-timeline` |
| `.tb-panel` | `.tb-console` |
| `.tb-lane` | `.tb-docbar` |
| `.tb-lane-head` / `-title` / `-count` / `-body` / `-composer` | `.tb-docbar-head` / `-title` / `-count` / `-body` / `-composer` |
| `.tb-anchor` | `.tb-pane-label` |
| `.tb-mark` | `.tb-commentable` |
| `.tb-open` | `.tb-docbar-open` |
| `.tb-count` / `.tb-hint` | `.tb-console-count` / `.tb-console-hint` |
| `.tb-attn` | *removed* |

`.tb-pin` is the one that is not a straight substitution. Region anchors and text anchors were doing
the same job under two names; there is now one badge, and `.tb-floating` says which of them sits on a
picture. **A rule you wrote for `.tb-pin` becomes a rule for `.tb-badge.tb-floating`** — dropping the
`.tb-floating` half would reach every badge on the page.

### Renamed — root signals and message keys

| Before | After |
|---|---|
| `tb-popup-open` (on the root element) | `tb-pane-open` |
| `tb-lane-stacked` (on the root element) | `tb-docbar-stacked` |
| `popup.placeholder` / `.save` / `.cancel` / `.emojiOnly` / `.send` / `.pending` | `pane.*` |
| `panel.docLane` | `panel.docBar` |

**If you override message strings, check your keys.** An override under an old key is not an error —
it simply stops applying, and the built-in English comes back.

### Not renamed

Listed because "everything moved" is the wrong impression to leave:

| Unchanged | |
|---|---|
| `@brainworker/tackback/panel` | the npm subpath. Your imports are fine. |
| `attachPanel()` | so is your call. |
| `panel.*` message keys other than `docLane` | they belong to `attachPanel`, which kept its name |
| `surfaceId`, `regionSurfaces`, `[data-tb-surface]` | the coordinate system |
| `[data-tb-anchor]`, `[data-tb-section]` | attributes on your own elements |
| `--tb-mark-bg`, `--tb-mark-outline` | they still paint what can be commented on |
| `toggleMarks()` | the method kept its name; only the class it dresses moved |
| `.tb-badge`, `.tb-region`, `.tb-unread`, `.tb-orphan`, `.tb-sec` | already said what they meant |

### Fixed

- **Turning the marks off no longer takes the page with them.** Comment on a paragraph, press
  **Toggle marks**, and 0.9.8 hid the paragraph — not the badge on it, the paragraph itself.

  `tb-mark` — `.tb-commentable` as of this release — is a class the panel puts on **your** element, to
  tint it and outline it as somewhere a comment can go. 0.9.8 added it to the list of things
  `toggleMarks()` hides, and hiding an element wearing it hides the host's own content. Only what the
  panel drew is hidden now — the badges and the boxes over an area — and what it borrowed is undressed
  instead: the tint and the outline come off, the paragraph stays.

  The distinction is now the rule rather than a list: a class the panel **owns** may be hidden, a class
  it **borrowed** may only be undressed, and the set of hidden things is fixed exactly, so adding a
  fourth asks the question again instead of passing quietly.

  The rename in this release closes the same gap in the vocabulary: the class is called
  `.tb-commentable` because that is what it marks, and `toggleMarks()` covers more than it.

### Changed

- The Pane's cancel button reads **閉じる** in Japanese, not 取消. It closes the Pane; an empty
  composer was never a composition to undo.
- Errors and import validation are now **written down** in the README, as `## Errors` and
  `## What an import may not do`. Nothing about either changed — they had simply never been stated,
  so the only way to learn them was to read the source or to be surprised. The import rules are given
  as conditions rather than prose, because a validation contract you cannot check your envelope
  against is not much of one.
- Three of those statements had no test and now do: that `allowPartial` does not reach an identity
  fault, that a tombstone is honoured in both `merge` and `replace`, and that a refused entry does not
  consume its id.

## [0.9.8] — 2026-08-11

The version 0.9.7 said it was. Reading clears the mark — and writing never puts one up.

### Fixed
- **What you wrote is no longer new to you.** Type a comment into a document lane you have folded
  away, or send one from a Pane that closes as it commits, and 0.9.7 marked the thread as holding
  something you had not read. It was the thing you had just written.

  The rule is unchanged: unread is an utterance whose arrival number is above how far its thread has
  been read. What was wrong is that *everything* took an arrival number, so writing something
  registered as it reaching you. **An utterance handed in through this instance's own input path now
  takes no arrival number at all** — not one that is then marked read, none. Writing is not arriving.

  Taking no number is what makes the other half hold: a thread's reading is a single number, so
  "mine is read" could only have been said by moving that number up past everything below it,
  including an answer you never opened. Nothing is moved, so nothing is swallowed.

  **What this means for callers.** `addComment` / `addReply` are the local input path, so content
  injected through them is never unread. An integration relaying utterances from its own transport
  should import them — which is what a real one already does.

  **A stated cost.** Something the same person wrote on another device arrives like anyone else's and
  is new. Telling that apart needs accounts and stored profiles; that is not in this version.

### Changed
- **Unread is drawn as a fill that breathes, not a ring.** A badge holding something unread is filled
  in `--tb-unread` and pulses on a two-second cycle. Reading it takes the fill away and the badge goes
  back to the colour of whoever spoke last. The default value of `--tb-unread` moves with it — orange
  rather than blue, and lighter on a dark base. Override the token as before if you want your own.

  A reader whose system asks for reduced motion gets the fill without the movement. The mark stays; it
  is the movement that goes.
- **The document lane's count is a badge like any other.** It now carries the colour of whoever spoke
  last, the same as every other badge. It was the one mark that did not, which made "read is the
  speaker's colour" a rule with an exception nothing explained.
- **Hiding the marks hides the areas too.** `toggleMarks()` already hid badges and region boxes; it
  now also hides the outline on commentable blocks and the highlight on a quoted phrase, because an
  outline with no badge on it is the part that makes a page hard to read. **It does not change what is
  unread** — the state goes on being kept while it is out of sight, and turning marks back on shows
  whatever arrived meanwhile.

### Known issues
- **Turning the marks off hides commented paragraphs.** `toggleMarks()` hides elements carrying
  `tb-mark`, which is a class the panel puts on the host's own content — so a paragraph you have
  commented on disappears along with its badge. Fixed in the next version; until then, turning the
  marks back on restores it, and nothing is lost.

### Known limitations
- **Attention and unread now draw on the same channel.** Both are fills, so an anchor carrying both
  shows the unread one. Attention is on its way out and this is the version in between; nothing was
  built to arbitrate it.
- **The document thread's unread is not surfaced by any built-in UI beyond the lane.** The count is
  available from the core (`unreadCount('document')`), so an integration can show it wherever it
  likes; the panel does not add a place for it.
- Everything 0.9.7 listed under this heading still applies.

### Compatibility
- **0.9.7 stays on the registry and this version supersedes it.** If you are on 0.9.7, the fix above
  is the reason to move.
- If you were overriding `--tb-unread` to get an orange fill, you can stop — that is the default now.

## [0.9.7] — 2026-08-10

### Added
- **Unread — where there is something new, and a mark that goes when it is read.** Marking an anchor
  was only ever half of it: nothing could decide when to clear the mark, so it said "everything",
  forever, which carries no information at all. Tackback now tracks what has reached this reader and
  how far they have got, derives the rest, and paints it.

  ```js
  tb.unreadCount('block:intro');   // → utterances in that thread this reader has not seen
  tb.unreadThreads();              // → [{ threadKey, count }]
  tb.on('unread:change', ({ threads }) => …);   // the whole picture, whenever it changes
  ```

  **New means new here.** Utterances are numbered in the order they reach this environment;
  `createdAt` is never consulted. Something written a year ago and arriving now is new to this reader,
  which is the only sense of new a reader can act on. An edit is not an arrival, the same utterance
  arriving again is not an arrival, and a reply is.

  **Read means it was on screen** — in an open Pane or the expanded document lane, which is the same
  single question every thread host already answers. It does not mean a person read it, and it does
  not consult the viewport or your CSS.

  The panel draws it as a **ring** (`tb-unread`, `--tb-unread`) on the anchor, and on the lane's count
  for the document thread. Attention fills, unread outlines: an anchor that is both wears both.

- **`registerThreadVisibility(provider)` is documented as public.** It was already exported and typed;
  the guide now shows the provider shape, the replacement rule and the withdrawal function, so a
  display other than the built-in panel can answer.

### Changed
- **A readOnly mount now writes to storage.** `readOnly` means the document does not change, not that
  the reader leaves no trace — and a reader who cannot comment is exactly who unread is for. Their
  progress is written through the adapter you supplied. An adapter assuming "readOnly means no save"
  has that assumption broken in this version.
- **The storage adapter gains an optional second record.** What a reader has got to is saved through
  `loadProgress` / `saveProgress`, never folded into the document write. That separation is the
  guarantee rather than a tidiness choice: an instance that has only read cannot write a comment, so
  it can never undo what another one wrote — which a single combined write made possible, silently,
  whenever the same document was open twice. The two are also written INDEPENDENTLY, on a channel each:
  neither failing stops the other being attempted, neither being slow (or never answering) holds the
  other up, and each stays pending until its own write lands. Within a record the writes stay serial,
  so an older snapshot can never land on top of a newer one. An adapter
  supplying neither method (or only one, which is reported and counts as neither) keeps nothing
  between mounts: whatever is already stored becomes the baseline this reader is taken to have seen.
  Its comments are never at risk either way. The built-in adapters implement both, keeping progress
  under its own key.
- **Restoring asks four questions, in order.** Is there a document; can its own shape be read; can
  this adapter reach a progress record; and only then, what does the record say. Each is asked only
  when the one before leaves the question open, so nothing waits on an answer it was never going to
  use. A document declares its shape with `keepsProgress`, present only when the adapter can actually
  keep a record — so one written where progress cannot be kept is not mistaken for one whose write
  failed. Absent is its only other value, and a value nobody recognises means the shape itself cannot
  be read: reported, and the record not believed.

  **Exactly one outcome counts as read without a record saying so**: a document whose surviving shape
  declares none. Declared and missing, present and unreadable, out of reach — all leave everything to be looked
  at again. Unknown is never turned into already-read, because a mark that should be there and is not
  is the failure this version exists to remove. An `error` names the cases that are actually broken —
  a document shape that cannot be read, a record that cannot be read, half a progress pair — and stays
  quiet about the two that are merely uncertain: a declared record that has not landed yet, and an
  adapter with no progress pair at all. The declaration says how what is
  stored is arranged, not anything about a reader, so it stays with the document and out of the
  export envelope.
- **Two requirements come with progress**: one storage belongs to **one environment** (a server-backed
  adapter shared between viewers would make one person's reading everybody's), and arrival numbering
  assumes **one live instance at a time** per environment.
- **An import may no longer change which utterance is which.** Every utterance needs a non-empty id,
  unique across the document, and stays in the thread it was written into. An entry breaking either —
  an id-less reply, an id already in use, a known utterance carried to another anchor, or one the same
  envelope also buries — is dropped and named by an `IMPORT_ENTRY_DROPPED` error. A **merge** drops it
  and continues; a **replace** is refused whole (`IMPORT_REPLACE_REJECTED`, document untouched, and
  `allowPartial` does not override it), because taking the good half of a complete-state declaration
  composes a document neither side asked for. Moving an utterance means burying the old id and
  creating a new one. A stored document from your adapter is checked for the same things about
  identity, with its errors arriving just before `ready` — but **not** for anchors: an import asks to
  change the document now and must supply anchors this build can place, while a stored anchor of an
  unknown kind was written by a newer build and is kept rather than destroyed.
- **`thread:visibility` is a snapshot** (see below) and now also drives reading — it is the single
  input to it. No new reporting path was added.

### Known limitations
- **An older build ignores unread rather than corrupting it — but it does not carry the declaration.**
  Progress is its own record, which 0.9.6 neither reads nor writes, so the record itself is safe there:
  come back and the progress is as you left it, while whatever arrived meanwhile reads as new. The
  document is a different matter. An older build rebuilds it from the fields it knows, so **any save
  from one drops the declaration that progress is kept beside it** — the record survives and is still
  believed, and only the document forgets that one was expected. What that costs is the next entry.
- **A progress record that goes missing can read as one that was never there.** A document declares
  when it was written with progress beside it. A declaration that survives **proves** a record was
  expected; an absent one proves nothing — it only selects the reading that nothing was kept here,
  which is the one state counted as read. An older build rewriting the document drops the declaration,
  because it does not know to keep it. Lose the record as well and what remains is indistinguishable
  from a document written before progress existed, and is taken as read, in silence. Losing only the
  record is the safe half — the surviving declaration still says something was expected, so the reader
  is offered everything again.
- **One instance per environment, for numbering.** Two live instances hand out the same arrival
  numbers, so what each has read is its own. They can no longer destroy each other's comments — that was
  what separating the two records removed — but reconciling their numbering is not attempted here.
- **A failed save is not retried by itself.** It is reported, memory is unaffected, and the next save
  carries everything. If nothing changes and nothing is read after it, that state is not written.
- **Unread is carried by colour and shape only** — no screen-reader text, no motion, no sound.

### Compatibility
- **If you have been using attention to mean "unread", you can stop.** Tackback expresses unread
  itself now, on its own class and its own token, and clears it when the thread is actually read.
  Attention goes back to being a flag with no meaning of its own — and the two draw on different
  channels, so nothing forces you to choose in the meantime.

- **`thread:visibility` — which threads a reader can actually see.** A flag like anchor attention is
  only half of a read state; something has to decide when to clear it, and that takes knowing what is
  in front of the reader. `tb.on('thread:visibility', ({ visible, opened, closed }) => …)` reports it
  as a **settled snapshot**, with `tb.visibleThreads()` answering the same question on the spot. Each
  entry carries `{ threadKey, anchor, comments }`, where `comments` is every utterance id in the
  thread, replies included. `opened` and `closed` are the library's own difference against what it
  last delivered, so no two consumers can compute them differently.

  A snapshot rather than an open/close pair because an edge contract makes the consumer responsible
  for balancing it, and a report that arrives out of order or not at all is unrecoverable — nothing
  later says what the truth now is. A snapshot repairs itself on the next report. It also lets the
  library report the case an edge pair cannot express at all: **a thread the reader is watching while
  it grows** is reported again when its contents change, though it never opened or closed.

  Reports settle at the microtask boundary from a state that has finished moving, so several changes
  in one turn arrive as one report and nothing is announced while a Pane or the lane is still changing. A
  thread with no identity yet — an uncommitted region — is **absent** rather than reported with nulls,
  and appears once its first commit gives it one.

  The panel is what can see its own Panes and lane, so the panel is what answers: attach one and reports begin, and
  a core with no panel reports nothing. Tearing the panel down is itself a transition, so a consumer
  that raised its update rate while a thread was open is told when that stops being true.

### Changed
- Nothing existing changes shape. `thread:visibility` is additive, and no other event's payload,
  ordering or timing is affected.

### Compatibility
- **`visibleThreads()` can throw.** When the display cannot be read, the core reports nothing rather
  than guessing — an unreadable display might be showing nothing or might still be showing what it
  showed, and only that display knows which. A pull throws `TackbackError('ADAPTER_FAILED')` and emits
  nothing; a scheduled report goes quiet, is retried a few times, and then hands the failure back as a
  single `error` that is not repeated while the situation lasts. Either way the last observed state is
  left standing and the next successful look repairs it. Callers should treat a failure as "unknown"
  and keep what they last rendered.
- **One display at a time.** `registerThreadVisibility(provider)` is public, so anything that shows
  threads can answer instead of the panel. Registering a second replaces the first, matching the
  existing one-panel-per-document rule; the replaced one is never asked again and withdrawing it is a
  no-op.
- **Same-turn transients are coalesced away, by design.** Open a thread and close it before the
  boundary and nothing is emitted. This reports settled visibility; it is **not** a lossless
  interaction log. Anything that needs to count impressions or measure how long a thread was open must
  do so from its own handlers.

### Fixed
- **`panel.destroy()` now gives the document back.** Teardown mirrored some two dozen acquisition
  sites by hand in a single list, and what that list missed it missed in silence. Each resource now
  records how to release it at the point it is taken, so the panel no longer has to remember. Fixed
  as a result: a **pointer capture** held by an unfinished gesture was never released, so the page
  went on routing pointer events to a panel that no longer existed; the **`tb-mark` class** stayed on
  the host's own elements; **`data-tb-root`** and a **root class** stayed on the document element; a
  **queued repaint** still ran and drove the core afterwards; and the **draft rectangle** of a gesture
  in flight stayed on the page.
- **A destroyed panel is inert.** Its stylesheet is gone, yet `openDocumentThread()` still built a
  Pane and the theme, locale, reaction and colour setters still ran — producing chrome the host never
  asked for and could not remove. Every public method is now a no-op afterwards, and `destroy()` is
  idempotent.
- **Deferred dismiss handlers can no longer outlive the Pane or menu that scheduled them.** Both the Pane
  and the anchor menu register theirs from a deferred callback against a single cleanup slot, so one that was closed
  — or replaced by another within the same tick — before the deferred callback ran left a mouse and a key listener
  on the document that nothing could take off again. Each registration now checks it still belongs to
  the one on screen; asking whether *some* Pane exists cannot tell replaced from closed.
- **A destroy that happens during a core event no longer lets the panel run afterwards.** The emitter
  snapshots its listeners before invoking them, so unsubscribing during a dispatch does not remove the
  panel from the run already in progress: an integrator calling `destroy()` from its own `change`
  handler had the panel's handler run next anyway, re-creating marks and writing to host elements
  after teardown.
- **A marked block detached before teardown gets its class back too.** The mark was released by
  searching the document, so a block the host removed while the panel was alive was never found —
  and re-attaching that element later brought the panel's class back with it. It is now released
  through the elements themselves.
- **Modals belong to the panel like anything else it puts on screen.** They appended unclassed children straight to the document
  body, outside every sweep: repeated clicks stacked several, and an import modal opened before
  teardown could still write into the core afterwards. At most one at a time now, and it closes with
  the panel.

### Documented
- `attachPanel` supports **one panel per document** — call `destroy()` before re-attaching. The one
  thing `destroy()` deliberately leaves behind is the **ids** it assigned to elements that had none,
  and the identity marks on region surfaces: a stored comment names its element by id, so removing
  those would orphan the anchors that depend on them. Everything else it wrote onto your elements is
  restored — and only where the value is still the one the panel wrote, so a host that changed it
  while the panel was alive keeps its own.

## [0.9.6] — 2026-08-07
One seam an integrator asked for, so it can stop losing deletions. Mechanism only, as ever: the
library reports what happened and attaches no meaning to it.

### Added
- **`core.deleteComments(ids)`** — deleting a whole anchor, or clearing a document, is one act.
  What is preserved is narrow and exact: one `comment:delete` per removed comment, with the same
  payload. The operation additionally emits **`comments:delete`** once and commits once — see
  **Changed** for what else an existing subscriber will see differently. From N indistinguishable
  events an integrator could not tell where one act ended. `comments:delete` carries
  `{ ids, previous }`, with `ids[i]` describing `previous[i]`; each `comment:delete` carries
  `{ id, previous }` as before. The panel's "delete anchor" and "clear all" now use it.
- **`importEnvelope` honours a `deleted[]` array in the incoming envelope.** A `merge` only ever
  added, so an integrator polling a server resurrected everything the server had deleted on the next
  sync. The envelope can now say what is gone. The client keeps **no tombstones** — the party that
  knows about a deletion is the one that recorded it, and a list that only grows is not something to
  make every mounted instance carry. **How a removal is reported depends on the mode**: under `merge`
  the tombstone does the removing, so it arrives on the ordinary deletion seam — a `comment:delete`
  carrying `{ id, previous }`, a `comments:delete` carrying `{ ids, previous }`, and a `deleted`
  count. Under `replace` the
  wipe has already removed it before tombstones are examined, so there are no per-comment deletion
  events and `deleted` is `0`; the removal appears only in the aggregate `removed` of the `change`.
  **An id present in both `comments` and `deleted` resolves to the tombstone, in either mode** —
  precedence belongs to the envelope, not to the mode the reader passes, and a buried id is never
  taken in, so it appears in no count and triggers no event unless the store already held it.
  Envelopes given as a JSON string carry `deleted` exactly as object ones do.

### Changed
- **The panel's "delete anchor" and "clear all" are now one atomic act.** They looped
  `deleteComment`, so removing an anchor with three comments ran
  `change → comment:delete → change → comment:delete → …` and persisted after every removal.
  The order is now `change → comment:delete × N → comments:delete`, committed and persisted **once**.
  Four things change for an existing subscriber:
  - the number of `change` events (N → 1) and of persistence writes (N → 1);
  - the `changes` diff of that event now describes the whole removal rather than one comment;
  - the ordering above;
  - **the collection visible inside a `comment:delete` handler**, which now already reflects every
    removal in the act instead of a partially deleted state.

  What is preserved: an existing `comment:delete` subscription still receives exactly one event per
  removed comment, with the same payload.

### Compatibility
`deleteComment` itself is unchanged, and an envelope without `deleted` behaves exactly as before.
The behavioural change is the one described under **Changed** — it is not a purely additive release
for anyone observing deletions through `change` or through state read inside a `comment:delete`
handler.

## [0.9.5] — 2026-08-06
Hands-on corrections, from using 0.9.4 rather than reviewing it.

### Fixed
- **The lane's composer no longer carries a resize grip.** A bar fixed to the bottom of the viewport
  has just measured its own place there; a corner the reader can drag is an invitation to fight that.

### Docs / demo
- The hosted demo loads **0.9.4**, so the lane is finally visible there — it had been pinned at 0.9.2.
- The demo's Japanese reaction labels read like a dictionary rather than like a person: *Ship it* was
  「出そう」, *Idea* 「案」, *Cut* 「削る」, *Blocker* 「障害」. They are now 「OK!!」「アイデア」「カット」
  「ブロッカー」.
- Two descriptions corrected: the stacked lane takes the *available* width, not the full width (it
  keeps its maximum), and the placement decision does not compare the two candidate widths.

### Note on 0.9.4
The package published to npm as 0.9.4 was built from tag `v0.9.4` **plus** the resize fix above,
which arrived minutes after the tag was cut. The published artifact is slightly ahead of its tag
rather than behind it. 0.9.5 restores the invariant that a tag marks exactly the tree npm received —
vendor 0.9.5, not 0.9.4, where byte-identity to a tag matters.


## [0.9.4] — 2026-08-06

### Added
- **The document lane** — the conversation about the document as a whole now lives in a bar across the
  bottom of the viewport (`controls: { docLane }`, on by default). Its composer is there whether or not
  the thread is expanded, so you can say something without opening anything; expanding adds the history
  above it. It is about no particular place, so it has no mark to hang on: the lane doubles as its mark,
  carrying the utterance count and the attention tint on its head, which is a real button and announces
  whether it is expanded. It **floats** — the library still never shifts the host's layout — sitting
  beside the panel when that leaves a lane worth typing into and moving above it and taking the available width, up to its own maximum,
  when it does not — measured rather than guessed at a breakpoint. A host with its own bottom chrome declares
  it with `--tb-lane-left` / `--tb-lane-right` and can watch for `tb-lane-stacked` on the root element.
  `env(safe-area-inset-bottom)` and the visual viewport keep it clear of a home indicator and above a
  software keyboard.
- Because a host that never dies has no death to hide behind, three things the popup relied on are now
  explicit: committing **always** resets the composer and dismissal is the host's own decision;
  reconciliation **removes** rows for utterances that left the thread, not only adds new ones; and every
  conversation on screen — not just an open popup — follows a transport change, a locale change and a
  new participant colour map.
- **`panel.toggleDocumentLane(force?)`** — expand or collapse it; returns the resulting state.
- **`transport:change`** — `setTransport` now announces a real change of descriptor. A UI that decides
  "Save or Send" when it opens went stale the moment the descriptor moved; an open Pane re-derives, so
  both the button and close-vs-stay-open follow. Equality is by descriptor *field*, so re-setting the
  same descriptor — in any property order — stays quiet. The core still transports nothing.

### Changed
- **`controls.docThread` is replaced by `controls.docLane`.** 0.9.3 reached the document thread from a
  button in the panel; hands-on use said it belongs at the bottom of the screen instead, so the button
  is gone rather than duplicated. `panel.openDocumentThread()` remains, and opens the thread as an
  ordinary Pane when the lane is switched off. A 0.9.3 integrator passing `docThread: false` now
  silently has no effect — pass `docLane: false`. The label key `panel.docThread` is likewise
  `panel.docLane`.
- Tackback's own chrome is now excluded from region anchoring: a right-press starting on the lane (or
  the panel, or a popup) begins no gesture, and a document region no longer anchors itself to the
  chrome its top-left corner happens to land on.

### Fixed
- **`popup.send` / `popup.pending` were in neither label bundle.** They reached the screen through
  literal fallbacks, so a Japanese reader saw "Send" and "sent — awaiting reply…" in English from the
  moment the transport seam shipped.

### Internal
- The conversation — timeline rows, input, reactions, commit button, send/pending state machine, and
  the reconciliation that keeps an open thread current — moved out of the popup's closure into a
  factory the popup merely hosts. A thread is not a popup, and a second surface is coming. No
  behaviour change; the suite passed unchanged, which is the signal that refactor is meant to give.

### Demo
- Both demo pages present the bottom-left bar as **the customization axes an integrator drives**,
  rather than a pile of toggles: colours, reactions, language, which panel controls show, and whether
  a transport is attached.
- **Colour is one axis.** It read as two — one control changed colours, the other changed whether the
  theme *button* was shown. Panel tokens and participant colours now move together; the button's
  visibility belongs to the axis about which controls show.
- **"Simulate a reply" is gone.** With the scenario toggle carrying Save vs Send, the simulated
  participant already answers every send; the button only did anything in local mode, where a reply
  implies the backend that local mode is defined as not having.

## [0.9.3] — 2026-08-06
The second Interaction shape: a conversation about the **document as a whole**, alongside the
per-anchor threads that were already there. Still mechanism only — the library supplies the thread
and the hook, never a server and never a meaning.

### Added
- **A fourth anchor kind, `document`.** A comment anchored to `{ type: 'document' }` is about the
  whole document rather than a place inside it. It reuses everything the anchored threads use: the
  flat multi-participant timeline, actor colors, reactions, the attention flag, the transport seam
  (Save vs Send, the pending marker, live arrival of replies), export/import.
  Its *place* is the document surface, so it takes part in the ordinary resolve/orphan lifecycle
  rather than needing an exception carved out of it.
- **`controls: { docThread }`** (default **on**) — the panel control that opens it. Every other
  thread advertises itself with a badge on the thing it is about; this one has nowhere on the page to
  sit, so the control is its mark: it shows the same utterance count and wears the same attention
  tint. New label keys `panel.docThread` / `anchor.document` (EN + JA).
- **`panel.openDocumentThread()`** — the same action on the PanelInstance, so hiding the control
  never removes the capability.

### Fixed
- **Anchor dispatch no longer guesses.** An anchor kind a build did not recognise used to borrow
  another kind's handling: `resolveAnchorDom` fell through to the region path (resolving against
  `surfaces.get(undefined)`, failing, and getting **stamped as orphaned**), `threadKeyOf` produced
  `block:undefined` so every such comment collapsed into one imaginary shared thread, and
  `anchorLabelOf` rendered `📍 undefined`. Each now returns nothing for a kind it does not know.

### Compatibility
- Additive: `schemaVersion` is unchanged, because nothing reads it — the envelope's anchor field is a
  union and this adds a member.
- **Older consumers drop document comments on import.** 0.9.2 and earlier reject
  `anchor.type:'document'` as invalid: a `merge` import silently skips them (counted in the returned
  `dropped`), a `replace` import throws `IMPORT_INVALID` unless `allowPartial: true`. A 0.9.2 build
  reading 0.9.3 *storage* will also stamp them as orphaned; returning to 0.9.3 clears that stamp.

### Known limitation
- **`importEnvelope` is still not document-bound**, and a document anchor cannot fail to resolve — so
  importing an envelope from a *different* document merges its document thread into this one silently,
  where a block/range/region anchor would have orphaned visibly. Match the document yourself before
  importing.

## [0.9.2] — 2026-08-05
Corrections from hands-on use of 0.9.1. Same rule as before: mechanism only — what a participant *is*,
what a reaction *means*, and which colors stand for what all stay with the integrator.

### Changed
- **An anchor badge counts every utterance under it**, replies included. It counted root comments only,
  so a thread that had drawn three answers still read as "1" from the page — the conversation was
  invisible until you opened it. The panel's total now counts the same way, so the two agree.
- **The thread Pane no longer offers a per-utterance delete.** A reply belongs to its comment and is
  removed with it, so a per-row ✕ presented a granularity the model does not have: deleting one comment
  could take a whole side of the conversation away with no warning. Deletion is an **anchor-level** act
  — right-click an anchor → *Delete anchor*. `core.deleteComment` is unchanged for integrators with
  their own rules.

- **A sent utterance stops saying "awaiting reply" once it is answered.** The pending marker is
  settled by another utterance landing in the thread, and only the latest send carries one — they used
  to outlive the answer they were waiting for and stack up, one per send. Two things deliberately do
  not settle it: an anchor being moved or resized (nobody said anything), and the send's own utterance.
  An answer sent synchronously from a `comment:add` handler settles it too — that arrives before the
  commit call has even returned.
- **An open thread keeps up with the conversation.** Utterances that arrive while the Pane is showing —
  an answer through the `addReply` seam, a comment committed elsewhere on the same anchor — are appended
  in place instead of waiting for the next open. Rows already on screen are skipped by key, and the
  input box, its draft and the reaction selection are untouched.

### Docs / demo
- README: the customization section now shows, in one snippet, how to replace the reaction set, the
  theme tokens and the participant colors — the axes an integrator is expected to drive. New *Deleting*
  section states the anchor-level model.
- The demo gained a **Scenario** toggle: *local (Save)* — no transport, the popup closes on commit, the
  backend-free shape — versus *conversation (Send)* — an interactive transport descriptor, so the popup
  stays open and the simulated participant answers a beat after each Send. Simulating a reply against a
  Save button was telling the wrong story about what the mode is.
- The demo's alternative reaction set is now genuinely distinct (🚀🔁✂️💡🛑, five ids of its own) instead
  of the default three plus one, and a new **Colors** toggle swaps the participant colors and the panel
  theme tokens together — so both replaceability axes are visible in one page.

## [0.9.1] — 2026-08-05
*Git release only — never published to npm; superseded the same day by 0.9.2, which is the first
published version carrying this work.*

Multi-party rendering polish (a patch on the 0.9 Pane-thread work). All changes are generic library
mechanism — no domain meaning (who is "AI", what "approval" or "unread" mean) is baked into Tackback;
those stay with the integrator, supplied via options / read off the model.

### Added
- **`core.setAnchorAttention(commentId, on?)` + `core.hasAttention(commentId)`** — a generic, live
  ATTENTION flag on an anchor, driven by the integrator (emits `attention:change`). SESSION-only: never
  persisted, never written into the export envelope. The panel paints a flagged anchor with the new
  `--tb-attention` token (a generic "needs-notice" tint). Tackback attaches no meaning to the flag.
- **`attachPanel({ actorColors })`** (+ `panel.setActorColors(map)`) — an optional map from an author
  *category* (`author.kind`, an opaque string to Tackback) to a CSS color, e.g.
  `{ ai: '#2563eb', human: '#db2777' }`. An anchor is tinted by its **last speaker's** category using
  the injected map; with no map it falls back to a generic per-identity hue. No categories or colors
  are hard-coded in the library.
- Theme token **`--tb-attention`** (default orange, light/dark), overridable like any other token.
- **`core.getAuthor()`** — read back the author new comments are attributed to, so a UI can edit the
  name without replacing (and thereby flattening) a `{ id, kind }` provenance object.

### Changed
- **Reduced `DEFAULT_REACTIONS`** from eight to a focused three (👍 `agree` / 👎 `disagree` /
  ❓ `question`) — fewer icons read faster. Ids/labels stay generic sentiments; a review workflow assigns
  its own meaning by reading `comment.reaction`, or replaces the set via the `reactions` option.
  **Upgrade note:** `concern` / `cut` / `good` / `rethink` / `add` are gone from the default set. A stored
  comment that references one is never lost or altered — but the panel has only the id to render, so it
  shows as the bare id text (`concern note…`) instead of its old icon. An export carries a reaction legend
  only when the integrator mounted with a `reactions` option, so a default-mount envelope cannot restore
  its own icons. To keep them, pass the previous set explicitly: `attachPanel(core, { reactions: [...] })`.
- **Flat Pane timeline** — comments and replies now render as individual, chronologically-ordered rows
  (no reply nesting/indent); each row carries its actor color + label so who-said-what stays legible.
- **Commit button disables** (greys out) while the Pane input is empty — no body text and no reaction —
  and re-enables the instant either is present. Cmd/Ctrl+Enter obeys the same rule.
- **A conversation shows what you just sent.** With an `interactive` transport the popup stays open; the
  sent utterance is now echoed into the timeline as its own row (followed by its pending marker) instead
  of only appearing the next time the thread is opened.
- An anchor's attention flag now flips as a **targeted class toggle** instead of a full mark re-render,
  so raising a notice can no longer interrupt an in-progress region move/resize.
- `attachPanel` **copies** the reaction set it is given, so `panel.setReactions()` can no longer rewrite
  the exported `DEFAULT_REACTIONS` for every other consumer on the page.

### Fixed
- **Deleting a comment now removes its replies from the open thread.** In the flat timeline a reply is a
  sibling row, not a child, so deleting its comment left the reply rows on screen until the popup closed.
- **Commit button state after an interactive send.** With an `interactive` transport the popup stays open;
  clearing the text box fires no `input` event, so the button stayed enabled over an empty box and the
  next click dismissed the conversation. The text, the reaction and the button state now all reset.
- **Attention flags no longer outlive their comment.** A wipe (clear-all / `replace` import) drops the
  flags of comments that went away, so re-importing the same comment id starts unflagged instead of
  resurrecting a stale notice. `setAnchorAttention` also refuses to run on a destroyed instance.
- **The panel's name field no longer destroys `author.kind`.** It patches the author's `id` and keeps the
  rest of the provenance object, so typing a name cannot silently disable `actorColors`.
- **Fallback author hues are disjoint from `actorColors`.** The generic per-identity palette excludes any
  color the injected category map claimed, so an unmapped author can never be painted as a mapped one.
- `panel.setActorColors()` re-tints an open thread popup, not just the anchors.

### Compatibility
- No breaking API changes. `attachPanel` / `deriveBlockId` / resolution / `setTransport` /
  export-import are unchanged. Existing stored comments and exports round-trip as before.
- The one behavioral trim is the shorter default reaction set (see the upgrade note above); pass your own
  `reactions` to keep any of the removed ids rendering as icons.

## [0.9.0] — 2026-06-16
Initial public-prep release (staging). Standalone extraction of the Tackback library.

### Features
- **Anchored comments** on any rendered web content: **block** (whole element), **range** (text
  phrase via a W3C TextQuoteSelector), and **region** (a normalized rectangle over images, diagrams,
  inline SVG, or any non-text DOM content) — one consistent anchor model.
- **Region interaction**: right-drag to create (dashed preview → solid on save); move by dragging the
  anchor icon; resize via a hover-revealed top-left handle; non-intrusive overlays that never shift the
  host layout; an append-only move/resize history; right-click an anchor to delete it.
- **Document-region content-anchoring**: a region on the document is anchored to the content under its
  origin, so changes elsewhere on the page (e.g. an embedded PDF re-rendering at a different zoom) never
  move it.
- **Surface-bound regions are visually distinguished**: a region bound to a sub-surface (image / figure /
  `<canvas>` / PDF page — content with its own coordinate space) shows a double-frame border, vs a single
  line for a free document region.
- **Headless zero-dependency core** (state, anchors, events, import/export) + an optional **panel** UI
  (theming / reactions / i18n, EN+JA) + an optional **pdf** adapter (bring-your-own pdf.js).
- **Self-describing export**: a single JSON envelope (`schemaVersion`, document source + revision hash,
  reactions legend, comments, raster `surfaces[]` descriptors) — no backend, no network, fully offline.
- Distribution: npm subpath exports (`.`, `/panel`, `/pdf`) + a single UMD min file usable from one
  offline page with no build step; tree-shakeable ESM. A self-contained single demo (`demo/demo.html`).

### Notes
- Pre-1.0 staging: the API is functional and tested but may change before 1.0.
- **PDF / raster surfaces are post-v1**: v1 region surfaces are DOM-rendered content (images, figures,
  SVG, diagrams). The `pdf` adapter ships as an optional sample, not a v1 focus.
- Reply threads, connected-transport / AI-in-the-loop, and multi-author import/replay are present in
  the codebase but are post-v1 and not part of the v1 product surface.

### License
- [PolyForm Shield License 1.0.0](https://polyformproject.org/licenses/shield/1.0.0): free for any use
  including commercial, except to provide a product that competes with Tackback.

[Unreleased]: https://github.com/brainworker-org/tackback/compare/v0.9.10...HEAD
[0.9.10]: https://github.com/brainworker-org/tackback/releases/tag/v0.9.10
[0.9.9]: https://github.com/brainworker-org/tackback/releases/tag/v0.9.9
[0.9.8]: https://github.com/brainworker-org/tackback/releases/tag/v0.9.8
[0.9.7]: https://github.com/brainworker-org/tackback/releases/tag/v0.9.7
[0.9.6]: https://github.com/brainworker-org/tackback/releases/tag/v0.9.6
[0.9.5]: https://github.com/brainworker-org/tackback/releases/tag/v0.9.5
[0.9.4]: https://github.com/brainworker-org/tackback/releases/tag/v0.9.4
[0.9.3]: https://github.com/brainworker-org/tackback/releases/tag/v0.9.3
[0.9.2]: https://github.com/brainworker-org/tackback/releases/tag/v0.9.2
[0.9.1]: https://github.com/brainworker-org/tackback/releases/tag/v0.9.1
[0.9.0]: https://github.com/brainworker-org/tackback/releases/tag/v0.9.0
