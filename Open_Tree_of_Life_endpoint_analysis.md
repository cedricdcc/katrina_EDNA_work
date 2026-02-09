
# Open Tree of Life Endpoint Analysis

## Overview
The Open Tree of Life (OTL) is a collaborative project to assemble, curate, and share a comprehensive, open-access phylogenetic tree of all life. The OTL API is RESTful, open source, and designed for both programmatic and interactive use. It supports integration with major taxonomy and sequence resources, and provides a Python client for advanced workflows.

- **Type:** REST API (JSON), web UI
- **Home:** https://opentreeoflife.github.io/
- **API Docs:** https://opentree.readthedocs.io/en/latest/apidocs.html
- **Access:** RESTful endpoints, Python client, web UI, open source

## API/Endpoint Details
The OTL API provides endpoints for:
- **Synthetic tree:** Retrieve induced subtrees, MRCA, and node information for the synthetic tree of life. Example: `/v3/tree_of_life/induced_subtree`
- **Taxonomy and name resolution:** Match names, resolve taxonomic contexts, and retrieve taxon information. Example: `/v3/tnrs/match_names`, `/v3/taxonomy/taxon_info`
- **Source trees and studies:** Access curated source trees, study metadata, and feedback. Example: `/v3/studies/find_studies`, `/v3/study/{id}`
- **Mappings and feedback:** Map external IDs, submit feedback, and retrieve mapping information.

The API supports HTTP GET and POST requests, with responses in JSON. The Python client (`python-opentree`) provides convenient access to all endpoints and is well-documented.

## Digital Objects Provided
OTL delivers:
- **Synthetic tree:** A comprehensive, curated phylogenetic tree covering all life, with induced subtrees and MRCA queries.
- **Taxonomy and source trees:** Integrated taxonomy, curated source trees, and study metadata.
- **Mappings and feedback:** Cross-references to external resources, mapping of IDs, and user feedback mechanisms.

## Findability
The OTL API documentation is easily accessible from the main website, typically within two clicks. API and documentation links are available in the "Use" and "For Devs" menus, and the site provides clear navigation for both new and experienced users.

## Interaction Type
The OTL API is designed for machine-to-machine (M2M) interaction, supporting automated data retrieval, integration into phylogenetic workflows, and large-scale analysis. The Python client and web UI also support data-to-machine (D2M) workflows for manual exploration and visualization.

## Guides/Descriptions
OTL provides comprehensive guides and documentation, including:
- Human-readable documentation and FAQs
- API docs with endpoint references and usage examples
- Python client documentation and example scripts
- Developer resources for integration and community contributions

## Cross-References
OTL is integrated with major taxonomy and sequence data infrastructures, including:
- NCBI (GenBank)
- GBIF (Global Biodiversity Information Facility)
- Catalogue of Life
- Other global and regional data providers

## Additional Notes
OTL is open source, developer-friendly, and supports community curation. The infrastructure is widely used in phylogenetics, taxonomy, and biodiversity research, and is continuously updated with new data and features.
