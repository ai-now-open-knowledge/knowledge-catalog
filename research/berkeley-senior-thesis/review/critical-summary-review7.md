# Review 7 — Verbatim Verification / Citation Anchors, Batch 1

**Status:** partial verified scan landmarks; **not** a full second-pass verbatim critical edition.

## Work actually completed

1. Examined original PDF images for pages **7–10** and Endnotes page **33**.
2. Visually located and recorded **10 numbered superscript anchors**: 1–2 on PDF p. 7; 3–6 on p. 8; 7 on p. 9; 8–10 on p. 10.
3. Recorded each marker's nearest identifiable original passage and corresponding thesis printed page (PDF index −2 for main text).
4. Preserved all **34** Review 6 editorial endnote entries; updated no author text, only a separate citation apparatus.
5. Flagged a **numbering artifact**: the Endnotes scan appears to print repeated superscript `1` glyphs for successive entries; handwritten ordinal labels exist in the margin. Therefore matching the 10 body markers to the first ten note descriptions is a **provisional inference from sequence**, not verified original note numbering.
6. Packaged source-page image witnesses for independent checking of anchors 1–10.

## Findings and qualifications

- **Marker verification:** `body_marker_status=scan_verified` records a numeral visible at a specific text passage in the source image. This is stronger than keyword-based candidate matching.
- **Endnote assignment:** `endnote_entry_position_status=provisional_sequential_mapping` records the apparent order of entries in Endnotes, *not* an authenticated printed note number.
- **Bibliography claims:** bibliographic years and authors may disagree with Endnotes as documented in Review 6; no external bibliographic correction is asserted here.
- **Transcription status:** passages on most other pages still have mixed OCR quality. No claim of full manuscript proofreading.

## What remains

- Verify body markers 11–34 page by page and test whether the Endnotes order corresponds throughout.
- Resolve source title/year discrepancies by edition-aware bibliographic research, separately from original transcription.
- Transcribe the page 2 table of contents and annotations independently.
- Dual-pass proofread printed pages 1–30 including the conclusion's unresolved scan zones.

## Reproducibility

- Source PDF is unchanged; `source-pdf-sha256.txt` identifies it.
- The source image witness copies in `review/scan-witness-pages-07-10/` are JPEG derivatives; consult the original PDF for fine typographic and handwritten details.
- `verified-body-anchors-review7.json` and `.csv` contain machine-readable evidence status.
- The read-only editorial layer does not manufacture fully linked Markdown footnotes.
