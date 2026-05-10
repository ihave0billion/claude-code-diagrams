# Prompt improvements – MEL1 NX-OS session

Captured during the run that produced `MEL1-NXOS-physical-logical.drawio` and the supporting deliverables.

## What worked

- The Step 0 interview ran clean as a one-question-at-a-time loop. Confirming BOM-inferred answers (technology, controller count, no-server, no-OOB) without re-asking saved time.
- The skeleton + skeleton-README inflate procedure (image refs → base64 data URIs) is the right factoring. Output `.drawio` finished at 303 KB versus the 20 MB ceiling, with no need to fall back to pod abstraction.
- Drawio Desktop CLI (`/Applications/draw.io.app/Contents/MacOS/draw.io --export …`) handled PDF / SVG / XML cleanly. PDF came out as 2 pages (one per tab), each cropped to content — no manual page-fit work needed.

## What slowed the session down or required correction

1. **Optic / breakout question was not in CLAUDE.md.** The user explicitly asked for it mid-interview. The BOM strongly implied 400G→4×100G breakout (QDD-400G-SR4.2-BD spine optics + PP-216X100G-MMF + CB-M12-4LC-MMF30M breakout cables) but a future session shouldn't have to re-derive this from optic part numbers. **Add as Step 0 question 19 or 9.5**, with a built-in BOM-inference step: if the BOM has an MPO-to-LC breakout cable + a patch panel SKU, propose breakout and ask the user to confirm.

2. **Hostname regex is too tight on two axes.**
   - It only allows the literal site prefix `EDC<digit>`. The user wanted `MEL1` (city code). The regex needed loosening to `^[A-Z]{3,4}\d-…`.
   - It enumerates only `LF|BL|SP` for the role. Controllers (APIC, ND) don't fit. In this session ND nodes were named `MEL1-U-R01-ND1` etc., which fall outside the regex.
   - Proposed replacement: `^[A-Z]{3,4}\d-(U|S|T)-R\d{2}-(LF|BL|SP|ND|APIC)\d+$`.

3. **CLAUDE.md doesn't distinguish site display name from site hostname code.** This session needed both: "Melbourne" in titles/legends, "MEL1" in hostnames. **Add an interview question pair** (or split #17 into two): site display name + site code, where the code is what flows into the regex.

4. **No PDF tooling on a fresh Mac.** First read of BOM.pdf failed because poppler-utils wasn't installed. Recovered by `pip install --user pypdf`. **Add a one-line prerequisite** to CLAUDE.md: "If BOM.pdf is the only BOM and `pdftoppm` is missing, install pypdf in user-space rather than poppler system-wide."

5. **Breakout port notation is undefined.** CLAUDE.md says "assign spine ports sequentially" but says nothing about subport syntax for breakout. This session used `E1/X/Y` where Y ∈ {1..4}. The verification hook *"Spine port count used must equal sum of leaf uplinks"* also needs a breakout-aware variant: with 4:1 breakout, *physical spine ports used = ceil(leaf_uplinks / 4)*; *logical lanes used = leaf_uplinks*. Both should pass.

6. **Patch panels aren't mentioned in CLAUDE.md but matter in literal style.** For breakout designs, the patch panel is a real physical device that the user (and customer) will install. The Physical tab benefited from a one-line legend mention plus per-PP rectangles in the Logical tab. **Add a guideline:** "If the BOM contains a patch panel SKU, draw it as a labeled rectangle between spine and leaves on the Logical tab and reference it in the Physical legend."

7. **Leaf SKU substitution is BOM-driven but easy to miss.** The BOM shipped `N9348Y2C6D-SE1U` — explicitly labeled in the BOM as the *"Replacement for Nexus 93180YC-FX3"*. CLAUDE.md's uplink convention only names `93180YC-FX3` and `93400LD-H1`. **Generalize:** "E1/49→SP1, E1/50→SP2 applies to the 93180YC-FX3 family, including the SE1U replacement and any future drop-in replacement that keeps the 48-port-25G + 2-port-100G layout."

8. **Backup-file drift.** `claude_backup.md` started byte-identical to `CLAUDE.md` and was deleted this session, but the pattern of keeping a manual backup of the prompt file is risky — it silently goes stale the moment CLAUDE.md is edited. If the user wants a backup, suggest a git-tracked snapshot or a date-stamped copy, not a sibling file with no diff hooks.

