# Dataset Instructions

This study uses the publicly available multi-SCM concrete compressive strength repository compiled by **Liu et al. (2025), Version 2** ($N = 1,456$ concrete mixtures).

To respect original dataset licensing and provenance, the raw Excel file is not redistributed directly inside this repository.

## How to Prepare the Dataset
1. Download the Version 2 SCM-blended concrete dataset from the original publication repository (Liu et al., 2025).
2. Save or rename the Excel workbook as:
   ```text
   SCM-based concrete final(CS).xlsx
   ```
3. Place the file in the repository root (or upload it when prompted in Google Colab).

## Expected Columns
- **Raw mixture constituents (8):**
  - `Cement(kg/m3)`
  - `Water(kg/m3)`
  - `Coarse aggregate(kg/m3)`
  - `Fine aggregate(kg/m3)`
  - `FA (kg/m3)` (Fly ash)
  - `SF (kg/m3)` (Silica fume)
  - `GGBFS (kg/m3)` (Ground-granulated blast-furnace slag)
  - `SP (kg/m3)` (Superplasticizer)
- **Target column (1):**
  - `Cylinder compressive strength (MPa)` (28-day cylinder compressive strength)
- **Optional metadata column (automatically dropped by the notebook):**
  - `Reference`

Derived engineering ratios (`w_c_ratio` and `w_b_ratio`) are computed automatically inside the notebook during feature engineering.
