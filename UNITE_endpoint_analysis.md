
# UNITE Endpoint Analysis

## Overview
UNITE is a global reference database for molecular identification of fungi, focusing on the fungal ITS region. It provides a REST API (with restricted access), a web UI, and a partner program for advanced programmatic integration. UNITE is widely used for species hypothesis management, sequence curation, and linking fungal data to global biodiversity resources.

- **Type:** REST API (JSON), web UI
- **Home:** https://unite.ut.ee/
- **API Docs:** https://portal.unite.eu/en_GB/developers/
- **Access:** RESTful endpoints, web UI, partner program for API access

## API/Endpoint Details
The UNITE API provides endpoints for:
- **Species hypotheses:** Retrieve and manage species hypotheses, including DOIs and metadata. Example: `/specieshypotheses`
- **Sequences:** Access curated fungal ITS sequences and associated metadata. Example: `/sequences`
- **DOIs:** Manage and resolve DOIs for species hypotheses. Example: `/dois`
- **Statistics and metadata:** Retrieve database statistics and metadata for quality control. Example: `/stats`

The API supports HTTP GET requests, but access is restricted to partners. The web UI provides open access to search and download data, while advanced programmatic access requires participation in the partner program.

## Digital Objects Provided
UNITE delivers:
- **Fungal ITS sequences:** Curated, high-quality sequences for molecular identification and research.
- **Species hypotheses:** Stable, DOI-referenced species hypotheses for reproducible taxonomy.
- **DOIs and metadata:** Persistent identifiers and rich metadata for all records.
- **Cross-references:** Links to INSDC, GenBank, GBIF, and other global data resources.

## Findability
The UNITE API documentation is accessible from the main website, typically within two clicks. API and documentation links are available in the developers menu, and the site provides clear navigation for both new and experienced users.

## Interaction Type
The UNITE API is designed for machine-to-machine (M2M) interaction, supporting automated data retrieval and integration for partners. The web UI supports data-to-machine (D2M) workflows for manual exploration, search, and download.

## Guides/Descriptions
UNITE provides comprehensive guides and documentation, including:
- Human-readable documentation and FAQs
- API docs with endpoint references and usage examples
- Statistics and search pages for data exploration

## Cross-References
UNITE is integrated with major biodiversity and sequence data infrastructures, including:
- INSDC (International Nucleotide Sequence Database Collaboration)
- GenBank
- GBIF (Global Biodiversity Information Facility)
- Other global and regional data providers

## Additional Notes
UNITE assigns DOIs to species hypotheses, ensuring persistent and citable taxonomy. The database is open access for most data, but API access is restricted to partners. Data is released under a CC BY-NC-ND 4.0 license, and the infrastructure is widely used in mycology, ecology, and environmental genomics.
