# 🌧️ Regional Rainfall Synchronization

This module implements a two-stage process for climate monitoring. 

1. `rainfall_bulk.py` 
The ingestion engine. It features _Exponential Backoff_ to handle HTTP 503 errors from NOAA servers. If a server is busy, the script waits (5×3attempt) seconds before trying again. 

2. `rainfall_bulk.sh` 
The production wrapper. It handles: 
* Virtual Environment activation. 
* Absolute path resolution. 
* Dual-stream logging (Console + File).