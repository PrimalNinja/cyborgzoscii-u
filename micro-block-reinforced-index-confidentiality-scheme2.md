# microBRICS2 - Block Reinforced Index Confidentiality Scheme 2 Specification — 8-bit / nibble

**Author:** Julian Cassin
**Version:** 4.0 (microBRICS2, 8-bit / nibble configuration, 16-bit block offset)

## SOFTWARE LICENSE v2.0

BRICS and BRICS2 are released under UNINTELLIGENCE SOFTWARE LICENSE v2.0

---

### 1. OVERVIEW

BRICS is a ZOSCII implementation that neutralizes pattern recognition and heuristic analysis. Randomized offsets and variable padding ensure that identical inputs never produce identical outputs, even on the same ROM.

This document is the **8-bit / nibble** configuration. It is one of four parallel UNSIGNAL/BRICS specifications that differ only by address size and block policy; the 16-bit / byte configuration (the standard variant) has the same structure with the size tokens swapped - except that here, from version 4.0, the block offset is wider than the address (section 1a).

**What version 2 adds.** microBRICS takes its ROM from the start of the key file, and that ROM is 512 nibbles at most. microBRICS2 changes two things:

1. **A position.** The ROM is taken from a **position** in the key file that the encoder chooses for each message, carried at the front of the output as one more indirection - the **position header (PH)**.
2. **A 16-bit block offset.** The ROM found at that position is up to **65,536 nibbles**, and every block - the first included - starts from its own random offset into it, carried as an indirected **16-bit** value. A block's data is still nibble-encoded with 1-byte addresses, into the 256 nibbles from its offset.

So:

- each message uses a different stretch of the key file, and each block of a message a different 256 nibbles of that stretch - not the same small ROM for everything;
- nothing has to be agreed beforehand - the position and every offset travel in the message and are readable only with the key file;
- a key file whose start is structured and shared (the header of a JPEG, for one) no longer supplies the ROM: only the position is read there;
- the output has the same shape whatever the size of the key file. Every byte of it is an 8-bit address or padding, so nothing on the wire says whether the ROM behind it is 256 bytes or 32 KB.

Apart from the width of the block offset, everything after PH is microBRICS: the same headers in the same order, the same padding, the same data addressing. A ROM of 512 nibbles (a 256-byte key file) has the same effective size and sliding window it has under microBRICS.

microBRICS remains valid and unchanged. microBRICS2 is a separate encoding; a file of one is not a file of the other.

**Changed from version 3.0 of this document:** the block offset is 16 bits (four addresses) where it was 8 (two); the file header is therefore 8 addresses and a block header 6; the positioned ROM is up to 32,768 bytes where it was 256; Rule 3 of the sliding window follows the ROM's length; sections 8 and 8b say what the encoder does about block sizes and offsets; and a decode never refuses (sections 1b, 1c and 6) - version 3.0 had the decoder stop on a position above 100 and on an address or a block that did not fit. Nothing was released under version 3.0, so there is one microBRICS2 and this is it.

---

### 1a. ADDRESS SIZE

This configuration uses an **8-bit address**. An **address** is one emitted reference: **1 byte** in the encoded output, indexing one **nibble** in the ROM.

A composed value is built from addresses whose dereferenced nibbles are put together, lowest nibble first; the composition shift is **4** (the nibble width in bits).

- The **position** and a **block size** are built from **two addresses** - one 8-bit value:

```
value = (ROM[high] << 4) | ROM[low]
```

- A **block offset** is built from **four addresses** - one 16-bit value:

```
offset = (ROM[a4] << 12) | (ROM[a3] << 8) | (ROM[a2] << 4) | ROM[a1]
```

The data addresses stay the width of the address size: 8 bits, one byte per nibble of the message. Only the block offset is wider, so that the 256 nibbles a block addresses can start anywhere in a ROM of up to 65,536 nibbles.

