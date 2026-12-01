+++
slug = "ls-wikidata"
title = "Links to the Wikidata records"
author = "Kai Eckert"
date = "2026-10-18"
example = "http://data.judaicalink.org/data/yivo/abramovich_rafail"
kind = "linkset"
stable = "2026-11-26"
method = ["deterministic", "rule-based"]
inputs = ["wikidata", "yivo", "bhr", "rujen", "dbpedia-persons"]
replaces = ["ls-yivo-wikidata"]

[identity]   # the properties that state identity, and towards which sources (decision 0032)
"jl:sameAs" = ["wikidata"]

[license]
name = "CC0"
uri = "https://creativecommons.org/publicdomain/zero/1.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/cc-zero.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/ls-wikidata"

[[versions]]
version = "2026-11-26"
issued = "2026-11-26"
author = "Kai Eckert"
commit = "e4918967692159e196209d743fc6e50054529374"
description = "From the cascade of 2026-11-26, which adds the places of rujen-geonames (rujen to GeoNames, decision 0051)."

  [[versions.files]]
  path = "ls-wikidata.ttl.gz"
  bytes = 2302940
  sha256 = "c3d4696d5756d269d549ba0032d3ade43dcb592de650c5ca01e02c975cd8b672"
  triples = 210015

  [[versions.files]]
  path = "ls-wikidata-meta.ttl.gz"
  bytes = 2859
  sha256 = "7de13c915e7fdaab55a4c0af240496718d2ebd4a77dae4375c6f07df544aa599"
  triples = 152

[[versions]]
version = "2026-11-11"
issued = "2026-11-11"
author = "Kai Eckert"
commit = "5c1925e013a0eb6bf7147855d97790dd995572ff"

  [[versions.files]]
  path = "ls-wikidata.ttl.gz"
  bytes = 2244167
  sha256 = "76c988d6ba540344d6627e5d77f5f9e656c12b8203bdb8927a313bde6cf99a66"
  triples = 204791

  [[versions.files]]
  path = "ls-wikidata-meta.ttl.gz"
  bytes = 2798
  sha256 = "65a42dd6ee68ef9a4153f459344c4830fca70fff8653e954d4ff692c833006e7"
  triples = 149

[[versions]]
version = "2026-10-26"
issued = "2026-10-26"
author = "Kai Eckert"
commit = "7f1572d6c0ba5fdc5ddabcbee2d7370744df4870"
description = "Made in the cascade of the authority datasets of 2026-10-26 (decisions 0029, 0032)."

  [[versions.files]]
  path = "ls-wikidata.ttl.gz"
  bytes = 2208999
  sha256 = "4a91d644da2404e50ff7c68cc0b4364102f918b2886db5f65626a56dc65f9cd0"
  triples = 201514

  [[versions.files]]
  path = "ls-wikidata-meta.ttl.gz"
  bytes = 2790
  sha256 = "79d0ed0db8705b55df9077482ecc71c8365019c11e659bd58c79b350f7f1e213"
  triples = 146

[[versions]]
version = "2026-10-19"
issued = "2026-10-19"
author = "Kai Eckert"
commit = "a925699a8fcec1c453a3634722f5c3625f385e78"
description = "Made in the cascade of the authority datasets of 2026-10-19 (decisions 0029, 0032)."

  [[versions.files]]
  path = "ls-wikidata.ttl.gz"
  bytes = 2226494
  sha256 = "5c52dd8ea2345afe5cc20f32ff13db8722c13611fdae7d8bca2e119d77d85a32"
  triples = 203139

  [[versions.files]]
  path = "ls-wikidata-meta.ttl.gz"
  bytes = 2894
  sha256 = "51dd4390828ab44d26c8aa5229a01e145a959f93e3498b849ec89cc2c273583b"
  triples = 158

[[changelog]]
date = "2026-11-26"
version = "2026-11-26"
author = "Kai Eckert"
text = "Cascade of 2026-11-26: the rujen places linked to GeoNames (rujen-geonames, 0051) and what they bring in."

[[changelog]]
date = "2026-11-11"
version = "2026-11-11"
author = "Kai Eckert"
text = "Made again from the cascade of 2026-11-11 (inputs:cascade/2026-11-11) on the stable versions of that day (geo-enriched, records-normalized, ep and conflicts 2026-11-10 new)."

[[changelog]]
date = "2026-10-26"
version = "2026-10-26"
author = "Kai Eckert"
text = "New version in the cascade of 2026-10-26: with the VIAF and GeoNames identifiers of footprints 2026-10-26 (from the Footprints API), without the records only the withdrawn 2014links and the former footprints version led to."

[[changelog]]
date = "2026-10-19"
version = "2026-10-19"
author = "Kai Eckert"
text = "First version, replacing ls-yivo-wikidata: 203,139 links to the Wikidata items, also by the YIVO, BHR and rujen identifiers Wikidata states (2,506)."
+++
<!-- Copy of catalog/ls-wikidata.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
Every JudaicaLink record that is a Wikidata item, linked to the JudaicaLink record of the current item in the
dataset wikidata.

<!--more-->

The links come from the Wikidata identifiers our datasets and the other authority datasets state, resolved through
the replacements Wikidata states (dataset `wikidata`), and from the identifiers of our sources that Wikidata states:
the articles of the YIVO Encyclopedia, the Biographisches Portal der Rabbiner and the Encyclopedia of Russian Jewry.
These are linked only where the match is unique in both directions. The Wikipedia articles (dataset `dbpedia`) name
their items themselves. The links join the records of different datasets on the entity pages (decision 0029).
