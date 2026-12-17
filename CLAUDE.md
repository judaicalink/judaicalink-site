# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Was das hier ist

Hugo-Statikseite für **web.judaicalink.org**, gepflegt an der TH Mannheim. Inhalte als
Markdown unter `content/`, Templates unter `layouts/`, Assets unter `static/`.

## Navigation

Das Menü führt die eigenen Seiten; der Verweis auf den Produktivbetrieb in Frankfurt steht
abgesetzt am Ende in einem eigenen Block (`.nav-external`, Trennlinie und Kleinüberschrift,
Stile am Ende von `static/css/labs.css`). Dort gehört genau **ein** Link hin – Suche und
Portal getrennt zu führen war redundant.

## Redaktionelle Linie

Das ist der entscheidende Punkt für jede Änderung: **JudaicaLink läuft produktiv in
Frankfurt**, im Portal des FID Jüdische Studien unter
<https://www.jewishstudies.de/judaicalink/>. Diese Seite ist nicht der Dienst, sondern die
Seite des Mannheimer Projekts, in dem an der Weiterentwicklung von JudaicaLink gearbeitet
wird.

Daraus folgt:

- Auf jeder Einstiegsseite gehört ein prominenter Verweis auf die JudaicaLink-Einstiegsseite
  in Frankfurt. Wer den Dienst nutzen will, soll dorthin geleitet werden, nicht hierher.