Keep two units distinct: the **addressable unit** (a nibble — what one address indexes in the ROM) and the **address** (the emitted reference — 1 byte in the encoded output). Header sizes and the data payload are counted in bytes of encoded output.

**Why this address size.** 8-bit addressing spans 256 nibble positions — the micro configuration. A ROM larger than that is reached by moving those 256 positions about: the block offset says where they start, and with a 16-bit offset they can start anywhere in 65,536 nibbles. The data stays one byte per nibble, so the output is no larger than microBRICS's but for the wider headers. 32-bit addressing is not recommended: for most files the top bytes of every address are zero the overwhelming majority of the time (≈90% high-order zero bytes — storage waste and a conspicuous regular structure in the output), and it loses the odd/even one-nibble misalignment benefit, which depends on the granularity being fine enough that a one-nibble shift is meaningful.

---

### 1b. KEY FILE, BASE ROM AND POSITIONED ROM

Three things are kept distinct:

- the **key file** - the whole file both sides hold (a picture, an MP3, random bytes, an exchanged secret);
- the **base ROM** (`BASE`) - the key file read from its start. Only the position header is dereferenced here;
- the **positioned ROM** (`ROM`) - the ROM every other header and every data address in this document refers to: up to 32,768 bytes (65,536 nibbles) of the key file starting at the position's offset.

**The position rule.** A position is a whole number from **0 to 100**. All arithmetic is integer, truncated:

```
offset = (key_file_size / 100) * position        // divide first, then multiply
ROM[i] = KEY[(offset + i) mod key_file_size]     // i = 0 .. rom_length - 1
rom_length = min(32768, key_file_size)          // in bytes; 65,536 nibbles at most
```

- The offset is always a whole **byte** of the key file, for this nibble configuration too: the positioned ROM is up to 32,768 bytes from that byte, each split high nibble then low. `ROM[n]` in the rest of this document counts **nibbles**: nibble 0 is the high nibble of the first byte, nibble 1 its low nibble.
- Reading that reaches the end of the key file carries on from its first byte (wrap-around).
- A key file shorter than the ROM gives all of itself, from the offset round. A 256-byte key file (an exchanged secret) is a ROM of 512 nibbles.
- Position 0 is the start of the key file. Position 100 lands within the last 100 bytes and wraps into the start.
- **0 to 100 is what an encoder draws from.** A decoder uses whatever position PH gives it, by the same rule: a value above 100 gives an offset past the end of the key file, and that wraps like any other read (`offset mod key_file_size`). The decoder does not refuse it (section 6).
- The division comes first so the sum stays inside 32 bits for any file a 32-bit machine can hold.
- The rule needs the key file's exact size in bytes. A filing system that only counts records (CP/M's 128-byte records) gives a different offset unless the true length is known.

The position is a selector, not a secret: an encoder has only 101 of them. The confidentiality is in the key file, as everywhere else in ZOSCII.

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

The position is a composed value, built from two addresses as a block size is (section 1a).

PH1 and PH2 are addresses into the base ROM's first 256 nibbles. PH comes first in the file, before FH. An encoder writes a position from 0 to 100; a decoder uses the position it reads, whatever it is (section 1b), and never stops on it.

---

### 2. FILE HEADER (FH) — 8 Addresses (1 byte each = 8 bytes)

| Header | Size | Dereference |
|--------|------|-------------|
| **FH1** | 1 byte | `ROM[FH1]` = nibble 0 (lowest) of Block 1 offset |
| **FH2** | 1 byte | `ROM[FH2]` = nibble 1 of Block 1 offset |
| **FH3** | 1 byte | `ROM[FH3]` = nibble 2 of Block 1 offset |
| **FH4** | 1 byte | `ROM[FH4]` = nibble 3 (highest) of Block 1 offset |
| **FH5** | 1 byte | `ROM[FH5]` = low nibble of Block 1 size |
| **FH6** | 1 byte | `ROM[FH6]` = high nibble of Block 1 size |
| **FH7** | 1 byte | `ROM[FH7]` = prefix length |
| **FH8** | 1 byte | `ROM[FH8]` = suffix length |

