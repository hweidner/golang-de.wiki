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

02.07.2025 - Am kommenden Dienstag (8.7.) sollen Go 1.24.5, 1.23.11 sowie ein
neuer Release Candidate von Go 1.25 veröffentlicht werden. Darin wird die
(wie immer zunächst nicht näher beschriebene) Sicherheitslücke
[CVE-2025-4674](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-4674)
beseitigt.

01.07.2025 - Am 16. und 17. August 2025 findet in St. Augustin die
[FrOSCon](https://froscon.org/) statt. Das
[Programm](https://programm.froscon.org/) beinhaltet mit
[OpenCloud: Unsere Learnings für eine einfache, stabile Filecloud](https://programm.froscon.org/2025/events/3287.html),
[Incus - The Poweful system container and virtual machine manager](https://programm.froscon.org/2025/events/3286.html),
[Open Source overlay network](https://programm.froscon.org/2025/events/3240.html),
[Bootable containers](https://programm.froscon.org/2025/events/3245.html),
[Föderiertes Forgejo](https://programm.froscon.org/2025/events/3275.html),
[Immutable Turtles All the Way Down](https://programm.froscon.org/2025/events/3330.html),
[Develop Secure Software - The DevGuard Project](https://programm.froscon.org/2025/events/3322.html) und
[Scale Your Monitoring Solution With the VictoriaMetrics Ecosystem](https://programm.froscon.org/2025/events/3368.html)
zahlreiche Vorträge über Software in Go.

24.06.2025 - Im aktuellen [Programmiersprachen-Ranking von
Redmonk](https://redmonk.com/rstephens/2025/06/18/top20-jan2025/)
belegt Go Platz 12. Die Auswertung basiert im Wesentlichen aus Pull Requests
von GitHub und Diskussionen auf StackOverflow.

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
