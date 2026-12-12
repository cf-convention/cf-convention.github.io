---
layout: default
title: Historical documentation and references to the COARDS conventions
---

# Historical documentation and references to the COARDS conventions

This page is the supporting documentation for the [COARDS conventions](../index.md). It records the provenance and integrity of the original documents, historical evidence concerning their development, authorship, publication, distribution and adoption, and outstanding questions concerning their preservation.

The evidence and observations collected here are intended to support further investigation and discussion within the CF community. They distinguish information recorded in the original documents from subsequent bibliographic attributions, historical accounts and unresolved questions.

## Contents

- [Archived documents (COARDS1995)](#archived-documents)
- [Provenance](#provenance)
- [Revision history](#revision-history)
- [Participating institutions](#participating-institutions)
- [Authorship](#authorship)
  - [Provisional citation](#provisional-citation)
- [Historical context and adoption](#historical-context-and-adoption)
- [Annotated bibliography](#annotated-bibliography)
- [Copyright and licensing](#copyright-and-licensing)
- [Open questions and further work](#open-questions-and-further-work)

<a name="COARDS1995"></a>

## Archived documents

The original files have been preserved without modifications, including their historical links. The bibliographic identifier `COARDS1995` refers to version 1.0 of the conventions, represented here by two revisions of the document in different formats. See [Provenance](#provenance) for the history of the sources and alternative copies.

### COARDS conventions (HTML)

**Archived file:** [COARDS-1.0-1995-05-01.html](../COARDS-1.0-1995-05-01.html)

**File and provenance metadata**

- **Source file name:** `coop_cdf_profile.html`
- **Format:** HTML.
- **Size (bytes):** 19026.
- **SHA-256:** `a1a65b2529ac30df44f54457aacd3db907baefd28bb966c65c0f4f02d5e91ab7`
- **Source URL:** [NOAA-PMEL Ferret repository: coop_cdf_profile.html](https://github.com/NOAA-PMEL/Ferret/blob/89f53cb33aab44906d78b508dabb6eae2e6208df/html_docs/old_html_docs/coop_cdf_profile.html)
- **Retrieval date:** 2026-12-06.

**Document metadata**

- **Version:** 1.0.
- **Revision date:** 1 May 1995.

### COARDS conventions (Unidata FTP distribution)

**Archived file:** [coards_conventions.dat](../coards_conventions.dat)

**File and provenance metadata**

- **Source file name:** `coards_conventions.dat`
- **Format:** Plain text.
- **Size (bytes):** 17036.
- **SHA-256:** `531846c5275bbf0d51a0e7615441bd33926cb5dc55a0e4d2860f060b6fa15c40`
- **Source URL:** [NOAA-PMEL Ferret repository: coards_conventions.dat](https://github.com/NOAA-PMEL/Ferret/blob/89f53cb33aab44906d78b508dabb6eae2e6208df/html_docs/old_html_docs/coards_conventions.dat)
- **Retrieval date:** 2026-12-06.

**Document metadata**

- **Version:** 1.0.
- **Revision date:** 24 April 1995.

### Example CDL file

**Archived file:** [coop_cdf_example.html](../coop_cdf_example.html)

**File and provenance metadata**

- **Source file name:** `coop_cdf_example.html`
- **Format:** HTML.
- **Size (bytes):** 13952.
- **SHA-256:** `d5672bd7ce25a4fa83721025a64bfbe4a1dbd16ed31e42e54fcefdafde97f892`
- **Source URL:** [NOAA-PMEL Ferret repository: coop_cdf_example.html](https://github.com/NOAA-PMEL/Ferret/blob/89f53cb33aab44906d78b508dabb6eae2e6208df/html_docs/old_html_docs/coop_cdf_example.html)
- **Retrieval date:** 2026-12-06.

**Document metadata**

- **Date:** December 1994.

## Provenance

### Unidata netCDF conventions registry

The original documents record the registration of the COARDS conventions with Unidata and their distribution through its FTP server:

`ftp://ftp.unidata.ucar.edu/pub/netcdf/Conventions/COARDS/`

The [Unidata netCDF conventions registry](https://assets.unidata.ucar.edu/software/netcdf/conventions.html) refers to the COARDS conventions hosted on the NOAA-PMEL Ferret website:

`https://ferret.pmel.noaa.gov/Ferret/documentation/coards-netcdf-conventions`

The Unidata FTP distribution is also cited in [OGC2012], with a retrieval date of 17 February 2012.

### NOAA-PMEL Ferret repository

The archived documents were retrieved on 6 December 2026 from the `html_docs/old_html_docs` directory of the NOAA-PMEL Ferret repository, at revision [89f53cb33aab44906d78b508dabb6eae2e6208df](https://github.com/NOAA-PMEL/Ferret/tree/89f53cb33aab44906d78b508dabb6eae2e6208df/html_docs/old_html_docs).

The individual source file names and links are recorded under [Archived documents](#archived-documents).

The HTML documents refer to their original locations on the NOAA-PMEL website:

- `http://ferret.pmel.noaa.gov/noaa_coop/coop_cdf_profile.html`
- `http://ferret.pmel.noaa.gov/noaa_coop/coop_cdf_example.html`

Another historical URL for the conventions is recorded in both [AMIP1996] and [Rew2010]:

- `http://ferret.wrc.noaa.gov/noaa_coop/coop_cdf_profile.html`

The plain text document refers to its original location on the Unidata FTP server:

- `ftp://ftp.unidata.ucar.edu/pub/netcdf/Conventions/COARDS/coards_conventions`

### File integrity

File sizes and SHA-256 checksums are recorded directly alongside each [archived document](#archived-documents).

The HTML version of the conventions has been renamed for archival identification. All three files have been preserved without modifications.

### Alternative sources

Copies of these documents are also available in the [Debian ferret-vis 7.6.0-2 source package](https://sources.debian.org/src/ferret-vis/7.6.0-2/html_docs/old_html_docs/).

All three files have been retrieved from this source and verified to be byte-for-byte identical to their corresponding files in the NOAA-PMEL Ferret repository.

A later version of the HTML document is available in the [PyFerret Community documentation](https://acmanke.github.io/PyFerret.Community/documentation/coards-netcdf-conventions.html). As documented in [CF Conventions issue #692](https://github.com/cf-convention/cf-conventions/issues/692), it omits parts of the text present in the archived HTML document and is therefore not used as the source for this collection.

## Revision history

The following dates are recorded in the archived documents:

| Date | Description |
|---|---|
| 13 December 1994 | Generation of the example netCDF file using Ferret V3.20 |
| 10 February 1995 | Version 1.0 |
| 13 March 1995 | Minor editorial repairs |
| 24 April 1995 | Reformatting with slight modifications for the Unidata conventions FTP site (KRS) |
| 1 May 1995 | Addition of links and a note on the conventions |

The original version date of 10 February 1995 is also recorded in informative reference I3 of [Rew2010]. The date of the plain text revision, 24 April 1995, corresponds to the date used in the bibliographic reference in [OGC2012].

## Participating institutions

The original documents identify the following institutions.

### University participants

- CIRES (University of Colorado Joint Institute, Boulder, Colorado)
- JISAO (University of Washington Joint Institute, Seattle, Washington)

### NOAA participants

- Climate Diagnostics Center (CDC), Boulder, Colorado
- National Climatic Data Center (NCDC), Asheville, North Carolina (GCPS project, as identified in the plain text document)
- Pacific Marine Environmental Laboratory (PMEL), Seattle, Washington

## Authorship

The archived documents do not provide an explicit list of authors.

The text version distributed through Unidata identifies Steve Hankin (NOAA-PMEL) and Keith Searight (NOAA-CDC) as contact persons. It also attributes the revision of 24 April 1995 to KRS, initials consistent with Keith Searight.

The following additional evidence has been identified. Further details, including the relevance and limitations of each source, are recorded in the [annotated bibliography](#archived-references).

- [Mock1996] identifies D. R. Mock, S. Hankin, C. B. Baker, J. Davison and K. Searight as authors of a conference paper on the COARDS initiative. The original paper has not yet been retrieved.
- [Rew2010], Appendix B, section 5.1, identifies Steve Hankin (NOAA-PMEL) as the leader of the COARDS cooperative.
- [OGC2012] attributes the conventions to S. Hankin and K. Searight in its bibliography, referring to the revision of 24 April 1995.
- [Burger2023], co-authored by Steve Hankin, identifies PMEL as one of the original institutional authors of the 1995 COARDS standard.

Authorship of publications about the COARDS initiative, institutional participation, leadership, and authorship of the conventions themselves should be distinguished. Further investigation is needed to establish the original authorship and editorial contributions.

### Provisional citation

The [suggested citation](../index.md#suggested-citation) on the COARDS main page attributes version 1.0 of the conventions to S. Hankin and K. Searight (1995).

The attribution follows [OGC2012], which cites Hankin and Searight as the authors of the 24 April 1995 revision. It is consistent with the contact information in that revision, the initials KRS in its revision history, and the account of Hankin's leadership in [Rew2010]. However, neither archived revision explicitly identifies its authors, and the available evidence does not establish a complete list of contributors or independently confirm the authorship of the HTML revision.

The suggested citation refers to version 1.0, dated 10 February 1995, and explicitly identifies the archived HTML revision of 1 May 1995. Both dates are recorded in the document itself. See [Archived documents](#archived-documents) and [Revision history](#revision-history). COARDS is identified as the sponsoring initiative, not as a verified publisher.

The citation should be reviewed if further evidence of authorship or editorial contributions becomes available. See [Open questions and further work](#open-questions-and-further-work).

## Historical context and adoption

[AMIP1996], section 5.2, documents the use of COARDS for netCDF data produced by the Library for AMIP Data Transmission Standards (LATS). AMIP II required data exchanged with PCMDI to be generated using LATS, which supported both COARDS-compliant netCDF and GRIB. Its bibliography cites [Mock1996] and provides a historical URL for the conventions.

[Rew2010], Appendix B, section 5.1, describes COARDS as an extension of the earlier netCDF User's Guide conventions and traces the subsequent development of GDT and NCAR-CSM as independent extensions of COARDS, the start of the CF development effort in December 1999, and the release of CF-1.0 in October 2003.

[Burger2023] documents PMEL's contributions to COARDS and the subsequent development of CF, complementing the account from Unidata in [Rew2010]. The article uses a different expansion of the acronym COARDS; the original documents and [Mock1996] support the use of *Cooperative Ocean/Atmosphere Research Data Service*. See the [observations on Burger et al.](#Burger2023).

## Annotated bibliography

The bibliographic identifiers are used throughout the COARDS documentation and are independent of the availability or location of the corresponding documents.

Where archived copies are available, the files are preserved as retrieved, without modifications to their contents. File names have been changed for archival identification. File identification, source URLs, retrieval dates, sizes and SHA-256 checksums are recorded directly in each entry, together with bibliographic and copyright and licensing information.

Each entry records the relevance of the source to the historical documentation of COARDS, followed by observations about its bibliographic details, provenance or preservation.

| Reference | Document | Availability |
|---|---|---|
| [Mock1996] | The Cooperative Ocean-Atmosphere Research Data Service (COARDS): A Virtual Data Center on the World Wide Web | Pending retrieval |
| [AMIP1996] | AMIP Newsletter No. 8: AMIP II Guidelines | HTML |
| [Rew2010] | CF Metadata Conventions (NASA ESDS-RFC-021v0.02) | PDF |
| [OGC2012] | WaterML 2.0 - Timeseries - NetCDF Discussion Paper (OGC 12-031r2) | PDF |
| [Burger2023] | Data Processing and Management at PMEL: A 50-Year Perspective | PDF |

### Archived references

<a name="AMIP1996"></a>

#### \[AMIP1996\] AMIP Newsletter No. 8 (1996)

**Archived file:** [AMIP-Newsletter-8-1996.html](AMIP-Newsletter-8-1996.html)

**File and provenance metadata**

- **Source file name:** `amipnl8.html`
- **Format:** HTML (UTF-8).
- **Size (bytes):** 113522.
- **SHA-256:** `598b15597ef2d627c7a008cbe84b1fc8aafb5b3a026863ec4622778a4773f601`
- **Source URL:** <https://pcmdi.github.io/mips/amip/NEWS/amipnl8.html>
- **Alternative online version:** [AMIP II Requirements](https://pcmdi.llnl.gov/mips/amip/requirements.html)
- **Historical website:** `http://www-pcmdi.llnl.gov/amip/amipnews.html`
- **Retrieval date:** 2026-12-08.

**Bibliographic metadata**

- **Title:** AMIP Newsletter No. 8, August 1996: AMIP II Guidelines.
- **Editor:** Peter Gleckler.
- **Publisher:** Program for Climate Model Diagnosis and Intercomparison (PCMDI), Lawrence Livermore National Laboratory (LLNL).
- **Document identifier:** UCRL-MI-125180.
- **Publication date:** August 1996.
- **Last update (archived HTML):** 1997-09-09.

**Copyright and licensing**

- **License:** LLNL's [Copyright and Reuse policy](https://www.llnl.gov/copyright-reuse) specifies [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) for content created by LLNL. Its applicability to this historical document has yet to be confirmed.

**Relevance to COARDS**

- Section 5.2, *Supporting software*, documents the use of COARDS-compliant netCDF as one of the two output formats of LATS for AMIP II. Section 4.3 describes the requirement to use LATS for AMIP II data exchanged with PCMDI. This is contemporary evidence of the adoption of COARDS in an international climate model intercomparison project, although GRIB was also supported. See [Historical context and adoption](#historical-context-and-adoption).
- The bibliography cites [Mock1996](#Mock1996), providing a contemporary bibliographic record of a conference paper describing the COARDS initiative.
- The bibliographic entry also records the following historical URL for the conventions, independently of the archived copies of [COARDS1995]:

  `http://ferret.wrc.noaa.gov/noaa_coop/coop_cdf_profile.html`

  The same URL is recorded in [Rew2010](#Rew2010). See [NOAA-PMEL Ferret repository](#noaa-pmel-ferret-repository) for the other historical URLs.

**Observations**

The alternative online version contains the same newsletter and relevant bibliographic reference. It has not been verified to be byte-for-byte identical to the archived HTML file. Both locations are therefore documented under the same bibliographic identifier, rather than treated as separate publications.

The AMIP bibliography records Boston, MA in the reference to Mock et al.; see [Mock1996](#Mock1996) for the discrepancy with the Unidata Bibliography.

Historical links and references to external resources have been preserved without modifications. The rights applicable to this HTML copy remain to be confirmed.

<a name="Rew2010"></a>

#### \[Rew2010\] Rew (2010)

**Archived file:** [Rew-2010-ESDS-RFC-021-v0.02.pdf](Rew-2010-ESDS-RFC-021-v0.02.pdf)

**File and provenance metadata**

- **Source file name:** `ESDS-RFC-021-v0.01.pdf`
- **Format:** PDF 1.6.
- **Pages:** 15.
- **Size (bytes):** 817736.
- **SHA-256:** `9696d8d97c3b9692548e051eb592bb8bb740e80eac171ef8895fc17e71caec95`
- **Source URL:** <https://earthdata.nasa.gov/s3fs-public/imported/ESDS-RFC-021-v0.01.pdf>
- **Retrieval date:** 2026-12-08 (manual download).

**Bibliographic metadata**

- **Title:** CF Metadata Conventions.
- **Author (Appendix B):** Russ Rew (UCAR Unidata).
- **Document identifier:** ESDS-RFC-021v0.02.
- **Document status:** First draft, nominating CF for adoption as a NASA ESDS community standard.
- **Publication date:** April 2010.

**Copyright and licensing**

- **Copyright:** NASA (2010), all rights reserved; UCAR (2010) for Appendix B.
- **Distribution:** Both the main document and Appendix B state that distribution is unlimited.

**Relevance to COARDS**

- Appendix B, section 5.1, *Development of the CF Metadata Conventions* (pp. 5-6), identifies Steve Hankin as the leader of the COARDS cooperative. This complements the contact information in [COARDS1995] and the bibliographic attribution in [OGC2012](#OGC2012), but does not establish a complete list of authors of the conventions. See [Authorship](#authorship).
- The same section describes the relationship between COARDS and the earlier netCDF User's Guide conventions and traces the subsequent development of GDT, NCAR-CSM and CF. It provides historical context from the perspective of Unidata. See [Historical context and adoption](#historical-context-and-adoption) and [Burger2023](#Burger2023) for the perspective of PMEL.
- Appendix B, section 8, informative reference I3 (p. 13), identifies the original COARDS conventions as version 1.0, dated 10 February 1995, corroborating the date recorded in [COARDS1995]. See [Revision history](#revision-history). It also records the following historical URL:

  `http://ferret.wrc.noaa.gov/noaa_coop/coop_cdf_profile.html`

  This is the same URL cited in [AMIP1996](#AMIP1996).

**Observations**

Although the source file name identifies version v0.01, the document itself identifies version v0.02. The embedded PDF title refers to `ESDS-RFC-021-v0.02.doc`. The PDF metadata records a creation date of 28 April 2010 and a modification date of 29 April 2010, and identifies S. Daniel Jacob in its Author field. This metadata should be distinguished from the attribution of Appendix B to Russ Rew. The archived file name reflects the version identified within the document.

The document is a draft RFC; its status as a draft does not affect its relevance as a source of historical information.

<a name="OGC2012"></a>

#### \[OGC2012\] OGC 12-031r2 (2012)

**Archived file:** [OGC-12-031r2.pdf](OGC-12-031r2.pdf)

**File and provenance metadata**

- **Source file name:** Not specified in the download URL.
- **Format:** PDF 1.4.
- **Pages:** 72.
- **Size (bytes):** 2111216.
- **SHA-256:** `b38b271f077da7e772f504c9eccb4f3120d2502a82cb3b1a2d5ecbdaf82e50ba`
- **Source URL:** <https://docs.ogc.org/dp/12-031r2/12-031r2/pdf>
- **Alternative access URL:** <https://portal.ogc.org/files/49025>
- **Document identifier URI:** `http://www.opengis.net/doc/DP/waterml-timeseries-netcdf`
- **Retrieval date:** 2026-12-08.

**Bibliographic metadata**

- **Title:** WaterML 2.0 - Timeseries - NetCDF Discussion Paper.
- **Editor:** Doug Palmer.
- **Publisher:** Open Geospatial Consortium (OGC).
- **Document identifier:** OGC 12-031r2.
- **Document type:** OGC Discussion Paper.
- **Document stage:** Approved for public release.
- **Approval date:** 2012-06-22.
- **Publication date:** 2012-07-12.

**Copyright and licensing**

- **Copyright:** Open Geospatial Consortium (2012).
- **License:** OGC License Agreement, included in the original document.

**Relevance to COARDS**

- The bibliography explicitly attributes the COARDS conventions to S. Hankin and K. Searight. This is evidence of how the conventions have been cited, complementing the contact information and the initials KRS in [COARDS1995] and the account of Hankin's leadership in [Rew2010](#Rew2010). See [Authorship](#authorship).
- The bibliographic entry gives the date 24 April 1995, which corresponds to the revision recorded in the archived plain text document, rather than the original version date of 10 February 1995 or the HTML revision of 1 May 1995. See [Revision history](#revision-history).
- The reference records a retrieval date of 17 February 2012 and points to the Unidata FTP distribution. This provides evidence of the historical distribution of that revision, complementing the URLs in [AMIP1996](#AMIP1996) and [Rew2010](#Rew2010). See [Unidata netCDF conventions registry](#unidata-netcdf-conventions-registry).

**Observations**

The bibliographic attribution to Hankin and Searight is not an explicit authorship statement in the conventions themselves, nor does it establish that they were the only contributors.

The license agreement permits copying, publishing and distributing the document, subject to its terms, including retaining all copyright notices intact and requiring recipients to agree to the agreement. The document is an OGC Discussion Paper, not an OGC Standard. Its original status, copyright notices and license agreement have been preserved without modifications.

<a name="Burger2023"></a>

#### \[Burger2023\] Burger et al. (2023)

**Archived file:** [Burger-et-al-2023.pdf](Burger-et-al-2023.pdf)

**File and provenance metadata**

- **Source file name:** `noaa_56317_DS1.pdf`
- **Format:** PDF 1.5.
- **Pages:** 6.
- **Size (bytes):** 556530.
- **SHA-256:** `290e5edcdeee3274092e922bf44cc46675b65ab8714c6410f17485acfe8b3b7f`
- **Source repository:** NOAA Institutional Repository.
- **Source record:** <https://repository.library.noaa.gov/view/noaa/56317>
- **Source URL:** <https://repository.library.noaa.gov/view/noaa/56317/noaa_56317_DS1.pdf>
- **Publisher's version:** [Oceanography](https://tos.org/oceanography/article/data-processing-and-management-at-pmel-a-50-year-perspective).
- **DOI:** <https://doi.org/10.5670/oceanog.2023.230>
- **Retrieval date:** 2026-12-08.

**Bibliographic metadata**

- **Title:** Data Processing and Management at PMEL: A 50-Year Perspective.
- **Authors:** Burger, E. F., O'Brien, K. M., Hankin, S., Schweitzer, R., Kamb, L., Osborne, S., and Manke, A.
- **Journal:** Oceanography, 36(2-3), pp. 26-31.
- **Publisher:** The Oceanography Society.
- **Publication date (online):** 2023-10-30.

**Copyright and licensing**

- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

**Relevance to COARDS**

- The section *From Tapes to ERDDAP: Changing Perspectives on Data Management* identifies PMEL as one of the original institutional authors of the 1995 COARDS standard and describes its subsequent contribution to CF. This complements the list of [Participating institutions](#participating-institutions) in [COARDS1995].
- Steve Hankin is a co-author of the article. This retrospective account from PMEL complements the account of COARDS leadership and development from Unidata in [Rew2010](#Rew2010). See [Authorship](#authorship) and [Historical context and adoption](#historical-context-and-adoption). Institutional contributions should not be confused with individual authorship.

**Observations**

The article expands the acronym COARDS using "Comprehensive" rather than "Cooperative". The latter is the form used in both archived revisions of [COARDS1995] and in the title of [Mock1996](#Mock1996). The original wording of the article has been preserved, while the name used in the original conventions is retained in this documentation.

The SHA-256 checksum of the archived file matches the checksum published in the NOAA Institutional Repository source record.

### References pending retrieval

<a name="Mock1996"></a>

#### \[Mock1996\] Mock et al. (1996)

**Archived file:** Not yet available.

**Bibliographic metadata**

- **Title:** The Cooperative Ocean-Atmosphere Research Data Service (COARDS): A Virtual Data Center on the World Wide Web.
- **Authors:** Mock, D. R., Hankin, S., Baker, C. B., Davison, J., and Searight, K.
- **Publication:** Preprints, 12th International Conference on Interactive Information and Processing Systems for Meteorology, Oceanography, and Hydrology (IIPS).
- **Publisher:** American Meteorological Society (AMS).
- **Publication year:** 1996.
- **Pages:** 393-396 (as cited in AMIP1996).

**Bibliographic sources**

- [Unidata Bibliography](https://www.unidata.ucar.edu/about/unidata-bibliography).
- [AMIP Newsletter No. 8 (1996)](#AMIP1996).

**Copyright and licensing**

- **Copyright:** To be confirmed.
- **License:** To be confirmed.

**Relevance to COARDS**

- This is a contemporary conference paper describing the COARDS initiative, published the year after the initial version of [COARDS1995]. Its bibliographic record identifies five authors, including both of the contact persons named in the Unidata revision of the conventions. It is a potential source of further evidence about the participants, objectives and development of COARDS, subject to retrieval of the original paper. See [Authorship](#authorship).
- The paper is cited in [AMIP1996](#AMIP1996) as a reference for the COARDS conventions. This establishes a link between the contemporary literature describing COARDS and its adoption in AMIP II. See [Historical context and adoption](#historical-context-and-adoption).

**Observations**

The Unidata Bibliography independently lists the same title and authors, and records Atlanta, GA, January 1996 as the conference location and date. The AMIP bibliography records Boston, MA, which may refer to the publisher's location rather than the conference venue. These details have not yet been checked against the original paper.

The historical URL included in [AMIP1996](#AMIP1996) points to the conventions rather than to the conference paper. Authorship of this paper should not be taken as establishing authorship of the conventions themselves.

The original paper has not yet been retrieved. The bibliographic record is retained independently of the availability of the artifact, and no claims based on the full text of the paper are made here.

## Copyright and licensing

Each document retains its original copyright and licensing conditions. Inclusion in this collection does not imply that the documents are covered by the license of the CF website repository.

The rights applicable to the historical AMIP Newsletter copy remain to be confirmed before its public redistribution. The permanent archival location of the supporting documents is also subject to discussion within the CF community. The presence of a local archival copy does not imply approval for public redistribution.

## Open questions and further work

Further investigation and preservation decisions are discussed in [CF Conventions issue #692](https://github.com/cf-convention/cf-conventions/issues/692). The proposed changes to the CF website are recorded in [pull request #654](https://github.com/cf-convention/cf-convention.github.io/pull/654).

| Topic | Status / next step |
|---|---|
| Authorship and editorial contributions | Establish the original authorship and editorial contributions, distinguishing them from the authorship of related publications and the leadership of the cooperative. See [Authorship](#authorship). |
| Publication history | Clarify the relationship between the revisions of 10 February, 13 March, 24 April and 1 May 1995 and investigate other contemporary copies or records. See [Revision history](#revision-history). |
| Mock et al. (1996) | Retrieve the original conference paper and resolve the discrepancy between the bibliographic records. See [Mock1996]. |
| Copyright and licensing of COARDS | Establish the applicable copyright and licensing conditions for the original documents. |
| Copyright and licensing of supporting sources | Confirm the terms applicable to the historical AMIP Newsletter and review the redistribution conditions of the other supporting documents. See [Copyright and licensing](#copyright-and-licensing). |
| Permanent archival location | Discuss whether the original documents and supporting sources should be preserved on the CF website, in Zenodo, or in another suitable repository. |

The original conventions are distinct from the supporting historical references. The preservation of a copy does not establish or change the original authorship, copyright or licensing conditions.

<!-- Bibliographic references -->

[COARDS1995]: #COARDS1995
[Mock1996]: #Mock1996
[AMIP1996]: #AMIP1996
[Rew2010]: #Rew2010
[OGC2012]: #OGC2012
[Burger2023]: #Burger2023
