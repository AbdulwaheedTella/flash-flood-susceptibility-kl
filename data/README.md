# Input data

The notebook expects three inputs, which are not included in this repository, and one optional input.

**`data/points/FinalFloodPoints_512.shp`** (with .shx, .dbf, .prj): 512 inventory points.
* 256 flash-flood locations compiled from the annual flood reports of the Department of
  Irrigation and Drainage (DID) Malaysia, 2017–2025. The attribute `Year` holds the report year.
* 256 non-flood points selected from higher-elevation locations with no history of inundation,
  based on local knowledge. Their `Year` value is 0.
* The flood label is derived as `Year > 0`. Other attribute fields are not used.

**`data/factors/*.tif`**: the 14 conditioning factors on a common 30 m grid, with the file names
listed in `FACTORS` (Setup section of the notebook): 1hourly, 3hourly, DistanceToRiver, DistanceToRoad, DrainageDensity,
Elevation, LandCover, MonthlyRainfall, NDBI, NDVI, SPI, Slope, TRI, TWI.
* Elevation and its derivatives: 30 m DEM from the Department of Survey and Mapping Malaysia (JUPEM).
* Rainfall: DID rain-gauge records interpolated by inverse distance weighting (IDW).
* NDVI, NDBI and land cover: derived from satellite imagery.

**`data/alt_dem/Copernicus_DSM_COG_10_N03_00_E101_00_DEM.tif`**: one tile of the Copernicus GLO-30 DEM, used only in the
sensitivity analysis at the end of the notebook (elevation from an alternative DEM). It is openly available, for example from
https://copernicus-dem-30m.s3.amazonaws.com/Copernicus_DSM_COG_10_N03_00_E101_00_DEM/Copernicus_DSM_COG_10_N03_00_E101_00_DEM.tif
(European Space Agency, 2021; https://doi.org/10.5069/G9028PQB). The notebook resamples it to the factor grid.

**`data/removed_factors/*.tif`** (optional): the four rainfall factors removed by the VIF screening (6hourly, 12hourly,
AnnualRainfall, MaxDailyRainfall), interpolated from the same gauge records as the retained rainfall factors. Any grid and
coordinate system can be used, because the values are sampled at the inventory points. When present, the VIF screening of
all 18 candidate factors is repeated with all points and with the pre-2023 training points of the temporal test.

The valid pixels of `Elevation.tif` define the modelling domain (the Kuala Lumpur boundary).
Flood records are available from DID (https://www.water.gov.my); the other layers are available
from the corresponding author on reasonable request.
