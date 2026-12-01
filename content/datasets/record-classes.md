+++
slug = "record-classes"
title = "Classes of untyped records"
author = "Kai Eckert"
date = "2026-10-12"
example = "http://data.judaicalink.org/data/yivo/abramovich_rafail"
kind = "complement"
method = ["lookup", "rule-based"]
inputs = ["yivo", "footprints", "viaf"]
stable = "2026-11-26"

[license]
name = "CC0"
uri = "https://creativecommons.org/publicdomain/zero/1.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/cc-zero.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/record-classes"

[[versions]]
version = "2026-11-26"
issued = "2026-11-26"
author = "Kai Eckert"
commit = "b3e52e1a43becb578d6f34f69a2c11f9d516398a"
description = "On the authority datasets of 2026-11-26."

  [[versions.files]]
  path = "record-classes.ttl.gz"
  bytes = 51081
  sha256 = "ed81417ff185f6752bf836bf9a3ed31c05a249d158556c0f34d5111d099ffb32"
  triples = 13440

  [[versions.files]]
  path = "record-classes-meta.ttl.gz"
  bytes = 2735
  sha256 = "f6b23e58d20ca4c71e827ae6bc25a2a6e0525f2eaf24dcd819f6d9b106c3561f"
  triples = 80

[[versions]]
version = "2026-11-11"
issued = "2026-11-11"
author = "Kai Eckert"
commit = "ab71aadc4c0349c853ae424957b2beae398541e0"

  [[versions.files]]
  path = "record-classes.ttl.gz"
  bytes = 51081
  sha256 = "70d175f4748e9b2150e492cea515f976193e819e2f0ac9271226d6b8ff9d9607"
  triples = 13440

  [[versions.files]]
  path = "record-classes-meta.ttl.gz"
  bytes = 2715
  sha256 = "809dcb436df795e1e3b31e242f3865095e77f34e65b0237ef32a87e83308d135"
  triples = 79

[[versions]]
version = "2026-10-26"
issued = "2026-10-26"
author = "Kai Eckert"
commit = "d2861c7d51ed66906da52e6c87474b715ca5611d"
description = "The classes of the yivo articles, as 2026-10-18, and of the Footprints persons (person or organisation)."

  [[versions.files]]
  path = "record-classes.ttl.gz"
  bytes = 51080
  sha256 = "fe59603fca41f2a9f8e012d221e8ecd98573fe909424da66ca8ea41e5d4568a0"
  triples = 13440

  [[versions.files]]
  path = "record-classes-meta.ttl.gz"
  bytes = 2739
  sha256 = "23baef9e9c90b1fc830d289f2c8955cdf346f9aa8f0f718f080449cfbff3bcea"
  triples = 80

[[versions]]
version = "2026-10-12"
issued = "2026-10-12"
author = "Kai Eckert"
commit = "8255612e31d1e6e4ac6dd976e47b3db40187d161"
description = "Classes of the yivo articles: from their Wikidata item, else life dates (person), else subject."

  [[versions.files]]
  path = "record-classes.ttl.gz"
  bytes = 16207
  sha256 = "dceebb5945367771d4a535051f1916c9fc29bb0e4e0522d634cedbafbfa5e642"
  triples = 1798

  [[versions.files]]
  path = "record-classes-meta.ttl.gz"
  bytes = 2609
  sha256 = "ec7211395ae0b34d34f13316a3a5e4bc27165f0981b73d2fc282e146016f556a"
  triples = 73

[[changelog]]
date = "2026-11-26"
version = "2026-11-26"
author = "Kai Eckert"
text = "Made again on the authority datasets of 2026-11-26 (cascade with rujen-geonames); records-normalized with its parsers of 2026-11-11 (German dates, EDTF for decades, centuries, ranges; Hebrew dates)."

[[changelog]]
date = "2026-11-11"
version = "2026-11-11"
author = "Kai Eckert"
text = "Made again on the stable versions of 2026-11-11 (the authority datasets and linksets of the cascade of 2026-11-11; decision 0043)."

[[changelog]]
date = "2026-10-31"
version = "2026-10-18"
author = "Kai Eckert"
text = "Pruned (decision 0041): no longer published; its files, sizes and checksums are in the git history of this entry."
refs = ["0041"]

[[changelog]]
date = "2026-10-26"
version = "2026-10-26"
author = "Kai Eckert"
text = "New version, made the stable version: also the classes of the 11,642 persons of footprints 2026-10-26 (decision 0034): organisation by VIAF 119, by name 766; person 10,757."

[[changelog]]
date = "2026-10-26"
version = "2026-10-26"
author = "Kai Eckert"
text = "New version, made by the generator in judaicalink-data (run-20261026T072452Z)."

[[changelog]]
date = "2026-10-18"
version = "2026-10-18"
author = "Kai Eckert"
text = "Classes of the common layer: skos:Concept (356), schema:Place (199), schema:CreativeWork (54) instead of jl:Subject, jl:Place, jl:Work."

[[changelog]]
date = "2026-10-12"
version = "2026-10-12"
author = "Kai Eckert"
text = "First version (decision 0025): the 1,798 yivo articles typed: 1,092 persons (986 by Wikidata, 106 by life dates), 199 places, 97 organisations, 54 works, 356 subjects."
+++
<!-- Copy of catalog/record-classes.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
The class (person, place, organisation, work, subject) of records that their datasets state no type for, so that
they appear on the entity pages.

<!--more-->

The articles of the YIVO Encyclopedia (dataset yivo) have no `rdf:type`. Their class is taken from the Wikidata item
of the article (property P8569, the classes of its instance-of statements): humans are persons; geographic
locations, administrative territorial entities and settlements places; organisations organisations; written works,
periodicals and creative works works. Articles without such an item are persons if their abstract starts with life
dates, "(1880–1963), revolutionary and publicist", and subjects otherwise.

The persons of Footprints (dataset footprints) are persons or organisations; the API does not tell them apart. A
person is an organisation if its VIAF record (the VIAF number given by Footprints) is one, or if its name names an
institution, a firm or a group (library, seminary, congregation, bookseller, printing house, heirs, "&", in the
languages of the data); every other one is a person.

The classes are assigned automatically and not checked one by one.
