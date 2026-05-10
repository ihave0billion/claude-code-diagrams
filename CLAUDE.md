# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Project overview

This directory is a workflow for producing Cisco ACI / NX-OS network-topology deliverables from a Bill of Materials. It is not a software project — there is no build, test, or lint. The "code" is the procedure encoded in the steps below.

**Inputs (already in this directory):**
- `BOM.xlsx` and/or `BOM.pdf` — authoritative device list. **Read first.** If both are present and disagree, the .xlsx wins. If only the .pdf is present, that is sufficient.
- `Example Diagram.skeleton.drawio` — 2-tab (Physical, Logical) layout template. Geometry, cell IDs, and connections are byte-identical to the original full diagram; image cells reference `file:PNG/<name>.<ext>` instead of inlining base64.
- `Example Diagram.skeleton.README.md` — documents how to inflate the skeleton into a real .drawio: replace each `image=file:PNG/<name>.<ext>` reference with an `image=data:image/<mime>;base64,<b64>` data URI per the PNG-sizing rules later in this file. Read this before touching the skeleton.
- `Example Rack Elevation.xlsx` — template for Step 2.
- `PNG/` — Cisco rack-front icons referenced by the skeleton and reused for any from-scratch build.

**Outputs (all placed in `deliverables/`):**
- `<SITE>-<technology>-physical-logical.drawio` (e.g., `EDC1-ACI-physical-logical.drawio`)
- `<SITE>-<technology>-physical-logical.pdf` — one PDF page per drawio tab; no overflow
- `<SITE>-<technology>-physical-logical.svg`
- `<SITE>-<technology>-physical-logical.xml` (drawio XML export)
- `<SITE>-<technology>-rack-elevation.xlsx`
- `<SITE>-<technology>-prompt-improvements.md` — feedback on this prompt plus a self-contained prompt for the next session

**End-to-end procedure:** read BOM → run Step 0 interview → build (or inflate the skeleton into) the .drawio per Step 1 → build the rack-elevation .xlsx per Step 2 → export to PDF / SVG / XML → write the prompt-improvements .md.

# Step 0 – Interview (ask ONE question at a time)
**Procedure:** ask ONE question, wait for the user's answer, then ask the next. Do NOT batch questions or present a long form. Skip any question whose answer is already unambiguous from the BOM, but confirm the inferred answer with the user before moving on. Capture every answer so it can be cited in the final Prompt Improvements doc.

**First, ask:** any conflicts, concerns, or missing information that would prevent completing all deliverables in this session?

**Then walk through these design questions, one at a time:**

1. **Technology** – ACI or NX-OS? (often inferable from BOM if APIC is present; confirm)
2. **Switches per rack** – how many leaf switches per rack? (default: 2)
3. **APIC nodes** – how many APIC nodes? (default: 3 for ACI; "none" for NX-OS)
4. **Nexus Dashboard nodes** – how many? (default: 0)
5. **Server NICs per server** – how many NICs per server? (skip if no servers in BOM)
6. **Server connection type** – vPC or active/standby?
7. **Server NIC port mapping** – e.g., NIC1 → LF1, NIC2 → LF2
8. **NIC port speed** – e.g., 10G, 25G, 100G
9. **Mgmt / OOB switch SKU** – does not connect to spines (e.g., N9K-C9348GC-FX3)
10. **Uplinks per leaf (total count)** – how many fabric uplinks does each leaf have in total? (default: 2 = one to each of 2 spines)
11. **Uplinks per spine, per leaf** – of those uplinks, how many go to each spine? (e.g., 4 total → 2 to each of 2 spines; 2 total → 1 to each of 2 spines)
12. **Spine port operating speed** – e.g., 400G, 100G, 40G. State the *operating* speed, not the port's max capability.
13. **Leaf uplink port operating speed** – e.g., 400G, 100G, 25G. State the *operating* speed; this can differ from the physical port capability — for example, a 400G-capable QSFP-DD port may operate at 100G when feeding a 4:1 breakout. Confirm both the physical port spec (e.g., "E1/49 is 400G-capable") and the operating speed (e.g., "running at 100G").
14. **Optic SKUs and breakout topology** – which optic SKU on the spine side (e.g., `QDD-400G-SR4.2-BD`)? Which optic SKU on the leaf side (e.g., `QSFP-100G-SR1.2`)? Confirm the topology: **1:1** (each spine optic ↔ one leaf optic) or **breakout** (one spine optic ↔ *N* leaf optics via MPO patch panel + MPO-to-LC breakout cable, where *N* = spine_speed ÷ leaf_speed). If the BOM contains a patch panel SKU **and** an MPO-to-LC breakout cable SKU, pre-fill "breakout" with *N* derived from Q12 ÷ Q13 and ask the user to confirm rather than asking blank.
15. **Physical style** – literal (every switch, every link, every port label – wide canvas ~5500 px, best for as-built docs) OR pod abstraction (1–2 representative leaf pairs in detail, then `[× N more identical]` annotation, cleaner for design reviews)?
16. **Controller placement** – which rack(s) host the APIC / Nexus Dashboard?
17. **Spine rack** – which rack hosts the spines? (e.g., R01)
18. **L3Out / external connections** – describe (e.g., dual peer to cloud icon)
19. **OOB drawn?** – yes or no
20. **Target physical page layout** – single page or tiled?
21. **Logical color convention** – e.g., SP1=blue, SP2=blue, server vPC=black, LF=blue
22. **Site name + classification** – site identifier (default EDC1; if more than one site, enumerate with DC prefix) and classification U/S/T (default U)
23. **Rack numbering** – use BOM-provided rack numbers if present; otherwise sequentially assign R01, R02, …

