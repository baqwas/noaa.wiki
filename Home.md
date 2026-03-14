# Welcome to the wiki! 

> An **Integrated NOAA & NASA Data Processing Pipeline** > Harnessing GIBS, GOES, Landsat, NWS, and GHCND data for regional monitoring and land-use observations.

***

## 📖 Introduction

Welcome to the core documentation for the NOAA/NASA Unified Pipeline. This project automates the ingestion, processing, and visualization of environmental data. Whether you are tracking North Texas rainfall trends or monitoring satellite imagery from the DSCOVR EPIC mission, this repository provides the robust infrastructure to do so. 

## 🏗️ System Architecture

The system is divided into three primary functional tiers: 
* 🌊 **Weather**: Rainfall bulk synchronization and historical trend analysis. 
* 📡 **Satellite**: Ingestion of GOES-East/West, DSCOVR EPIC, and NASA GIBS imagery. 
* 🌱 **Terran**: Biosphere monitoring including NDVI vegetation and Land Surface Temperature (LST). 

Module | Icon | Description
-- | -- | --
Rainfall Sync | 🌧️ | Bulk NOAA CDO ingestion with exponential backoff.
Texas Alerts | ⚠️ | NWS Alert aggregator with geofence-ready MQTT publishing.
Terran Watch | 🌱 | Multi-county land-use and biosphere monitoring.
GOES Fetcher | 🛰️ | ABI Full Disk and CONUS geocolor imagery retrieval.


```mermaid
graph TD
    %% External Data Sources
    subgraph Data_Providers [🌐 External Data Sources]
        NOAA_CDO[NOAA CDO API]
        NWS_API[NWS Alert API]
        NASA_GIBS[NASA GIBS/EPIC]
    end

    %% Internal Processing Tier
    subgraph Processing_Tier [⚙️ Processing Tier - Python/Bash]
        RB[rainfall_bulk.sh/py]
        AT[alerts_texas.sh/py]
        TW[terran_watch.py]
        UTIL[CoreService Utilities]
    end

    %% Persistence & Messaging
    subgraph Delivery_Tier [📦 Delivery & Persistence]
        DB[(MariaDB: weather_db)]
        MQTT[[MQTT Broker: raspbari7]]
        LOCAL_FS[Local Filesystem /home/user/...]
    end

    %% Visualization
    subgraph Frontend [📊 Visualization]
        NR[Node-RED Dashboard]
        PLT[Matplotlib Trend Graphs]
    end

    %% Relationships
    NOAA_CDO -->|GHCND Data| RB
    NWS_API -->|GeoJSON Alerts| AT
    NASA_GIBS -->|Satellite Imagery| TW
    
    UTIL -.->|Config Parsing| RB
    UTIL -.->|Config Parsing| AT
    UTIL -.->|Config Parsing| TW

    RB -->|Bulk Upsert| DB
    AT -->|QoS 1 Publish| MQTT
    TW -->|Image Storage| LOCAL_FS

    DB --> PLT
    MQTT -->|Subscription| NR
    LOCAL_FS --> NR
```

Module | Icon | Description
-- | -- | --
Rainfall Sync | 🌧️ | Bulk NOAA CDO ingestion with exponential backoff.
Texas Alerts | ⚠️ | NWS Alert aggregator with geofence-ready MQTT publishing.
Terran Watch | 🌱 | Multi-county land-use and biosphere monitoring.
GOES Fetcher | 🛰️ | ABI Full Disk and CONUS geocolor imagery retrieval.

### [Troubleshooting Checklist](https://github.com/baqwas/noaa/wiki/TroubleshootingKPI)
