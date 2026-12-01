+++
slug = "2014links"
title = "Links to external sources"
author = "Kai Eckert"
date = "2014-11-15"
namespaces = ["2014links"]
stable = "2026-10-12"
withdrawn = "Name matches of 2014 (Silk) below the quality threshold (DBpedia 0.91, GeoNames 0.92, decision 0032), most targets gone (Freebase, DM2E, LinkedGeoData, NYTimes); not reproducible."
kind = "linkset"
method = ["rule-based"]

[identity]   # the properties that state identity, and towards which sources (decision 0032)
"owl:sameAs" = ["wikipedia-en", "geonames"]

[license]
name = "CC0"
uri = "https://creativecommons.org/publicdomain/zero/1.0/"
image = "https://mirrors.creativecommons.org/presskit/buttons/88x31/png/cc-zero.png"

[generator]
repo = "https://github.com/judaicalink/judaicalink-data"
path = "generators/2014links"

[files]
"rujen/rujenDBpediaPlace.nt.gz" = "Rujen to DBpedia Places"
"rujen/rujenFreebase.nt.gz" = "Rujen to Freebase"
"rujen/rujenDBpediaAgent.nt.gz" = "Rujen to DBpedia Agents"
"rujen/rujenDM2E.nt.gz" = "Rujen to DM2E"
"rujen/rujenLGDOPlace.nt.gz" = "Rujen to Linked Open Geodata"
"yivo/yivoDM2E.nt.gz" = "YIVO to DM2E"
"yivo/YivoLGDOPlace.nt.gz" = "YIVO to Linked Open Geodata"
"yivo/yivoDBpediaAgent.nt.gz" = "YIVO to DBpedua Agents"
"yivo/yivoFreebase.nt.gz" = "YIVO to Freebase"
"yivo/yivoNYtimes.nt.gz" = "YIVO to NY Times"
"yivo/yivoDBpediaPlace.nt.gz" = "YIVO to DBpedia Places"
"yivo/yivoGeonames.nt.gz" = "YIVO to Geonames"

[[versions]]
version = "2026-10-12"
issued = "2026-10-12"
author = "Kai Eckert"
commit = "bd358b927714061b3dd280c78c9b78c83a02c720"

  [[versions.files]]
  path = "rujen/rujenDBpediaAgent.nt.gz"
  bytes = 2702
  sha256 = "4dac87394421edf75d5b18153be1df0428826405ff516c7a5ade34c5765d819d"
  triples = 122

  [[versions.files]]
  path = "rujen/rujenDBpediaPlace.nt.gz"
  bytes = 11969
  sha256 = "4c7ee1066add43bee481ee455e924e1a91780373012ac48c83e89bc5d929bb47"
  triples = 1062

  [[versions.files]]
  path = "rujen/rujenDM2E.nt.gz"
  bytes = 4476
  sha256 = "3258bd51a563e6aef2d16f5b8ae8950905f31ae1a8ba8c44096e85fb3b09b335"
  triples = 391

  [[versions.files]]
  path = "rujen/rujenFreebase.nt.gz"
  bytes = 162
  sha256 = "f36270156a8c546fe5d4ceb682f3adac9cd6f8ac6d5d2c5a615f4a325269e3ed"
  triples = 2

  [[versions.files]]
  path = "rujen/rujenLGDOPlace.nt.gz"
  bytes = 21632
  sha256 = "69c26528fe5d89d3431875a0cca888e53368a1c221aa8f0635d604981a03672c"
  triples = 1944

  [[versions.files]]
  path = "yivo/YivoLGDOPlace.nt.gz"
  bytes = 1924
  sha256 = "53f7cdaeb7822512b995d637f0147f9c1310b6a5340ae8ac22e7a03d0d8d3830"
  triples = 136

  [[versions.files]]
  path = "yivo/yivoDBpediaAgent.nt.gz"
  bytes = 219
  sha256 = "15d54066aeba47fdb6b78d24f5d72e3dbedcfc245ec1d8ae4a1dc98e60901f70"
  triples = 4

  [[versions.files]]
  path = "yivo/yivoDBpediaPlace.nt.gz"
  bytes = 2587
  sha256 = "adc6d56266031dca7d39274ead2ffa53758dd31fddc7deba716a87044f41e5a4"
  triples = 215

  [[versions.files]]
  path = "yivo/yivoDM2E.nt.gz"
  bytes = 16298
  sha256 = "c1b43258c3e65638c5f6771a8d02ebc52eea054719a90a3212d2bff29822bda4"
  triples = 815

  [[versions.files]]
  path = "yivo/yivoFreebase.nt.gz"
  bytes = 3120
  sha256 = "92253f54a2eff23c2d9c1e1c41b24bf156ef27dae39b534e13ccebc45492180a"
  triples = 259

  [[versions.files]]
  path = "yivo/yivoGeonames.nt.gz"
  bytes = 1449
  sha256 = "094621c68cbe5064768383e11d9daa295a3936bb05e454f922e9f00db384a378"
  triples = 109

  [[versions.files]]
  path = "yivo/yivoNYtimes.nt.gz"
  bytes = 1737
  sha256 = "0fe4baed200349ab17768732f527cf15f3eb0c69df525ce7ed4e2ea0145632b1"
  triples = 116

  [[versions.files]]
  path = "2014links-meta.ttl.gz"
  bytes = 2689
  sha256 = "4cd6acb3e381a52542f65342ce71a780472114b2134fcd71846394d24c0c93ae"
  triples = 211

