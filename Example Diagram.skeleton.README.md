# Example Diagram skeleton — usage notes

`Example Diagram.skeleton.drawio` is a context-cheap stand-in for the original
`Example Diagram.drawio` (490 KB, ~122 K tokens). The skeleton is 128 KB,
~30–35 K tokens — a 75% reduction — and preserves every cell, geometry,
connection, and label of the **Physical** and **Logical** tabs verbatim.
The third tab (Failure Domains) is intentionally omitted.

## What changed vs. the original

1. **Failure Domains tab dropped.** `pages="3"` → `pages="2"`. Only Physical
   and Logical remain.
2. **Embedded images replaced with file refs.** Every `style="...;image=data:image/webp;base64,UklG..."`
   is rewritten to `style="...;image=file:PNG/<name>.<ext>"`. Nothing else
   in the cell markup changes.

Everything else (cell IDs, `<mxGeometry>`, parent/child relationships, edge
endpoints, labels, font sizes, colors, ports, the spine "tall rectangle"
construction, layout coordinates) is byte-identical to the original.

## Image ref mapping

Five distinct images were embedded in the original (each reused many times).
They were identified by inspecting which cell-id prefixes referenced each
payload, cross-checked against cell labels:

| Ref in skeleton                       | Used by              | Count | Source label evidence                |
|---------------------------------------|----------------------|------:|--------------------------------------|
| `file:PNG/N9K-C9364D-GX2A.jpg`        | spine cells (`sp*`)  |     2 | label says "N9K-C9364D-GX2A 64×400G ACI Spine" |
| `file:PNG/N9K-C93180YC-FX3.png`       | leaves + border leaves (`LF*`, `BL*`) | 36 | dominant fabric leaf in this BOM     |
| `file:PNG/N9K-C93400LD-H1.png`        | secondary leaves (`LF*`) |   14 | high-speed leaf class                |
| `file:PNG/N9K-C9348C-FX3.png`         | OOB switches + mgmt-class leaves (`OB*`, `LF*`) | 43 | OOB role in CLAUDE.md                |
| `file:PNG/ND-NODE-G5S.png`            | APIC/ND nodes (`apic*`) |    3 | only ND-class image in `PNG/`        |

If any mapping is wrong, fix it once in this file — every cell using that
icon updates with a single find/replace.

## How to inflate the skeleton back into a real .drawio

A future Claude session can reconstruct a full, drawio-openable file in a
short script:

1. Read this skeleton (well within a single `Read` with `offset/limit`).
2. For each unique `image=file:PNG/<name>.<ext>` ref:
   - Read the PNG bytes from `PNG/<name>.<ext>`.
   - Re-encode per the rules in `CLAUDE.md` (PIL `optimize=True`, palettize
     line-art at 128 colors, photographic shots → WebP quality 80).
   - Base64-encode and substitute back: `image=data:image/<mime>;base64,<b64>`.
3. Write the result to `deliverables/<diagram>.drawio`.

The skeleton itself is also valid-ish XML — drawio will open it, but image
cells render as broken-image placeholders until step 2 is applied.

## Why this format (vs. alternatives)

- **Markdown spec only**: lossy. Cell coordinates and connection topology
  would have to be re-derived, and small layout decisions (parallel-routed
  links, tall-rectangle spine construction) get lost in translation.
- **YAML/JSON manifest**: more compact but requires a translator to round-trip
  to drawio XML. Two layers of fidelity loss instead of one (PNGs only).
- **Style-alias compressed XML**: would shave another ~20% off but breaks
  drawio compatibility entirely and adds an expansion step every read/write.
  Not worth the fragility for the marginal token savings.

The stripped-XML approach keeps a 1-to-1 mapping with the original file and
makes the only "lossy" step the image substitution — which is reversible by
reading 5 small PNG files.
