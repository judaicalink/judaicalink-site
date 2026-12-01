+++
slug = "ls-gnd"
title = "Links to the GND records"
author = "Kai Eckert"
date = "2026-10-16"
example = "http://data.judaicalink.org/data/bhr/1"
kind = "linkset"
stable = "2026-11-26"
method = ["deterministic"]
inputs = ["gnd"]

[identity]   # the properties that state identity, and towards which sources (decision 0032)
"jl:sameAs" = ["gnd"]

[license]
name = "CC0"
uri = "https://creativecommons.org/publicdomain/zero/1.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/cc-zero.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/ls-gnd"

[[versions]]
version = "2026-11-26"
issued = "2026-11-26"
author = "Kai Eckert"
commit = "e4918967692159e196209d743fc6e50054529374"
description = "From the cascade of 2026-11-26, which adds the places of rujen-geonames (rujen to GeoNames, decision 0051)."

  [[versions.files]]
  path = "ls-gnd.ttl.gz"
  bytes = 1401317
  sha256 = "3d1537900ef29f6743d5209057fc3cffeea6d243689c8797c701cb3303a5a5da"
  triples = 140400

  [[versions.files]]
  path = "ls-gnd-meta.ttl.gz"
  bytes = 2738
  sha256 = "583d35f12e5cd683ee2d0605f5e9252624c17776ad2048c673ea45fe7c84c25b"
  triples = 142

[[versions]]
version = "2026-11-11"
issued = "2026-11-11"
author = "Kai Eckert"
commit = "5c1925e013a0eb6bf7147855d97790dd995572ff"

  [[versions.files]]
  path = "ls-gnd.ttl.gz"
  bytes = 1393888
  sha256 = "1d54123faf6e2c5a9cbdb5bdbdf2446410f623f429e82a8116ea9012456d054d"
  triples = 139710

  [[versions.files]]
  path = "ls-gnd-meta.ttl.gz"
  bytes = 2680
  sha256 = "b31e4336e2cff87e8a5e2d3ecb148969ab0bd5b5845895aace8d18f1563f6a63"
  triples = 139

[[versions]]
version = "2026-10-26"
issued = "2026-10-26"
author = "Kai Eckert"
commit = "7f1572d6c0ba5fdc5ddabcbee2d7370744df4870"
description = "Made in the cascade of the authority datasets of 2026-10-26 (decisions 0029, 0032)."

  [[versions.files]]
  path = "ls-gnd.ttl.gz"
  bytes = 1379136
  sha256 = "a3aa80bc45cd6748a9ad0ce739c455a0557b076e24a2437d1329d44b1b477ace"
  triples = 138069

  [[versions.files]]
  path = "ls-gnd-meta.ttl.gz"
  bytes = 2679
  sha256 = "d0e83150d5ea5ebaa9f24866cf495e45c981943f1c4bb9cadc6e1d89aca42030"
  triples = 136

[[versions]]
version = "2026-10-19"
issued = "2026-10-19"
author = "Kai Eckert"
commit = "a925699a8fcec1c453a3634722f5c3625f385e78"
description = "Made in the cascade of the authority datasets of 2026-10-19 (decisions 0029, 0032)."

  [[versions.files]]
  path = "ls-gnd.ttl.gz"
  bytes = 1384243
  sha256 = "536817e13cea4f8cf1eb8602f836aaf0cead2ecbdf8c35dccfe5009bf7c0e09f"
  triples = 138571

  [[versions.files]]
  path = "ls-gnd-meta.ttl.gz"
  bytes = 2787
  sha256 = "87689aa2980ff9834b95ea890a040c6374450eb159f740ca8a1ee1de7bfb1bdb"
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
text = "Made from gnd 2026-10-19 with the declared identity of every dataset (0032): 138,571 links; links of units below the quality threshold left out (footprints 951)."
+++
<!-- Copy of catalog/ls-gnd.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
Every JudaicaLink record that refers to a GND entry, linked to the JudaicaLink record of the current entry in the
dataset gnd.

<!--more-->

The links rely on the identity statements our datasets and the other authority datasets make, as each catalogue entry
declares them (decision 0032), and on the replacements of identifiers that the GND itself states (dataset `gnd`,
whose description says how its records are made). A reference to a deprecated identifier, or to one the dataset `gnd`
does not have, is left out; so are the links of a dataset whose measured link quality is below the threshold, and
links between a person, a work and a place. These links are what joins the records of different datasets on the
entity pages (decision 0029).
