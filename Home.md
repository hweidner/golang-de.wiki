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

23.06.2025 - Go 1.25 wird ein neues, überarbeites JSON Package mitbringen,
das wegen inkompatibler Änderungen die Version v2 bekommt.
[JSON evolution in Go: from v1 to v2](https://antonz.org/go-json-v2/)
erklärt die Motivation und die Unterschiede bei Funktionalität und
Performance.

17.06.2025 - OpenTelemetry ist zum de-facto Standard für die Messung
applikationsinterner Performancedaten geworden. Ein
[Blogartikel](https://coroot.com/blog/opentelemetry-for-go-measuring-the-overhead/)
misst die Auswirkungen des aktiven OpenTelemetry-Moduls für Go bezüglich
Durchsatz, Antwortzeiten sowie CPU- und Memory-Auslastung.

17.06.2025 - Das verbreitete Tool [Kaniko](https://github.com/GoogleContainerTools/kaniko)
zum Bauen von OCI Containern wurde vor einiger Zeit abgekündigt. Seit Anfang Juni
ist das Repository nun archiviert und wird keine Updates oder Security Patches
mehr enthalten. Zu den Alternativen gehören [BuildKit](https://github.com/moby/buildkit)
und [Buildah](https://github.com/containers/buildah).

16.06.2026 - Nach [Docker in
Docker](https://www.docker.com/resources/docker-in-docker-containerized-ci-workflows-dockercon-2023/)
und [Kubernetes in Docker](https://github.com/k3d-io/k3d) gibt es nun auch
[Kubernetes in Kubernetes](https://github.com/rancher/k3k). Letztes ist nicht
für den produktiven Einsatz empfohlen, ermöglicht aber das schnelle Aufsetzen
eines Clusters, etwa zum Testen neuer Konfigurationen.

05.06.2025 - Die Fehlerbehandlung in Go gehört zu den am häufigsten kritisierten
Themen. [Das Go-Team diskutiert nun über neue syntaktische
Unterstützung.](https://go.dev/blog/error-syntax)

02.06.2025 - Für kommenden Donnerstag (5.6.25) ist die Veröffentlichung von
Go 1.24.4 und 1.23.10 geplant. Darin werden die Sicherheitsprobleme
[CVE-2025-4673](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-4673),
[CVE-2025-0913](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-0913) und
[CVE-2025-22874](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-22874)
adressiert.

02.06.2025 - Die kryptographischen Funktionen von Go wurden einem Security
Audit unterzogen. Das Go-Blog
[berichtet über die Ergebnisse](https://go.dev/blog/tob-crypto-audit).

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
