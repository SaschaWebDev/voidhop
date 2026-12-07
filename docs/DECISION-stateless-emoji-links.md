# Decision: stateless / emoji-encoded links (ha.mr-style)

**Status:** Rejected for now — 2026-12-07

**Prompted by:** [p2r3/ha.mr](https://github.com/p2r3/ha.mr) and the video
["I Made the World's First Link Compressor"](https://www.youtube.com/watch?v=TOr1Vvji6jA).

## What ha.mr does

- **Fully stateless.** There is no backend and no database. The destination URL *is* the link: `https://ha.mr#<payload>`, or `HTTPS://HA.MR/<payload>` in QR mode.
- **Domain-aware compression, not DEFLATE.** The URL is split into parts (scheme, `www.`, TLD, SLD, host, path, query, …). The parts are encoded with static Huffman tables trained on Reddit and ada-url link datasets, then bit-packed into a BigInt and written out base-N. The compressor is about 129 KB, mostly dictionaries.
- **Three output alphabets:**
  - ASCII: 84 characters. It includes `[ ] ' , ; ! ?`, which the author admits was a mistake.
  - QR alphanumeric: 45 characters.
  - Emoji: a large set of multi-codepoint sequences.
- **Click-through redirect.** Decoding happens in the browser from the fragment, and the page then shows a prompt to continue.
- **Frozen format.** The dictionaries can never change without breaking every existing link.

## How VoidHop differs

- The destination is encrypted with AES-256-GCM (`src/crypto/encrypt.ts`) and padded to at least 1 KB (`src/crypto/padding.ts`). The ciphertext is stored in KV for at most 7 days (`worker/routes/links.ts`).
- Links look like `/<8-char id>#<43-char key>[.<22-char salt>]` (`src/crypto/fragment.ts`). That is about 72 characters, or about 95 with a password, **however long the destination is**.
- These features all depend on the server-side record:
  - expiry (TTL)
  - read limits
  - password attempt limits with backoff
  - deletion links

## Options considered

### 1. Emoji encoding of the existing id + key — rejected

- **Still about 30 emoji.** The id and key are 48 + 256 bits, and even a large emoji alphabet (about 1,500 symbols, about 10.5 bits each) needs about 30 emoji, against 52 base64url characters.
- **Shorter only visually:**
  - Each emoji is 4–25 UTF-8 bytes.
  - Copied or pasted URLs are often percent-encoded, which turns one emoji into 12 or more ASCII characters.
  - X counts each emoji as 2 characters.
- **Fragile.** Messaging apps, auto-linkers and in-app browsers routinely truncate or mangle non-ASCII fragments. Fragments are already a weak spot: see `src/utils/ua-detection.ts`.

### 2. Compress the URL into the link instead of storing it — rejected

- **Length grows with the destination.** A stateless link is shorter than a VoidHop link only for URLs under about 70–100 characters, and nobody needs to shorten those.
- **Loses every server-backed feature:** expiry, read limits, rate-limited passwords and deletion.

### 3. Opt-in "stateless" mode (e.g. `/s#<payload>`) — deferred

It is technically feasible and works under the current CSP with no new origins, but the costs outweigh the niche benefit:

- **No takedown, ever.** Abuse reports against voidhop.com could not be acted on. That puts the domain's Safe Browsing reputation at risk, and with it every normal link.
- **No safe password option.** A password-protected stateless link can be brute-forced offline without limit, because no server counts attempts.
- **Cost of reusing ha.mr's compressor:**
  - about 129 KB of dictionary in the bundle;
  - a link format frozen forever;
  - the license must be confirmed before vendoring any of its code.
- **Built-in compression doesn't help.** `CompressionStream('deflate-raw')` has no dependencies but saves almost nothing on short URLs, and it does not expose preset dictionaries.

## If we revisit this

- **Cheapest way to shorten links:** a 128-bit key instead of 256-bit. The key drops from 43 to 22 characters, and every existing feature is kept. This needs its own crypto review.
- **Minimum requirements for any stateless mode:**
  - an interstitial that shows the full destination and needs a click, with no auto-redirect;
  - no password option;
  - scrubbing the hash on load, as `src/hooks/use-redirect.ts` does;
  - a size cap on decompressed output, to prevent decompression bombs;
  - ASCII base64url only, never emoji.
