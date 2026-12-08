# Box Elder Parcel Processing

Join Box Elder County parcel geometries with parcel attribute data and produce two layers: all parcels, and new parcels (built \>= 2020).

## Workflow

- I (the user) say "execute section X". Then you:
  1.  Give a short plan for that section.
  2.  Write the code.
  3.  Stop and wait for my review before moving on.
- Work one small section at a time. Never run ahead.

## Data (`Source_Data/`)

- `Box_Elder_Parcel_Data.xlsx` - attribute data per parcel. Has duplicate `Parcel_ID` rows.
- `Box_Elder_Parcels.gdb` - file geodatabase, layer `Parcels_BoxElder`, geometry only (no attributes).

### Key columns

- `YEAR_BUILT` - year built. A value of `0` is assumed to be a filler for missing (NA); treat as NA, not as a year.
- `EFFECTIVE_AGE` - building age; `0` is treated as missing (NA).
- `SQ_FEET` - building square footage.
- `PRIMARY_RESIDENCE` - boolean; TRUE = residential.
- `ASMT_DPO_Types` - categorical; may distinguish housing types (single family, townhome, apartment, etc.).

## Deliverables

Saved as layers in a new file geodatabase (`.gdb`), reprojected to EPSG:26912 (skip if already in it):

1.  All Box Elder parcels joined with data. Parcels with no matching data stay (left join from the parcel layer).
2.  New Box Elder parcels (`YEAR_BUILT` \>= 2020) with data.

## Analysis Steps

1.  Resolve duplicate `PARCEL_ID` rows in the data (57,115 rows -\> 50,816, one row per ID). Filters run in order; each keeps all rows tied for best and passes ties to the next:

    1.  Drop exact duplicate rows (all columns identical, keep one): removes 239.
    2.  Keep the latest `YEAR_BUILT` (0 is lowest, so any real year wins). 790 IDs still tied.
    3.  Keep the smallest `EFFECTIVE_AGE` (newest). 0 = missing, so a real age wins. 556 IDs still tied.
    4.  Keep the largest `SQ_FEET`. 0 IDs still tied; `PARCEL_ID` is unique.

    Remaining differences in tied rows were only building-size/detail columns (likely multiple buildings per parcel).

2.  Fix `Parcel_ID` format in the parcel layer and in the data: keep leading zeros, remove dashes.

3.  Join data to parcels on `Parcel_ID` -\> deliverable 1. Then go back to working with layer and data separately.

4.  Subset to residential parcels (`PRIMARY_RESIDENCE` = TRUE).

5.  Subset to `YEAR_BUILT` \>= 2020 (excluding the 0 filler) -\> deliverable 2.

6.  Explore `ASMT_DPO_Types`.

## Git

- `Source_Data/` is small (\~25 MB), so it is tracked. If data or outputs grow too large for GitHub (100 MB per file limit), add them to `.gitignore`.

## Tech Stack & Commands

- Python: pandas, geopandas, numpy, matplotlib. Notebook is `BoxElder_Parcels.qmd`.
- `uv` manages the venv (`uv sync`, `uv run ...`).
- `ruff` lints and formats all code (`uv run ruff check .`, `uv run ruff format .`).
- Document the analysis steps as a Mermaid flowchart inside `BoxElder_Parcels.qmd`.

## Coding Rules

- One chunk = one task; keep chunks easy to follow.
- Each chunk starts with a brief comment saying what it does.
- Prioritize simplicity; no fluff. Each chunk's output should be checkable without bloating the notebook.