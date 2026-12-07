---
name: daoheng-tower-modeling
description: >
  Analyze PDF transmission-tower drawings and prepare verified, structured
  tower geometry and member data for Daoheng tower modeling. Use when extracting
  tower dimensions, classifying drawing sheets, building node/member datasets,
  validating tower geometry, exporting Excel review files, or assisting with
  Windows-based Daoheng modeling. Do not claim to create a native Daoheng model
  unless the installed version's import/API workflow has been verified.
---

# Daoheng Tower Drawing Recognition and Modeling

## Mission
Convert supplied PDF transmission-tower drawings into traceable, reviewable
engineering data, then assist a human operator with Daoheng modeling.

## Mandatory workflow
1. Inspect the PDF. Record page count, page sizes, whether selectable text exists,
   and whether pages appear scanned.
2. Render relevant pages before interpreting geometry. Keep original page
   numbers and image coordinates traceable.
3. Classify sheets: general arrangement, elevations, sections, leg details,
   crossarm details, connection details, material schedules, or unknown.
4. Extract text/vector information first. Use OCR and image analysis only where
   the PDF text/vector layer is absent or insufficient.
5. Build an evidence table. Every important value must include source page,
   evidence/region description, unit, recognition method, and confidence.
6. Resolve dimensions by cross-checking related views. Never silently reconcile
   contradictory dimensions.
7. Build nodes and members only when supported by explicit dimensions or a
   documented geometric construction rule. Mark uncertain values as null or
   `needs_review`.
8. Validate the model data before exporting.
9. Export JSON as the canonical internal format and Excel as a review/exchange
   format. Do not assume Excel is directly importable by Daoheng.
10. Inspect the installed Daoheng version and discover its actual UI/import/API
    capabilities before automating model creation.
11. Require human confirmation before irreversible actions, overwriting files,
    saving a final model, or executing an unverified UI sequence.

## Engineering rules
- Use millimetres internally unless a source explicitly requires another unit.
- Preserve original dimensions and units in the evidence record.
- Distinguish tower height, nominal/呼称 height, leg extension, and foundation
  or stub elevations. Do not treat them as interchangeable.
- Define and document the coordinate convention for each project. Default
  proposal: X = cross-line, Y = along-line, Z = vertical; origin at tower
  reference centre. Confirm this against the drawing and Daoheng version.
- Do not assume symmetry, identical faces, constant taper, or repeated panels
  unless the drawing supports that assumption.
- Member endpoints must reference existing node IDs.
- A crossing in a 2D projection is not proof of a physical connection.
- OCR output is a candidate, not an engineering fact. Critical dimensions and
  member sizes require visual verification.
- Never invent angle sections, steel grades, bolt details, node coordinates,
  or connection topology.
- Keep a link from each generated parameter/node/member to its source sheet and
  evidence record.

## Commands
Run scripts from the skill directory or pass explicit paths.

Inspect a PDF:
`python scripts/pdf_inspect.py path/to/drawing.pdf --out output/pdf_inspection`

Validate a tower JSON:
`python scripts/model_validate.py path/to/tower.json`

Export review workbook:
`python scripts/export_excel.py path/to/tower.json --out output/tower_review.xlsx`

Inspect Daoheng windows (read-only):
`python scripts/daoheng_ui.py --list-windows`

## Data contract
Read `references/model_schema.md` before creating or modifying tower JSON.
Read `references/drawing_rules.md` before interpreting drawing evidence.
Read `references/daoheng_ui_rules.md` before using desktop automation.

## Daoheng automation boundary
The initial implementation is read-only UI inspection. Do not click controls,
type values, trigger calculations, or save models until the user has confirmed
the installed version, a repeatable manual workflow has been recorded, and
selectors/coordinates have been calibrated on a non-production test model.
Prefer documented vendor import/API interfaces over coordinate-based clicking.
