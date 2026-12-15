---
title: "JudaicaLink in production"
description: "JudaicaLink is operated in the portal of the FID Jewish Studies in Frankfurt. This page describes the move, how development in Mannheim and operation in Frankfurt relate, and how the data is made and curated."
keywords: ["production", "frankfurt", "portal", "migration", "infrastructure", "curation", "judaicalink-data"]
---

# JudaicaLink in production

JudaicaLink started as a research project around 2012. Since 2016, the development is funded by the German Research Foundation as part of the Specialized Information Service Jewish Studies
(FID Jüdische Studien) at the University Library Johann Christian Senckenberg in Frankfurt am
Main.

<div class="alert alert-primary" role="alert">
<b>Use JudaicaLink in the FID portal.</b><br>
<a class="btn btn-primary mt-2" href="https://www.jewishstudies.de/en/judaicalink/">JudaicaLink at jewishstudies.de</a>
</div>

## Why the move

While JudaicaLink originally was a stand-alone Linked Data project, it became clear that the knowledge graph ultimately should be integral part of the FID services and run in Frankfurt to ensure long-term availability and to facilitate further applications and developments built on top of JudaicaLink within the FID portal. JudaicaLink within the FID portal allows a closer integration with the subject catalogue, the repository and the authority data work of the FID.

Moving JudaicaLink into the FID portal was therefore part of the mission of the since third DFG
funding phase (2023 - 2025). This phase actually saw two migrations: first, in 2023, JudaicaLink moved from Stuttgart Media University to Mannheim Technical University. Then the actual migration to Frankfurt followed, in close coordination with the development of the FID portal.


## What changed technically

The move was not a copy. The service was rebuilt to fit the portal:

- JudaicaLink is integrated as several **Django applications** in the FID portal rather than running
  as a separate system.
- The search backend was migrated from **ElasticSearch to Apache SOLR** already in Mannheim,
  ahead of the move, since SOLR is what all search applications in the Frankfurt portal use.
  All indices were rebuilt, and data structures and source code were adapted.
- The service was **containerized**, again already in Mannheim ahead of the move, to make
  deployment simpler and more flexible than the previous server setup allowed.
- **Data ingestion was consolidated.** The portal loads the published versions of
  [judaicalink-data](#how-the-data-is-made-and-curated) with one command and builds the search
  indices from them; the former loaders and the background tasks that controlled them were removed.
- **New data pages replaced Pubby**, the Linked Data frontend that JudaicaLink had used from its
  beginning ([Farewell to Pubby](/news/farewell-to-pubby/)). They are made for the portal and
  for the entity pages, which bring together for every entity what each source says about it,
  with its identifiers in the authority files.
- **`data.judaicalink.org` now resolves to Frankfurt.** Entity URIs keep working and serve
  HTML, RDF/XML, Turtle or JSON-LD through content negotiation, so references stored in other
  applications remain valid.
- **Dumps and the BEACON file** are delivered from Frankfurt. JudaicaLink is integrated with
  the GND via EntityFacts.

## Who does what now

**Frankfurt runs the service.** Operation and user support are with the FID, and the
[dataset catalogue in the portal](https://www.jewishstudies.de/en/judaicalink/datasets/)
describes what is in production. For questions about the content of JudaicaLink or about the
service itself, the [FID team in Frankfurt](/about-us/#the-fid-team-in-frankfurt) are the
people to ask.

**Mannheim develops.** This is where work continues on the knowledge graph itself: the data
model and ontology, the entity pages, the provenance of individual statements, the
integration with Wikidata, and the processes that turn heterogeneous source data into Linked
Open Data. New developments can be tried on
[mannheim.judaicalink.org](https://mannheim.judaicalink.org/) before they move into the portal.

## How the data is made and curated

<div class="curation">
<div class="curation-inner">
<div class="curation-text">

All data of JudaicaLink is made in one open repository,
[judaicalink-data](https://github.com/judaicalink/judaicalink-data): the generator of every
dataset, the [catalogue](/datasets/) and every published version with its history. Anyone can
see how a dataset was made and how it changed. Frankfurt and Mannheim both contribute to it,
with new datasets and with improved or updated versions of existing ones. A published version
never changes: a fix is a new version or a correction dataset. The portal and
mannheim.judaicalink.org both load the published versions.

Curation happens on four levels:

1. **New datasets.** A new source gets a generator of its own. This is mostly technical work,
   with advice from domain experts on what the source means and what matters in it.
2. **Improved generators.** An existing process is adjusted, because the representation of
   its source changed or because an issue was found. This is technical work too, usually
   started by a domain expert, by a change of the source, or by issues that users reported.
3. **Routine updates.** A dataset is generated again from the current state of its source.
   This is simple, but every new version needs to be watched for problems; technical staff and
   domain experts alike do it.
4. **Corrections.** Feedback from users is reviewed: is it a systematic issue, which goes back
   to the generator (level 2), or an issue with a single statement, which goes into a
   correction dataset? This needs domain experts, with advice from technical staff.

Users report issues directly on the data pages of the portal, in the public
[issue tracker of judaicalink-data](https://github.com/judaicalink/judaicalink-data/issues).

</div>
<figure class="curation-figure">
<img src="/img/curation.svg" width="410" height="612" alt="How the data of JudaicaLink is made and curated: Frankfurt and Mannheim contribute to judaicalink-data, where curation happens on four levels; the published versions go to the FID portal and to mannheim.judaicalink.org; users report issues, which are reviewed as corrections.">
</figure>
</div>
</div>

## The systems

During development, JudaicaLink was spread over several subdomains and servers. This was
always the reason for the distribution: we want to keep the entry points stable, but systems
should be able to move.

| Address | What it is | Status |
|---|---|---|
| `web.judaicalink.org` | this website, the project site | active, Mannheim |
| `data.judaicalink.org` | Linked Data delivery | migrated to Frankfurt |
| `mannheim.judaicalink.org` | the development platform: newer versions of the data, showcases | active, Mannheim |
| `archive.judaicalink.org` | the published versions of the data (dumps) | active, Mannheim |
| `labs.judaicalink.org` | where JudaicaLink itself ran during development | [retired](/labs/) |
| `search.judaicalink.org` | Search backend | migrated to Frankfurt, now part of the API |
