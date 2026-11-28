# Satling Births — build notes

Page: `deploy/play/index.html` (single self-contained file, vanilla JS/CSS, no
libraries, no trackers) + species art in `deploy/play/assets/`.
Built 28 Nov 2026. NOT deployed — no git push was made.

## Species ↔ file mapping (verified, not guessed)

Source of truth: `batch-proof/item-sheet-proof.csv` (generator metadata),
cross-checked against `community-pack/paket-7-hari.md` reveal schedule.
Both agree:

| Species | File in batch-proof | Copied to play/assets |
|---|---|---|
| Golden  | 01.png | golden.png  |
| Magma   | 02.png | magma.png   |
| Crystal | 03.png | crystal.png |
| Shadow  | 04.png | shadow.png  |
| Slime   | 05.png | slime.png   |
| Robo    | 06.png | robo.png    |
| Shroom  | 07.png | shroom.png  |
| Ghost   | 08.png | ghost.png   |

## The derivation rule (exactly as implemented in `derive()`)

Input: block height + block hash (64 lowercase hex chars), fetched live.

1. **Species roll** — last 16 hex digits of the hash, read as an integer,
   mod 1000 → 0–999. Table: Magma 0–169, Crystal 170–329, Shadow 330–479,
   Slime 480–629, Robo 630–769, Shroom 770–889, Ghost 890–999.
2. **Golden override** — if the **last 40** hex digits contain a run of
   **≥ 4 consecutive '0' digits**, a Golden is born instead, regardless of
   the roll. (The last-40 window is deliberate: a slice starting earlier in
   the hash would overlap the ~19–20 leading zeros and fire constantly.)
   Theoretical rate ≈ 37 start positions × (1/16)^4 ≈ 1 in ~1,800 blocks
   (~12 days). In a 150-block live sample the longest tail run seen was 3 —
   no golden, consistent with the rate.
3. **Spark trait** — hex digits 25–32 of the hash, mod 100:
   faint 0–69, bright 70–94, radiant 95–99.
4. **Rare block** — height % 1000 === 0, OR leading-zero count ≥ 22.
5. **Guaranteed whitelist spot** — a birth carries one iff the block is
   rare OR the birth is golden. Max 1 per person (rules copy).

## Threshold basis (measured from live data, 28 Nov 2026)

Sampled the 150 most recent blocks (heights 977,782–977,931) via
`GET /api/blocks/<height>`:

- Leading-zero hex digits: **19 → 81 blocks, 20 → 65, 21 → 4, ≥22 → 0.**
  Typical is 19–20, so the hash-rare threshold is set at **22** (≈2 above
  typical), as briefed. Expected frequency from the distribution: roughly
  1 in a few hundred blocks.
- Longest zero-run in last 40 digits: 0→9, 1→115, 2→22, 3→4, ≥4→0.

## API endpoints (all verified live from this VM)

- `GET https://mempool.space/api/blocks/tip/height` → plain-text height
- `GET https://mempool.space/api/blocks/tip/hash` → plain-text hash
- `GET https://mempool.space/api/block/<hash>` → JSON (height, timestamp,
  tx_count, nonce, difficulty, …)
- `GET https://mempool.space/api/block-height/<height>` → plain-text hash
  (used by the verifier)

Polling: tip hash every 30 s; block JSON fetched only when the tip changes.
Tip is cached in localStorage, so repeat visits render instantly and the
page degrades gracefully (last known block + retry note) if the API is down.

## Features added in the quality pass

- **Public verifier** ("VERIFY ANY BIRTH"): enter any block height or full
  hash; the page fetches that block and runs the identical `derive()` on
  it, showing species, roll, zero-run, leading zeros, rarity and whitelist
  eligibility, with the reasoning spelled out. No trust in us required.
- **Next rare block panel**: next multiple-of-1,000 height, blocks
  remaining, ETA at ~10 min/block, explicitly labelled an estimate; also
  notes hash-rare blocks can land unannounced at any height.
- **Open Graph / Twitter cards**: og:title/description/url/image set;
  og:image is `https://satlings.xyz/play/assets/magma.png` (live after
  deploy). Favicon: the main site uses an empty `data:,` icon — the play
  page uses the identical link, so they match.
