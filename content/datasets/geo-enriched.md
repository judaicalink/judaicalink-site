+++
slug = "geo-enriched"
title = "Geographic Enrichment"
author = "Kai Eckert"
date = "2019-12-18"
example = "http://data.judaicalink.org/data/djh/banco-alma-henriette-del"
stable = "2026-11-26"
kind = "complement"
method = ["rule-based"]
inputs = ["bhr", "djh", "gnd-persons", "haskala", "hirsch-family", "ubffm-persons", "geo-coordinates", "geonames"]

[license]
name = "CC0"
uri = "https://creativecommons.org/publicdomain/zero/1.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/cc-zero.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/geo-enriched"

[files]
"geo_interlinks.ttl" = "Mappings Geonames - JudaicaLink"

[[versions]]
version = "2026-11-26"
issued = "2026-11-26"
author = "Kai Eckert"
commit = "b3e52e1a43becb578d6f34f69a2c11f9d516398a"
description = "On the authority datasets of 2026-11-26."

  [[versions.files]]
  path = "geo-enriched.ttl.gz"
  bytes = 311011
  sha256 = "48e34e93b5fba907a1eb90bf2ed75cec173f2fbb9ed7ad293b626edcfb971772"
  triples = 37609

  [[versions.files]]
  path = "geo-enriched-meta.ttl.gz"
  bytes = 3232
  sha256 = "e1172d2353c2ade629a34a58fb00718f75c2daeaa7435598adef8eb90f8a684a"
  triples = 130

[[versions]]
version = "2026-11-11"
issued = "2026-11-11"
author = "Kai Eckert"
commit = "ab71aadc4c0349c853ae424957b2beae398541e0"

  [[versions.files]]
  path = "geo-enriched.ttl.gz"
  bytes = 310373
  sha256 = "750819bda6a93ad45bb3296dc7ff4ccdf43f7308d0f6672dda770d293b994fe8"
  triples = 37505

  [[versions.files]]
  path = "geo-enriched-meta.ttl.gz"
  bytes = 3237
  sha256 = "dafbf3721b6f1370ec69a0541cc11f8019fab9472cd75791b12ffd7cbf0ead7d"
  triples = 129

[[versions]]
version = "2026-11-10"
issued = "2026-11-10"
author = "Kai Eckert"
commit = "6ebe86672092fff6ad48158d5d1a8ac14d68c7c1"

  [[versions.files]]
  path = "geo-enriched.ttl.gz"
  bytes = 307820
  sha256 = "a3b15e8aac1ef9cc704796101b985a6c0927b1e405b89058aaac4557bb353e99"
  triples = 37204

  [[versions.files]]
  path = "geo-enriched-meta.ttl.gz"
  bytes = 3268
  sha256 = "3372af1f508bf2469606246a26a3e74a3d3ffd4230b7f48d517e6f8f347dcefd"
  triples = 129

[[versions]]
version = "2026-10-16"
issued = "2026-10-16"
author = "Kai Eckert"
commit = "8ce98cbcb278dc4ce4df6d093e75a36f3c0bda1e"
description = "Made again (decision 0024): the birth and death places that our records give only as text, linked to a geo-coordinates place or a GeoNames feature by a stated, conservative rule (gazetteer.py); places that have an IRI are not touched."

  [[versions.files]]
  path = "geo-enriched.ttl.gz"
  bytes = 270321
  sha256 = "b1b5783f1669b50cadf1fb46e7492ba9644d5ecc20ba5578c4a30c2473c246e9"
  triples = 32952

  [[versions.files]]
  path = "geo-enriched-meta.ttl.gz"
  bytes = 3258
  sha256 = "e2c54fa8f7aa361e01d81d67e73f7a62c53bf42b69114d34bf17702640819fd2"
  triples = 123

