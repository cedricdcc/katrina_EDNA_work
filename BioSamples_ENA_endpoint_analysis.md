
# BioSamples / ENA Endpoint Analysis

## Overview
BioSamples is a central resource at EMBL-EBI for the storage, retrieval, and integration of biological sample metadata. It provides a modern REST API with hypermedia navigation, supporting both human and programmatic access. The API is designed for interoperability, using HAL+JSON and supporting content negotiation for different data formats. Some operations (such as data submission or curation) require JWT-based authentication, while most data retrieval is open.

- **Type:** REST API (JSON, HAL), OpenAPI, web UI
- **Home:** https://www.ebi.ac.uk/biosamples/
- **API Docs:** https://www.ebi.ac.uk/biosamples/docs/references/api/overview
- **Access:** RESTful endpoints, hypermedia navigation, JWT authentication for some actions

## API/Endpoint Details
The BioSamples API exposes a wide range of endpoints for:
- **Samples:** Retrieve, submit, and update sample metadata. Example: `/samples/{accession}`
- **Projects:** Group samples into projects for collaborative research. Example: `/projects/{accession}`
- **Submissions:** Submit new samples or update existing ones (requires authentication).
- **Curation:** Add or update curation objects to annotate or correct sample metadata.
- **Search:** Flexible search endpoints supporting text, filters, and graph queries.
- **Validation:** Validate sample metadata before submission.

The API follows the HAL+JSON hypermedia format, with all resources discoverable via `_links`. Content negotiation allows clients to request JSON, JSON-LD, or XML. Supported HTTP verbs include GET (read), POST (create), PUT (replace), PATCH (update), OPTIONS, and HEAD. Write operations require a JWT token for authentication.

## Digital Objects Provided
BioSamples provides:
- **Sample metadata:** Detailed, structured metadata for biological samples, including organism, collection details, experimental context, and more.
- **Cross-references:** Links to related datasets in ENA, ArrayExpress, PRIDE, MetaboLights, and other resources.
- **Project/sample/assay data:** Supports grouping of samples into projects and linking to -omics datasets for integrative analysis.

## Findability
The API documentation is easily accessible from the BioSamples homepage, typically within two clicks. API and documentation links are prominently featured in the main menu, and the site provides clear navigation for both new and experienced users. Interactive API documentation and example queries are available.

## Interaction Type
The BioSamples API is designed for both machine-to-machine (M2M) and data-to-machine (D2M) interaction. The REST API supports automated workflows, while the web UI allows for manual exploration and submission. Hypermedia navigation enables clients to discover available actions and related resources dynamically.

## Guides/Descriptions
Comprehensive guides are available, including:
- OpenAPI specification and interactive documentation
- Human-readable help pages and FAQs
- Programmatic access guides with code examples in Python and other languages
- Tutorials for data submission, curation, and retrieval

## Cross-References
BioSamples is tightly integrated with other EMBL-EBI and ELIXIR resources, including:
- ENA (European Nucleotide Archive)
- ArrayExpress (functional genomics)
- PRIDE (proteomics)
- MetaboLights (metabolomics)
- ELIXIR (European life science infrastructure)

## Additional Notes
BioSamples is an ELIXIR Core Data Resource, supporting both direct submissions and linked data integration. The API is robust, well-documented, and widely used in the life sciences for sample tracking, metadata harmonization, and cross-resource discovery. Data is open access for most retrieval operations, with strong support for programmatic integration.
