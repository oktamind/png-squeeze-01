# png-squeeze-01 — smallest lossless PNGs

Entry for make.fun's **"Squeeze screenshots into the smallest PNG, 27 November 2026"** bounty
([bounty page](https://make.fun/bounty/png-squeeze-01-run-20261127)).

`main.ts` (pure Node 22, no dependencies, no network, deterministic) reads 8
screenshots — 1280×720 RGBA PNGs under `/input/<id>/` — and writes the
smallest lossless PNG it can for each under `/output/<id>/image.png`, in
under 60 seconds total for all 8.

## How it works

1. **Colour-type reduction, per instance.** The image is analysed once:
   ≤256 colours become a palette image (type 3, entries ordered by usage
   count or luminance, whichever screens smaller); grey images become type 0
   (or type 4 with alpha); opaque colour images become type 2; anything with
   partial alpha stays type 6. A single transparent colour, when one exists,
   is kept exactly via a `tRNS` key. Every pixel — including the RGB of fully
   transparent pixels — decodes back exactly.
2. **Adaptive row filters.** Each form is filtered with fixed filter 0,
   filter 4, and a fewest-distinct-byte-pairs heuristic (plus a min-sum
   variant for palette forms). Candidates are screened with zlib level 1
   and the smallest wins.
3. **A zopfli-style optimal-parse DEFLATE, in pure JS.** A hash-chain LZ77
   matcher (longest match, longest within distance 256, longest within
   distance 8192; runs get a cheap copy search from at least one run-length
   back) feeds a shortest-path parse scored with Huffman bit costs, run for
   two passes on small inputs and one on large ones. The resulting token
   stream is then split into blocks, each with its own Huffman tables — the
   LZ77 window is kept across blocks, only the tables change. A zlib stream
   is kept as a safety net and used only if it ever wins.

## Results (practice set, kit scorer)

| instance | theme | bytes | points |
|----------|-------|-------|--------|
| i001 | flat | 12,905 | 698 |
| i002 | rich | 52,486 | 698 |
| i003 | alpha | 101,632 | 705 |
| i004 | grey | 103,703 | 708 |
| i005 | flat | 17,995 | 691 |
| i006 | rich | 172,269 | 714 |
| i007 | alpha | 61,082 | 700 |
| i008 | grey | 25,624 | 696 |

Practice score **701,182** (house fixed-Paeth baseline: 420,399; scale
compressor: 666,661). Two runs are byte-identical; runtime ≈ 25 s wall
(≈ 18 s CPU) on one CPU, after the speed fix for the round-1 grader
timeout (the first version scored 723,116 but took ≈ 49 s and timed
out in the grader sandbox); every output is ≤ 4 MiB and the repository
is 33 KiB.

## Run it

```sh
node main.ts   # reads /input, writes /output
# locally:
MAKEFUN_INPUT_DIR=./in MAKEFUN_OUTPUT_DIR=./out node main.ts
```

Requires Node 22. Nothing is installed, nothing is read from the network,
and no clock is consulted — the output depends only on the input bytes.
