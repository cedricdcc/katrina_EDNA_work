
# PR2 Endpoint Analysis

## Overview
PR2 (Protist Ribosomal Reference database) is a curated resource for 18S rRNA gene sequences from protists, supporting molecular ecology, taxonomy, and environmental genomics. The database is accessible via an R package (pr2database), a web UI, and direct downloads. PR2 is open source and maintained by a community of experts, with a focus on data quality and reproducibility.

- **Type:** R package (REST-like), web UI, downloads
- **Home:** https://pr2-database.org/
- **API Docs:** https://pr2database.github.io/pr2database/articles/pr2database.html
- **Access:** R package (pr2database), web UI, direct downloads

## API/Endpoint Details
The PR2 database is primarily accessed via the R package `pr2database`, which provides:
- **Reference data:** Access to curated 18S rRNA sequences, taxonomy, and metadata. Example: `pr2_database()`
- **Primers and metabarcodes:** Retrieve information on commonly used primers and metabarcoding regions. Example: `pr2_primers`, `pr2_metabarcodes`
- **Metadata and annotations:** Rich metadata for each sequence, including environmental context and curation status.

Data is available as R data frames for analysis, and as downloadable files (FASTA, CSV) for integration with other tools. The web UI provides search, visualization, and download features for manual exploration.

## Digital Objects Provided
PR2 delivers:
- **18S rRNA sequences:** High-quality, curated sequences for protists, with taxonomic assignments and environmental metadata.
- **Taxonomy and annotations:** Expert-curated taxonomy, including synonyms and lineage information.
- **Primers and metabarcodes:** Information on primer sets and target regions for molecular studies.
- **Cross-references:** Links to NCBI, EukRef, metaPR2, and other relevant resources.

## Findability
The PR2 API documentation and R package guides are accessible from the main website, typically within two clicks. Documentation is linked in the articles and downloads sections, and the site provides clear navigation for both new and experienced users.

## Interaction Type
The PR2 R package is designed for machine-to-machine (M2M) interaction, supporting automated data retrieval and integration into R-based analysis workflows. The web UI supports data-to-machine (D2M) workflows for manual exploration, search, and download.

## Guides/Descriptions
PR2 provides comprehensive guides and documentation, including:
- Human-readable documentation and FAQs
- R package vignettes and function references
- Downloadable example scripts and workflows
- GitHub repository for source code and issue tracking

## Cross-References
PR2 is integrated with major sequence and taxonomy resources, including:
- NCBI (GenBank)
- EukRef
- metaPR2

## Additional Notes
PR2 is focused on protists and is curated by a community of experts. The database is open source, with regular updates and improvements. Data quality and reproducibility are central goals, and the infrastructure is widely used in molecular ecology, taxonomy, and environmental genomics.
