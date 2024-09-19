# Die Programmiersprache Go

Go (golang) ist eine relativ junge Programmiersprache, deren Entwicklung
maßgeblich von Google getragen wird.
Seit März 2012 steht Go in Version 1 als freie Software mit einem
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat) zur Verfügung.

Go ist eine imperative und modulare Programmiersprache
mit Anleihen aus der Objektorientierung und funktionalen Sprachen.
Ein starker Fokus liegt auf den eingebauten Sprachmitteln für
nebenläufige Programmierung.
In die Entwicklung flossen Erfahrungen mit zahlreichen Sprachen ein,
darunter C, C++, Java, Perl, Python und Algol.

Die Sprache, Standardbibliothek und Toolchain sind erstklassig dokumentiert.
Daneben gibt es eine Reihe von Newsseiten, Diskussionsforen und Blogs, die sich ganz
oder teilweise der Go-Programmierung widmen. Diese Dokumente sind jedoch fast
ausschließlich in englischer Sprache verfasst. Deutschsprachige Informationen über
Go sind dagegen vergleichsweise rar.

Auf diesen Seiten entsteht nach und nach eine deutschsprachige Informationssammlung über
Go mit Anleitungen, Codebeispielen, Programmiertipps und Links auf interessante
Informationquellen. Wenn ihr Vorschläge oder Informationen habt, die hier publiziert werden
sollten, schreibt mir an hweidner (at) gmx (dot) net oder per [Telegram](http://t.me/hweidner).

## News

19.09.2024 - Ein neues Feature der nächsten Version Go 1.24, die im Februar 2025
erscheinen soll, werden Typ-Aliase für parametrisierten (generischen) Typen sein.
In einem [Artikel im Go-Blog](https://go.dev/blog/alias-names) beschreibt Robert
Griesemer, worum es genau geht, warum das Feature benötigt wird und wie man es
heute schon testen kann.

17.09.2024 - Der Markt an Linux-Distributionen und dazugehöriger Paketmanager ist
unübersichtlich. Hinzu kommen distributionsübergreifende Lösungen wie Appimage.
[App](https://github.com/hkdb/app) ist ein in Go geschriebenes Tool, das die
Funktionen zahlreicher Paketmanager unter einem einzigen CLI Tool vereint.

17.09.2024 - Im [State of Open Source Report
2024](https://www.openlogic.com/sites/default/files/pdfs/report-ol-state-of-oss-2024.pdf),
der auf einer Anwenderbefragung im Herbst 2023 basiert, liegt Go als Sprache für
Eigenentwicklungen auf Platz 10. In Go geschriebene Anwendungen und Technologien
wie Docker, Kubernetes, Prometheus, Terraform oder Podman sind ebenfalls überwiegend
auf den vorderen Plätzen der jeweiligen Kategorien vertreten.

16.09.2024 - Seitdem Redis durch die Abkehr von seiner Open Source Lizenz an
Popularität verliert, mehren sich die Alternativen.
[DragonFly](https://github.com/dragonflydb/dragonfly) will vor allem mit
Performance und Skalierbarkeit punkten, steht allerdings auch unter einer
unfreien "source available" Lizenz (BSL 1.1).

15.09.2024 - Jupyter Notebook ist ein vor allem in der Python-Welt beliebtes
Tool zur Dokumentation von Codeschnipseln, Entwürfen und Lehrmaterialien.
Seit 2018 unterstützt es auch Go.
Mit [GoNB](https://github.com/janpfeifer/gonb) steht ein weiterer, moderner Go
Kernel zur Verfügung.

15.09.2024 - [Readeck](https://codeberg.org/readeck/readeck) ist eine Open Source
(AGPLv3) Webanwendung in Go zum Archivieren und späteren Lesen von Webseiten und
potenziell flüchtigem Content.

14.09.2024 - Wie jedes Jahr bittet das Go Team die Nutzer wieder um die Teilnahme an der
jährlichen [Go Entwicklerbefragung](https://go.dev/blog/survey2024-h2). Sie ist
noch bis zum 23. September geöffnet.

[Alle Nachrichten](News)

## Infrastruktur

- [Compiler für Go](Compiler)
- [Laufzeitumgebung](Runtime)
- [Anbindung an Apache Webserver mit FastCGI](Apache)
- [Tipps und Tricks](Tipps)

## Sprache

- [Spracheigenschaften](Eigenschaften)
- [Die Syntax von Go in Beispielen](Syntax)
- [Referenzsemantik](Referenz) - wann wird *call by value*, wann *call by reference* verwendet?
- [Objektorientierung in Go](Objektorientierung)
- [Unicode, UTF-8, Strings und Byte Slices](UTF8)

## Externe Links

- [Artikel, Vorträge, Community](LinksDE)
- [Bücher und eBooks](Books)

## Internationale Links

- Links in englischer Sprache (wird noch überarbeitet)
- [Go und andere Sprachen (größtenteils englisch)](Other)
