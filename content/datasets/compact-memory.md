+++
slug = "compact-memory"
title = "Linking Compact Memory - Pages"
author = "Kai Eckert"
date = "2021-01-19"
namespaces = ["compact-memory"]
inputs = ["compact-memory-supp"]
stable = "2026-10-12"
kind = "support"
method = ["converted"]

[license]
name = "CC0"
uri = "https://creativecommons.org/publicdomain/zero/1.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/cc-zero.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/compact-memory"

[files]
"cm_tagme_pages.ttl.gz" = "Page metadata in RDF for Compact Memory, for pages where entity references have been found (624682 triples)."
"compact-memory-journals.ttl.gz" = "The corpus (http://data.judaicalink.org/data/compact-memory/corpus) and its journals: title, subtitle, place of publication, publisher, period, language, ZDB and URN, Visual Library page, number of pages in the full-text index."
"compact-memory-pages.ttl.gz" = "Volumes, issues and pages: for every page its issue, sequence, label and image in the Visual Library; for every volume and issue its parent, journal, label and date."

[[versions]]
version = "2026-10-12"
issued = "2026-10-12"
author = "Kai Eckert"
commit = "b8e227c3dc120eeabdda242096eca3683fbc2683"
description = "The whole corpus of the full-text index: the corpus resource, 336 journals from the MODS records, 88,691 volumes, issues and articles (classes from schema.org where the page table gives the kind), 846,499 pages (jl:Page) with their images. Compared with 2021-01-18, 4,710 triples are no longer stated (second IRIs of 2,060 pages, 3 pages not in the index, journal titles as jl:title and journal-level images, 16 nodes assigned to a second record of their journal; see the generator README)."

  [[versions.files]]
  path = "compact-memory-journals.ttl.gz"
  bytes = 29685
  sha256 = "a772acceb7afcec44e37c253d64b9bef74e7ecf655353d9436311248e1ee5cb3"
  triples = 4047

  [[versions.files]]
  path = "compact-memory-pages.ttl.gz"
  bytes = 11842228
  sha256 = "f6a8f335d9fc4e7b03c9ac9b29eabc3f81307f1fe382682701caaef251fef04c"
  triples = 4549427

  [[versions.files]]
  path = "compact-memory-meta.ttl.gz"
  bytes = 3508
  sha256 = "252a855449727d61fd4ee10d2d8b6445322e6a789ad5eeb738665c3cbe5786f1"
  triples = 107

[[versions]]
version = "2021-01-18"
rests_on = ["cm-tagme/2021-01-18", "compact-memory-supp/2021-01-19"]
issued = "2021-01-18"
author = "Marco Rovera"
description = "Data files of the catalogue state judaicalink-site 81b42a5 (the state Frankfurt loaded)."

  [[versions.files]]
  path = "cm_tagme_pages.ttl.gz"
  bytes = 3908853
  sha256 = "6c6bbedb82547dd4b06d8969760b312a03b0b7233b6b6620e334a8d69adb0874"

  [[versions.files]]
  path = "compact-memory-meta.ttl.gz"
  bytes = 2118
  sha256 = "24e927029eed2695e97b5064ede14dfce50db301e4a79a11af644ccf47c1c694"
  triples = 64

[[changelog]]
date = "2026-12-01"
author = "Kai Eckert"
text = "What the version made before the framework rests on (decision 0054, `rests_on`), with the dates of its sources: 2021-01-18: 2020-06-15/2021-01-18, the page table of 2020-06-15 and the annotation of cm-tagme 2021-01-18."

[[changelog]]
date = "2026-10-12"
version = "2026-10-12"
author = "Kai Eckert"
text = "New version from the framework generator: the whole Compact Memory corpus (journals, volumes, issues, all pages of the full-text index), with classes; the version 2021-01-18 covered only pages with entity mentions. Stable version."

[[changelog]]
date = "2025-06-05"
author = "Benjamin Schnabel"
text = "Generator ported from Jupyter notebooks to Python scripts (judaicalink-generators); the published version was not regenerated."
+++
<!-- Copy of catalog/compact-memory.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
The Compact Memory corpus of UB Frankfurt (Jewish periodicals in German-speaking countries) as linked data: its journals, their volumes and issues, and the pages of the full-text index, with links to the journal pages and page images in the Visual Library.

<!--more-->

Journal descriptions come from the MODS records of UB Frankfurt (export of 15 June 2020), the structure of volumes,
issues and pages from its page table (compact-memory-supp). Since 2026 the dataset describes every page of the
full-text index of the FID portal; the version of 2021 described only the pages on which entities had been found
(see cm-tagme), and its page IRIs are kept. Page IRIs have the form
`<journal>-<volume>-<issue>--<file prefix>-<page VLID>`; the page VLID is the document id of the full-text index, and
the page image is `http://sammlungen.ub.uni-frankfurt.de/cm/periodical/pageview/<VLID>`.
