# microBRICS2 - Block Reinforced Index Confidentiality Scheme 2 Specification — 8-bit / nibble

**Author:** Julian Cassin
**Version:** 3.0 (microBRICS2, 8-bit / nibble configuration)

## SOFTWARE LICENSE v2.0

BRICS and BRICS2 are released under UNINTELLIGENCE SOFTWARE LICENSE v2.0

---

### 1. OVERVIEW

BRICS is a ZOSCII implementation that neutralizes pattern recognition and heuristic analysis. Randomized offsets and variable padding ensure that identical inputs never produce identical outputs, even on the same ROM.

This document is the **8-bit / nibble** configuration. It is one of four parallel UNSIGNAL/BRICS specifications that differ only by address size and block policy; the 16-bit / byte configuration (the standard variant) is identical in structure with the size tokens swapped.

**What version 2 adds.** microBRICS takes its ROM from the start of the key file. microBRICS2 takes it from a **position** in the key file that the encoder chooses for each message, and carries that position at the front of the output as one more indirection - the **position header (PH)**. Everything after PH is an ordinary microBRICS file, unchanged in every detail, encoded against the ROM found at that position. So:

- each message uses a different stretch of the key file, not the same ROM every time;
- nothing has to be agreed beforehand - the position travels in the message and is readable only with the key file;
- a key file whose start is structured and shared (the header of a JPEG, for one) no longer supplies the ROM: only the position is read there.

microBRICS remains valid and unchanged. microBRICS2 is a separate encoding; a file of one is not a file of the other.

---

### 1a. ADDRESS SIZE

This configuration uses an **8-bit address**. An **address** is one emitted reference: **1 byte** in the encoded output, indexing one **nibble** in the ROM.

A composed value — the ROM start pointer, a block offset, a block size — is built from **two addresses** (a low part and a high part) whose dereferenced values combine into **one** value the width of the address: `ROM[low]` is the low nibble, `ROM[high]` the high nibble, together one 8-bit value. The composition shift is **4** (the nibble width in bits):

```
value = (ROM[high] << 4) | ROM[low]
```

The pointer is the same width as the address size — two nibbles compose one address-sized value, not a wider one.

Keep two units distinct: the **addressable unit** (a nibble — what one address indexes in the ROM) and the **address** (the emitted reference — 1 byte in the encoded output). Header sizes and the data payload are counted in bytes of encoded output.

**Why this address size.** 8-bit addressing spans a nibble-scale ROM up to 256 positions — the micro configuration. A ROM larger than 256 nibbles (e.g. 512) needs 16-bit addressing to reach every position. 32-bit addressing is not recommended: for most files the top bytes of every address are zero the overwhelming majority of the time (≈90% high-order zero bytes — storage waste and a conspicuous regular structure in the output), and it loses the odd/even one-nibble misalignment benefit, which depends on the granularity being fine enough that a one-nibble shift is meaningful.

---

### 1b. KEY FILE, BASE ROM AND POSITIONED ROM

Three things are kept distinct:

- the **key file** - the whole file both sides hold (a picture, an MP3, random bytes, an exchanged secret);
- the **base ROM** (`BASE`) - the key file read from its start. Only the position header is dereferenced here;
- the **positioned ROM** (`ROM`) - the ROM every other header and every data address in this document refers to: 256 bytes (512 nibbles) of the key file starting at the position's offset.

**The position rule.** A position is a whole number from **0 to 100**. All arithmetic is integer, truncated:

```
offset = (key_file_size / 100) * position        // divide first, then multiply
ROM[i] = KEY[(offset + i) mod key_file_size]     // i = 0 .. rom_length - 1
rom_length = min(256, key_file_size)            // in bytes
```

- The offset is always a whole **byte** of the key file, for this nibble configuration too: the positioned ROM is 256 bytes from that byte, each split high nibble then low.
- Reading that reaches the end of the key file carries on from its first byte (wrap-around).
- A key file shorter than the ROM gives all of itself, from the offset round.
- Position 0 is the start of the key file. Position 100 lands within the last 100 bytes and wraps into the start.
- The division comes first so the sum stays inside 32 bits for any file a 32-bit machine can hold.
- The rule needs the key file's exact size in bytes. A filing system that only counts records (CP/M's 128-byte records) gives a different offset unless the true length is known.

The position is a selector, not a secret: there are only 101 of them. The confidentiality is in the key file, as everywhere else in ZOSCII.

---

### 1c. POSITION HEADER (PH) — 2 Addresses (1 byte each = 2 bytes)

| Header | Size | Dereference |
|--------|------|-------------|
| **PH1** | 1 byte | `BASE[PH1]` = low nibble of the position |
| **PH2** | 1 byte | `BASE[PH2]` = high nibble of the position |

