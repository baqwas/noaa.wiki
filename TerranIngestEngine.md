# The Evolution of the Terran Ingest Engine

This wiki summarizes the development and stabilization of the `terran_watch.py` module within the **BeUlta Satellite Suite**. It documents the transition from rigid tiling protocols to flexible mapping interfaces, ensuring reliable data for Vision Language Model (VLM) analysis.

---

## 1. Project Overview

The `terran_watch.py` script is a specialized ingest engine designed to fetch high-fidelity satellite imagery from NASA’s Global Imagery Browse Services (GIBS). The goal was to automate the download of daily granules for specific regions of interest (ROI) in Texas (Collin, Kaufman, and Harris counties) to support local VLM benchmarking.

## 2. The Challenge: Coordinate & Grid Complexity

The primary hurdle in development was aligning standard Geographic coordinates (Latitude/Longitude) with NASA’s specialized internal grid systems.

### The Bounding Box (ROI)

Users define a Region of Interest using a Bounding Box (BBOX) in `config.toml`. A BBOX consists of four points: `[Minimum Longitude, Minimum Latitude, Maximum Longitude, Maximum Latitude]`.

### The Scaling Conflict

Early iterations attempted to use the **Web Map Tile Service (WMTS)**. This protocol requires the client to request a specific "tile" identified by a Row and Column at a specific Zoom Level.

* **The Problem:** NASA GIBS uses a non-standard 288-degree tile matrix for high-resolution products.
* **The Result:** Standard tiling math often resulted in "Out of Bounds" errors (HTTP 400), leading to the persistent `[RETRY]` and `[FAILED]` loops seen in early logs.

## 3. Algorithms & Conversions

### WMTS Tile Calculation (Advanced)

To find a tile, the script originally used a linear resolution algorithm:

1. **Resolution ($res$):** $180 / 2^{zoom}$
2. **Column ($col$):** $floor((lon + 180) / res)$
3. **Row ($row$):** $floor((90 - lat) / res)$

While mathematically sound for a global $512 \times 512$ grid, it failed to account for the specific "MatrixSet" boundaries of the NASA 250m resolution layers.

### WMS GetMap (The Solution)

The engine was pivoted to the **Web Map Service (WMS)** protocol. This removed the need for manual tile math by shifting the coordinate conversion burden to the NASA server.

* **Logic:** The script sends the raw BBOX and a requested pixel size (e.g., $1024 \times 1024$).
* **Transformation:** The server clips the imagery to the exact coordinates provided, ensuring that every request returns a valid image regardless of tile boundaries.

## 4. Categorical Warning on Map Conversions

The BeUlta Satellite Suite is designed as an accessible tool for **beginners, students, and hobbyists** to explore satellite data and AI.

**⚠️ CATEGORICAL NOTICE:**
Manual Map-Tile coordinate conversions and EPSG projection math are highly complex spatial operations. **Manual tile-row/column calculations should only be attempted by individuals with advanced levels of experience in Geospatial Engineering or GIS Development.** For the purposes of the BeUlta Suite and student learning, the **WMS BBOX method** (implemented in v2.8.0) is the standard, as it provides a robust "failsafe" handshake with NASA's infrastructure.

## 5. Version History & Actions Taken

| Version | Action | Outcome |
| --- | --- | --- |
| **1.8.2** | Initial Release using WMTS tiling. | Constant `[FAILED]` due to grid mismatch. |
| **2.6.0** | Shifted to "True Color" layers and $T-1$ search window. | Improved reliability but still hit tiling errors. |
| **2.7.0** | Adjusted math for 288-degree GIBS grid. | Partial success; still fragile at high zoom levels. |
| **2.8.0** | **Final Stabilized Release.** Pivoted to WMS GetMap. | **1024x1024 [OK] across all target counties.** |

---

*This wiki is maintained as part of the ParkCircus Productions documentation for the BeUlta Suite.*