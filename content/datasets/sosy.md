+++
slug = "sosy"
title = "Soundscape Synagogue"
author = "Kai Eckert"
date = "2022-07-06"
website = "https://www.soundscape-synagoge.de"
example = "http://data.judaicalink.org/data/sosy/Adler_Abraham"
namespaces = ["sosy"]
stable = "2026-10-12"
kind = "records"
method = ["converted"]

[license]
name = "CC BY 4.0"
uri = "https://creativecommons.org/licenses/by/4.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/sosy"

[[versions]]
version = "2026-10-12"
issued = "2026-10-12"
author = "Kai Eckert"
commit = "0e9e6a8837f89b2042d674113dd4cfcb08640034"

  [[versions.files]]
  path = "sosy-final-01.ttl.gz"
  bytes = 12555
  sha256 = "c16c4f706682012415cc6234024018e525d071197dc3198d9dc0f2b24ec93484"
  triples = 1312

  [[versions.files]]
  path = "sosy-meta.ttl.gz"
  bytes = 1853
  sha256 = "6dc9e90480f8e36fadaf461e717d4501b1ac4bf1526e7019b79c3efdf7196284"
  triples = 68

[[versions]]
version = "2022-07-07"
rests_on = ["inputs:sosy/api-2022-07-07"]
issued = "2022-07-07"
author = "Benjamin Schnabel"
description = "Data files of the catalogue state judaicalink-site 81b42a5 (the state Frankfurt loaded)."

  [[versions.files]]
  path = "sosy-final-01.ttl.gz"
  bytes = 12497
  sha256 = "89890dd8b42bb09afd30809e8b8f963abf0e07a5ba402ecdf13e36fb295297d8"

  [[versions.files]]
  path = "sosy-meta.ttl.gz"
  bytes = 2037
  sha256 = "d44420b65505dc6fc38c504c27edbfd6cc831601137073dc365c03818e9b42d3"
  triples = 71

[[changelog]]
date = "2026-12-01"
author = "Kai Eckert"
text = "What the version made before the framework rests on (decision 0054, `rests_on`), with the dates of its sources: 2022-07-07: 2022-07-07, the run of 2022-07-07 against the Soundscape Synagoge API."

[[changelog]]
date = "2026-10-12"
version = "2026-10-12"
author = "Kai Eckert"
text = "The 204 addresses of HTML views given as occupations stated as occupation IRIs with jl:occupationURI (decision 0024). Made from 2022-07-07 by generators/sosy/generate.py."

[[changelog]]
date = "2026-10-12"
author = "Kai Eckert"
text = "Licence name corrected to CC BY 4.0 (was \"CC4.0\"); the licence URI is unchanged."
+++
<!-- Copy of catalog/sosy.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
[Soundscape Synagogue](https://www.soundscape-synagoge.de) provides information on the musical heritage of Jewish communities in Europe. <!--more-->
Here you will find knowledge on Jewish cantors of the past and present, as well as information on various traditions of Jewish-liturgical music, including texts, images, sound recordings and films. 
Some contents are freely accessible and may be used with reference to the source. 
New content is added on a regular basis.

European Center for Jewish Music

Hannover University of Music, Drama and Media

Represented by the Director of the European Centre for Jewish Music, Prof. Dr. Sarah M. Ross

The dataset holds currently 120 entities.