**Total position header size:** 2 × 1 = 2 bytes

```
position = (BASE[PH2] << 4) | BASE[PH1]
```

The position is a composed value, built from two addresses exactly as every other composed value in this configuration (section 1a).

PH1 and PH2 are addresses into the base ROM's first 256 nibbles. PH comes first in the file, before FH. A position above 100 is not a microBRICS2 file: the decoder stops.

---

### 2. FILE HEADER (FH) — 6 Addresses (1 byte each = 6 bytes)

| Header | Size | Dereference |
|--------|------|-------------|
| **FH1** | 1 byte | `ROM[FH1]` = low nibble of Block 1 offset |
| **FH2** | 1 byte | `ROM[FH2]` = high nibble of Block 1 offset |
| **FH3** | 1 byte | `ROM[FH3]` = low nibble of Block 1 size |
| **FH4** | 1 byte | `ROM[FH4]` = high nibble of Block 1 size |
| **FH5** | 1 byte | `ROM[FH5]` = prefix length |
| **FH6** | 1 byte | `ROM[FH6]` = suffix length |

**Total file header size:** 6 × 1 = 6 bytes

All six are dereferenced in the **positioned ROM** (section 1b), as is everything from here on. FH5 and FH6 each point to a ROM position whose value is 10 or greater; that value is the length of a random prefix / suffix byte array. FH1/FH2 and FH3/FH4 can point to odd or even positions, shifting all addresses by one nibble from the start or end without an attacker knowing which. The prefix hides where the message starts; the suffix hides where it ends (defeating a backwards walk).

---

### 3. FILE STRUCTURE

```
[PH][FH][Prefix][Block 1][Block 2]...[Suffix]

PH:       [PH1][PH2]                       (2 bytes, dereferenced in the base ROM)

FH:       [FH1][FH2][FH3][FH4][FH5][FH6]  (6 bytes)
Prefix:   random bytes                     (length from ROM[FH5])
Payload:  [Block 1][Block 2]...            (variable)
Suffix:   random bytes                     (length from ROM[FH6])
```

**BRICS uses multiple blocks (N ≥ 1), each with its own offset and size.** The same address decodes to a different value in different blocks, because each block re-offsets the ROM. The file header points at block 1; each block's header points at the next. The chain terminates when the payload region (bounded by the known suffix length) is consumed — the final block's "NEXT block" values are unused noise. A single-block BRICS file (N = 1) is exactly an UNSIGNAL file. Everything after PH is exactly a microBRICS file against the positioned ROM.

---

### 4. BLOCK HEADER (BH) — 4 Addresses (1 byte each = 4 bytes)

| Header | Size | Dereference |
|--------|------|-------------|
| **BH1** | 1 byte | `ROM[BH1]` = low nibble of NEXT block offset |
| **BH2** | 1 byte | `ROM[BH2]` = high nibble of NEXT block offset |
| **BH3** | 1 byte | `ROM[BH3]` = low nibble of NEXT block size |
| **BH4** | 1 byte | `ROM[BH4]` = high nibble of NEXT block size |

**Total block header size:** 4 × 1 = 4 bytes

---

### 5. BLOCK STRUCTURE

```
Block N:
  [BH1][BH2][BH3][BH4][Data bytes...]

  BH1 = 1 byte ADDRESS → ROM[BH1] = low nibble of NEXT block offset
  BH2 = 1 byte ADDRESS → ROM[BH2] = high nibble of NEXT block offset
  BH3 = 1 byte ADDRESS → ROM[BH3] = low nibble of NEXT block size
  BH4 = 1 byte ADDRESS → ROM[BH4] = high nibble of NEXT block size

  next_offset = (ROM[BH2] << 4) | ROM[BH1]
  next_size   = (ROM[BH4] << 4) | ROM[BH3]

  Data = bytes encoded using CURRENT block's offset
       → One dereference: ROM[offset + address]
```

---

### 6. DECODING

```
position      = (BASE[PH2] << 4) | BASE[PH1]     // base ROM: the key file from its start
if position > 100: stop                          // not a microBRICS2 file
offset        = (key_file_size / 100) * position
ROM           = 256 bytes of the key file from offset, wrapping

block1_offset = (ROM[FH2] << 4) | ROM[FH1]
block1_size   = (ROM[FH4] << 4) | ROM[FH3]
prefix_len    = ROM[FH5]
suffix_len    = ROM[FH6]

Skip prefix_len bytes

// Block 1
Read BH1, BH2, BH3, BH4
next_offset = (ROM[BH2] << 4) | ROM[BH1]
next_size   = (ROM[BH4] << 4) | ROM[BH3]
Decode block1_size bytes using ROM[block1_offset + address]

// Subsequent blocks (BRICS N>1; UNSIGNAL has none)
Read BH1, BH2, BH3, BH4
next_offset = (ROM[BH2] << 4) | ROM[BH1]
next_size   = (ROM[BH4] << 4) | ROM[BH3]
Decode previous_next_size bytes using ROM[previous_next_offset + address]

// Continue until the payload region is consumed
Skip suffix_len bytes
```