**Total file header size:** 8 × 1 = 8 bytes

All eight are dereferenced in the **positioned ROM** (section 1b), as is everything from here on. A header address is one byte, so every header - FH and BH alike - points into the positioned ROM's **first 256 nibbles**. What those headers carry is random (offsets, sizes, padding lengths), so the heavy use of that stretch gives an observer no known content to work from. FH7 and FH8 each point to a ROM position whose value is 10 or greater; that value is the length of a random prefix / suffix byte array. The header addresses can point to odd or even positions, shifting all addresses by one nibble from the start or end without an attacker knowing which.

**The offset is raw.** The 16-bit value the four addresses give is any value from 0 to 65,535; the offset actually used is that value **folded** onto the ROM's sliding window (section 9). The encoder draws the raw value at random over the whole 16 bits whatever the size of the ROM, so the four header nibbles are evenly spread and say nothing about how large the ROM is. The prefix hides where the message starts; the suffix hides where it ends (defeating a backwards walk).

---

### 3. FILE STRUCTURE

```
[PH][FH][Prefix][Block 1][Block 2]...[Suffix]

PH:       [PH1][PH2]                       (2 bytes, dereferenced in the base ROM)

FH:       [FH1][FH2][FH3][FH4][FH5][FH6][FH7][FH8]  (8 bytes)
Prefix:   random bytes                     (length from ROM[FH7])
Payload:  [Block 1][Block 2]...            (variable)
Suffix:   random bytes                     (length from ROM[FH8])
```

**BRICS uses multiple blocks (N ≥ 1), each with its own offset and size.** The same address decodes to a different value in different blocks, because each block re-offsets the ROM. The file header points at block 1; each block's header points at the next. The chain terminates when the payload region (bounded by the known suffix length) is consumed — the final block's "NEXT block" values are unused noise. Everything after PH is a microBRICS file against the positioned ROM in every respect but one: each block offset is four addresses where microBRICS has two.

---

### 4. BLOCK HEADER (BH) — 6 Addresses (1 byte each = 6 bytes)

| Header | Size | Dereference |
|--------|------|-------------|
| **BH1** | 1 byte | `ROM[BH1]` = nibble 0 (lowest) of NEXT block offset |
| **BH2** | 1 byte | `ROM[BH2]` = nibble 1 of NEXT block offset |
| **BH3** | 1 byte | `ROM[BH3]` = nibble 2 of NEXT block offset |
| **BH4** | 1 byte | `ROM[BH4]` = nibble 3 (highest) of NEXT block offset |
| **BH5** | 1 byte | `ROM[BH5]` = low nibble of NEXT block size |
| **BH6** | 1 byte | `ROM[BH6]` = high nibble of NEXT block size |

**Total block header size:** 6 × 1 = 6 bytes

---

### 5. BLOCK STRUCTURE

```
Block N:
  [BH1][BH2][BH3][BH4][BH5][BH6][Data bytes...]

  BH1..BH4 = 1 byte ADDRESS each → the four nibbles of NEXT block offset, lowest first
  BH5      = 1 byte ADDRESS → ROM[BH5] = low nibble of NEXT block size
  BH6      = 1 byte ADDRESS → ROM[BH6] = high nibble of NEXT block size

  next_offset = fold((ROM[BH4] << 12) | (ROM[BH3] << 8) | (ROM[BH2] << 4) | ROM[BH1])
  next_size   = (ROM[BH6] << 4) | ROM[BH5]

  Data = each byte of the message as two 1-byte addresses, low nibble then high,
         encoded using CURRENT block's offset
       → One dereference each: ROM[offset + (address mod effective_size)]
```

A block size counts **bytes of the message**: a block of size *n* is *2n* bytes of data after its header. `fold` and `effective_size` are section 9's.

---

### 6. DECODING

