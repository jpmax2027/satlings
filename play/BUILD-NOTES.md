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
