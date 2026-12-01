+++
slug = "cm-tagme"
title = "Linking Compact Memory - Resources and References"
author = "Kai Eckert"
date = "2021-01-19"
namespaces = ["cm-tagme"]
aliases = ["/datasets/cm-tagme-supp/"]
stable = "2021-01-18"
kind = "complement"
method = ["statistical"]
inputs = ["compact-memory"]

[license]
name = "CC0"
uri = "https://creativecommons.org/publicdomain/zero/1.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/cc-zero.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/cm-tagme"

[files]
"cm_tagme_resources.ttl.gz" = "Judaicalink resources (entities) mentioned in Compact Memory (749.446 triples)."
"cm_tagme_references.ttl.gz" = "Description of each single mention (start, end, text, page, confidence scores, 5.246.122 triples)."

[[versions]]
version = "2021-01-18"
data_state = "2020-06-15/2021-01-18"
issued = "2021-01-18"
author = "Marco Rovera"
description = "Data files of the catalogue state judaicalink-site 81b42a5 (the state Frankfurt loaded)."

  [[versions.files]]
  path = "cm_tagme_resources.ttl.gz"
  bytes = 3034326
  sha256 = "ae42fdcf74c9b33452dad9110fe6f94aee67cda8a50852812cb448412da56379"

  [[versions.files]]
  path = "cm_tagme_references.ttl.gz"
  bytes = 29040075
  sha256 = "bbf4bb9aab99408eb4e229ac776b4519910411c2e480a0b6ab44694ea7bf4d2e"

  [[versions.files]]
  path = "cm-tagme-meta.ttl.gz"
  bytes = 1965
  sha256 = "b97950ad86953b801c505e41468d0d90c4d19e527bf4f625b0bf498af70b2bd4"
  triples = 78

[[changelog]]
date = "2026-12-01"
author = "Kai Eckert"
text = "Data state (decision 0054) of the version made before the framework, by hand: 2021-01-18: 2020-06-15/2021-01-18, the OCR of the UB Frankfurt delivery of 2020-06-15, annotated by TagMe in 2020 (date not on file)."

[[changelog]]
date = "2025-06-05"
author = "Benjamin Schnabel"
text = "Generator ported from Jupyter notebooks to Python scripts (judaicalink-generators); the published version was not regenerated."
+++
<!-- Copy of catalog/cm-tagme.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
References of Judaicalink resources (entities, mainly persons and places) in Compact Memory.

<!--more-->