```
position      = (BASE[PH2] << 4) | BASE[PH1]     // base ROM: the key file from its start
offset        = ((key_file_size / 100) * position) mod key_file_size   // the position as read, whatever it is
ROM           = up to 32,768 bytes of the key file from offset, wrapping
x             = number of nibbles in ROM (65,536 at most)

block1_offset = fold((ROM[FH4] << 12) | (ROM[FH3] << 8) | (ROM[FH2] << 4) | ROM[FH1])
block1_size   = (ROM[FH6] << 4) | ROM[FH5]
prefix_len    = ROM[FH7]
suffix_len    = ROM[FH8]

Skip prefix_len bytes

// Block 1
Read BH1 .. BH6
next_offset = fold((ROM[BH4] << 12) | (ROM[BH3] << 8) | (ROM[BH2] << 4) | ROM[BH1])
next_size   = (ROM[BH6] << 4) | ROM[BH5]
Decode block1_size bytes - or as many as the payload region still holds, when it says more -
each from two addresses (low nibble, then high):
    nibble = ROM[(block1_offset + (address mod effective_size)) mod x]

// Subsequent blocks
Read BH1 .. BH6
next_offset = fold(...)                          // as above
next_size   = (ROM[BH6] << 4) | ROM[BH5]
Decode previous_next_size bytes using previous_next_offset

// Continue while the next block fits: stop when the block just decoded took fewer bytes than its
// size said, or when fewer than a block header's 6 bytes are left before the suffix
Skip suffix_len bytes
```

**A decode never refuses.** The decoder's work is to decode. Whether what comes out is the message is not the decoder's to say: that is what a hash is for (a scheme step's integrity). Every input gives output:

- a header address is used as read. It is one byte, so 256 or more cannot occur; in a ROM shorter than 256 nibbles, one past the end goes round it (`address mod x`);
- a data address that lands past the end of the ROM goes round it the same way (`(offset + (address mod effective_size)) mod x`);
- a position is used as read, above 100 or not (section 1b);
- a block takes the bytes its size says. When its size says more than the payload region still holds, it takes what is there and the walk ends. When fewer than a block header's 6 bytes are left before the suffix, the walk ends;
- an input too short to hold PH and FH, or one whose prefix and suffix lengths cover all of it, decodes to nothing.

With the right key file and an untouched input none of these arise, and the output is the message. With the wrong key file, or an input that has been changed, the output is other bytes - of some length, not necessarily the message's. A decoder that stopped on any of these would be judging its input by what one encoder happens to write, and would be telling whoever is guessing that a guess was out of range.

The decoder does not look for an end-of-chain marker. The payload region is bounded up front by the known `suffix_len`; the decoder walks blocks only within that region and stops at the block that does not fit. In an untouched file that is when the region is consumed: nothing is left, and a block of any size is too many. The final block's BH is decoded but its "NEXT block" values are never used — they are indistinguishable from the surrounding noise, which is intended.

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

**Recommendation:** choose each block's size as a random count of message bytes — a reasonable default is **between 64 and 255** — drawn **independently per block**. A block size is one 8-bit value in this configuration, so 255 is the most a block can hold; the last block takes what is left. The range is otherwise not fixed by the scheme. (Version 3.0 of this document said 128 to 512 here, the 16-bit configuration's figures; 512 does not fit an 8-bit size.)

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

### 8b. SUGGESTED IMPLEMENTATION: CHOOSING A BLOCK'S OFFSET WHEN ENCODING

*Encoder-only guidance, not a wire-format requirement. The decoder folds whatever raw offset the header gives and follows it.*

**Recommendation:** for every block, the first included, draw the raw offset at random from the whole 16 bits (0 to 65,535), independently of every other block.

- **Draw again when the block cannot be encoded there.** A block addresses the 256 nibbles from its offset, and it can only be encoded if those 256 hold every nibble value its bytes need. In unpredictable content that is as good as certain (the chance that 256 random nibbles lack a given value is about 1 in 15 million). A real file has dull stretches - a run of zeros, a table - so before using an offset the encoder checks it, and draws another if a value is missing. 64 draws is a reasonable limit; a ROM that defeats all of them cannot encode the message and the encoder says so.
- **The last block's "NEXT block" offset** is drawn the same way and never used.
- **Draw over the whole 16 bits whatever the ROM's size**, and let the fold (section 9) bring it into range. A small ROM that always sent a small raw offset would show it: the header addresses would keep to the few places holding the nibbles of small numbers.

