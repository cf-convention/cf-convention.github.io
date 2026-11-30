---
layout: default
title: CF Conventions Home Page
#flash_message: "The <strong>CF Conventions Workshop 2026</strong> will take place at ECMWF, Bonn, Germany, from 21st to 24th September. See the details and register <a href='Meetings/2026-Workshop.html'><strong>here</strong></a>"
#flash_message_type: "info"  # Optional: Use 'info', 'success', 'warning', or 'error'
#hero_image: Data/media/images/CF2024_group1.JPG # Overwrites gradient if
hero_gradient: to bottom, rgb(70, 110, 140), rgb(30, 70, 110)
hero_header: CF Metadata Conventions # Only displays if hero_image or hero_gradient are provided
#hero_paragraph: Some words about the CF Conventions # Only displays if hero_image or hero_gradient are provided
hero_button_text: View latest release # Only displays if hero_image or hero_gradient are provided
hero_button_url: Data/cf-conventions/cf-conventions-1.13/cf-conventions.html # Only displays if hero_image or hero_gradient are provided
hero_button2_text: View standard names # Optional second button; only displays if hero_image or hero_gradient are provided
hero_button2_url: Data/cf-standard-names/current/build/cf-standard-name-table.html # Optional second button; only displays if hero_image or hero_gradient are provided
---

<br>

<!-- The classes in the <div>s are used to produce two columns. They respond
to the width of the browser window.  Within each row-class <div>, the number of
columns N in the col-md-N-class <div>s should add up to 12, and the window is
divided into columns according to the proportions of the Ns. The attribute
markdown="1" signals that the text within the div is markdown, not HTML. -->

<!-- Block 1: About + video -->
<div class="row row-block row-centered">
<div class="col-md-8" markdown="1">

The CF metadata conventions are designed to promote the processing and sharing of files created with the [NetCDF API](https://www.unidata.ucar.edu/software/netcdf).
The conventions define metadata that provide a definitive description of what the data in each variable represents, and the spatial and temporal properties of the data.
This enables users of data from different sources to decide which quantities are comparable, and facilitates building applications with powerful extraction, regridding, and display capabilities.
The CF convention includes a standard name table, which defines strings that identify physical quantities.

Initially CF was developed for gridded data from climate and forecast models (hence "CF") of the atmosphere and ocean, but its use has subsequently extended to other geosciences, and to observations as well as numerical models.
The use of CF is recommended where applicable by Unidata.

</div>
<div class="col-md-4">

<div class="embed-responsive embed-responsive-16by9">
<iframe
  class="embed-responsive-item"
  src="https://www.youtube.com/embed/VgO1hnhIS1E?si=3DqXuKl831mFCxA0"
  title="YouTube video player"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  referrerpolicy="strict-origin-when-cross-origin"
  allowfullscreen>
</iframe>
</div>

</div>
</div>

<!-- Block 2: Conventions -->
<div class="row row-block row-centered">
<div class="col-md-6" markdown="1">

### Conventions

<span style="display: inline-block; min-width: 11em; font-weight: bold;">Latest release (1.13)</span>
[HTML](Data/cf-conventions/cf-conventions-1.13/cf-conventions.html){:.btn .btn-primary .btn-lg style="margin-bottom: 8px"}
[PDF](Data/cf-conventions/cf-conventions-1.13/cf-conventions.pdf){:.btn .btn-primary .btn-lg style="margin-bottom: 8px"}

<span style="display: inline-block; min-width: 11em; font-weight: bold;">Working draft</span>
[HTML](/cf-conventions/cf-conventions.html){:.btn .btn-default .btn-lg style="margin-bottom: 8px"}
[PDF](/cf-conventions/cf-conventions.pdf){:.btn .btn-default .btn-lg style="margin-bottom: 8px"}

</div>
<div class="col-md-6" markdown="1">

The CF conventions document describes the metadata that CF-compliant files should contain.
The latest release is the current agreed version of the conventions.
The working draft includes changes that have been accepted but not yet released.

</div>
</div>

<!-- Block 3: Vocabularies -->
<div class="row row-block row-centered">
<div class="col-md-6" markdown="1">

### Vocabularies

Alongside the conventions, CF maintains controlled vocabularies that give data a shared meaning.
The standard name table identifies physical quantities, the area type table describes the types of surface that data may represent, and the standardized region list names geographical regions.

</div>
<div class="col-md-6" markdown="1">

[Standard names](Data/cf-standard-names/current/build/cf-standard-name-table.html){:.btn .btn-primary .btn-lg style="margin-bottom: 8px"}
[Area types](Data/area-type-table/current/build/area-type-table.html){:.btn .btn-primary .btn-lg style="margin-bottom: 8px"}
[Standardized regions](Data/standardized-region-list/standardized-region-list.current.html){:.btn .btn-primary .btn-lg style="margin-bottom: 8px"}

</div>
</div>

<!-- Block 4: Get involved + image -->
<div class="row row-block row-centered">
<div class="col-md-4" markdown="1">

### Get involved

CF is developed through open discussion on GitHub.
If you would like to propose a change, make a suggestion, report a problem or ask a question, please [see here](discussion.html).
Changes are decided according to the CF [governance arrangements](governance.html).
The CF community embraces a philosophy of producing excellence by maintaining an open and welcoming culture and an environment that promotes debate and inquiry in a respectful, bold and intellectually rigorous fashion.

</div>

<div class="col-md-8">

<figure>
<img src="Data/media/images/CF2024_group2_cropped.jpg" style="max-width:100%; height:auto;" alt="Members of the CF community at the 2024 conventions workshop">
<figcaption>Members of the CF community at the 2024 conventions workshop</figcaption>
</figure>

</div>
</div>

<!-- Blocks 5 and 6: Questions and comments | Other resources -->
<div class="row">
<div class="col-md-6" markdown="1">

### Questions or comments&#x2753;

[CF GitHub Discussions](https://github.com/orgs/cf-convention/discussions) is the place for asking [questions](https://github.com/orgs/cf-convention/discussions/categories/q-a-about-using-cf) about how to use CF,<br>and for [discussions](https://github.com/orgs/cf-convention/discussions/categories/comments-and-ideas-for-changing-cf) and [announcements](https://github.com/orgs/cf-convention/discussions/categories/announcements-relevant-to-cf)

</div>
<div class="col-md-6" markdown="1">

### Other resources

See also the links in the navigation bar at the top of this page.

Rules for contributing to CF: [vocabulary](https://cfconventions.org/standard_name_rules.html) (including standard names), [conventions](https://github.com/cf-convention/cf-conventions?tab=contributing-ov-file#contributing-to-the-cf-conventions)

Proposals for changing CF: [vocabulary](https://github.com/cf-convention/vocabularies/issues), [conventions](https://github.com/cf-convention/cf-conventions/issues), [website and governance](https://github.com/cf-convention/cf-convention.github.io/issues)

[CF GitHub organisation](https://github.com/cf-convention)

[FAQ](faq.html)

[List of software for working with CF](software.html)

[List of projects and activities that use the CF metadata conventions](projects-activities.html)

[Paper](https://doi.org/10.5194/gmd-10-4619-2017) describing the CF data model and reference software

Overview of CF, presented at 2025 AGU: [DOI](https://doi.org/10.5281/zenodo.15015065) [PDF](https://zenodo.org/records/15015065/files/2024-12_AGU_CF_OpenSciPrize_presentation.pdf?download=1&preview=1)

More detailed [presentation](Data/cf-documents/overview/viewgraphs.pdf) and [paper](Data/cf-documents/overview/article.pdf) about CF basics

</div>
</div>
<br>