The decoder does not look for an end-of-chain marker. The payload region is bounded up front by the known `suffix_len`; the decoder walks blocks only within that region and stops when it is consumed. The final block's BH is decoded but its "NEXT block" values are never used — they are indistinguishable from the surrounding noise, which is intended.

---

### 7. CORE LOGIC (MINIMAL)

The block/offset/padding machinery above wraps plain ZOSCII. The underlying encode/decode is address-size-agnostic and is the same operation in every configuration:

```javascript
// Minimal ZOSCII (Internal)
encode = (r,m) => [...m].map(c => [...r].map((b,i)=>b==c?i:[]).flat().sort(()=>Math.random()-.5)[0]);
decode = (r,a) => a.map(a => r[a]).join('');
```

For each message value, collect every ROM index holding that value and pick one at random; decode is `ROM[address]`. ZOSCII itself remains under the MIT license; the BRICS layer is under UNINTELLIGENCE SOFTWARE LICENSE v2.0.

---

### 8. SUGGESTED IMPLEMENTATION: BLOCK SIZE WHEN ENCODING

*Encoder-only guidance, not a wire-format requirement. The decoder reads each size from the headers and follows it; only the encoder applies this. Implementations are free to choose their own range.*

**Recommendation:** choose each block's size as a random element count — a reasonable default is **between 128 and 512** — drawn **independently per block**. The range is not fixed by the scheme.

Per-block offsets mean the same address decodes to a different value in different blocks; this is the primary strengthening and holds even for fixed-size blocks. Randomising the size per block replaces a single known structural template with a per-block combinatorial constraint: a candidate ROM must produce a length chain in which every block independently lands in the chosen range and the chain fits the payload. There is nothing to brute-force in the usual sense — every ROM decodes to plausible output — so the only cheap attack is *discarding* made-up ROMs whose decoded block-length chain does not fit the file; random per-block sizing forces each such decision to satisfy an independent length constraint at every block.

**No CSPRNG is required.** The size randomness selects block sizes only; it carries no security. An attacker without the ROM cannot read any block size, offset, or content regardless of how predictably the sizes were chosen. The confidentiality is in ROM secrecy, exactly as everywhere else in ZOSCII — never in a random number generator.

---

### 8a. SUGGESTED IMPLEMENTATION: CHOOSING THE POSITION WHEN ENCODING

*Encoder-only guidance, not a wire-format requirement. The format allows any position from 0 to 100; the decoder follows whatever PH gives. Only the encoder applies this.*

**Recommendation:** draw the position at random from **10 to 90**, independently for every message.

- Away from the start, the ROM is clear of whatever structure the key file opens with - a JPEG's header and tables are the same from picture to picture out of one camera, which matters most for a small ROM.
- Away from the end, a small ROM does not wrap into the start, and anything a device appends after the content is avoided.
- A key file that is unpredictable throughout (random bytes, an exchanged secret) may use the whole of 0 to 100.

**Finding the address.** For each of the position's two nibbles: choose a random starting place in the first 256 nibbles (the first 128 bytes) of the base ROM, and walk forward - round the end to the beginning - until a nibble holding the wanted value is met. That place is the address. Arriving back at the start without meeting it means the base ROM has no such value and the key file cannot be used; a ROM fit for microBRICS always has one, since every nibble value must be present for its headers.

**No CSPRNG is required.** The randomness selects a position and an address only; it carries no security.

---

### 9. SUGGESTED IMPLEMENTATION: REGIME 1 — EFFECTIVE ROM SIZE AND SLIDING WINDOW

*Default offset regime (`-r1`). One reasonable way to derive an effective ROM size and sliding window from the actual ROM size, so the 8-bit pointer behaves sensibly across small and large ROMs. Suggested, not normative — encoder and decoder must agree. All percentage math uses integer division, truncated — never floating point with rounding.*

**Variables:**

```
x  = actual ROM size in nibbles
xp = (x * 2) / 100                 // 2% of x, integer division
t1 = 256 + (256 * 2) / 100          // = 261 — fixed Rule-1 trigger (2% of 256, not of x)
```

