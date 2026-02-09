

# EurOBIS (via EMODnet) Endpoint Analysis

## Overview
EurOBIS (European Ocean Biogeographic Information System) is a key European node for marine biogeographic data, providing access to occurrence records and related metadata for marine species. While EurOBIS itself does not expose a direct API, all programmatic access is provided through EMODnet's suite of OGC-compliant web services. These services follow international geospatial standards and are widely supported by GIS and data science tools.

- **Type:** OGC web services (CSW, WMS, WFS, WCS), REST, SOAP
- **Home:** https://eurobis.org/
- **API Docs:** https://emodnet.ec.europa.eu/en/emodnet-web-service-documentation
- **Access:** All programmatic access is via EMODnet OGC endpoints (no direct EurOBIS API)

## API/Endpoint Details
EMODnet provides several OGC-standard endpoints for accessing EurOBIS data:

- **Catalog Service for the Web (CSW):** Used for searching and retrieving metadata records. Supports operations like `GetCapabilities`, `GetRecords`, and `GetRecordById`. Example: https://emodnet.ec.europa.eu/geonetwork/emodnet/eng/csw
- **Web Map Service (WMS):** Delivers georeferenced map images for visualization in GIS clients. Operations include `GetCapabilities` and `GetMap`. Example: https://ows.emodnet-bathymetry.eu/wms
- **Web Feature Service (WFS):** Provides access to vector features (e.g., occurrence points, polygons) in formats like GML and GeoJSON. Example: https://geo.vliz.be/geoserver/Dataportal/wfs
- **Web Coverage Service (WCS):** Used for downloading gridded (raster) data such as environmental layers. Example: https://ows.emodnet-bathymetry.eu/wcs

All endpoints support standardized HTTP requests and return data in XML, JSON, image, or geospatial formats. Tutorials and sample code are available for both R and Python, making integration into data workflows straightforward. Authentication is not required for most endpoints, and rate limits are generally not restrictive for research use.

## Digital Objects Provided
EurOBIS (via EMODnet) delivers:
- **Marine biogeographic occurrence records:** Point data for marine species observations, including location, date, and taxonomic information.
- **Rich metadata:** OGC-compliant metadata records describing datasets, data providers, and data quality.
- **Maps and layers:** Raster map images (WMS), downloadable vector features (WFS), and gridded environmental coverages (WCS) for use in GIS and analysis tools.

## Findability
The EMODnet web service documentation is easily accessible from the EurOBIS homepage (typically within two clicks). OGC endpoints are clearly listed, and usage guides, including tutorials and code samples, are provided for both beginners and advanced users. This ensures that both human and machine users can quickly locate and utilize the available services.

## Interaction Type
All EMODnet OGC endpoints are designed for machine-to-machine (M2M) interaction, supporting automated data retrieval and integration into workflows. REST and SOAP protocols are supported, and there are official and community-supported clients for R and Python, as well as broad compatibility with GIS software (QGIS, ArcGIS, etc.).

## Guides/Descriptions
Comprehensive, human-readable documentation is available, including:
- OGC specification references for each service type
- Step-by-step tutorials for accessing data in Python and R
- Example scripts and notebooks
- Official EMODnet GitHub repositories for client code and workflow examples

## Cross-References
EurOBIS is closely linked with other major marine data infrastructures, including:
- EMODnet (European Marine Observation and Data Network)
- OBIS (Ocean Biodiversity Information System)
- WoRMS (World Register of Marine Species)
- Other European and global marine data networks

## Additional Notes
EurOBIS does not provide a direct API; all programmatic access is routed through EMODnet's OGC web services. The system is designed for interoperability and is widely used in marine biodiversity research, environmental monitoring, and policy support. Data is open access, and the infrastructure is supported by the European Commission.
- EurOBIS has no direct API; all programmatic access is via EMODnet OGC endpoints
