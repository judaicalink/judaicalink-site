+++
slug = "dbp-wiki-geo-linking"
title = "DBpedia and Wikipedia Geographical External Links"
author = "Kai Eckert"
date = "2021-01-13"
stable = "2021-01-13"
kind = "linkset"
method = ["lookup"]

[identity]   # the properties that state identity, and towards which sources (decision 0032)
"owl:sameAs" = ["wikipedia-en", "wikipedia-de"]

[license]
name = "CC0"
uri = "https://creativecommons.org/publicdomain/zero/1.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/cc-zero.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/dbp-wiki-geo-linking"

[[versions]]
version = "2021-01-13"
data_state = "2015-04-20/2021-01-13"
issued = "2021-01-13"
author = "Marco Rovera"
description = "Data files of the catalogue state judaicalink-site 81b42a5 (the state Frankfurt loaded)."

  [[versions.files]]
  path = "dbp-wiki-geo-links.ttl"
  bytes = 515033
  sha256 = "25a8e0ea9d3a2eb06f5ffcfad3929328322c252454707398f28a7e5ecefd5236"

  [[versions.files]]
  path = "dbp-wiki-geo-linking-meta.ttl.gz"
  bytes = 1849
  sha256 = "e7507c2458535305af0ad841e1b42a1a02ce50910c9db6042ca9160063b91ca0"
  triples = 58

[[changelog]]
date = "2026-12-01"
author = "Kai Eckert"
text = "Data state (decision 0054) of the version made before the framework, by hand: 2021-01-13: 2015-04-20/2021-01-13, made from geo-coordinates 2018-08-08 and geo-enriched 2019-12-18, with a GeoNames mirror asked live (notebook of 2021-01-13)."

[[changelog]]
date = "2025-06-05"
author = "Benjamin Schnabel"
text = "Generator ported from Jupyter notebooks to Python scripts (judaicalink-generators); the published version was not regenerated."
+++
<!-- Copy of catalog/dbp-wiki-geo-linking.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
The places of geo-coordinates linked to Wikidata, DBpedia and their Wikipedia articles.
<!--more-->

Since 2026-10-15 the links come from Wikidata: the item with the GND number of the place (P227), or, for places
without one, the item with its GeoNames id (P1566); `owl:sameAs` the item and the DBpedia resource of its English
article, `foaf:isPrimaryTopicOf` the English, German and Russian articles. The version of 2021 was made through a
GeoNames mirror that is closed.

Counts in the former catalogue entry: links: 7023 triples.
