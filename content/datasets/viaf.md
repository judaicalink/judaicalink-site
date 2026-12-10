+++
slug = "viaf"
title = "VIAF: the clusters JudaicaLink uses"
author = "Kai Eckert"
date = "2026-10-18"
website = "https://viaf.org/en/viaf/data"
example = "http://data.judaicalink.org/data/viaf/54984961"
kind = "authority"
stable = "2026-12-09"
method = ["converted"]
namespaces = ["viaf"]

[identity]   # the properties that state identity, and towards which sources (decision 0032)
"owl:sameAs" = ["gnd", "lc-names", "wikidata", "isni", "wikipedia-en"]

[license]
name = "ODC-By 1.0"
uri = "https://opendatacommons.org/licenses/by/1-0/"
statement = "https://viaf.org/en/viaf/data"
attribution = "VIAF (Virtual International Authority File), OCLC"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/viaf"

[[versions]]
version = "2026-12-09"
issued = "2026-12-09"
author = "Kai Eckert"
commit = "92039884e36dbc2b7fb6107e1f0385da27ce4306"
description = "The preferred names also from schema:name, which about half the clusters of the dump use instead of skos:prefLabel."

  [[versions.files]]
  path = "viaf-selection.tsv.gz"
  bytes = 2374584
  sha256 = "be40f3ce38af09622622eed3530c2911274cdef57696581356be60975938397a"

  [[versions.files]]
  path = "viaf.ttl.gz"
  bytes = 26958151
  sha256 = "9d724a453a4a33aeafdb0eafdd28d85d6b2250fd678e8e39eb04dc87b1c10cec"
  triples = 3649566

  [[versions.files]]
  path = "viaf-meta.ttl.gz"
  bytes = 2909
  sha256 = "af966fc630f405cb50f9598a7a7356ca8645c342f46f2f589b6344870d204d1f"
  triples = 97

[[versions]]
version = "2026-11-26"
issued = "2026-11-26"
author = "Kai Eckert"
commit = "e4918967692159e196209d743fc6e50054529374"
description = "From the cascade of 2026-11-26, which adds the places of rujen-geonames (rujen to GeoNames, decision 0051)."

  [[versions.files]]
  path = "viaf-selection.tsv.gz"
  bytes = 2358550
  sha256 = "3f94beb034aa3d47324815b9f4ad93162636ae834e70aef14828e4edcf99b2bf"

  [[versions.files]]
  path = "viaf.ttl.gz"
  bytes = 22978263
  sha256 = "f5a8761e74bfd2812622a66c837004e10b314d244533d3bbf72f5f40b89d44fe"
  triples = 2984066

  [[versions.files]]
  path = "viaf-meta.ttl.gz"
  bytes = 2916
  sha256 = "facb7fe929c5e643e4c9d0868784c565085f820277c60d64499c042c94946527"
  triples = 97

[[versions]]
version = "2026-11-11"
issued = "2026-11-11"
author = "Kai Eckert"
commit = "5c1925e013a0eb6bf7147855d97790dd995572ff"

  [[versions.files]]
  path = "viaf-selection.tsv.gz"
  bytes = 2349054
  sha256 = "eeb6c65fa1c6bf08deeb27d7ca015a9003289ffe74f560d40b2f4b8a7554424d"

  [[versions.files]]
  path = "viaf.ttl.gz"
  bytes = 22777924
  sha256 = "8277bf9d4d0078dca5256153d8c74de47d45c33dbceb78b0c1c4d363d911a42a"
  triples = 2962078

  [[versions.files]]
  path = "viaf-meta.ttl.gz"
  bytes = 2852
  sha256 = "3fcf833a049e07135fee77fe9f040800076e2218b3b85ed7b612930a9030ee01"
  triples = 96

[[versions]]
version = "2026-10-26"
issued = "2026-10-26"
author = "Kai Eckert"
commit = "7f1572d6c0ba5fdc5ddabcbee2d7370744df4870"
description = "Made in the cascade of the authority datasets of 2026-10-26 (decisions 0029, 0032)."

  [[versions.files]]
  path = "viaf-selection.tsv.gz"
  bytes = 2346608
  sha256 = "61db926f3a5d8f3aa56f87fd08e0988e8fcbfc91031dce4f362dbb61d5bf1011"

  [[versions.files]]
  path = "viaf.ttl.gz"
  bytes = 22731604
  sha256 = "c33131702b851856b18f4d970c6ade3d091cae8852cef0b11bcbd6a9078f7b88"
  triples = 2957280

  [[versions.files]]
  path = "viaf-meta.ttl.gz"
  bytes = 2867
  sha256 = "546f6f474aa708ab56d34da11a77eb9a840f88a4838e17d1eb8b588ef1ab9c74"
  triples = 97

[[versions]]
version = "2026-10-19"
issued = "2026-10-19"
author = "Kai Eckert"
commit = "a925699a8fcec1c453a3634722f5c3625f385e78"
description = "Made in the cascade of the authority datasets of 2026-10-19 (decisions 0029, 0032)."

  [[versions.files]]
  path = "viaf-selection.tsv.gz"
  bytes = 2346416
  sha256 = "846baaf184f816a2a18aeba05b4124932f8a81c505a2557321d5086db5ceb36a"

  [[versions.files]]
  path = "viaf.ttl.gz"
  bytes = 22825972
  sha256 = "efa37ab23f4906295dd74d8632808f6c5dae30ba7ce90c8f50a5371343116485"
  triples = 2968180

  [[versions.files]]
  path = "viaf-meta.ttl.gz"
  bytes = 2843
  sha256 = "f900c0c28765face6e9bb05aa26825989f233b298a6bd4266ad61db77a0e5fb4"
  triples = 97

[[changelog]]
date = "2026-12-09"
version = "2026-12-09"
author = "Kai Eckert"
text = "Preferred names also from schema:name: before, 109,986 of 214,460 clusters had no name, now 9."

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
text = "First version: the 213,653 VIAF clusters (dump 2024-08-04) our datasets and the other authority datasets link; BnF links without an identifier (http://data.bnf.fr/#foaf:Person) left out."
+++
<!-- Copy of catalog/viaf.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
The clusters of the Virtual International Authority File (VIAF, OCLC) that JudaicaLink uses: every cluster our
datasets or the other authority datasets link, with its names, life dates, class and the records of the libraries and
knowledge bases it brings together (GND, Library of Congress, Wikidata, ISNI, BnF and others). Made from the yearly
VIAF dump.
<!--more-->

VIAF clusters the authority records of national libraries and other sources that describe the same person,
organisation, place or work. The clustering is automated and, as a whole, reliable; individual clusters can join
records of different entities or split one entity into several clusters. JudaicaLink links its records to VIAF in the
linkset `ls-viaf`, unless the life dates contradict (decision 0029).