- **Dataset catalogue (since 2026-10, decision 0014 of judaicalink-data):** `/datasets/` shows the complete
  catalogue of the Mannheim data version, copied from `judaicalink-data` (`jl sync-site`): every dataset with its
  versions, files, sources and changelog. The page says that production runs in Frankfurt and that the Frankfurt
  catalogue (<https://www.jewishstudies.de/judaicalink/datasets/>) describes the production state, which can
  differ; each dataset page links to its Frankfurt page where Frankfurt lists it. Entries are changed in
  `judaicalink-data`, never here.
- Eigene Such- und Datenzugänge bietet diese Seite nicht mehr. Suchanfragen gehören an die
  Graph Search im Portal.

## Systemlandschaft

Historisch gab es vier Systeme. Wer hier etwas ändert, sollte wissen, was wo läuft:

| Host | Was | Betrieb | Status |
|---|---|---|---|
| `web.judaicalink.org` | diese Hugo-Seite | Mannheim, 141.19.143.18 | aktiv, auf Langzeitbetrieb ausgelegt |
| `data.judaicalink.org` | LOD-Auslieferung: zuerst das Java-Pubby (`judaicalink-pubby`), dann pubby-django (geschrieben 2020), seit dem Update von Dezember 2026 die eigenen Datenseiten des Portals (`dataviews`; News „Farewell to Pubby“) | **Frankfurt, 141.2.140.18** | migriert, DNS umgestellt |
| `labs.judaicalink.org` | Django-Anwendungen: die tatsächliche Produktivplattform für JudaicaLink bis zur Migration (Ingestion, Backend-Indexsteuerung, Frontend-Suche) | Mannheim, 141.19.143.18 | Abschaltung vorgesehen, zeitweise 502 |
| `search.judaicalink.org` | ElasticSearch-Backend der alten Suche | Mannheim, 141.19.143.18 | defekt, Abschaltung vorgesehen |

`data.judaicalink.org` ist bereits vollständig migriert. Alte Entitäts-URIs und Dump-Links
lösen über Content Negotiation korrekt nach Frankfurt auf, HTML, RDF/XML, Turtle und JSON-LD
werden ausgeliefert. Prüfbeispiel:

```
curl -sIL -H "Accept: text/turtle" http://data.judaicalink.org/data/gnd/118584472
```

Zwei Linkmuster fangen **nicht**: `data.judaicalink.org/sparql.html` (404) und die
Named-Graph-URIs `data.judaicalink.org/datasets/<slug>` (404). Beide kommen im Content vor.

## Bauen und ausliefern

```bash
hugo serve          # lokaler Server, http://localhost:1313
hugo                # baut nach public/
hugo -d <ziel>      # baut in anderes Verzeichnis
```

### Hugo-Version

Gepinnt ist **0.166.0, extended**. Der Binary liegt nicht im Repo – `hugo*` steht ganz oben
in `.gitignore` – sondern wird lokal heruntergeladen und verlinkt. Der Ordner wird zwischen
einem Mac und einem Linux-Rechner synchronisiert, deshalb liegen beide Binaries nebeneinander,
mit je einem Symlink: `./hugo-lin` (Linux, amd64) und `./hugo-mac` (macOS, universal).

```bash
cd judaicalink-site
curl -sLO https://github.com/gohugoio/hugo/releases/download/v0.166.0/hugo_0.166.0_checksums.txt
mkdir -p hugo_0.166.0
# Linux
curl -sLO https://github.com/gohugoio/hugo/releases/download/v0.166.0/hugo_extended_0.166.0_linux-amd64.tar.gz
grep " hugo_extended_0.166.0_linux-amd64.tar.gz$" hugo_0.166.0_checksums.txt | sha256sum -c -
tar -xzf hugo_extended_0.166.0_linux-amd64.tar.gz -C /tmp hugo && mv /tmp/hugo hugo_0.166.0/hugo-lin
ln -sf hugo_0.166.0/hugo-lin hugo-lin
# macOS (nur als Installer-Paket; entpacken, nicht installieren)
curl -sLO https://github.com/gohugoio/hugo/releases/download/v0.166.0/hugo_extended_0.166.0_darwin-universal.pkg
grep " hugo_extended_0.166.0_darwin-universal.pkg$" hugo_0.166.0_checksums.txt | shasum -a 256 -c -
pkgutil --expand-full hugo_extended_0.166.0_darwin-universal.pkg /tmp/hugo-pkg && mv /tmp/hugo-pkg/Payload/hugo hugo_0.166.0/hugo-mac
ln -sf hugo_0.166.0/hugo-mac hugo-mac
rm hugo_extended_0.166.0_* hugo_0.166.0_checksums.txt
./hugo-lin version   # bzw. ./hugo-mac version
```

Die Konvention ist `hugo_<version>/` als Zielverzeichnis mit `hugo-lin` und `hugo-mac` darin,
`./hugo-lin` und `./hugo-mac` als Symlinks darauf. Wer die Version wechselt, legt ein neues
`hugo_<version>/` an und zieht die Symlinks um, statt das alte Verzeichnis zu überschreiben;
die alte Version bleibt so greifbar, bis sie sich als unnötig erweist, und wird dann gelöscht.

**Extended, nicht Standard:** Das Template nutzt kein Sass/SCSS, Standard-Hugo würde
reichen. Extended ist aber die von Hugo empfohlene Ausgabe ohne Nachteil und vermeidet eine
Überraschung, falls spätere Templates doch Ressourcenverarbeitung brauchen.

Bei Templatefehlern nach einem Hugo-Update zuerst `./hugo-lin version` bzw. `./hugo-mac version` prüfen – die häufigste
Ursache ist eine zwischen den Versionen verschärfte Prüfung (siehe Fallstrick unten zum
Datumsformat) oder eine Config-Option, die umbenannt wurde (`languageCode` → `locale` seit
0.158.0).

Deployment is manual (since the move from the labs server to the current web server, which hosts the static
and stable JudaicaLink data; the automation was removed in `f1c007d`): build locally and rsync the result to
the server `bart` (ssh), document root `/home/eckert/judaicalink/`. A push to `master` does not change the live
site.

A push to `master` does update a **copy on GitHub Pages** (`.github/workflows/pages.yml`, since 2026-12-17: Hugo
0.166.0 extended, checksum verified, custom domain `web.judaicalink.org` in the Pages settings). Visitors reach it
only while the DNS of `web.judaicalink.org` points to GitHub (CNAME `judaicalink.github.io`), e.g. while the university
network is closed; otherwise bart serves the site. Test the copy without DNS:
`curl -H "Host: web.judaicalink.org" http://185.199.108.153/`.

## Assets: lokal und gefingerprintet

CSS und eigenes JS liegen unter `assets/css/` und `assets/js/`, nicht unter `static/` –
`layouts/partials/header.html` und `footer.html` holen sie über `resources.Get` und haengen
per `fingerprint` einen Content-Hash an den Dateinamen (`resources.Minify` zusaetzlich für
eigene Dateien, nicht für die bereits minifizierten Vendor-Dateien). Ein geaendertes
`labs.css` oder `nav.js` bekommt beim naechsten Build automatisch eine neue URL – dadurch
kann kein Besucher mehr auf einer alten Version aus dem Browser-Cache haengen bleiben, ein
frueher aufgetretener Fehlerklasse (Hamburger-Menü zeigte beide Icons gleichzeitig, weil
CSS und JS aus unterschiedlichen Deploys im Cache standen).

Es gibt keine externen CDN-Abhängigkeiten mehr außer Matomo (siehe „Offene Punkte“).
Vendorisiert und selbst gehostet:

- **Bootstrap 4.6.2** (`assets/css/bootstrap.min.css`), nur die CSS – kein Bootstrap-JS,
  kein Popper, kein jQuery, weil die Seite keine ihrer interaktiven Komponenten (Dropdown,
  Modal, Tooltip, Collapse …) nutzt. Nachpruefbar mit
  `grep -rn "data-toggle\|dropdown\|modal" layouts/ content/`.
- **Icons** (`assets/css/icons.css` + `static/webfonts/fa-solid-900.woff2`): auf die zwölf
  tatsaechlich verwendeten Glyphen aus Font Awesome Free 5.15.4 Solid zugeschnitten, das
  Woff2 mit `pyftsubset` von ~80 KB auf ~1,3 KB verkleinert. Kein JS mehr fürs Icon-Rendering
  (vorher: `use.fontawesome.com/.../all.js` mit `data-auto-replace-svg`). Kommt eine neue
  Icon-Klasse dazu, muss sie in `icons.css` ergänzt und der Font neu subsettet werden:
  ```
  pyftsubset fa-solid-900.woff2 --output-file=fa-solid-900.woff2 --flavor=woff2 \
    --unicodes=U+xxxx,U+yyyy,... --no-layout-closure --glyph-names \
    --notdef-glyph --notdef-outline
  ```
  Die Unicode-Codepoints der Icons stehen im offiziellen Font-Awesome-Free-Release
  (`css/fontawesome.min.css`, `.fa-<name>:before{content:"\fXXX"}`).
- Das **jQuery-Custom-Scrollbar-Plugin** (`malihu-custom-scrollbar-plugin`) ist ersatzlos
  entfernt – es war reine Zierde, `#sidebar` hat dafür jetzt `overflow-y: auto`.
- **`jquery.simplePagination.js`** war totes Gewicht: eingebunden, aber nirgends
  aufgerufen (Rest der alten, nicht mehr funktionierenden Suche). Ersatzlos gelöscht,
  ebenso `static/js/npm.js` (ungenutzte Grunt-Build-Datei aus dem Bootstrap-Quellpaket).
- `static/js/activePageHighlighting.js` (jetzt `assets/js/active-page-highlighting.js`)
  nutzte jQuery für eine einzige Zeile, jetzt Vanilla JS.

## Titelanimation

Die Animation auf der Startseite (seit 2026-10-25, ersetzt `static/img/Animation.mp4`) zeichnet die Daten des
Atlas (`jlma-atlas`): Personen, Organisationen und Publikationen erscheinen Jahrzehnt für Jahrzehnt auf der Karte,
dann das Logo; vor dem Neustart taucht die Karte ins Tote Meer neben Jerusalem, bis alles weiß ist. Ein Link
*View the data* führt zum Atlas auf mannheim.judaicalink.org. Canvas, eigenes
Vanilla-JS (`assets/js/title-animation.js`), keine Bibliothek, keine fremden Anfragen; Farben als `--jg-*` in
`labs.css` (`.title-animation`). Wer reduzierte Bewegung eingestellt hat, sieht die fertige Karte mit Logo. Die
Daten (`assets/data/title-animation.json`) entstehen in `jlma-atlas` mit `tools/make_title_animation.py` aus einem
Atlas-Build; danach neu bauen und ausliefern.

## Datensatz-Wolke

Oben auf `/datasets/` zeigt eine Wolke (seit 2026-10-26), wie die Datensätze zusammenhängen: die Entitätsseiten in
der Mitte, die Normdaten im Ring darum, die Quellen (records) beim Normdatensatz, mit dem sie verlinkt sind, die
Komplemente außen bei den Datensätzen, aus denen sie gemacht sind. Unsere Linksets je Normdatensatz (`jl:sameAs`)
sind die farbigen Linien zwischen Quelle und Normdatensatz, ältere Linksets bleiben Kreise. Alles kommt aus den
Katalogeinträgen (`kind`, `inputs`, `identity`, Tripel der stabilen Version), die `layouts/partials/dataset-cloud.html`
als JSON ausgibt; das Layout rechnet `assets/js/dataset-cloud.js` im Browser, ohne Zufall, immer gleich. Fehlt eine
Verbindung, gehört sie in den Katalog von judaicalink-data (`inputs`), nicht hierher.

## Content-Konventionen

Dataset pages under `content/datasets/` are copies of the catalogue entries of `judaicalink-data` (format of its
decision 0013: `kind`, `method`, `[[versions]]` with files, `stable`, `[[changelog]]`, `[license]` with an optional
`attribution`), made by `jl sync-site`, which also writes `data/dataindex.json` (where the files are, decision 0014)
and `data/catalogvocabulary.json` (labels of kinds and methods). Rendered by `layouts/datasets/single.html` and
`layouts/section/datasets.html` (grouped by kind); the data finder `/dataindex/` is `content/dataindex.md` with
`layouts/_default/dataindex.html`. Files are linked only at the dumps locations named in `params.dumpLocations`
(`config.toml`).

News unter `content/news/`, ein Beitrag pro Datei, gerendert über `layouts/news/single.html`.
Bild im Frontmatter: `image = "<datei>"` (in `static/img/news/`), Bildnachweis optional als
`imagecredit = "Photo: [Name](https://unsplash.com/photos/<id>) on [Unsplash](https://unsplash.com/)"`
(Markdown), erscheint klein unter dem Bild der Einzelseite. Unsplash-Dateien heißen
`<fotograf>-<id>-unsplash.jpg`; eigene Screenshots brauchen keinen Nachweis.
Platzhalter: ohne `image` zeigt ein Beitrag `placeholder.jpg` (Logo auf Netz); für Themen gibt es eigene:
`compact-memory-title-pages.jpg` (Titelseiten aus Compact Memory, IIIF der UB Frankfurt) für alles zu Compact Memory,
`wikidata.jpg` (Wikidata-Logo auf „Wikidata nodes“ von Thepwnco, CC BY-SA 4.0) für alles zu Wikidata; beide mit
dem `imagecredit` aus den bestehenden Beiträgen.
Darstellung (seit 2026-11-27): alle Bilder in einer Form, 2:1, randlos gefüllt (beschnitten, `object-fit: cover`;
`layouts/partials/news-image.html`, Stil `.news-image` in `labs.css`); `imagefocus = "center 30%"` im Frontmatter
setzt den Bildausschnitt (Porträts). Sehr breite oder hohe Bilder bekommen eine eigene 2:1-Datei (z. B.
`haskala-library-2019-wide.jpg`), statt sie in den Rahmen zu quetschen. `/news/`: auf Seite 1 der neueste Beitrag als
Aufmacher (Bild links, Text rechts), danach eine einspaltige Liste (Vorschaubild 2:1, Datum, Titel, zwei Zeilen;
`news-compact.html`), 12 pro Seite mit Seitenzahlen; bewusst kein Archiv nach Jahren. Startseite (`newssidebar.html`):
der neueste mit Bild, die drei nächsten nur mit Datum und Titel. Einzelseite: dasselbe Bild als 3:1-Streifen, rechts
neuer/älterer Beitrag und die neuesten fünf.
Historische Beiträge bleiben inhaltlich stehen. Links auf abgeschaltete Dienste werden nicht
stillschweigend umgebogen, sondern deaktiviert und mit einem datierten Update-Hinweis
versehen, der auf `/production/` verweist – Muster siehe
`content/news/bhr-encyclopedia.md`.

**Namensgebung:** Die Hochschule heißt seit Anfang 2026 **Technische Hochschule Mannheim**,
vorher Hochschule Mannheim. Englische Bezeichnung ist durchgängig **Mannheim Technical
University** – nicht „Mannheim University of Applied Sciences" und nicht der deutsche Name.
Da die Seite englisch ist, steht überall die englische Form; im Impressum zusätzlich der
juristische Name in Klammern. In historischen News-Beiträgen bleibt der damalige Name
stehen, auch in Überschriften wie „We moved to the Hochschule Mannheim".

`content/imprint.md` ist Impressum und Datenschutzerklärung in einem, erreichbar unter
`/imprint/` mit Aliassen für die alten Pfade `/legal/` und `/disclaimer/`. Verlinkt wird nur
aus der Fußzeile, nicht aus dem Menü.

`content/production.md` beschreibt den Umzug nach Frankfurt und die Rollenteilung zwischen
Entwicklung in Mannheim und Betrieb in Frankfurt. Das ist die Seite, auf die bei Fragen zum
Produktivbetrieb verwiesen wird. Seit Dezember 2026 ist sie keine einmalige Beschreibung des Umzugs mehr, sondern
ein laufend gepflegter Bericht: was es in Frankfurt gibt und wo es von dem abweicht, was Mannheim anbietet. Bei jedem
Update im Portal mitpflegen (mit Link auf die News, wo es eine gibt); keine Jahreszahl des Umzugs und keine Aufzählung,
was genau zum Umzug gehörte. Die Seite soll irgendwann so umgebaut werden, dass sie diese Rolle auch in Aufbau und
Überschriften zeigt ("Why the move", "What changed technically" sind noch Umzugsberichte).

`content/labs.md` fängt alte Labs-Links ab und ordnet die früheren Funktionen den heutigen Angeboten zu.

## Fallstricke

- **Strengeres Datumsparsing seit dem Hugo-Upgrade.** `content/datasets/hhkeydocs.md` trug
  `date = "2023-011-22T..."` (dreistelliger Monat, Tippfehler). Hugo 0.73.0 hat das
  klaglos akzeptiert, 0.166.0 bricht den Build mit einem harten Fehler ab. Korrigiert;
  falls beim nächsten Versionswechsel wieder ein Build abbricht, zuerst alle
  `date =`-Felder in `content/` auf gültige TOML-Daten prüfen – das ist der Klassiker.
- **`statistics.py` ist funktionslos.** Das Skript fragt
  `data.judaicalink.org/sparql/query` ab; der Endpoint liefert seit der Migration HTTP 500.
  Das Skript fängt den Fehler ab und schreibt eine **leere**
  `layouts/partials/statistics.html` – deshalb fehlt der Statistikblock auf der Startseite
  kommentarlos. Nicht als „Zahlen stimmen nicht" missdeuten: es werden gar keine geliefert.
  Das Portal in Frankfurt ermittelt seine Zahlen anders und zeigt sie korrekt an.
- **Die Suche auf `content/search.md` funktioniert im Browser nicht.**
  `static/js/search.js` ruft `http://search.judaicalink.org` auf. Der Host spricht kein TLS,
  die Seite läuft über HTTPS, der Browser blockiert die Anfrage als Mixed Content.
  Zusätzlich antwortet der Pfad `/search/<page>/<query>` mit 404. Die Trefferliste verlinkt
  `_id`, also alte `data.`-URIs, die heute nach Frankfurt zeigen – Index aus Mannheim,
  Ergebnisse aus Frankfurt.
- **Alle `data.judaicalink.org`-Links im Content sind `http://`**, rund 156 Stück. Sie
  funktionieren über Weiterleitung, sollten aber auf `https://` gezogen werden.
- **Navigation und Kontakt zeigen auf Labs.** `layouts/partials/header.html` verlinkt Suche,
  Kontakt und „Labs Home" nach `labs.judaicalink.org`, ebenso `content/faq.md` und
  `content/about-us.md`. Vor Abschaltung von Labs umhängen.
- **`content/about-us.md` ist auf dem Stand der HdM Stuttgart**, mit
  `@hdm-stuttgart.de`-Adressen und Links auf `wiss.iuk.hdm-stuttgart.de`.
- Bilder in alten News-Beiträgen: die zwei Rom-Fotos und `index.png` (2021 beim Aufräumen gelöscht) sind seit
  2026-11-27 wieder aus der Git-Geschichte hergestellt; Patricia Kaluzas Foto zeigt auf `kaluza.jpg`. Prüfen, ob
  alles da ist: alle `src="/img/…"` in `content/` gegen `static/` abgleichen.

## Navigation und Responsiveness

Die Sidebar kennt zwei Mechaniken, abhaengig vom Breakpoint bei 540px: Auf breiten
Schirmen steht sie offen und `.nav-collapsed` auf `#sidebar` und `#content` klappt sie weg;
auf schmalen liegt sie ausserhalb des Viewports und `.nav-expanded` auf `#sidebar` schiebt
sie herein. Beide Klassen bedeuten genau eine Sache – die fruehere `.active` bedeutete je
nach Breakpoint das Gegenteil und war die Quelle mehrerer Fehler. Verschoben wird per
`transform`, nicht ueber negative Margins.

Den sichtbaren Zustand schreibt `static/js/nav.js` als `data-nav="open|closed"` an den
Button; die Icon-Regeln am Ende von `static/css/labs.css` haengen daran. Wer die Mechanik
aendert, muss beide Seiten anfassen.

Die Media Queries stehen **von gross nach klein**. Bei `max-width` gelten bei schmalem
Viewport alle Bloecke gleichzeitig, der zuletzt notierte gewinnt – in der urspruenglichen
Reihenfolge ueberschrieben die breiteren Bloecke die schmaleren.

Zum Testen: `hugo serve` und das Fenster verkleinern. Ein Iframe taugt nicht als
Ersatz – in der Browser-Automatisierung liefert er eingefrorene Stilwerte und damit
falsche Messungen.

## Teamseite

Die Seite nutzt ein eigenes Layout: `layouts/_default/about.html`, angezogen ueber
`layout: "about"` im Frontmatter von `content/about-us.md`. Links steht der Fliesstext
(Vision, dann Team mit Mannheim, darin auch Dov Winer, und ehemalige Mitglieder), rechts das Panel mit den
Frankfurter Ansprechpartnern aus `layouts/partials/team-frankfurt.html`.

Das **FID-Team in Frankfurt** steht dort, weil es Kontaktangaben sind und kein Fliesstext:
Karten ohne Fotos (`.team-external`, `.team-external-panel`), waehrend Mannheim im Text mit
Portraits erscheint (`.people`). Der Unterschied ist gewollt und markiert die verschiedenen
Rollen. Fotos des Frankfurter Teams gibt es nicht und sind nicht vorgesehen.

Namen und Durchwahlen stammen von
<https://www.jewishstudies.de/en/fid-jewish-studies/kontakt/>; dorthin wird auch verlinkt,
statt die Liste hier vollstaendig zu pflegen. Reihenfolge: Kerstin von der Krone,
Marie-Luise Schmidt, Aaron Christianson. Die Ueberschrift im Partial traegt die id
`the-fid-team-in-frankfurt`; `/production/` verlinkt darauf.

## Dataset catalogue

Until 2026-10 `content/datasets/` held the archived catalogue state (commit `81b42a5`, 36 entries with `productionurl`
and dump links to the old archive paths). It was replaced by the copies of the `judaicalink-data` catalogue
(43 entries): the five datasets dropped there (`beacon-persons`, `cm-tagme-supp`, `cmtest`, `ep-supp`,
`rujen-translation-supp`) and `stolperstein` (now `stolpersteine`) were removed; their old URLs redirect through
`aliases` in the entries where a related dataset exists. The dump links follow the store layout
`<slug>/<version>/<path>`; they point to `archive.judaicalink.org/store/` (the old `/dumps/` stays for now, decision 0027 in judaicalink-data).

**Fallstrick:** `content/datasets.md` als Sibling neben `content/datasets/` verwirft in
Hugo 0.73.0 den Markdown-Body der Section-Seite, obwohl Kind und `.Pages` korrekt
aufgeloest werden – nur `.Content` bleibt leer. Inhalt fuer eine Section-Listing-Seite
gehoert nach `_index.md` innerhalb des Verzeichnisses, nicht in eine gleichnamige Datei
daneben.

## Offene Punkte

- **Matomo.** Im Seitenkopf wird ein Matomo unter `//web.judaicalink.org/matomo/` ohne
  Einwilligung geladen. Zu klären ist zweierlei: ob dort überhaupt etwas erfasst wird, und
  wie das datenschutzrechtlich behandelt werden soll. Das Portal in Frankfurt betreibt
  Matomo nach Vorgabe des Datenschutzbeauftragten der Goethe-Universität im Opt-in; hier
  gibt es keine Einwilligungsabfrage. Nicht anfassen, bevor das entschieden ist.
  **Der Datenschutzabschnitt in `content/imprint.md` hängt daran** und beschreibt derzeit
  nur den Ist-Zustand; er ist im Quelltext entsprechend markiert.

## Alte Links auffangen

Vorgesehen ist ein `/labs/`-Bereich auf dieser Seite, der erklärt, dass der Dienst nach
Frankfurt umgezogen ist, und auf das Portal verweist. `labs.judaicalink.org` wird vorerst
vollständig dorthin umgeleitet. Beim Anlegen darauf achten, dass die Erklärung auch für
Deep-Links trägt, die auf konkrete Labs-Funktionen zeigten (Suche, Kontakt, Issue-Tracker).
