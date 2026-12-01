+++
slug = "ls-lc"
title = "Links to the LC Name Authority File records"
author = "Kai Eckert"
date = "2026-10-16"
example = "http://data.judaicalink.org/data/nli/record/viaf-100219535"
kind = "linkset"
stable = "2026-11-26"
method = ["deterministic"]
inputs = ["lc"]

[identity]   # the properties that state identity, and towards which sources (decision 0032)
"jl:sameAs" = ["lc-names"]

[license]
name = "CC0"
uri = "https://creativecommons.org/publicdomain/zero/1.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/cc-zero.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/ls-lc"

[[versions]]
version = "2026-11-26"
issued = "2026-11-26"
author = "Kai Eckert"
commit = "e4918967692159e196209d743fc6e50054529374"
description = "From the cascade of 2026-11-26, which adds the places of rujen-geonames (rujen to GeoNames, decision 0051)."

  [[versions.files]]
  path = "ls-lc.ttl.gz"
  bytes = 3254776
  sha256 = "2ed77d23006989a2c1abfcce480eafece35ebf6707602b2dc74ff3113e12229d"
  triples = 314720

  [[versions.files]]
  path = "ls-lc-meta.ttl.gz"
  bytes = 2649
  sha256 = "20fb02b39276a6a1a564b371d7437b41ba4763cd17fd6b0da09482d8b21aaaf5"
  triples = 142

[[versions]]
version = "2026-11-11"
issued = "2026-11-11"
author = "Kai Eckert"
commit = "5c1925e013a0eb6bf7147855d97790dd995572ff"

  [[versions.files]]
  path = "ls-lc.ttl.gz"
  bytes = 3241735
  sha256 = "065b731a185d11c6c28074f949020332244e76eb5f90c572ed88894226948a30"
  triples = 313298

  [[versions.files]]
  path = "ls-lc-meta.ttl.gz"
  bytes = 2604
  sha256 = "b6376a371c499dee6d33a531c647b4af1ff4c600fdd3d4cfb7e6275d4118b33a"
  triples = 139

[[versions]]
version = "2026-10-26"
issued = "2026-10-26"
author = "Kai Eckert"
commit = "7f1572d6c0ba5fdc5ddabcbee2d7370744df4870"
description = "Made in the cascade of the authority datasets of 2026-10-26 (decisions 0029, 0032)."

  [[versions.files]]
  path = "ls-lc.ttl.gz"
  bytes = 3239431
  sha256 = "72bb6b9400946258d27613c3a7cae4a9e26f4cc1cd2697be02d6686ee5d137cb"
  triples = 313041

  [[versions.files]]
  path = "ls-lc-meta.ttl.gz"
  bytes = 2595
  sha256 = "3c5d0fac1a452cb9d50660e1d30378e0fa646749c8d4c7c93ed73a1da5f8ffc1"
  triples = 136

[[versions]]
version = "2026-10-19"
issued = "2026-10-19"
author = "Kai Eckert"
commit = "a925699a8fcec1c453a3634722f5c3625f385e78"
description = "Made in the cascade of the authority datasets of 2026-10-19 (decisions 0029, 0032)."

  [[versions.files]]
  path = "ls-lc.ttl.gz"
  bytes = 3244011
  sha256 = "ebab6bce12c790df7b28f4da8f5b5ea91632526fe8c62c589453e8d1655d1947"
  triples = 313533

  [[versions.files]]
  path = "ls-lc-meta.ttl.gz"
  bytes = 2712
  sha256 = "6358ed13fa573ded2c66284cabd818ef8299acfb7f9f073e3eab91b0e756db31"
  triples = 148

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
text = "Made from lc 2026-10-19 with the declared identity of every dataset: 313,533 links; 28 left out for contradicting classes (a person and the LC record of a work)."
+++
<!-- Copy of catalog/ls-lc.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
Every JudaicaLink record that refers to an LC Name Authority File entry, linked to the JudaicaLink record of the
current entry in the dataset lc.

<!--more-->

The links rely on the identity statements our datasets and the other authority datasets make, as each catalogue entry
declares them (decision 0032); the dataset `lc` says how LC's records are made. A reference to a deprecated
identifier, or to one the dataset `lc` does not have, is left out; so are the links of a dataset whose measured link
quality is below the threshold, and links between a person, a work and a place. These links are what joins the
records of different datasets on the entity pages (decision 0029).