- **Edge cases handled**:
  - API down on first visit → designed "chain is not answering" state,
    button waits, auto-retry every 30 s.
  - API down with cache → last known block shown with a warning note.
  - New tip lands mid-mining → the birth finishes on the block the player
    started; the reveal card says so explicitly.
  - One birth per block enforced via localStorage; button state explains
    why it's disabled and when the next birth opens.
  - Empty collection has a designed empty state; collection + handle
    persist in localStorage across visits.
  - Verifier rejects malformed input with a specific message; unmined
    heights and bad hashes get a plain-language error.
- **Copy pass**: every string re-read. The phrase is "guaranteed whitelist
  spot" everywhere (badges, rules, share text, OG). No hype words, no
  price/value promises; rules state plainly that a whitelist spot is a
  place in line, not money.

## Derivation correctness tests

The page's `derive()` was extracted verbatim and run in Node, then compared
against an independent Python re-implementation of the same rule on real
block hashes fetched from mempool.space. **All fields agreed on all blocks**
(species, roll, zero-run, golden, spark, leading zeros, rare, WL):

| Height | Hash (first 20…last 6) | Species | Roll | Spark | LZ | Rare | WL |
|---|---|---|---|---|---|---|---|
| 977,000 | 00000000000000000001…b085da | Slime | 594 | bright | 19 | yes (round) | yes |
| 977,500 | 00000000000000000000…4ad1a3 | Shroom | 771 | faint | 20 | no | no |
| 900,000 | 00000000000000000001…96968a | Magma | 90 | faint | 19 | yes (round) | yes |
| 977,931 | 00000000000000000000…c93584 | Shadow | 348 | bright | 20 | no | no |

(Full hashes were used in the test; truncated here for readability.
977,931 was the live tip at test time.)

Golden branch tests (synthetic hashes, labelled as such — no real golden
block occurred in the sampled window): a hash with a 5-zero run in the last
40 digits → Golden, overriding a roll of 930 (ghost range); the same shape
with a 3-zero run → no golden, species falls back to the roll table.

Other validation:
- `node --check` passes on the script, both standalone and as embedded in
  the served page.
- Served locally (`python3 -m http.server` over `deploy/`): page and all
  assets return 200; all 47 element IDs referenced from JS exist in the
  markup; HTML structure verified.

## What remains for launch (owner decisions / manual steps)

1. **Main-page link**: `deploy/index.html` has no nav element, so per the
   brief the PLAY link was NOT added. Someone needs to decide where it
   goes (footer next to the X link is the least invasive spot) and add:
   `<a href="/play">play — satling births</a>`.
2. **Deploy**: commit + push `deploy/` to the GitHub Pages repo
   (satlings.xyz). Deliberately not done here.
3. **Post-deploy checks**: open satlings.xyz/play on a phone, mine one
   block end-to-end, run the verifier on block 977,000, and confirm the
   OG card renders (X/Twitter cache the card — first share may lag).
4. **Launch timing**: block 978,000 (the first round block after launch)
   is the natural headline moment — at the 28 Nov tip (977,931) it was
   69 blocks out, ≈ 11–12 h, i.e. the morning of 29 Nov WIB.
5. Known limits, by design: births and the Book are per-browser
   (localStorage) until a birth is shared/claimed; there is no global
   backend, and the page copy says exactly that. WL claiming by signed
   message is a pre-mint step that does not exist yet — the rules describe
   it as a future claim step, nothing on the page pretends otherwise.

## Addendum — dual-source fetch layer (28 Nov 2026, post-launch fix)

**Problem:** mempool.space was the page's only data source and it
intermittently failed to answer — a clean test browser hit "the chain is
not answering right now" on first load (recovered on the 30 s retry), and
the owner's phone on an Indonesian mobile network stayed stuck on
"WAITING FOR THE CHAIN…" for minutes. Both APIs answer fine from
servers; the failure is in the path, so the fix is a resilient fetch
layer, not a tweak. Game logic, derivation, design and copy tone are
unchanged.

**What changed (fetch/state layer only):**

- **Dual-source failover** — `SOURCES`: mempool.space primary,
  blockstream.info fallback. Every chain read goes through
  `fetchChain(path, json)`, which tries the source that answered last
  first, then the other, and only fails if both fail. Endpoints used on
  both: `/blocks/tip/hash`, `/block/<hash>`, `/block-height/<height>`.
  `normBlock()` pins the internal block shape
  (`height, hash, timestamp, tx_count, nonce, difficulty`).
