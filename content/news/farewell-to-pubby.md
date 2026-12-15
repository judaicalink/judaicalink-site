+++
author = "Kai Eckert"
date = "2026-12-16T00:15:00+01:00"
title = "Farewell to Pubby"
image = "fid-portal-entity-page.jpg"
imagefocus = "center 25%"
+++

We have just deployed an update of JudaicaLink in the [FID portal](https://www.jewishstudies.de/en/judaicalink/)
with many smaller bug fixes and a few improvements for everyday use, such as the new
[SPARQL page](https://www.jewishstudies.de/en/judaicalink/sparql/), which is built on YASGUI and offers syntax
highlighting, autocompletion and example queries to start from. Usually we do not write a news article about such a
routine update, but one aspect of it is important to us. It is a change that few users will notice, although it
replaces the software behind every data page of JudaicaLink: the data pages are no longer served by Pubby.

<!--more-->

Pubby was written by Richard Cyganiak in 2007, in the early years of Linked Data, in the group of Chris Bizer at
Freie Universität Berlin, who later moved the project with him to the University of Mannheim. It puts a website in
front of a SPARQL endpoint, so that every resource can be looked up under its URI, as an HTML page for people and as
RDF for programs, and it needs little more than the address of the endpoint and a short configuration. The last Java
version, which includes the extensions developed by Kai Eckert in the European project DM2E (Digitised Manuscripts to
Europeana), is kept in the GitHub organisation [lod-pubby](https://github.com/lod-pubby).

JudaicaLink used this version from its beginning, with a configuration of its own that is rather complex, as it
collects the statements about a resource from all named graphs with a SPARQL query of its own; it can still be seen in
[judaicalink-pubby](https://github.com/judaicalink/judaicalink-pubby/commit/85d4a07c393f9fe96968db17bbafd3131872be08).
In 2020, as part of our work in the FID Jewish Studies, we ported it to Python and Django as
[pubby-django](https://github.com/lod-pubby/pubby-django), and Benjamin Schnabel later adapted it to the portal,
where it served the data pages of JudaicaLink until now.

Over the years, the demands on the data pages grew. An entity page of JudaicaLink
([since 2021](/news/entity-pages-2021/)) joins the records that many sources hold about the same person, place or
work, shows which source makes which statement, and keeps track of pages that were merged or split. The entity page
of [Leopold Zunz](https://www.jewishstudies.de/en/judaicalink/data/html/ep/1026402), one of the founders of the
Wissenschaft des Judentums, shown in the picture above, joins ten records from sources such as the GND, the Library
of Congress, VIAF and Wikidata. Each of these features added complexity to the configuration of Pubby and increasingly
required adaptations of the code, which would have moved it further away from its purpose as a general frontend that
works in a simple fashion with any SPARQL endpoint and any data. We have therefore now decided to build data pages that
are tailored to the data model of JudaicaLink and to the portal. They answer under
the same paths as Pubby did, so that every URI under `data.judaicalink.org` continues to resolve and delivers HTML,
Turtle, RDF/XML or JSON-LD, depending on what is requested.

Pubby itself remains what it has always been, a way to set up a Linked Data website in very little time.
pubby-django is open source under the MIT licence and can be used by anyone who wants to publish a dataset from a
SPARQL endpoint without developing an application of their own.