[[versions]]
version = "2017-02-15"
rests_on = ["inputs:rujen/crawl-2014", "inputs:yivo/crawl-2014", "inputs:2014links/endpoints-2014"]
issued = "2017-02-15"
author = "Dominique Ritze"
description = "Data files of the catalogue state judaicalink-site 81b42a5 (the state Frankfurt loaded)."

  [[versions.files]]
  path = "rujen/rujenDBpediaPlace.nt.gz"
  bytes = 13296
  sha256 = "5f87ec7a23815f9346f130bf708e6c3edf524bee26c8181897d004c006e478b7"

  [[versions.files]]
  path = "rujen/rujenFreebase.nt.gz"
  bytes = 162
  sha256 = "f36270156a8c546fe5d4ceb682f3adac9cd6f8ac6d5d2c5a615f4a325269e3ed"

  [[versions.files]]
  path = "rujen/rujenDBpediaAgent.nt.gz"
  bytes = 2702
  sha256 = "4dac87394421edf75d5b18153be1df0428826405ff516c7a5ade34c5765d819d"

  [[versions.files]]
  path = "rujen/rujenDM2E.nt.gz"
  bytes = 13996
  sha256 = "12c91e33c318241207f8711baf81ffa3937d41385f6191aa1dc576013dac26ef"

  [[versions.files]]
  path = "rujen/rujenLGDOPlace.nt.gz"
  bytes = 23403
  sha256 = "a41271ec6ab405451bae60f6a587248152b60521de1ec103e5c7d64ba09d2c5d"

  [[versions.files]]
  path = "yivo/yivoDM2E.nt.gz"
  bytes = 16298
  sha256 = "c1b43258c3e65638c5f6771a8d02ebc52eea054719a90a3212d2bff29822bda4"

  [[versions.files]]
  path = "yivo/YivoLGDOPlace.nt.gz"
  bytes = 1924
  sha256 = "53f7cdaeb7822512b995d637f0147f9c1310b6a5340ae8ac22e7a03d0d8d3830"

  [[versions.files]]
  path = "yivo/yivoDBpediaAgent.nt.gz"
  bytes = 219
  sha256 = "15d54066aeba47fdb6b78d24f5d72e3dbedcfc245ec1d8ae4a1dc98e60901f70"

  [[versions.files]]
  path = "yivo/yivoFreebase.nt.gz"
  bytes = 3120
  sha256 = "92253f54a2eff23c2d9c1e1c41b24bf156ef27dae39b534e13ccebc45492180a"

  [[versions.files]]
  path = "yivo/yivoNYtimes.nt.gz"
  bytes = 1737
  sha256 = "0fe4baed200349ab17768732f527cf15f3eb0c69df525ce7ed4e2ea0145632b1"

  [[versions.files]]
  path = "yivo/yivoDBpediaPlace.nt.gz"
  bytes = 2587
  sha256 = "adc6d56266031dca7d39274ead2ffa53758dd31fddc7deba716a87044f41e5a4"

  [[versions.files]]
  path = "yivo/yivoGeonames.nt.gz"
  bytes = 1449
  sha256 = "094621c68cbe5064768383e11d9daa295a3936bb05e454f922e9f00db384a378"

  [[versions.files]]
  path = "2014links-meta.ttl.gz"
  bytes = 2908
  sha256 = "a4c6add8f2d01ba3bb011331c2456b16467209f1fcee9639736f48d6b9c09074"
  triples = 215

[[changelog]]
date = "2026-12-01"
author = "Kai Eckert"
text = "What the version made before the framework rests on (decision 0054, `rests_on`), with the dates of its sources: 2017-02-15: 2014, the Silk runs of 2014 against the live endpoints (generators/2014links/README.md)."

[[changelog]]
date = "2026-10-19"
author = "Kai Eckert"
text = "Withdrawn (decision 0033): no longer part of the knowledge graph and no longer a seed of the authority cascade."

[[changelog]]
date = "2026-10-12"
version = "2026-10-12"
author = "Kai Eckert"
text = "The links of rujen persons whose name is a place name to places (DBpedia, LinkedGeoData, DM2E) dropped: 298 triples (decision 0024); the other files unchanged. Made from 2017-02-15 by generators/2014links/generate.py."
+++
<!-- Copy of catalog/2014links.md of https://github.com/judaicalink/judaicalink-data (jl sync-site); change it there. -->
Links from JudaicaLink entities to external data sources.
<!--more-->

This dataset contains a collection of links obtained using [Silk](http://silkframework.org/).