[[versions]]
version = "2019-12-18"
rests_on = [
  "bhr/2018-10-24",
  "djh/2018-10-22",
  "gnd-persons/2018-11-29",
  "haskala/2019-07-01",
  "hirsch-family/2018-10-30",
  "ubffm-persons/2019-01-24",
  "inputs:geonames/search-api-2019",
]
issued = "2019-12-18"
author = "Marco Rovera"
description = "Data files of the catalogue state judaicalink-site 81b42a5 (the state Frankfurt loaded)."

  [[versions.files]]
  path = "bhr-final-05.ttl"
  bytes = 68032
  sha256 = "c41abb0ec2f45696f990ae09318d4b8f12d09b327e5fe1963407c172f3ec5ad7"

  [[versions.files]]
  path = "djh.ttl"
  bytes = 30333
  sha256 = "0eea649ea56a43abcd44aaa39999e9fc4b1949ed2bcab26fdb6084711d70eb69"

  [[versions.files]]
  path = "generated_persons_GND_enriched.ttl"
  bytes = 78222
  sha256 = "502517c89ff6e122c7a5cc44614ff9b9cbbde352ad860f24b4e83ba27041c798"

  [[versions.files]]
  path = "Haskala_enriched.ttl"
  bytes = 390
  sha256 = "61e0ab29fb2f6c76e5016a81cd1a4e4959152c9e746fb1591f1c60629773d12d"

  [[versions.files]]
  path = "HirschFamily.ttl"
  bytes = 6226
  sha256 = "ff5bca2dbbabaccfa0cb3f8ead851ed497973b82e680b96cb8582890d2a74f19"

  [[versions.files]]
  path = "ubffm-authors.ttl"
  bytes = 121351
  sha256 = "129bc5e805971128c7b123d113da5934295ad15e0b185e0c37bcf412e1f7f810"

  [[versions.files]]
  path = "geo_interlinks.ttl"
  bytes = 676542
  sha256 = "e6352d602c21aabf682932734f8c292b91b73cff02e32c3ac3c731571ef26621"

  [[versions.files]]
  path = "geo-enriched-meta.ttl.gz"
  bytes = 2843
  sha256 = "617ad6b94209335728d1eb4c3aab91add0ddbaadf6267d7ccf8288c82147f1d3"
  triples = 135

[[changelog]]
date = "2026-12-01"
author = "Kai Eckert"
text = "What the version made before the framework rests on (decision 0054, `rests_on`), with the dates of its sources: 2019-12-18: 2015-04-20/2019-12-18, made from bhr, djh, gnd-persons, haskala 2019, hirsch-family and ubffm-persons, with the GeoNames API asked live in 2019."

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
date = "2026-11-10"
version = "2026-11-10"
author = "Kai Eckert"
text = "Made again: a place text gets the place our sources state for it (two thirds of the records), else the place our data names most often; population only among places our data does not name (decision 0044). Bonn, Königsberg, Lissa by the GND's statements; Carlsbad, Hollywood, Rostov, Jarosław no longer namesakes elsewhere. 37,204 links."
refs = ["0044"]

[[changelog]]
date = "2026-10-16"
version = "2026-10-16"
author = "Kai Eckert"
text = "Made again from the current records: 32,952 links of place texts without an IRI (bhr, nli-records, ubffm-persons, dbpedia-persons, epidat, djh, sosy, haskala, hirsch-family) to geo-coordinates places or GeoNames features (data/geonames/<id>); ambiguous names left out; the first-hit links of 2019 (89 of them wrong places) replaced."
+++
<!-- Copy of catalog/geo-enriched.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
The birth and death places of the persons of bhr, djh, gnd-persons, haskala, hirsch-family and ubffm-persons as IRIs
(`jl:birthLocationURI`, `jl:deathLocationURI`, next to the place names of the records).
<!--more-->

Since 2026-10-15 the places are found offline and deterministically: a place name that is the label of a place of
geo-coordinates gets that place (with its GND and GeoNames links); any other name is looked up in the GeoNames dump,
with rules for exonyms (Lissa for Leszno), qualifiers ("(Oberschlesien)", ", Calif.") and population, and ambiguous
names are left out. The version of 2019 took the first hit of the GeoNames search for every name, which linked, for
example, Königsberg to Königsberg in Bayern and Karlsbad to Carlsbad in California.
