+++
slug = "gba"
title = "Gidal Image Archive"
author = "Kai Eckert"
date = "2022-07-08"
website = "https://www.steinheim-institut.de/wiki/index.php/Archive:Gidal-Bildarchiv"
example = "http://data.judaicalink.org/data/gba/Moses_Mendelssohn"
namespaces = ["gba"]
stable = "2026-10-18"
kind = "records"
method = ["converted", "curated"]

[identity]   # the properties that state identity, and towards which sources (decision 0032)
"owl:sameAs" = ["gnd"]
"gndo:gndIdentifier" = ["gnd"]

[license]
name = "CC BY 4.0"
uri = "https://creativecommons.org/licenses/by/4.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/gba"

[[versions]]
version = "2026-10-18"
issued = "2026-10-18"
author = "Kai Eckert"
commit = "704a36d0f885a2199ea12de02114899ff909f577"
description = "Made by the framework from gidal.csv (2022-07-08), with common terms instead of terms invented in the GND namespace."

  [[versions.files]]
  path = "gba.ttl.gz"
  bytes = 2981
  sha256 = "ae7d84aeba44e09a0c937676129e554b12879c75f1dc070bd83189d8ce71667a"
  triples = 202

  [[versions.files]]
  path = "gba-meta.ttl.gz"
  bytes = 2622
  sha256 = "e4aa3267723329d01ca914395eb6210f88c37597545a98a925f2bff886222bb0"
  triples = 79

[[versions]]
version = "2025-03-21"
rests_on = ["inputs:gba/gidal-csv-2022-07-08"]
issued = "2025-03-21"
author = "Benjamin Schnabel"
description = "Data files of the catalogue state judaicalink-site 81b42a5 (the state Frankfurt loaded)."

  [[versions.files]]
  path = "gba-final-01.ttl.gz"
  bytes = 2937
  sha256 = "33fe2d67b4c621c75a7386429c3acd1b15435b2e41b3dfdf9dd2ba74a938192d"

  [[versions.files]]
  path = "gba-meta.ttl.gz"
  bytes = 2428
  sha256 = "c56c9b545f1b11604e3f289bfaabe9d0c05ed2eb9fe15bace10c0ac0066b1015"
  triples = 72

[[changelog]]
date = "2026-12-01"
author = "Kai Eckert"
text = "What the version made before the framework rests on (decision 0054, `rests_on`), with the dates of its sources: 2025-03-21: 2022-07-08, the table gidal.csv of 2022-07-08."

[[changelog]]
date = "2026-10-18"
version = "2026-10-18"
author = "Kai Eckert"
text = "Common terms instead of gndo:birthDate, gndo:occupation and other terms the GND ontology does not have; relations as gndo:relatedPerson; links to the GND and to the archive's search by GND number."

[[changelog]]
date = "2026-10-12"
author = "Kai Eckert"
text = "Licence name corrected to CC BY 4.0 (was \"CC4.0\"); the licence URI is unchanged."

[[changelog]]
date = "2022-07-08"
author = "Benjamin Schnabel"
text = "First version."
+++
<!-- Copy of catalog/gba.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
[Gidal Image Archive](https://www.steinheim-institut.de/wiki/index.php/Archive:Gidal-Bildarchiv) contains information 
on the image collection from Ignaz Nachum Gidalewitsch.
<!--more-->

The Gidal Photography Collection comprises approximately 3,000 pictures documenting the history of Jews in Germany and Europe, covering in particular the areas of:

important Jewish persons (approx. 1,200 pictures)
Biblical and antique motives
Jewish world history
culture and religion
anti-Semitism and Nazism
Link to the collection: Gidal-archive

The original collection has since been enlarged by:

pictorial documents from the estate of the actress and cabaret artist Ruth Klinger, mainly on the Yiddish cabaret “Kaftan” in Berlin, which she founded and directed from 1930 to 1933 together with her husband Maxim Sakaschansky, and on the author Arnold Zweig, whose secretary she was in Haifa from 1943 to 1947,
a large number of photos and picture postcards with the focus on Eastern Europe (synagogues, schools, etc.) from the Werner Seewi collection, which was given to the institute on permanent loan.

The Gidal Image Archive is a collection from the Steinheim Institute, maintained by Harald Lordick.