- **Timeouts** — every fetch runs under an `AbortController` at 8 s, so a
  hanging source fails over instead of stalling the page.
- **Retry cadence** — on failure the page retries after ~4 s, then
  ~10 s, then the existing 30 s poll carries it. Every attempt, poll
  included, tries both sources before any error state is shown. A
  re-entry guard keeps overlapping refreshes from stacking.
- **Manual retry** — whenever the page is offline, a "tap to retry now"
  button appears under the status note and forces an immediate
  dual-source attempt (also resetting the fast-retry cadence). The
  no-chain note now reads: "the chain is not answering right now." with
  "two independent sources were tried — mempool.space and
  blockstream.info. this page keeps retrying on its own."
- **Source transparency** — the live block panel has a `source` row
  naming the source that produced the displayed block (persisted with
  the cached tip). The reveal card's VIEW BLOCK link and the verifier's
  result note point at the answering source's explorer
  (`mempool.space/block/…` or `blockstream.info/block/…`).

**Cross-source verification (live, 28 Nov 2026):**

- Both APIs returned identical tip height (977,932) and identical tip
  hash at check time.
- Block JSON key sets are identical on both sources, and the fields the
  page uses (`id, height, timestamp, tx_count, nonce, difficulty`) held
  identical values for the same block.
- **Derivation agreement, one real block per source** — block 977,000
  was fetched independently from each source (`/block-height/977000` →
  `/block/<hash>`): identical hash
  (`00000000000000000001d9ed…b085da`), identical normalized block, and
  the page's extracted `derive()` produced byte-identical output on
  both: **Slime, roll 594, run 1, golden no, spark bright, leading
  zeros 19, rare (round block), whitelist-eligible yes** — matching the
  977,000 row in the original test table above.
- Failover harness (page's own fetch-layer code extracted and run in
  Node with a stubbed `fetch`): mempool rejecting → blockstream answers,
  last-good-source index updates so the healthy source is tried first;
  both rejecting → `fetchChain` throws, which is what `refresh()` catches
  to drive the retry cadence.
- `node --check` passes on the updated script; page + assets serve 200
  locally; all 49 JS-referenced element IDs exist in the markup (47
  before, + `blockSource` and `retryBtn`).

Not deployed by this change — the parent agent reviews and pushes.

## Addendum — wallet-based entry + winner-record submission (28 Nov 2026)

**Owner decision:** entry is by wallet, not by free-text name — so the
wallets that earn guaranteed whitelist spots are recorded from birth.

**What changed:**

- **Wallet gate.** Before the first MINE, the player pastes a bitcoin
  address into the "attach your wallet" panel (where the handle panel
  was). The mine button stays disabled with "ATTACH YOUR WALLET FIRST"
  until a valid address is attached. The address is stored in
  localStorage (`sb.wallet`) and kept only in the browser. The handle
  is demoted to an optional display label under the wallet panel.
  **No wallet connect of any kind** — paste only, on purpose (no
  external dependencies; the owner's refinement removed the Unisat
  connect idea entirely — zero references remain).
- **Validation, properly.** `validateAddress()` (marked
  `/*__VALIDATE_START__*/…/*__VALIDATE_END__*/` in the script):
  bech32 with checksum (BIP-173) for `bc1q…`, bech32m (BIP-350) for
  `bc1p…` — including the BIP-350 encoding rules (v0 must be bech32,
  v1+ must be bech32m, v1 program exactly 32 bytes, mixed case
  rejected, ≤90 chars) — and Base58Check for `1…`/`3…`, backed by a
  small pure-JS SHA-256 (needed for the double-SHA checksum).
  Testnet (`tb1`/`bcrt1`) gets its own calm rejection. Errors are
  specific: checksum failure, mixed case, inner space, wrong network.
- **Birth stamping.** Every birth records `wallet` (and `submitted:
  false`). The reveal card reads "recorded for bc1q…kt3a" (first 4 +
  last 4 chars) with the full address in the born line's `title`.
  One-birth-per-block now keys on **wallet + height**. The Book shows
  only the attached wallet's births; births under other wallets — and
  pre-wallet births — are counted in a note ("…live in other books")
  but not shown. Attaching a different wallet warns, in the panel,
  that it starts a separate book and old births stay under their
  wallet.
