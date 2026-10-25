# Input data

The notebook expects two inputs, which are not included in this repository.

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

The valid pixels of `Elevation.tif` define the modelling domain (the Kuala Lumpur boundary).
Flood records are available from DID (https://www.water.gov.my); the other layers are available
from the corresponding author on reasonable request.