9. **Filename convention has only one tested instance.** The proposed pattern `<SITE>-<technology>-…` left the technology slug ambiguous (`NX-OS` vs `NXOS`). This session standardized on `NXOS` (no hyphen) for filenames, `NX-OS` (with hyphen) for display labels. Worth pinning in CLAUDE.md.

## Next-session prompt (self-contained — paste into a fresh Claude Code session)

```
You are running the workflow described in CLAUDE.md to produce a 2-tab drawio
diagram + rack elevation .xlsx + PDF/SVG/XML exports + a prompt-improvements
.md, all in deliverables/. Read CLAUDE.md and BOM (.xlsx if present, otherwise
.pdf) before doing anything else.

Apply these refinements to the workflow:

INTERVIEW
- Ask one question at a time, per CLAUDE.md.
- Add as question 19 (after rack numbering): "Spine optic SKU? Leaf optic SKU?
  1:1 (e.g. 400G ↔ 400G) or breakout (e.g. 400G QDD on spine ↔ 4 × 100G QSFP
  on leaves via MPO patch panel)?" If the BOM contains an MPO patch panel SKU
  AND an MPO-to-LC breakout cable SKU, pre-fill the answer as "breakout" and
  ask for confirmation rather than asking blank.
- Split question 17 into 17a (site display name, free text) and 17b (site code,
  3-4 letter + digit, used in hostnames).
- Skip server questions if the BOM has no servers; skip OOB questions if the
  BOM has no OOB switch SKU. Confirm both inferences before moving on.

HOSTNAME REGEX
  ^[A-Z]{3,4}\d-(U|S|T)-R\d{2}-(LF|BL|SP|ND|APIC)\d+$
- Allows city-code site prefixes (MEL1, SYD1, NYC1, …)
- Includes ND and APIC controller roles

PORT NOTATION
- Use Cisco subport syntax `E1/X/Y` for breakout (Y is the 100G subport of a
  400G physical port, 1..N where N = breakout factor).
- Verification hook variant for breakout: physical spine ports used =
  ceil(total_leaf_uplinks / breakout_factor); logical lanes = total_leaf_uplinks.

PATCH PANELS
- If the BOM contains a patch panel SKU, draw two labeled rectangles (one per
  spine) on the Logical tab between spines and leaves, and add a legend line
  on the Physical tab naming the patch panel SKU and the breakout cable SKU.
- Don't draw individual MPO trunks unless the user explicitly asks.

LEAF FAMILY
- The CLAUDE.md uplink convention "E1/49→SP1, E1/50→SP2 for 93180YC-FX3 and
  93400LD-H1" also applies to N9348Y2C6D-SE1U (BOM-described as "Replacement
  for Nexus 93180YC-FX3") and any drop-in replacement with the same
  48×25G + 2×100G uplink port layout.

FILE NAMING
- Slug technology with no hyphens: NXOS (filename), NX-OS (display).
- Outputs:
  deliverables/<SITE>-<TECH_SLUG>-physical-logical.drawio
  deliverables/<SITE>-<TECH_SLUG>-physical-logical.pdf      (one PDF, one page per tab)
  deliverables/<SITE>-<TECH_SLUG>-physical-logical.physical.svg
  deliverables/<SITE>-<TECH_SLUG>-physical-logical.logical.svg
  deliverables/<SITE>-<TECH_SLUG>-physical-logical.xml      (uncompressed)
  deliverables/<SITE>-<TECH_SLUG>-rack-elevation.xlsx
  deliverables/<SITE>-<TECH_SLUG>-prompt-improvements.md

EXPORTS
- Drawio CLI on macOS: /Applications/draw.io.app/Contents/MacOS/draw.io
  --export --format pdf --all-pages --crop --output <out.pdf> <in.drawio>
  Use --page-index N for per-page SVGs.

PRE-FLIGHT
- If poppler/pdftoppm is missing and the only BOM is .pdf, install pypdf in
  user space: `python3 -m pip install --user pypdf`. Don't try to brew-install
  poppler unless the user asks.

Don't proceed past Step 0 until the user has answered all interview questions
or explicitly accepted the inferred answers.
```
