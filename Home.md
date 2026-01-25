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

25.01.2026 - Neben [k9s](https://k9scli.io/) ist [ktop](https://ktop.app/)
eine TUI, die Einblicke in einen Kubernetes Cluster liefert.
Während bei k9s seinen Schwerpunkt in der Navigation durch die verschiedenen
Kubernetes-Objekte, Manifeste und Logfiles hat, zeigt ktop vor allem
Performancedaten aus dem Kubernetes Metrics Server an.

23.01.2026 - Generics (parametrisierte Typen) gibt es seit Go 1.18, allerdings
nur für Funktionen und Typen. Das Go Team diskutiert nun über den
[Vorschlag](https://github.com/golang/go/issues/77273),
diese auch für Methoden einzuführen.

17.01.2026 - [Marten](https://gomarten.github.io/) ist ein neues Framework für
webbasierte Anwendungen in Go.
Vom Ansatz und den Features her vergleichbar mit 
[Gin](https://gin-gonic.com/) oder [Chi](https://go-chi.io/),
kommt es ohne weitere Abhängigkeiten zu Drittmodulen aus.

12.01.2026 - Am kommenden Donnerstag werden Go 1.25.6 und 1.24.12 mit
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

25.12.2025 - Auf der Konferenz [FOSDEM 2026](https://fosdem.org/2026/) am
Wochenende 31. Januar und 1. Februar in Brüssel gibt es wieder einen
[Go Developer Room](https://fosdem.org/2026/schedule/track/go/). Darüber hinaus
behandeln zahlreiche Vorträge in anderen Developer Rooms, etwa zu
[Containers](https://fosdem.org/2026/schedule/track/containers/) und
[Virtualization and Cloud Infrastructure](https://fosdem.org/2026/schedule/track/virtualization-and-cloud-infrastructure/),
Softwareprojekte in Go.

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
