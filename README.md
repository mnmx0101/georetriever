# Geospatial Data Retrieval

This repository contains a reproducible notebook for retrieving administrative boundary data and extracting geospatial indicators from Google Earth Engine.

## Files

- `retrieve_geospatial_data.ipynb`: main workflow notebook.
- `environment.yml`: conda environment needed to run the notebook.
- `data/processed/`: local output directory created by the notebook.

## Setup

1. Create and activate the conda environment:

   ```bash
   conda env create -f environment.yml
   conda activate georetrieve
   python -m ipykernel install --user --name georetrieve --display-name "Python (georetrieve)"
   ```

2. Authenticate Google Earth Engine:

   ```bash
   earthengine authenticate
   ```

3. Set the Earth Engine project if you are not using the default project in the notebook:

   ```bash
   # macOS/Linux
   export EE_PROJECT="your-earth-engine-project-id"

   # Windows PowerShell
   $env:EE_PROJECT="your-earth-engine-project-id"
   ```

4. Start Jupyter and select the `Python (georetrieve)` kernel:

   ```bash
   jupyter lab
   ```

## Running The Notebook

Run `retrieve_geospatial_data.ipynb` from top to bottom. The notebook writes outputs to `data/processed/` by default.

The notebook currently defaults to Malawi and to the Earth Engine project `ee-mnmx0101-ifad`. Edit the country configuration cells and/or set `EE_PROJECT` to adapt the workflow.

For a more stable first run, the notebook uses one worker by default. To allow parallel Earth Engine requests, set:

```bash
# macOS/Linux
export N_CORES=4

# Windows PowerShell
$env:N_CORES="4"
```

## Retrievable Indicators & Datasets

The code in `retrieve_geospatial_data.ipynb` supports extracting the following geospatial datasets and indicators:

### 1. Administrative Boundaries
- **FAO GAUL Boundaries**: Administrative levels 1, 2, and 3 (`FAO/GAUL/2015/level1`, `level2`, `level3`).
- **geoBoundaries Polygons**: Open administrative boundaries fetched via geoBoundaries API.

### 2. Earth Engine Environmental & Climate Indicators
- **Vegetation Indices (MODIS)**:
  - `MODIS/061/MOD13A3` selecting `NDVI` (Normalized Difference Vegetation Index) & `EVI` (Enhanced Vegetation Index), scale factor `0.0001`
- **Drought Index (CSIC SPEI)**:
  - `CSIC/SPEI/2_11` selecting `SPEI_03_month` (3-Month Standardized Precipitation-Evapotranspiration Index)
- **Precipitation / Rainfall / Flood (CHIRPS)**:
  - `UCSB-CHG/CHIRPS/DAILY` selecting `precipitation` (Daily precipitation in mm)
- **Land Surface Temperature (MODIS)**:
  - `MODIS/061/MOD11A1` selecting `LST_Day_1km` (Daytime Land Surface Temperature, converted to Celsius: `LST * 0.02 - 273.15`)

## Expected Outputs

- `data/processed/final_geo_df.gpkg`: processed administrative geometry.
- `data/processed/modis_df.csv`: monthly MODIS-derived output from the first retrieval section.
- `data/processed/temp_df.csv`: monthly MODIS land surface temperature output.

Large generated data files are ignored by git so the repository stays lightweight.

## Git Push Plan

1. Confirm the notebook opens and uses the `Python (georetrieve)` kernel.
2. Run the notebook once after Earth Engine authentication.
3. Review changed files:

   ```bash
   git status
   git diff -- README.md environment.yml .gitignore retrieve_geospatial_data.ipynb
   ```

4. Commit the reproducibility work:

   ```bash
   git add README.md environment.yml .gitignore retrieve_geospatial_data.ipynb
   git commit -m "Make geospatial retrieval notebook reproducible"
   ```

5. Push to the intended remote branch:

   ```bash
   git push origin main
   ```
