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

12.08.2026 - Am kommenden Donnerstag werden Go 1.25.6 und 1.24.12 mit
Sicherheitsupdates für
[CVE-2025-61728](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-61728),
[CVE-2025-61726](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-61726),
[CVE-2025-68121](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68121),
[CVE-2025-61731](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-61731) und
[CVE-2025-68119](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68119)
veröffentlicht. Zudem gibt es einen zweiten Release Candidate für Go 1.26.

10.01.2026 - Der bekannte verteilte Storage Server mit S3-kompatibler API
[MinIO](https://github.com/minio/minio) hat die Weiterentwicklung der Open
Source Version eingestellt. Eine ebenfalls in Go geschriebene Alternative
ist [SeaweedFS](https://github.com/seaweedfs/seaweedfs).

06.01.2026 - Der Artikel
[Welche Programmiersprachen 2026 zählen](https://www.golem.de/news/zwischen-ki-boom-und-cloudrealitaet-welche-programmiersprachen-2026-zaehlen-2601-203745.html)
listet Go als unkomplizierte Cloudsprache, die wegen der engen Bindung von
Container-Orchestrierung und Observability-Tools unersetzlich ist.

04.01.2026 - Mit [Marmot](https://maxpert.github.io/marmot/) gibt es eine
weitere verteilte Datenbank in Go. Marmot bietet eine Multi-Master
Replikation von SQLite Datenbanken zwischen verschiedenen Instanzen mit
einstellbarem Konsistenzlevel (ONE, QUORUM oder ALL).

25.12.2025 - Auf der Konferenz [FOSDEM 2026](https://fosdem.org/2026/) am
Wochenende 31. Januar und 1. Februar in Brüssel gibt es wieder einen
[Go Developer Room](https://fosdem.org/2026/schedule/track/go/). Darüber hinaus
behandeln zahlreiche Vorträge in anderen Developer Rooms, etwa zu
[Containers](https://fosdem.org/2026/schedule/track/containers/) und
[Virtualization and Cloud Infrastructure](https://fosdem.org/2026/schedule/track/virtualization-and-cloud-infrastructure/)
Softwareprojekte in Go.

25.12.2025 - In der Go-Erweiterung für Visual Studio Code wurde mit der neuen
Version 0.52.1 die Schwachstelle
[CVE-2025-68120](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-68120)
behoben. Die Erweiterung wird vom Go-Team gepflegt, ist jedoch nicht Bestandteil
des Go Core (Compiler, Runtime, Standardbibliothek und Toolchain) und seines
halbjährigen Releasezyklus.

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
