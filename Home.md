Welcome to the wiki!
<h1 data-path-to-node="6">🛰️ Unified Environmental Intelligence System</h1><blockquote data-path-to-node="7"><p data-path-to-node="7,0"><b data-path-to-node="7,0" data-index-in-node="0">An Integrated NOAA &amp; NASA Data Processing Pipeline</b> &gt; <i data-path-to-node="7,0" data-index-in-node="53">Harnessing GOES, NWS, and GHCND data for regional monitoring and land-use analysis.</i></p></blockquote><hr data-path-to-node="8"><h3 data-path-to-node="9">📖 Introduction</h3><p data-path-to-node="10">Welcome to the core documentation for the <b data-path-to-node="10" data-index-in-node="42">NOAA/NASA Unified Pipeline</b>. This project automates the ingestion, processing, and visualization of environmental data. Whether you are tracking North Texas rainfall trends or monitoring satellite imagery from the DSCOVR EPIC mission, this repository provides the robust infrastructure to do so.</p><h3 data-path-to-node="11">🏗️ System Architecture</h3><p data-path-to-node="12">The system is divided into three primary functional tiers:</p><ul data-path-to-node="13"><li><p data-path-to-node="13,0,0"><b data-path-to-node="13,0,0" data-index-in-node="0">🌊 Weather Tier</b>: Rainfall bulk synchronization and historical trend analysis.</p></li><li><p data-path-to-node="13,1,0"><b data-path-to-node="13,1,0" data-index-in-node="0">📡 Satellite Tier</b>: Ingestion of GOES-East/West, DSCOVR EPIC, and NASA GIBS imagery.</p></li><li><p data-path-to-node="13,2,0"><b data-path-to-node="13,2,0" data-index-in-node="0">🌱 Terran Tier</b>: Biosphere monitoring including NDVI vegetation and Land Surface Temperature (LST).</p></li></ul><h3 data-path-to-node="14">🛠️ Core Components</h3><div class="horizontal-scroll-wrapper"><div class="table-block-component"><response-element class="" ng-version="0.0.0-PLACEHOLDER">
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
        LOCAL_FS[Local Filesystem /home/reza/...]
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
<!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!---->
Module | Icon | Description
-- | -- | --
Rainfall Sync | 🌧️ | Bulk NOAA CDO ingestion with exponential backoff.
Texas Alerts | ⚠️ | NWS Alert aggregator with geofence-ready MQTT publishing.
Terran Watch | 🌱 | Multi-county land-use and biosphere monitoring.
GOES Fetcher | 🛰️ | ABI Full Disk and CONUS geocolor imagery retrieval.

</div><div _ngcontent-ng-c858787147="" hide-from-message-actions="" class="table-footer hide-from-message-actions"><button _ngcontent-ng-c858787147="" mat-button="" class="mdc-button mat-mdc-button-base export-sheets-button-container mat-mdc-button mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" jslog="184701;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_3cebd46bf2ecaf4e&quot;,&quot;c_f6829c487b4e282d&quot;,null,null,null,null,null,null,1,null,null,null,0]]"><span class="mat-mdc-button-persistent-ripple mdc-button__ripple"></span><span class="mdc-button__label"><span _ngcontent-ng-c858787147="" class="export-sheets-button"><span _ngcontent-ng-c858787147="" class="export-sheets-icon"><mat-icon _ngcontent-ng-c858787147="" role="img" fonticon="drive_spreadsheet" class="mat-icon notranslate google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="drive_spreadsheet"></mat-icon></span><span _ngcontent-ng-c858787147="">Export to Sheets</span></span></span><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----><button _ngcontent-ng-c858787147="" mat-icon-button="" mattooltip="Copy table" aria-label="Copy table" data-test-id="copy-table-button" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button mat-unthemed ng-star-inserted" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="276666;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_3cebd46bf2ecaf4e&quot;,&quot;c_f6829c487b4e282d&quot;,null,null,null,null,null,null,1,null,null,null,0]]"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><mat-icon _ngcontent-ng-c858787147="" role="img" fonticon="content_copy" class="mat-icon notranslate gds-icon-l google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy"></mat-icon><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span><span class="mat-ripple mat-mdc-button-ripple"></span></button><!----><!----></div></div></table-block></response-element></div></div>
