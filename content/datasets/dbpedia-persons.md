+++
slug = "dbpedia-persons"
title = "Persons from DBPedia"
author = "Kai Eckert"
date = "2018-11-02"
example = "http://data.judaicalink.org/data/dbpedia/Aaron_Alfandari"
namespaces = ["dbpedia"]
stable = "2018-10-24"
kind = "authority"
method = ["converted", "lookup"]

[identity]   # the properties that state identity, and towards which sources (decision 0032)
"owl:sameAs" = ["wikipedia-en", "wikipedia-de"]

[license]
name = "CC-BY-SA-3.0"
uri = "https://creativecommons.org/licenses/by-sa/3.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-sa.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/dbpedia-persons"

[files]
"persons-gndid.ttl.gz" = "GND links for all persons in this dataset."
"Entityfacts-dbpedia-sameas.ttl.gz" = "EntityFacts links for all persons with an GND-id in this dataset."

[[versions]]
version = "2018-10-24"
rests_on = [
  "inputs:web-caches/dbpedia-wikidata-2017-03",
  "inputs:gnd/fuseki-2017",
  "inputs:gnd/entityfacts-2018-10-24",
]
issued = "2018-10-24"
author = "Maral Dadvar"
description = "Data files of the catalogue state judaicalink-site 81b42a5 (the state Frankfurt loaded)."

  [[versions.files]]
  path = "generated_persons_DBPedia_enriched_02.ttl.gz"
  bytes = 710023
  sha256 = "34e353fd9b7bf20e8c53a673503eeeb400e4bef4c14a6f532041fde3191c96b3"

  [[versions.files]]
  path = "persons-gndid.ttl.gz"
  bytes = 30570
  sha256 = "e8d8cdab643f0b98840c5181299b7c6a00ea0274331ffd3420b2fe9ff68392f8"

  [[versions.files]]
  path = "Entityfacts-dbpedia-sameas.ttl.gz"
  bytes = 135800
  sha256 = "c1ff0f22f44f0c244aec4f609822cccc5710b706ca1b4b21e8c68ab750844105"

  [[versions.files]]
  path = "dbpedia-persons-meta.ttl.gz"
  bytes = 2482
  sha256 = "182104d676f2813f3dc4a3f51185ee3f998dfa20cbc8692d16a8a83f363f1d1b"
  triples = 113

[[changelog]]
date = "2026-12-01"
author = "Kai Eckert"
text = "What the version made before the framework rests on (decision 0054, `rests_on`), with the dates of its sources: 2018-10-24: 2017-03/2018-10-24, DBpedia and Wikidata asked 2017-03, GND 2018-03, EntityFacts 2018-10-24."

[[changelog]]
date = "2018-04-03"
author = "Maral Dadvar"
text = "Enriched version (generated_persons_DBPedia_enriched_02.ttl.gz)."

[[changelog]]
date = "2017-04-21"
author = "Maral Dadvar"
text = "Regenerated (generated_persons_dbpedia.ttl.gz)."

[[changelog]]
date = "2017-03-27"
author = "Maral Dadvar"
text = "First version (dbpedia-persons.ttl.gz)."
+++
<!-- Copy of catalog/dbpedia-persons.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
List of persons from DBpedia.
<!--more-->

Currently, this dataset contains a set of Rabbis extracted from DBpedia. This was done using an iterative process to identify classes that are associated with Rabbis and consequently all Rabbis associated with these classes.

In a second step, we created links to persons in the common authority file (Gemeinsame Normdatei, GND) of the German National Library.
