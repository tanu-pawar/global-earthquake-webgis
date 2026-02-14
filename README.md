# global-earthquake-webgis
Interactive Web GIS visualization of global earthquake data using Leaflet. Marker size represents magnitude and color represents geographical region.

**Global Earthquake Web GIS Visualization**

1. Project Overview

This project presents an interactive Web GIS visualization of global earthquake data. The map was developed using Leaflet and displays earthquake events with proportional symbol mapping.

Marker size is proportional to earthquake magnitude.

Marker color represents the geographical region.

Interactive popups display key earthquake information.

2. Dataset Used

Earthquake dataset (CSV format)

Latitude

Longitude

Magnitude

Depth

Year

Location Name

Region

World Geographic Regions shapefile

Converted to GeoJSON for web visualization.

3. Methodology

Step 1: Data Preparation

Cleaned earthquake CSV data.

Converted latitude and longitude to numeric format.

Generated GeoJSON from CSV.

Converted region shapefile to GeoJSON.

Step 2: Web Map Development

Implemented Leaflet base map (OpenStreetMap).

Added earthquake GeoJSON layer.

Applied proportional circle markers:

Radius = magnitude × scale factor.

Applied thematic coloring based on region.

Added popup displaying:

Location Name

Depth

Year

Added region boundary layer.

Added legend and layer control.

4. Map Features

Interactive zoom and pan

Proportional symbol visualization

Region-based color coding

Informative popups

Layer control toggle

Legend explaining regional colors

5. Interpretation

Earthquakes are concentrated along tectonic plate boundaries.

Higher seismic activity observed in Asia and Pacific regions.

Most earthquakes are shallow depth events.

High magnitude earthquakes are fewer but geographically clustered.

6. Technologies Used

Python (Google Colab)

Pandas

GeoPandas

Leaflet.js

HTML / JavaScript