- **Book — whitelist section.** A bordered "GUARANTEED WHITELIST
  SPOTS" box lists each WL-eligible birth of the current book (block,
  species, spark) with its status: "not yet recorded" / "recorded —
  submitted for the official record", plus a per-birth "record my
  spot" button while unrecorded, and a "copy my spot record" button
  that copies a plain-text record (wallet, block, hash, species,
  spark, roll per birth). The intro states the rule plainly: a spot
  enters the official record only once submitted, and every record
  is checked against the public chain before it counts.
- **Record my spot (submission flow).** After a WL-eligible birth,
  the reveal card shows a prominent RECORD MY SPOT button. It opens
  the winner-record form in a new tab, pre-filled via query params
  (`?usp=pp_url&entry…=…`): wallet, block, hash, species, spark,
  roll. The form is configured by two constants at the top of the
  script — `FORM_URL` (currently the placeholder
  `https://forms.gle/REPLACE-ME`) and `FORM_FIELDS` (placeholder
  entry ids `entry.wallet`, `entry.block`, `entry.hash`,
  `entry.species`, `entry.spark`, `entry.roll`). **The parent must
  patch both with the real Google Form values before launch**; the
  button renders and works mechanically either way. Clicking marks
  the birth `submitted` locally (persisted), flips the reveal button
  to a disabled "SPOT RECORDED", and updates the Book row + cell.
- **Migration.** Births stored before this change have no `wallet`
  field. They render under a no-wallet book as "recorded before
  wallet entry" (cells, reveal line, WL status), a legacy WL-eligible
  birth shows the WL box with an intro explaining it cannot be
  submitted or claimed, and nothing throws. Verified by seeding two
  legacy births (one plain, one WL-eligible) in the DOM test below.
- **Copy.** Header now reads "births are written to a wallet, not a
  name — so a whitelist spot can be recorded and claimed." Rules:
  entry-by-wallet bullet added; "one birth per wallet per block";
  spot terms now per wallet, with the submit-and-chain-check rule
  spelled out; claim is by signing a message with **that same
  wallet**. Share text includes the truncated wallet
  ("…, recorded to bc1q…kt3a, so it carries…"). "guaranteed
  whitelist spot" remains the exact phrase (11 occurrences). No hype,
  no value promises added.

**Validation (28 Nov 2026):**

- `node --check` passes on the extracted script; page serves 200
  locally; all 65 JS-referenced element IDs exist in the markup
  (49 before; +16 wallet/record/WL elements).
- **Validator unit tests (Node, 33/33 pass).** SHA-256 checked
  against Node's crypto on the empty/"abc" vectors and 8 random
  buffers (lengths 1–1000, incl. padding boundaries). Accepted:
  two real `bc1q` (one from a live block output —
  `bc1qljdr4wp72wy3svrapayxt6ect92h6x7vdxkt3a` — and the BIP-173
  canonical example), one real `bc1p` from a live output
  (`bc1pzjurctelsh…fc8t68`), real `3…` and `1…` from live outputs,
  the genesis address `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa`, and
  uppercase bech32. Rejected: every corrupted variant (one char
  flipped mid-string and in the checksum, across bc1q/bc1p/3…/1…),
  mixed-case bech32, a testnet address, empty/garbage input, and an
  address with an inner space.
- **Derivation untouched.** Same live-fetched 977,000 hash through
  the extracted `derive()`: Slime, roll 594, rare, WL-eligible —
  identical to the original test table.
- **Full-flow DOM test (Node vm + stub DOM/fetch, 31/31 pass).**
  Seeded legacy births → rendered without crashing, correct
  "before wallet entry" labels, mine gated. Bad address rejected
  with the checksum message; valid address attaches, short form
  `bc1q…kt3a` shown, book switches (legacy counted as "other").
  Mining the stubbed tip (block 977,000) produced a wallet-stamped
  Slime birth; reveal showed the truncated wallet + full address in
  `title`, record row armed. RECORD MY SPOT opened exactly one URL
  on the placeholder form with all six fields pre-filled correctly;
  `submitted` persisted; reveal button, WL row and cell all flipped
  to "recorded"; one-birth-per-wallet then blocked a second mine.

Not deployed by this change — the parent agent reviews, patches
`FORM_URL`/`FORM_FIELDS` with the real form, and pushes.

