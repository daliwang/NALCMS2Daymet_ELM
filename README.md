## NALCMS → DAYMET processing for ELM

Utilities and scripts to:
- convert NALCMS land cover classes into per-class rasters,
- align and aggregate counts on the DAYMET grid,
- assemble ELM Plant Functional Type (PFT) NetCDF outputs,
- derive percentages and export GeoTIFFs for analysis and visualization.

The repository includes supporting methods write-ups in `methods_nadaymet.tex` and `methods_nalcms_to_daymet.tex`.

### Repository layout
- `NADaymet/entire_domain/`: per-class extraction and counting for the full domain.
- `NADaymet/ELM_PFTs/`: utilities for combining PFT NetCDFs and exporting products to GeoTIFF.
- `NADaymet/dataProduct_DOI/`: surfdata assembly, open-water mask correction, and final NetCDF build scripts for the released product (`c260524.nc`).
- `nalcms2daymet_script/`: variants of per-class extraction for small/large runs.

### Requirements
- Python 3.9+ recommended
- Packages: `rasterio`, `numpy`, `scipy`, `xarray`, `netCDF4`, `shapely`
- System libs: GDAL/PROJ compatible with `rasterio`

Example setup (conda):

```bash
conda create -n nadaymet python=3.10 -y
conda activate nadaymet
conda install -c conda-forge rasterio gdal proj shapely xarray netcdf4 scipy numpy -y
```

### Quick start
1) Separate NALCMS into per-class rasters (examples; pick one of the scripts and pass your input GeoTIFF):

```bash
python NADaymet/entire_domain/nalcms_seperate_class.py /path/to/nalcms_input.tif
# or
python nalcms2daymet_script/nalcms_seperate_class_small.py /path/to/nalcms_input.tif
# or
python nalcms2daymet_script/nalcms_seperate_class_large.py /path/to/nalcms_input.tif
```

Outputs are per-class GeoTIFFs like `nalcms_<class_id>_<short_name>.tif`.

2) Count landtype within a DAYMET mask (adjust paths inside the script as needed):

```bash
python NADaymet/entire_domain/class_count_na_para.py nalcms_<class_id>_<short_name>.tif
```

Note: `class_count_na_para.py` uses hardcoded `data_path` and output paths; update them to your environment before running.

3) Combine ELM PFT NetCDFs (run where your `pft*.nc` files are located):

```bash
python NADaymet/ELM_PFTs/combine_pft_counts.py
```

This writes `ELM_PFT_output/combined_pft_count.nc`.

4) Derive total counts and percentages:

```bash
python NADaymet/ELM_PFTs/pft_total_count_percentage.py
```

Produces `ELM_PFT_output/pft_total_count_percentage.nc`.

5) Combine PFT with urban/lake/glacier and compute percentages/fraction:

```bash
python NADaymet/ELM_PFTs/pft_urban_lake_glacier_percentage.py
```

Produces `ELM_PFT_output/combined_pft_urban_lake_glacier_total_count.nc`.

6) Export percentage/fraction variables to GeoTIFFs (requires a DAYMET-aligned mask `large_daymet_mask.tif`):

```bash
python NADaymet/ELM_PFTs/export_percentages_to_tif.py
```

7) Export average temperature from a NetCDF aligned to the DAYMET mask:

```bash
python NADaymet/ELM_PFTs/export_avgtemp_to_tif.py
```

8) Split tropical evergreen (NALCMS class 3) at 18 °C MTCO into PFT4/PFT5 before combining counts:

```bash
python NADaymet/ELM_PFTs/split_tropical_evergreen_18C.py --threshold-c 18
```

See `NADaymet/ELM_PFTs/README_split_landtype3_to_pft4_pft5.md` for the full rebuild sequence.

9) Build the stamped surfdata product (after PFT and land-unit percentages are ready):

```bash
# See NADaymet/dataProduct_DOI/README_VegMapLandUnit_Rebuild.md and
# NADaymet/dataProduct_DOI/README_NA_Mask_Open_Water_Fix.md for c260524 workflow.
python NADaymet/dataProduct_DOI/crop_align_merge.py ...
python NADaymet/dataProduct_DOI/build_vegmap_surfdata_from_combined.py ...
```

### Notes and tips
- Memory: several scripts process large rasters; tune `block_size` in scripts for your RAM.
- CRS/transform: ensure your input GeoTIFFs share the expected projection and grid.
- Paths: a few scripts (e.g., `class_count_na_para.py`) contain hardcoded input/output paths—update them before use.

### Citation
If you use this workflow or derivatives, please reference or adapt from the methods described in:
- `methods_nadaymet.tex`
- `methods_nalcms_to_daymet.tex`

### License
No license specified. Add one if you intend to distribute or open-source this work.


