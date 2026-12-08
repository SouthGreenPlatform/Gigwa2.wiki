# Welcome to the Gigwa2 wiki!

### Latest version may be tested online at https://gigwa.southgreen.fr/
**Source code repository for v2.x: https://github.com/SouthGreenPlatform/Gigwa2**

## v2.13.1 is available at [https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.13.1-RELEASE](https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.13.1-RELEASE) as of november 10th, 2026:

**Changes in v2.13.1:**

- Enhanced REST API error handling
- Added support for read-counts in DArTseq format imports
- Globally improved multithreaded queries' efficiency
- Applied configurable size-limits to genotype exports request via BrAPI
- Removed commons-compress dependency to rule out Brotli-related security issues (CVE-2026-111497)
- Various bugfixes

---

## v2.13 is available at [https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.13-RELEASE](https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.13-RELEASE) as of july 8th, 2026:

**Changes in v2.13:**
- Added /gigwa/search/genotypes endpoint for getting genotyping data aggregated at either callSet, sample or individual level
- Added support for variantNames in POST /brapi/v2/search/variants and variantName in GET /brapi/v2/variants
- Added /brapi/v2/delete/studies endpoint
- Improved error handling in API endpoint implementations
- Added support for importing in Agriplex and EBS-DArTag formats
- Improved support for unplaced variants in investigation UI (shown as being part of a blank name sequence)
- Made serversAllowedToImport config parameter able to cope with domain names (resolves IPs)
- Added trustedProxies config parameter
- Various bugfixes

---

## v2.12 is available at [https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.12-RELEASE](https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.12-RELEASE) as of march 13th, 2026:

**Changes in v2.12:**

- Allowed up to 5000 intervals for charts, allowed to increase display width up to 10x
- Exporting functional annotations (when available) into separate .ann file for formats other than VCF
- Speed optimizations on BrAPI v2's /search/allelematrix and /search/calls endpoints
- Collect user consent before communicating with Google Analytics (when enabled)
- Added igvProxiedDomains config parameter (allows to use an internal Proxy to workaround CORS issues in accessing genome / track files)
- Various bug fixes

---

## v2.11 is available at [https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.11-RELEASE](https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.11-RELEASE) as of january 22nd, 2026:

**Changes in v2.11:**

- Made PCA export an official feature
- Added ASD (allele-sharing-distance) export providing both tabular distance matrix and NJ tree in Newick format
- Merged JK-DIST and JK-NJ-NEWICK export formats into a single one called JUKES-CANTOR, providing both tabular distance matrix and NJ tree in Newick format
- Added support for maxDistanceMatrixSize and maxPcaMatrixSize config parameters
- Added charts for missing data distribution and heterozygosity distribution
- Fixed ordering of bio-entities in DARwin format export's .don file
- Provided means for administrators to fix out-of-date allele lists in existing records (seldom-happening issue only likely to occur when doing incremental imports via mutiple projects / runs, thus making the system discover new alleles for already known variants; will no more happen from v2.11)
* Fixed a chart query bug (introduced with v2.10 :warning:) leading to erroneously chart data in some cases when using multiple projects / runs
- Various optimizations and bug fixes

**Security warnings**


