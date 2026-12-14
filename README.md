# Nepal-Debris-Avalanche-and-Flash-Flood-2026-08-26
The code compares Sentinel-2 NDVI before and after a suspected debris flow in Nepal's Langtang region (August–October 2026). Using Google Earth Engine and geemap, it creates pre- and post-event composites and highlights dNDVI values above 0.1 on an interactive map. It indicates possible vegetation loss, but does not prove its cause.


Fetched [https://earthengine.google.com/terms/](https://earthengine.google.com/terms/)
Completed with input: {"url":"https://earthengine.google.com/terms/"}

Fetched [https://www.esri.com/en-us/legal/terms/full-master-agreement](https://www.esri.com/en-us/legal/terms/full-master-agreement)
Completed with input: {"url":"https://www.esri.com/en-us/legal/terms/master-agreement?rsource=https%3A%2F%2Fwww.esri.com%2Fen-us%2Flegal%2Fterms%2Ffull-master-agreement"}

Fetched [https://www.esri.com/en-us/legal/terms](https://www.esri.com/en-us/legal/terms)
Completed with input: {
  "url": "https://www.esri.com/en-us/legal/terms",
  "max_length": 1200
}

Fetched [https://github.com/gee-community/geemap/blob/master/LICENSE](https://github.com/gee-community/geemap/blob/master/LICENSE)
Completed with input: {"url":"https://github.com/gee-community/geemap/blob/master/LICENSE"}

# Sentinel-2 NDVI Change Mapping — Langtang, Nepal

The code compares Sentinel-2 NDVI before and after a suspected debris flow in Nepal's Langtang region (August–October 2026). Using Google Earth Engine and geemap, it creates pre- and post-event composites and highlights dNDVI values above 0.1 on an interactive map. It indicates possible vegetation loss, but does not prove its cause.

## Project Overview

This project explores potential vegetation changes following a reported debris flow and flood event near Langtang National Park, Nepal. The analysis uses Sentinel-2 imagery and compares vegetation conditions before and after the event. The study area is a rectangular region defined by longitude 85.1–85.7° E and latitude 27.8–28.5° N; it does not cover the entire reported downstream path.

## Method

The notebook uses the `COPERNICUS/S2_HARMONIZED` image collection in Google Earth Engine. For each period, it selects bands B8 (near-infrared) and B4 (red), creates a median composite, and calculates NDVI:

`NDVI = (B8 - B4) / (B8 + B4)`

It then calculates `dNDVI = NDVI_pre - NDVI_post`. Positive values indicate a lower NDVI in the post-event period. Pixels with `dNDVI > 0.1` are highlighted on an interactive map with an Esri World Dark Gray basemap.

The date ranges used are:

- Pre-event: 2026-08-01 to 2026-08-25
- Post-event: 2026-08-27 to 2026-10-12

Earth Engine's `filterDate` treats the end date as exclusive, so imagery from the listed end dates is not included.

## Limitations

The code does not explicitly mask clouds, cloud shadows, or snow. These, as well as seasonal changes and differences between image acquisition conditions, can affect NDVI. A decrease in NDVI does not by itself prove that the debris flow caused vegetation loss. The `0.1` threshold is an analysis choice, not a validated damage boundary. Interpret the map as an exploratory result and validate it with independent data or field observations before drawing conclusions.

## Setup and Usage

You need Python, the `earthengine-api` and `geemap` packages, access to Google Earth Engine, and a Google Cloud project with Earth Engine enabled.

Install the packages in a notebook cell:

```python
%pip install earthengine-api geemap
```

In the notebook, authenticate and initialize Earth Engine before running the analysis. Replace the placeholder with your own project ID:

```python
import ee
import geemap

ee.Authenticate(auth_mode="notebook")
ee.Initialize(project="YOUR_GOOGLE_CLOUD_PROJECT_ID")
```

Run the notebook cells in order. The final cell displays the interactive map. Do not publish authentication tokens, service-account keys, or other credentials. Check the current Earth Engine terms for project eligibility; commercial use may require paid access.

## Academic Context

This project was developed for **Analysis of Environmental Data 2 (SV0020, HT2026)**, taught by **William Lidberg** at the **Swedish University of Agricultural Sciences (SLU), Umeå, Sweden**.


### Third-Party Libraries

- [geemap](https://github.com/gee-community/geemap) — MIT License ([license file](https://github.com/gee-community/geemap/blob/master/LICENSE)).
- [earthengine-api](https://github.com/google/earthengine-api) — [Apache License 2.0](https://github.com/google/earthengine-api/blob/master/LICENSE).

The repository code license applies only to the project code; it does not cover the data, map tiles, or hosted services.

### Satellite Data & Basemap Attribution

- **Satellite imagery:** Copernicus Sentinel-2 MSI Level-1C data ([`COPERNICUS/S2_HARMONIZED`](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_HARMONIZED)), accessed and processed via [Google Earth Engine](https://earthengine.google.com/). *Contains modified Copernicus Sentinel data 2026.* See the [Copernicus Sentinel Data Legal Notice](https://sentinels.copernicus.eu/documents/247904/690755/Sentinel_Data_Legal_Notice), [Copernicus Data Space Ecosystem Terms and Conditions](https://dataspace.copernicus.eu/terms-and-conditions), and [Google Earth Engine Terms of Service](https://earthengine.google.com/terms/).
- **Basemap:** [World Dark Gray Canvas](https://server.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Dark_Gray_Base/MapServer), provided by Esri. *Powered by Esri. Sources: Esri, TomTom, Garmin, FAO, NOAA, USGS, © OpenStreetMap contributors, and the GIS User Community.* See Esri's [Master Agreement](https://www.esri.com/en-us/legal/terms/master-agreement) and [legal terms overview](https://www.esri.com/en-us/legal/overview). Confirm the attribution and terms applicable to your use of the service.

## References

- Swedish University of Agricultural Sciences (SLU). (2026). *Analysis of Environmental Data 2 (SV0020, HT2026)* [Course]. Canvas. [Course page](https://canvas.slu.se/courses/16480)
- Wu, Q. (2020). geemap: A Python package for interactive mapping with Google Earth Engine. *The Journal of Open Source Software, 5*(51), 2305. https://doi.org/10.21105/joss.02305

Replace **[Your Name]** and make sure the MIT `LICENSE` file and any final repository details are in place before publishing.