**Rule 1 — small ROM (`x < t1`):**

```
effective_size (y) = x - xp
sliding_window (w) = xp
```

**Rule 2 — medium ROM (`t1 <= x < 512`):**

```
effective_size (y) = 256
sliding_window (w) = 512 - x - xp
```

**Rule 3 — large ROM (`x >= 512`):**

```
effective_size (y) = 256
sliding_window (w) = 256
```

The offset derived from the FH pointer, and the ZOSCII addressing, operate against the effective size and sliding window — not the raw ROM size. Encoder and decoder must apply the same scheme or files will not round-trip.

**Rule 1 is a bonus:** because the sliding window shifts where addressing effectively starts each session, a given address does not resolve to the same underlying ROM nibble from one encode to the next. Completely different messages can produce the exact same address stream on the same ROM — an observer seeing overlapping address sequences learns nothing about whether the underlying messages are related. This holds even on ROMs far below 256 positions. The cost is proportional: `effective_size` and `sliding_window` are drawn from the same pool (`y + w = x`), so a ROM cannot have both a full 256 positions of address space and the maximum window count at once.

---

### 10. SUGGESTED IMPLEMENTATION: REGIME 2 — ADDRESS-SPACE WRAP-AROUND

*Second offset regime (`-r2`), backward compatible with Regime 1: `hl mod window_size` is a no-op on any address a Regime 1 encoder produced. Suggested, not normative; encoder and decoder must agree.*

**When to use Regime 2.** Where the cyclic repetition it creates does not leak. The clearest case is BRICS applied per block: the full address space is used within each block, and the blocks of a message have no correlation to each other, so per-block wrapping exposes no cross-block pattern. Choose Regime 2 where the wrapped address space is confined to a unit (a block, a segment, a session) with no exploitable relationship to any other unit. Where one flat address space spans correlated content, prefer Regime 1.

**What it does.** Regime 1 leaves the address space beyond the window unused when the window is smaller than the full address space (256 positions). Regime 2 wraps the address space around the window — addresses use the **full** address space, and on read the decoder folds each back in:

```
hl = hl mod window_size
ld a, (hl)
```

So a smaller window still gives full addressing — addresses past the window wrap back and re-use it from the start. At the limit, a **1-nibble ROM backs the full address space**: that single value has 256 instances (every address mods to 0). Any ROM size, however small, can back the full address space this way — provided it contains the values the message needs.

**Encoder side.** The encoder wraps too, expressed as cycling: it walks the window recording positions for each value, and at the window end cycles back to the start until the instance list spans the full address space. Encoder cycling and decoder `hl mod window_size` are the same wrap from both ends.

**The repeating pattern is still secret.** A small ROM wrapped to fill the address space is the small ROM repeated cyclically. This is not a leak: the pattern *is* the ROM, and the ROM is secret. Without the ROM the repetition is unreadable; with it, an observer would simply decode.

**Floor.** The ROM must still contain every value the message uses — wrapping supplies many instances of the values present, it cannot conjure an absent value. A 1-nibble ROM is the degenerate case: it can only encode a message of that single nibble value.

---

### 11. SUMMARY

| Element | In file | Dereference | Result |
|---------|---------|-------------|--------|
| **PH1** | 1 byte addr | `BASE[PH1]` | low nibble of the position (0..100) |
| **PH2** | 1 byte addr | `BASE[PH2]` | high nibble of the position |
| **FH1** | 1 byte addr | `ROM[FH1]` | low nibble of Block 1 offset |
| **FH2** | 1 byte addr | `ROM[FH2]` | high nibble of Block 1 offset |
| **FH3** | 1 byte addr | `ROM[FH3]` | low nibble of Block 1 size |
| **FH4** | 1 byte addr | `ROM[FH4]` | high nibble of Block 1 size |
| **FH5** | 1 byte addr | `ROM[FH5]` | prefix length |
| **FH6** | 1 byte addr | `ROM[FH6]` | suffix length |
| **BH1** | 1 byte addr | `ROM[BH1]` | low nibble of NEXT block offset |
| **BH2** | 1 byte addr | `ROM[BH2]` | high nibble of NEXT block offset |
| **BH3** | 1 byte addr | `ROM[BH3]` | low nibble of NEXT block size |
| **BH4** | 1 byte addr | `ROM[BH4]` | high nibble of NEXT block size |
| **Data** | 1 byte addr | `ROM[offset + address]` | actual byte |


`BASE` is the key file from its start; `ROM` is the key file at the position (section 1b).

---

**Block Reinforced Index Confidentiality Scheme: Block-level ambiguity. File-level security. Indirection everywhere.**