- [:warning:](#CVE‑2025‑14847) By default, Gigwa v2 uses **MongoDB 4.2**, which we recommend for performance reasons, but which is affected by CVE‑2025‑14847, exploitable when **zlib network compression** is enabled. This is the case by default in MongoDB 4.2, so it **must be disabled explicitly by starting mongod with --networkMessageCompressors snappy,zstd**. Bundles and the docker-compose file released after 2.13.1 will include this option and will no longer expose the MongoDB port to the network. **Users of 2.13.1 and earlier should apply both changes manually**: add the option to the mongod command line, and stop exposing the port. In docker-compose, remove the ports section of the mongo service (Gigwa does not need it, dumps included), or change it to 127.0.0.1:59393:27017 if you need to reach MongoDB from the host. In the bundle start scripts, add --bind_ip 127.0.0.1. Note that a host firewall such as ufw does not protect ports published by Docker. Gigwa does not need zlib network compression, and storage‑level compression (e.g. WiredTiger zstd) is not affected. MongoDB 4.2 no longer receives security fixes: its port must never be reachable from anything other than the Gigwa application server. The upcoming major release (v3) will rely on recent MongoDB versions.

- We recommend using Tomcat versions 9.0.99+ to avoid vulnerability CVE-2025-24813. New bundles and Docker image are now based on Tomcat v9.0.113

---

## v2.10 is available at [https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.10-RELEASE](https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.10-RELEASE) as of november 21st, 2025:

**Changes in v2.10:**

- UI now allows working on multiple projects at once (for variant search, visualization and export)
- Support for importing several genotypes for a same sample (via the implementation of the callset concept, as in BrAPI V2)
- UI now able to work with samples instead of individuals (in which case biological material may be selected using sample metadata and/or individual metadata, and genotype synthesis for search and export is made at the sample level)
- Added support for importing INDELs via the Intertek format
- New export format: Jukes-Cantor distance matrix
- New export format: PCA (beta functionality disabed by default, activated by setting the enableExperimentalFeatures config parameter to true, and which can be assigned a maximum samples x SNPs matrix size using the undocumented maxPcaMatrixSize config parameter)
- New config parameters (see docs for details): customTermsOfUseHtmlParagraph, termsOfUseCookieDuration, termsToAcceptToMakeDatabasePublic, mandatorySampleMetadata, mandatoryIndividualMetadata, alleleSearchMaxTotalPageSize
- Various speed optimizations and bugfixes

---

## v2.9 is available at [https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.9-RELEASE](https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.9-RELEASE) as of january 15th, 2025:

**Changes in v2.9:**

- Added means to link existing databases to taxa from back-office
- Added support for user email addresses
- Added password override feature (for users with a known email address)
- In charts, now calculating VCF numeric field (DP, GQ...) series as averaged
- PLINK import: added support for INDELs without unknown alleles (provided as I/D)
- Enabled Jukes-Cantor Newick tree export by default (stable enough)
- Parallelized export procedure (significantly faster, including for displaying genotypes in IGV.js)
- Flapjack-Bytes: Fixed scrollbar bugs, optimized genotype load time
- Added means to customize UI (persistently across webapp updates)
- Provided means to rearrange metadata columns' order
- Added a DB_CREATOR role allowing some users to create databases for which they automatically become supervisors
- Removed forbidMongoDiskUse config parameter
- Various bugfixes

---

## v2.8 is available at [https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.8-RELEASE](https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.8-RELEASE) as of july 2nd, 2024:

**Changes in v2.8:**

- Changes on BrAPI V2 web services:
  - search/germplasm:
    - fix to return external germplasmDbId into externalReferences
    - return external germplasmName as Gigwa germplasmName if the germplasm was imported from another BrAPI endpoint
    - filter on germplasmNames : look also in external germplasmNames (available for germplasm imported from BrAPI endpoint)
  - search/samples:
    - fix to return external sampleDbId into externalReferences
    - return external sampleName as Gigwa sampleName if the sample was imported from another BrAPI endpoint
    - filter on sampleNames : look also in external sampleNames (available for samples imported from BrAPI endpoint)
  - search/calls & search/allematrix:
    - fix on pagination
    - fix on filtering on variantSets
  - search/callsets:
    - return external sampleDbId into externalReferences if the germplasm was imported from another BrAPI endpoint
    - return external sampleName as Gigwa sampleName if the sample was imported from another BrAPI endpoint
    - in swagger doc, hide filters that are not managed yet
- Quick stats on variant details popup
- Ability to pull sample/individual metadata from BrAPI while importing genotypes
- Added support for importing DArTseq files
- Added MAF distribution chart
- Added "maxQueryThreads_HOST" configuration parameter allowing to tune allocation of MongoDB server resources
- Added support for editing genotypes with SnpClust (based on scatter plots of fluorescence values) via the "snpclustLink" configuration parameter
- Added "enableExperimentalFeatures" configuration parameter
- Implemented Jukes-Cantor neighbour-joining Newick tree export as experimental feature
- Re-added means to paste gene name list
- Provided means to name individual groups
- Added taxon selection dropdown to filter DBs from the navigation bar
- Simplified selection of individuals for charts, gave more flexibility in Fst group design
- Provided means to copy chart's X-avis range to clipboard from hamburger menu (may be pasted at once into any of the position filter fields in main search interface)
- Various bugfixes

---

## v2.7 is available at [https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.7-RELEASE](https://github.com/SouthGreenPlatform/Gigwa2/releases/tag/2.7-RELEASE) as of january 25th, 2024:

**Changes in v2.7:**

- Support for up to 10 groups of individuals
- New export formats : vcf.gz (bgzipped), BayPass (allele counts by population, i.e. group)
- Instance contents summary table available from a link on the homepage
- Ability to add a custom informative section to the homepage (see customHomepageParagraph property in online docs)
- Ability to find gene names via a lookup widget
- Flapjack-Bytes UI improvements
- Added support for individuals with multiple samples in the same run
- If a single sequence range is selected in Gigwa filters, directly focus on it when opening IGV.js
- Simplified the genotype format in GFF3 export
- Various bugfixes

---

## v2.6.1 is available on [Gigwa homepage](https://southgreen.fr/content/gigwa) as of may 30th, 2023:

**Changes in v2.6.1:**

* Added means to view/update project description from administration interface
* Changed chart interval size default and max values to respectively 200 and 500
* Better support for filtering non-SNP variants by position (now accounts for end-sites)
* Fixed a query bug (introduced with v2.6 :warning:) leading some filter combinations to erroneously return 0 result => we advise to activate the below setting to clear possible wrong cached counts
* Added "clearCachedCountsOnStartup" config property

---

## v2.6 is available on [Gigwa homepage](https://southgreen.fr/content/gigwa) as of may 5th, 2023:

**Changes in v2.6:**

* Improved filtering: MAF, missing data and heterozygosity percentages may now be applied by range
* New export functionalities for converting SNP genotypes into pseudo-alignments ready for tree construction (supported formats: NEXUS, PHYLIP, FASTA)
* Added means for any user to push exported data into Galaxy libraries (for any Galaxy instance the user has an account on)
* Import interface refactored to allow providing metadata along with genotypes (single-shot). Now attempts pulling BrAPI metadata as soon as extRefId and extRefSrc values are found (no more need to get back to the import interface and submit again)
* Added support for sample metadata (only accessible via BrAPI)
* Implemented the following BrAPI v2.1 calls: GET /allelematrix, POST /search/allelematrix, PUT /calls
* Importing genotypes via BrAPI v1 now prompts for token rather than doing unsecure authentication
* Improved support for online output tools, allowing to finely define URLs (in config.properties) for pushing each type of exported file according to its extension
* Added support for allowedOrigins parameter in config.properties, providing sysadmin means to precisely define CORS-policy based on URL patterns (convenient for securing REST API usage)
* Allowed to override config.properties values with environment variables by prefixing their name with "GIGWA." (particularly useful when using the Docker version)
* Various bugfixes

---

## v2.5.1 is available on [Gigwa homepage](https://southgreen.fr/content/gigwa) as of august 26th, 2022:

**Changes in v2.5.1:**

* At genotype import time, support for sample / individual mapping file, providing ability to consider provided biological material names as samples rather than individuals
* Support for sample metadata (may be uploaded or pulled via BrAPI)
* BrAPI V2: added consistency to germplasm-related calls, implemented additional sample-related functionalities
* Flapjack-Bytes now able to display unmapped variants
* Various bugfixes

:warning: Upgrading an **existing Docker container** from versions prior to v2.5 requires running a preliminary script, please refer to [this explanation](https://github.com/SouthGreenPlatform/Gigwa2/issues/41)

---

## v2.5 is available on [Gigwa homepage](https://southgreen.fr/content/gigwa) as of april 1st, 2022:

**Changes in v2.5:**

* Additional import formats: Intertek, Flapjack
* Ability to select markers by ID lists
* **Embedded IGV.js**, along with tens of remotely available genomes
* Enhanced version of Flapjack-Bytes (faster loading, more features implemented)
* Dynamic statistical analysis graphs: **Fst, Tajima’s D**
* **Single-Sign-On** compatibility via C.A.S. implementation
* Database **dump / restore** facility
* Enhanced BrAPI v1 & v2 metadata pulling functionality (working with germplasm & sample entities)
* Significant speed improvements for imports & exports

:warning: Upgrading an **existing Docker container** to v2.5 requires running a preliminary script, please refer to [this explanation](https://github.com/SouthGreenPlatform/Gigwa2/issues/41)

---

## v2.4.1 is available on [Gigwa homepage](https://southgreen.fr/content/gigwa) as of september 3rd, 2021:

**Changes in v2.4.1:**

* Importing using as many threads as available cores (faster!)
* Now storing sequence length when provided in VCF (and this able to re-export it)
* Fixed a **[major bug](https://github.com/SouthGreenPlatform/Gigwa2/issues/19)** (introduced **in v2.4**) making variant genotypes appear several times when exporting from multi-project databases
* Solved miscellaneous minor issues

---

## v2.4 is available on [Gigwa homepage](https://southgreen.fr/content/gigwa) as of august 6th, 2021:
> :warning: **Don't use v2.4, it [contains a bug](https://github.com/SouthGreenPlatform/Gigwa2/issues/19)**: please use v2.4.1 instead!

**Changes in v2.4:**

* Speed improvements in variant search, density chart calculation and (especially) export procedures
* Ability to export individuals' metadata (when available) along with genotyping data
* Made group discrimination feature available regardless of selected genotype patterns
* Integrated Flapjack-Bytes prototype for online visualization of datasets exported into Flapjack format
* Allowed feeding individual's metadata from multiple BrAPI (V1) sources at a time
* Implementation of BrAPI V2 calls covering pretty much the entire Gigwa data model 
* Migrated Swagger interface to Springfox3
* Showing host name for each existing database in the administration section
* Various bugfixes
* Upgraded several prime Java dependencies (Spring-data, MongoDB driver, htsjdk...) and third-party software for bundles (JRE v8u291, Tomcat v8.5.66, MongoDB v4.2.15)

NB: As of v2.4, in Docker images and bundles, default WiredTiger compression algorithm is zstd rather than zlib (configured in startGigwa.* scripts)

---

## v2.3 is available on [Gigwa homepage](https://southgreen.fr/content/gigwa) as of march 25th, 2020:

**New in v2.3:**

* Added feature to import individual metadata from BrAPI v1 sources (via germplasm + attributes related calls, see documentation for details)
* Added an **experimental** BrAPI v2 server implementation
* Implemented additional BrAPI v1 calls: GET germplasm, GET URL_GERMPLASM_ATTRIBUTES
* Added Docker containers (see docker-compose.yml)
* Added an updateGigwa script to bundles, that comes in handy to upgrade the web application without affecting configuration files
* Added unit tests to make sure not to break query engine when implementing new features
* Various bugfixes
* NB1: As of v2.3 the --directoryperdb option is set by default when launching MongoDB. Please refer to https://docs.mongodb.com/manual/reference/configuration-options/#storage.directoryPerDB if you need to migrate existing data (alternatively, you may disable that option in docker-compose.yml for Docker or in the startGigwa script for bundles)
* NB2: As of v2.3, in bundles, tomcat and mongodb binaries' folders are named just "tomcat" and "mongodb" (no more version numbers). This will help keep startGigwa / stopGigwa scripts consistent across future releases.

---

## v2.2 is available for download on [Gigwa homepage](https://southgreen.fr/content/gigwa) as of july 15th, 2019:

**v2.2 provides much faster hapmap import and allows any authentified user to add his own metadata!**
By upgrading MongoDB version from 4.0.4 to 4.0.10, it also becomes compatible with curl4 

---

## v2.1 is available for download on [Gigwa homepage](https://southgreen.fr/content/gigwa) as of may 17th, 2019:

**v2.1 fixes various bugs and features a query-bookmarking functionality!**
It also allows to define import and export size limits more conveniently (refer to maxImportSize and maxSearchableBillionGenotypes properties in the docs: for both of them a default setting may now be used in conjunction with settings specific to each user)

---

## v2.0 is available for download on [Gigwa homepage](https://southgreen.fr/content/gigwa) as of february 27th, 2019:
Because of modifications in the data structure, v2 is incompatible with data imported using previous versions

v2 is faster, more robust, and adds lots of new functionalities. Documentation is now embedded in the web-application

---

Gigwa v1 wiki is available at https://github.com/SouthGreenPlatform/gigwa/wiki