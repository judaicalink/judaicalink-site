+++
slug = "lc"
title = "LC Name Authority File: the records JudaicaLink uses"
author = "Kai Eckert"
date = "2026-10-16"
website = "https://id.loc.gov/download/"
example = "http://data.judaicalink.org/data/lc/n79021164"
kind = "authority"
method = ["converted"]
namespaces = ["lc"]
stable = "2026-11-26"

[identity]   # the properties that state identity, and towards which sources (decision 0032)
"madsrdf:hasExactExternalAuthority" = ["gnd", "tgn", "wikidata", "viaf", "isni", "geonames"]

[license]
name = "Public domain"
uri = "https://creativecommons.org/publicdomain/zero/1.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/cc-zero.png"
statement = "https://web.archive.org/web/20260814162252/https://id.loc.gov/about/"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/lc"

[[versions]]
version = "2026-11-26"
issued = "2026-11-26"
author = "Kai Eckert"
commit = "e4918967692159e196209d743fc6e50054529374"
description = "From the cascade of 2026-11-26, which adds the places of rujen-geonames (rujen to GeoNames, decision 0051)."

  [[versions.files]]
  path = "lc-selection.tsv.gz"
  bytes = 1251806
  sha256 = "c90ec44ef3bb6f41f0591180a33a2ae552fdb2f1b008df72eb3b23155d6d2751"

  [[versions.files]]
  path = "lc.ttl.gz"
  bytes = 10726509
  sha256 = "4375d2503c3e3fb77b1c4a45ff1f3c32baffb613015520eb7ac44a7ff8a21892"
  triples = 1997020

  [[versions.files]]
  path = "lc-meta.ttl.gz"
  bytes = 3201
  sha256 = "2e0a86f496d01a4663258c40947ae2d723638070221a7ed84713254a89d82b98"
  triples = 100

[[versions]]
version = "2026-11-11"
issued = "2026-11-11"
author = "Kai Eckert"
commit = "5c1925e013a0eb6bf7147855d97790dd995572ff"

  [[versions.files]]
  path = "lc-selection.tsv.gz"
  bytes = 1246261
  sha256 = "2e8e383a7f5ac142c69f84f34ab0fb8de060c81c304d4af8bf7a36db29526a84"

  [[versions.files]]
  path = "lc.ttl.gz"
  bytes = 10657639
  sha256 = "2b753bca0c632a977fa22306714d12d05043817007891e3b1fb314a7c0eb58e1"
  triples = 1985230

  [[versions.files]]
  path = "lc-meta.ttl.gz"
  bytes = 3143
  sha256 = "e00a3f82c6c56e42fb7c3f2893988f6ad8373f22d326dfafc3d39d0b53a77eb3"
  triples = 99

[[versions]]
version = "2026-10-26"
issued = "2026-10-26"
author = "Kai Eckert"
commit = "7f1572d6c0ba5fdc5ddabcbee2d7370744df4870"
description = "Made in the cascade of the authority datasets of 2026-10-26 (decisions 0029, 0032)."

  [[versions.files]]
  path = "lc-selection.tsv.gz"
  bytes = 1240053
  sha256 = "dfa5133d8fb9175306c6d18efe212806e0a7e47e1298d19486c9213434600d83"

  [[versions.files]]
  path = "lc.ttl.gz"
  bytes = 10639997
  sha256 = "18de75081066102d1066fd9e8a68f4c195a8872fa9e8930843e7ce9c50a6506c"
  triples = 1982800

  [[versions.files]]
  path = "lc-meta.ttl.gz"
  bytes = 3144
  sha256 = "2b65b8d24f216372ddf8b1376b304fbff181f8afc231b6a899dd3fa2c4e3d59a"
  triples = 100

[[versions]]
version = "2026-10-19"
issued = "2026-10-19"
author = "Kai Eckert"
commit = "a925699a8fcec1c453a3634722f5c3625f385e78"
description = "Made in the cascade of the authority datasets of 2026-10-19 (decisions 0029, 0032)."

  [[versions.files]]
  path = "lc-selection.tsv.gz"
  bytes = 1238030
  sha256 = "bc6140c8e84704c7cb1c53dd4294803708b7b12ad5bc8cc30276420fc16f8b13"

  [[versions.files]]
  path = "lc.ttl.gz"
  bytes = 10663248
  sha256 = "26c237b2c3e9a133f12696309b613d19b23a4354b41868d62da74d6839a7de51"
  triples = 1986497

  [[versions.files]]
  path = "lc-meta.ttl.gz"
  bytes = 3141
  sha256 = "bceab88693d5ebb3812463c6ff296eddfd45caf257d0f958deb19b20d97f89f6"
  triples = 100

[[versions]]
version = "2026-10-16"
issued = "2026-10-16"
author = "Kai Eckert"
commit = "9dec0f129c40ea47066735128868e0a869c4bed1"
description = "The records of the LC Name Authority File JudaicaLink uses, from the LC dump (MADS/RDF, 2026-09-27): every LC record that one of our datasets links."

  [[versions.files]]
  path = "lc-selection.tsv.gz"
  bytes = 669590
  sha256 = "859d9c9dbe96c591c97fda5c3e4b8fb437a06d30906318d99886a363e1ed5483"

  [[versions.files]]
  path = "lc.ttl.gz"
  bytes = 9233750
  sha256 = "8d79b2af56f36706457c18f4d1556d4600af7903b969e6651cc80417d7e806ca"
  triples = 1731974

  [[versions.files]]
  path = "lc-meta.ttl.gz"
  bytes = 3614
  sha256 = "dc855706ea6da536d5dc0d800d3e9b1af2b34a39cb70ba21a2a8040c3b0d8483"
  triples = 176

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
text = "Made in the cascade: 91,943 records (2026-10-16: 79,683), the LC identifiers of VIAF and Wikidata included; the MADS class namespace in canonical form."

[[changelog]]
date = "2026-10-16"
version = "2026-10-16"
author = "Kai Eckert"
text = "First version (decision 0029): 79,683 authority records with their MADS statements, names, life dates and places, occupations; deprecated records cited by our data marked owl:deprecated (LC states no successors)."
+++
<!-- Copy of catalog/lc.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
The records of the Library of Congress Name Authority File (LCNAF) that one of our datasets or another authority
dataset links.

<!--more-->

The LCNAF is the name authority file of the Library of Congress and its partners in the Name Authority Cooperative
Program (NACO): its records (persons, organisations, places, works) are made and maintained by cataloguers, by the
rules of RDA. They are among the most reliable identifiers we link; errors are reported to the Library of Congress.
The data of id.loc.gov is in the public domain.

The dataset is made from the bulk export of id.loc.gov in MADS/RDF; the file names and dates of the export are in the
metadata of each version. Each record keeps the statements of the authority record and of the person, organisation
or place it identifies (its "Real World Object": dates, places, occupations), with the IRIs in canonical form, and in
addition the JudaicaLink and SKOS terms that the other datasets use. Exact external authorities that are identifiers
of a known source (GND, VIAF, ISNI, Wikidata, TGN) are stated as `owl:sameAs`. Identifiers LC has withdrawn
(deprecated) that our data cites are stated with `owl:deprecated` (decision 0029); the export names no successors.

`lc-selection.tsv.gz` lists, for every LC identifier, the datasets that link it.