**BOM is authoritative.** If any interview answer conflicts with the BOM, the BOM wins; flag the substitution in the Prompt Improvements doc.

# Step 1 Create a draw.io diagram
using **Example Diagram.skeleton.drawio** as a starting point (see `Example Diagram.skeleton.README.md` for how to inflate it back into a fully-rendered .drawio), please create a 2 tab Draw.IO diagram — **Tab 1: Physical, Tab 2: Logical**. Do NOT create a third tab.

- Use BOM.xlsx and BOM.pdf for the list of devices
- BOM access: Make sure BOM.xlsx is "Always keep on this device" in OneDrive before running OR BOM.pdf is readable. Read BOM.xlsx or BOM.pdf FIRST. If unreadable, STOP and ask. **The BOM is authoritative for SKUs and counts.** If interview answers conflict with the BOM, the BOM wins. List every device count and every SKU substitution in Prompt Improvements.
- Tab1 should represent the physical diagram with port to port connections between spines and leaf switches, and between leaf switch to servers if any servers are present in the design. 
- - Tab 1 layout shall have Spine switches on the left and right sides of the diagram, wich all leaf and border leaf switches in the middle between them - the leaf and border leaf switches must be aligned vertically as one column between the spine switches
- - **No overlapping links, on either tab.** Each leaf's uplink must be individually traceable. Same-direction links draw in parallel with distinct `entryY`/`exitY` per edge; brief crossings OK, parallel overlap not OK. Applies to leaf↔PP and PP↔spine independently if a patch panel is in scope.
- - **Physical tab — parallel routing.** Use `edgeStyle=none` (straight lines), with each leaf row contributing distinct `entryY` values on the spine/PP face (e.g. `entryY = (leaf_y_center - rect_y) / rect_h`). Don't rely on drawio's auto-router.
- - **Logical tab — straight lines, never `orthogonalEdgeStyle` for the leaf fan.** Orthogonal routing merges adjacent leaves' lanes and produces visually overlapping uplinks (e.g. LF1 and LF2 sharing the same vertical lane). Use `edgeStyle=none`. Per-leaf: `N` distinct top-edge exit points at `exitX = (j+0.5)/N` for uplink `j ∈ 0..N-1`. Per PP/spine: `N×leaves` distinct bottom/top-edge entry points at `entryX = (slot+0.5)/(N×leaves)`. Space leaf icons wide enough that diagonal lines don't visually merge (≥ leaf-width × N apart). Single-link control-plane edges (e.g. ND↔fabric) may use orthogonal routing — the rule is about fans, not isolated edges.
- - **Breakout cabling — dashed fan inside each PP.** When the design uses N:1 breakout (e.g. 400G ↔ 4×100G), draw the breakout mapping inside each patch-panel rectangle on the Physical tab: floating-endpoint dashed lines connecting each MPO-side endpoint to its `N` corresponding LC-side endpoints. This visualizes the 4:1 mapping at a glance and matches as-built cabling.
- for the physical leaf and border leaf switches, use pictures the PNG folder 
- for the spine switches use a logical narrow rectangle that stretches up and down as far as needed to allow connections between the spines with all leaf switches and place a PNG of the spine switches in the middle of the rectangle
- the diagram should represent the final cabled topology using the devices in the BOM
- Use .png images of each component in the physical diagram
- Reuse the objects in **Example Diagram.skeleton.drawio** for the logical diagram tab, use them to represent Physical layer abstraction (spines, leaves, controllers).
- the finished draw.io diagram should be placed in the deliverables folder
- after creation of the diagram, create a .md text document in mark down format, that describes what changes to this prompt could improve future diagrams. Then use that feedback to create a prompt (within the same .md file) to carry over prompt improvements to the next session.
- if the design is ACI, there shall never be vPC peer-link between leaves nor any port-channels between the leaf switches. 