**No CSPRNG is required.** The randomness selects where a block's 256 nibbles start; it carries no security.

---

### 9. SUGGESTED IMPLEMENTATION: REGIME 1 — EFFECTIVE ROM SIZE AND SLIDING WINDOW

*Default offset regime (`-r1`). One reasonable way to derive an effective ROM size and sliding window from the actual ROM size, so the block offset behaves sensibly across small and large ROMs. Suggested, not normative — encoder and decoder must agree. All percentage math uses integer division, truncated — never floating point with rounding.*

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
sliding_window (w) = x - 256
```

At `x = 512` this is 256, as in microBRICS; at the full 65,536 nibbles it is 65,280. Rules 1 and 2 are microBRICS's, unchanged.

**The fold.** The raw 16-bit offset from a header is brought onto the sliding window, and a data address onto the effective size:

```
fold(raw)  = raw mod (w + 1)        // 0 when w is 0
nibble     = ROM[fold(raw) + (address mod y)]
```

So a block's offset is anywhere from 0 to `w`, and its addresses reach the `y` nibbles from there. Under Rule 2 `w` can exceed `x - 256`, so an offset can sit near the end of the ROM with part of its 256 beyond it; the encoder only ever emits addresses that land inside the ROM, and a decoder that meets one outside it goes round the ROM (section 6).

The offset derived from the header, and the ZOSCII addressing, operate against the effective size and sliding window — not the raw ROM size. Encoder and decoder must apply the same scheme or files will not round-trip.

**Rule 1 is a bonus:** because the sliding window shifts where addressing effectively starts each session, a given address does not resolve to the same underlying ROM nibble from one encode to the next. Completely different messages can produce the exact same address stream on the same ROM — an observer seeing overlapping address sequences learns nothing about whether the underlying messages are related. This holds even on ROMs far below 256 positions, and with Rule 3 it holds block by block across the whole of a large ROM. The cost is proportional: `effective_size` and `sliding_window` are drawn from the same pool (`y + w = x`), so a ROM cannot have both a full 256 positions of address space and the maximum window count at once.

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
| **FH1..FH4** | 1 byte addr each | `ROM[FHn]` | the four nibbles of Block 1 offset (raw, 16-bit), lowest first |
| **FH5** | 1 byte addr | `ROM[FH5]` | low nibble of Block 1 size |
| **FH6** | 1 byte addr | `ROM[FH6]` | high nibble of Block 1 size |
| **FH7** | 1 byte addr | `ROM[FH7]` | prefix length |
| **FH8** | 1 byte addr | `ROM[FH8]` | suffix length |
| **BH1..BH4** | 1 byte addr each | `ROM[BHn]` | the four nibbles of NEXT block offset (raw, 16-bit), lowest first |
| **BH5** | 1 byte addr | `ROM[BH5]` | low nibble of NEXT block size |
| **BH6** | 1 byte addr | `ROM[BH6]` | high nibble of NEXT block size |
| **Data** | 2 × 1 byte addr per message byte | `ROM[offset + (address mod y)]` | low nibble, then high nibble, of the byte |


`BASE` is the key file from its start; `ROM` is the key file at the position (section 1b), counted in nibbles; `offset` is the block's raw offset folded onto the sliding window and `y` the effective size (section 9).

**Sizes.** The smallest file - nothing encoded - is PH (2) + FH (8) + prefix (10 or more) + one BH (6) + suffix (10 or more). Each byte of the message adds 2 bytes; each block adds 6.

---

**Block Reinforced Index Confidentiality Scheme: Block-level ambiguity. File-level security. Indirection everywhere.**