
# NCBI GenBank - Taxonomy Endpoint Analysis

## Overview
NCBI GenBank is a foundational resource for nucleotide sequence data and taxonomic information, maintained by the National Center for Biotechnology Information (NCBI). The taxonomy database is accessible via Entrez Programming Utilities (E-utilities), which provide a REST-like interface for searching, retrieving, and linking taxonomic and sequence data. The system is designed for both interactive and programmatic use, with a web UI and FTP access for bulk downloads.

- **Type:** Entrez/E-utilities (REST-like), web UI
- **Home:** https://www.ncbi.nlm.nih.gov/taxonomy
- **API Docs:** https://www.ncbi.nlm.nih.gov/books/NBK25501
- **Access:** E-utilities (RESTful URLs), web UI, FTP

## API/Endpoint Details
The NCBI E-utilities API provides endpoints for:
- **Taxonomy:** Search and retrieve taxonomic records, including names, ranks, and lineage. Example: `esearch.fcgi?db=taxonomy`, `esummary.fcgi?db=taxonomy`
- **Sequence data:** Access nucleotide and protein sequences, annotations, and metadata. Example: `efetch.fcgi?db=nuccore`
- **Links and cross-references:** Navigate between taxonomy, sequence, literature, and other NCBI databases. Example: `elink.fcgi`
- **Search and summaries:** Flexible search and summary endpoints for all supported databases.
- **Downloads:** Bulk data available via FTP.

All endpoints use HTTP GET requests with query parameters. The API is well-documented, and example queries are provided in the official docs. No authentication is required for most queries, but NCBI recommends using an API key for higher rate limits.

## Digital Objects Provided
NCBI GenBank Taxonomy delivers:
- **Taxon names and hierarchy:** Curated classification for all organisms represented in GenBank, including scientific names, synonyms, and lineage.
- **Links to sequence data:** Direct cross-references to nucleotide and protein sequences, SRA (Sequence Read Archive), and INSDC partners.
- **Curated metadata:** Rich metadata for taxonomic and sequence records, including literature links and external database references.

## Findability
The E-utilities API documentation is accessible from the NCBI Taxonomy homepage, typically within two clicks. API and help resources are linked in the help menu, and the documentation includes quick start guides, FAQs, and example queries for all major endpoints.

## Interaction Type
The NCBI E-utilities API is designed for machine-to-machine (M2M) interaction, supporting automated data retrieval, integration into bioinformatics pipelines, and large-scale data mining. The web UI and FTP also support data-to-machine (D2M) and bulk workflows for manual exploration and download.

## Guides/Descriptions
NCBI provides extensive guides and documentation, including:
- Human-readable documentation and FAQs
- Entrez API docs with parameter references and usage examples
- Quick start guides for common tasks
- FTP instructions for bulk data access

## Cross-References
NCBI GenBank Taxonomy is integrated with:
- GenBank (nucleotide sequences)
- SRA (Sequence Read Archive)
- INSDC (International Nucleotide Sequence Database Collaboration)
- External databases (e.g., UniProt, PubMed)

## Additional Notes
NCBI provides a unified authentication system for advanced features, but most data is open access. The taxonomy and sequence databases are richly cross-linked, supporting integrative research across genomics, taxonomy, and literature. The infrastructure is robust, widely used, and continuously updated.