## Default port assignments
- **Uplink port allocation per leaf model:** use the conventional `E1/49 → SP01, E1/50 → SP02` for 93180YC-FX3 and 93400LD-H1; `E1/53/54` for 9348GC-FX3. State which ports you actually plan to patch.
- **Spine port plan:** assign spine ports sequentially.

## Host naming convention
**Pattern:** `SITEX-CLASSIFICATION-RACK-ROLE-DEVICENUMBER`
- **SITEX** = EDCX (e.g., EDC1, EDC2; if more than one site, enumerate with DC prefix)
- **CLASSIFICATION** = U, S, or T (U = unclassified, S = secret, T = top secret; assume U if not given)
- **RACK** = use any document provided that has rack numbers; otherwise sequentially assign R01, R02, etc., assuming 2 leaf switches per rack
- **ROLE** = LF (leaf), SP (spine), BL (border leaf)
- **DEVICENUMBER** = switch number in the rack (e.g., first switch = 1, second = 2 → LF1, LF2)
- **Hostname regex:** `^EDC\d-(U|S|T)-R\d{2}-(LF|BL|SP)\d+$`
- Border-leaf hostnames use **BL** (never LB).

## Verification hooks
- Spine port count used must equal sum of leaf uplinks. If the leaf-side and spine-side operating speeds differ (Q12 vs Q13), account for the breakout factor: spine *physical* ports used = leaf uplinks ÷ (spine_speed ÷ leaf_speed); spine *logical lanes* used = leaf uplinks.
- Every leaf must have the configured number of uplinks per Q10, distributed across spines per Q11 (default: 2 uplinks total, 1 per spine).
- Every server must have NIC1 → LF1 and NIC2 → LF2 in the same rack.
- Every device hostname must satisfy the regex above.

## Do not draw
- No power
- No console wiring
- No SmartNet / license info on the icons
- No serial numbers

# Step 2 Create an excel spreadsheet to visualize rack elevation
- using Example Rack Elevation.xlsx create a rack elevation diagram in excel based on the physical diagram
- **Rack height: 44 RU max.** Show U1–U44 as the body of each rack column.
- **Patch panels sit above U44** in a separate, clearly-labelled "overhead / patch-panel zone" band above the U44 row (modelling overhead cable tray / overhead PP enclosures). Do not assign U-numbers ≥ 45 to PP rows; label them as overhead instead.

# Image embedding
- Embed icons as base64 data URIs in `style=…;image=…`. drawio inlines per cell (no shared-image table); total file size ≈ icon_count × per-icon b64 size. Keep `.drawio` < 20 MB.
- **Critical: URL-encode the `;` between mime and base64 as `%3B`**, e.g. `image=data:image/webp%3Bbase64,UklG…`. drawio's style parser splits on `;` and silently truncates `image=data:<mime>;base64,…` at the first inner `;`, leaving empty rectangles with a broken-image icon on the Physical tab. The Electron URI loader decodes `%3B` back to `;` at render time, so the encoded form is functionally identical and renders correctly.
- Cell style: `shape=image;aspect=fixed;imageAspect=1;image=<encoded-uri>`. drawio letterboxes; no stretching.
- Source aspect: rack-front view (~10:1 for 1RU, ~5:1 for 2RU). For perspective shots / top-downs, substitute the closest rack-front from the same family and note the substitution.
- Resize before encoding (`source_width = 2 × rendered_cell_width`):
  - 1RU leaves / BL: ~260 px  •  Spines: ~400 px  •  Servers / APICs / ND nodes: ~220 px
- Format: schematic line-art → PNG palettized to 128 colors; photographic → WebP q80. Use PIL `optimize=True`.
- If `.drawio` > 20 MB: report dominant icon class (count × b64 size), shrink it, or drop to leaf-pair pod abstraction.

# exports of Diagram for customers without draw.io
- also create a PDF export of the tabs of the draw.io diagram file for customers who cannot open draw.io. Each diagram should fit on a PDF page and not stretch multiple pages.
-also create XML and SVG export formats to give customers more choices to open the diagrams in. 
