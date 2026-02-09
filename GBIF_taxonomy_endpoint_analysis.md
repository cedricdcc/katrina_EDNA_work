
# GBIF - Taxonomy Endpoint Analysis

## Overview
GBIF (Global Biodiversity Information Facility) is the world’s largest open-access platform for biodiversity data, providing a comprehensive taxonomic backbone and occurrence data for millions of species. The GBIF API is RESTful, well-documented, and designed for both programmatic and interactive use. It supports a wide range of taxonomic and occurrence queries, and is a central hub for integrating data from hundreds of sources.

- **Type:** REST API (JSON), OpenAPI, web UI
- **Home:** https://www.gbif.org/dataset/d7dddbf4-2cf0-4f39-9b2a-bb099caae36c
- **API Docs:** https://techdocs.gbif.org/en/openapi/v1/species
- **Access:** RESTful endpoints, OpenAPI, developer portal

## API/Endpoint Details
The GBIF API provides endpoints for:
- **Species and backbone taxonomy:** Query the taxonomic backbone, retrieve species details, synonyms, and higher taxonomy. Example: `/species/{usageKey}`
- **Occurrence data:** Access occurrence records for species, including georeferenced data and metadata. Example: `/occurrence/search`
- **Metrics and statistics:** Retrieve metrics on data usage, downloads, and dataset coverage.
- **Name parsing and matching:** Parse scientific names, perform fuzzy matching, and resolve identifiers. Example: `/parser/name`, `/species/match`
- **ID lookup:** Crosswalk between external IDs and GBIF identifiers.

The API supports HTTP GET and POST requests, with responses in JSON. The OpenAPI documentation provides interactive exploration and code samples. Most endpoints are open access, with some requiring registration for large-scale downloads.

## Digital Objects Provided
GBIF delivers:
- **Taxonomic backbone:** A curated, global taxonomy integrating >100 sources, including Catalogue of Life, ITIS, WoRMS, and more.
- **Names and synonyms:** Scientific names, synonyms, vernacular names, and external identifiers.
- **Occurrence data:** Billions of georeferenced species occurrence records, with rich metadata.
- **Cross-references:** Links to external resources such as GenBank, iBOL, UNITE, and others.

## Findability
The GBIF API documentation is easily accessible from the main website, typically within two clicks. API and developer resources are linked in the developer menu, and the OpenAPI explorer provides hands-on access to all endpoints and example queries.

## Interaction Type
The GBIF API is designed for machine-to-machine (M2M) interaction, supporting automated data retrieval, integration into analysis pipelines, and large-scale data mining. The web UI and developer portal also support data-to-machine (D2M) workflows for manual exploration and download.

## Guides/Descriptions
GBIF provides extensive guides and documentation, including:
- OpenAPI specification and interactive API explorer
- Human-readable documentation, FAQs, and best practices
- Developer portal with code samples and SDKs for multiple languages

## Cross-References
GBIF is deeply integrated with global biodiversity data infrastructures, including:
- Catalogue of Life, ITIS, WoRMS (taxonomic sources)
- GenBank, iBOL, UNITE (sequence and barcode data)
- >100 other data providers and networks

## Additional Notes
The GBIF taxonomic backbone integrates over 100 sources and provides global coverage. The API is robust, open access, and widely used in biodiversity research, conservation, and policy. Data is continuously updated, and the infrastructure is supported by an international consortium.