## Addendum — spot-banked retirement: banking a spot ends the hunt (28 Nov 2026)

**Owner decision (Raymond, 28 Nov 20:39 WIB, "biar menarik"):** once a
wallet has earned a guaranteed whitelist spot, that wallet can no longer
mine — its hunt is complete. A scarcity/tension rule: the hunt for a
spot is one-shot per wallet.

**What changed (state/render layer + one rules bullet; derivation and
eligibility logic untouched):**

- **`bankedBirth()` helper.** A wallet is spot-banked when its own book
  (births with `wallet === attached wallet`) contains any birth with
  `wlEligible === true` — the existing flag, set at birth from the
  unchanged rule (rare height multiple of 1,000, hash-rare ≥22 leading
  zeros, or golden). Returns the earliest such birth (by height, then
  bornAt) or null. Legacy pre-wallet births carry no `wallet` field, so
  they never bank — and never lock — anything.
- **Locked mine button.** `renderMineBtn()` gains a banked branch,
  checked after the born-in-this-block branch: button disabled, label
  **"SPOT BANKED — HUNT COMPLETE"**, and the mine note reads exactly
  "this wallet banked a guaranteed whitelist spot in block #<height of
  the earliest eligible birth>. its hunt is complete." Because the
  branch lives in `renderMineBtn()`, the lock applies on every path
  that re-renders it: page load with a stored banked wallet, attaching
  a banked wallet, switching wallets (fresh wallet re-enables, banked
  wallet re-locks), and — critically — the next block landing after an
  eligible birth: the birth block itself still shows "ALREADY BORN IN
  THIS BLOCK" (its note now adds "— and it banked this wallet a
  guaranteed whitelist spot. its hunt is complete." instead of
  promising a new birth), and from the following block on the button
  shows the locked state rather than re-enabling. `startMine()` also
  early-returns when banked, as a second guard behind the disabled
  button.
- **What keeps working while locked** (all verified in tests):
  recording the spot — both the reveal card's RECORD MY SPOT and the
  Book's GUARANTEED WHITELIST SPOTS rows — the copy-my-spot-record
  button, the verifier, the Book/collection rendering, and attaching a
  different wallet (existing "separate book" warning unchanged; the
  fresh wallet mines normally).
- **Copy.** The guaranteed-whitelist-spot terms bullet that read "one
  guaranteed whitelist spot per wallet, no matter how many rare births
  it collects" now reads: "one guaranteed whitelist spot per wallet.
  the first rare or golden birth banks it — and banking it ends that
  wallet's hunt: from then on, the wallet mines no more. it can still
  record its spot and read its book, and a different wallet starts a
  fresh hunt." The exact phrase "guaranteed whitelist spot" is kept;
  no other copy changed (the WL box intro and Book prose made no
  continued-mining promise).

**Validation (28 Nov 2026):**

- `node --check` passes on the extracted script; page + assets serve
  200 locally; all 65 JS-referenced element IDs exist in the markup
  (no new elements — the lock reuses `mineBtn`/`mineNote`).
- **Derivation untouched.** Same live-fetched 977,000 hash through the
  extracted `derive()`: Slime, roll 594, spark bright, WL-eligible —
  identical to the original test table.
- **DOM test (Node vm + stub DOM/fetch, 43/43 pass)** covering:
  banked wallet seeded before load → mine disabled, exact lock label
  and lock line naming block #977,000, `startMine()` guard creates no
  birth, WL box visible; live flow — mine the real 977,000 (stubbed
  chain) → WL-eligible birth, button shows ALREADY BORN with the
  hunt-complete note, RECORD MY SPOT opens the live form pre-filled
  exactly once and flips to SPOT RECORDED, then the tip advances to
  977,001 → button shows SPOT BANKED — HUNT COMPLETE with the lock
  line still naming #977,000, verifier and Book still work; a banked
  wallet with an unsubmitted birth records + copies its spot record
  from the Book while locked and stays locked; switching to a fresh
  wallet re-enables MINE (and switching back re-locks); a wallet with
  only non-eligible births is unaffected; a legacy WL-eligible birth
  (no wallet) locks nothing — the attach gate shows first, and a fresh
  wallet attached afterwards mines normally.

Not deployed by this change — the parent agent reviews, deploys, and
live-tests.
