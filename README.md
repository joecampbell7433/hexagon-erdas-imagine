<h1 align="center">Hexagon Erdas Imagine - Geospatial Raster Processing Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-06b6d4?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Hexagon Erdas Imagine - satellite imagery analysis, raster processing, spatial modeling, remote sensing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Hexagon Erdas Imagine on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Open Install Guide</h2>

<p align="center">
  <a href="https://joecampbell7433.github.io/hexagon-erdas-imagine/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Hexagon Erdas Imagine
​
Hexagon Erdas Imagine is a geospatial raster processing and remote sensing application from Hexagon AB. GIS analysts use it to import, correct, analyze, and interpret satellite and aerial imagery across large raster datasets on Windows workstations.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (1909) | Windows 11 64-bit (22H2 or later) |
| CPU | Quad-core x64, 2.5 GHz | 8-core x64, 3.0 GHz or higher |
| RAM | 16 GB | 32 GB or more for large mosaics |
| GPU | DirectX 11 with 2 GB VRAM | Discrete GPU with 6 GB VRAM for 3D viewing |
| Storage | 50 GB free SSD space | 500 GB NVMe SSD plus scratch disk |
| Display | 1920x1080 | 2560x1440 or dual monitors |

## Recipes

### Recipe N: Import a Landsat scene into an Imagine file

Bring a downloaded Landsat GeoTIFF bundle into a native .img container for faster band access.

1. Open **File > Open > Raster** and select the `_MTL.txt` metadata file.
2. In the **Select Layers** dialog, check the multispectral bands and click OK.
3. Choose **File > Save As > Imagine (IMG)** and set the output pyramid level to 2x.
4. Confirm the projection in **Raster > Geometric Correction > View Projection**.

**Gotcha:** Skipping the `_MTL.txt` and opening a single band GeoTIFF manually drops the band wavelength metadata needed for later indices.
​
### Recipe N: Build a normalized difference vegetation index layer

Generate an NDVI raster from red and near-infrared bands.
​
1. Open **Raster > Spectral > Indices** and choose **NDVI**.
2. Assign the red band to Input 1 and the NIR band to Input 2.
3. Set the output data type to Float Single and click OK.
4. Save the result with **File > Save As** into the same .img file as a new layer.

**Gotcha:** Integer input bands produce clipped results near 1.0; convert to float before running the index.

### Recipe N: Mosaic overlapping scenes into a single image

Combine adjacent scenes into one seamless raster.

1. Open **Raster > Mosaic > Mosaic Pro**.
2. Add each scene as an input and set the overlap rule to **Average** or **Feather**.
3. Define the output extent using **From Inputs** and choose a reference projection.
4. Set the output pixel size and click **Run**.

**Gotcha:** Mismatched radiometric calibration between scenes causes visible seams; apply histogram matching before mosaicking.

### Recipe N: Apply a histogram match between two dates

Normalize one image to another so change detection stays valid.

1. Open **Raster > Radiometric > Histogram Match**.
2. Set the reference image and the target image.
3. Choose **Overlap Region** as the sample area.
4. Run the match and save the corrected layer.

**Gotcha:** Matching over a non-overlapping region produces garbage statistics; always restrict to shared footprint.

### Recipe N: Classify an image with the maximum likelihood classifier

Produce a thematic land cover map from training samples.

1. Create an area of interest with **Vector > AOI > Draw Polygon** for each class.
2. Open **Raster > Classification > Supervised > Maximum Likelihood**.
3. Load the AOI signature file and set the output class count.
4. Run the classifier and review the result with **View > Attributes**.

**Gotcha:** Signatures trained on fewer than 30 pixels per class typically fail the covariance check.

### Recipe N: Export a subset to Cloud Optimized GeoTIFF

Deliver a footprint-cropped raster for web and cloud use.

1. Draw the crop extent with **Vector > AOI > Draw Rectangle**.
2. Open **File > Save As > TIFF** and check **Subset by AOI**.
3. Enable **Cloud Optimized** and set tile size to 512.
4. Set the compression to DEFLATE and click Save.

**Gotcha:** COG export requires the target to be reprojected to EPSG:3857 or EPSG:4326 for most web viewers.
​
## FAQ

### Does Erdas Imagine open Sentinel-2 SAFE archives directly?

Yes. Use **File > Open > Sentinel-2** and point at the `.SAFE` folder; Imagine reads the JP2 bands and metadata without unzipping.

### Can I run batch processes without the GUI?

Yes. The **Spatial Modeler** can be saved as a model file and executed from the command line via `imagine.exe` with the batch scripting option.

### Which formats are supported for LiDAR data?

Erdas Imagine reads LAS and LAZ point clouds through **File > Open > Point Cloud** and can convert them to rasterized surfaces.

### Does Erdas Imagine support Python scripting?

Yes. The **IMAGINE Python API** ships with the install under the `Scripting` folder and exposes raster, vector, and model operations.

## Notes

Hexagon Erdas Imagine is a commercial product of Hexagon AB. Windows and DirectX are trademarks of Microsoft Corporation. Refer to the vendor's release notes for version-specific capability and licensing terms.

<!-- m:cf1b648c3f -->
