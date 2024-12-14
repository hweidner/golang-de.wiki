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

13.12.2024 - Für nächsten Mittwoch (18.12.) ist ein Security Update des Package
[golang.org/x/net](https://golang.org/x/net) angekündigt. Die darin behobene
Sicherheitslücke ist
[CVE-2024-45338](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-45338).

13.12.2024 - Seit heute gibt es einen ersten Release Candidate von Go 1.24.
Die [vorläufigen Release Notes](https://tip.golang.org/doc/go1.24) erläutern
die Neuerungen.

06.12.2024 - Am kommenden Mittwoch (11.12.) wird es ein Sicherheitsupdate für
das Package [golang.org/x/crypto/ssh](https://pkg.go.dev/golang.org/x/crypto/ssh)
geben. Darin wird die (wie immer nicht vorab bekannte) Schwachstelle
[CVE-2024-45337](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-45337)
behoben.

29.11.2024 - Mit dem MySQL-protokollkompatiblen
[WeScale](https://github.com/wesql/wescale) gibt es wieder eine interessante
freie (Apache 2) Datenbanksoftware in Go.

16.11.2024 - [Go ist 15 Jahre alt](https://go.dev/blog/15years), wenn man die erste 
öffentliche Version vom November 2009 als Geburtstag ansieht.

12.11.2024 - Für den Betrieb von Anwendungen in Kubernetes oder auf Docker Hosts
wird eine Container Registry benötigt. Zwischen der Minimalimplementierung
[Docker Registry v2](https://hub.docker.com/_/registry) und Feature-Monstern wie
[Harbor](https://goharbor.io/) platziert sich
[Zot Registry](https://zotregistry.dev/) als guter Allrounder.

09.11.2024 - In der November-Ausgabe des [Tiobe-Index](https://www.tiobe.com/tiobe-index/)
erreicht Go mit dem siebten Platz eine neue Bestmarke. Das Editorial stellt fest,
dass Go gekommen sei, um zu bleiben.

07.11.2024 - Auf der [FOSDEM 2025](https://fosdem.org/2025/) wird es wieder einen
Go Developer Room geben. Gestern wurde dazu der
[Call for Papers](https://lists.fosdem.org/pipermail/fosdem/2024q4/003613.html)
veröffentlicht.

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
