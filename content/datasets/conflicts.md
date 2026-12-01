+++
slug = "conflicts"
title = "Conflicting statements of the records of one person"
author = "Kai Eckert"
date = "2026-11-10"
stable = "2026-11-26"
kind = "support"
method = ["rule-based", "deterministic"]
namespaces = ["conflicts"]
inputs = ["ep", "records-normalized", "bhr", "dbpedia", "djh", "epidat", "footprints", "gba", "geo-coordinates", "geonames", "gnd", "haskala", "hhkeydocs", "hirsch-family", "jre", "lc", "nli-records", "nrwbibdjg", "rujen", "sosy", "stolpersteine", "ubffm-persons", "viaf", "wikidata", "yivo"]

[license]
name = "CC0"
uri = "https://creativecommons.org/publicdomain/zero/1.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/cc-zero.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/conflicts"

[[versions]]
version = "2026-11-26"
issued = "2026-11-26"
author = "Kai Eckert"
commit = "1c677f4f05d3eb91fe59c7cfa1d54a2abb3eacea"
description = "On ep 2026-11-26: 3,328 conflicts."

  [[versions.files]]
  path = "conflicts.ttl.gz"
  bytes = 187146
  sha256 = "7b84abb9f0a76f5dd0d51cf2091c86dc3400822de2d0e375e219770c4aa09009"
  triples = 28717

  [[versions.files]]
  path = "conflicts-meta.ttl.gz"
  bytes = 2440
  sha256 = "6c4ad6f17d584f5596f260f535b26c0e9bbf7e05a96f22adecc82fbefd4e8d95"
  triples = 123

[[versions]]
version = "2026-11-11"
issued = "2026-11-11"
author = "Kai Eckert"
commit = "9d7c7190196f44f08a3c8fca0f301225e0a67c58"

  [[versions.files]]
  path = "conflicts.ttl.gz"
  bytes = 184605
  sha256 = "5a3580717aa756fc85da578f05bb49c38016f7afe601346a5a93c11256777f42"
  triples = 28402

  [[versions.files]]
  path = "conflicts-meta.ttl.gz"
  bytes = 2420
  sha256 = "7eafa300616c3947388cea2190207fa380ccc7862336d4a930b192be333a787d"
  triples = 122

[[versions]]
version = "2026-11-10"
issued = "2026-11-10"
author = "Kai Eckert"
commit = "3724aff43da3a4a0a9e3346352774627ce97f7ee"

  [[versions.files]]
  path = "conflicts.ttl.gz"
  bytes = 183992
  sha256 = "4177dd33364e6953b965826486271a05eb6feda69f44607357eefe6fa02b63a4"
  triples = 28323

  [[versions.files]]
  path = "conflicts-meta.ttl.gz"
  bytes = 2431
  sha256 = "0acbab3032a7ae4f1a2868bad18f0a574ad084bd098b266c110aa0cbf18c5993"
  triples = 122

[[changelog]]
date = "2026-11-26"
version = "2026-11-26"
author = "Kai Eckert"
text = "Made again on ep 2026-11-26: 3,328 conflicts (birth place 511, birth year 1,897, death place 232, death year 688)."

[[changelog]]
date = "2026-11-11"
version = "2026-11-11"
author = "Kai Eckert"
text = "Made again from ep 2026-11-11: 3,294 conflicts (1,896 birth years, 684 death years, 486 places of birth, 228 places of death)."

[[changelog]]
date = "2026-11-10"
version = "2026-11-10"
author = "Kai Eckert"
text = "New dataset: records of one person that state years or places of birth or death that disagree (decision 0045). 3,285 conflicts in ep 2026-11-10; 308 of them join two records of one authority on one page."
refs = ["0045"]
+++
<!-- Copy of catalog/conflicts.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
Where the records of one person, brought together on an entity page, state different years or places of birth or
death. One quality annotation (`dqv:QualityAnnotation`, `oa:Annotation`, `dcterms:type "conflict"`) per person and
property: `jl:onProperty` names the property (`jl:birthDate`, `jl:deathDate`, `jl:birthLocationURI`,
`jl:deathLocationURI`), `oa:hasTarget` the records that state a value, `oa:bodyValue` the values per record.

Years conflict when they are more than a year apart (a year apart comes from calendar conversions); dates the source
marks as uncertain are left out. Places conflict when they are more than 25 km apart and both are settlements; a
country or region against a place in it is no conflict. Compared are the facts the sources state; place links
derived from the text of a place are not.

The annotations are about records, never about entity pages.
