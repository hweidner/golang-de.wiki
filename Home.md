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

23.12.2026 - [gonn](https://github.com/isotopp/gonn) ist ein Server für
Usenet News in Go, veröffentlicht unter der
[Unlicense](https://en.wikipedia.org/wiki/Unlicense).

19.12.2026 - Vorgestern wurde der erste Release Candidate von Go 1.28
veröffentlicht.
Die [vorläuigen Go 1.28 Release Notes](https://tip.golang.org/doc/go1.28)
geben Einblick in die Änderungen. Darunter sind neben einer kleinen
Sprachänderung hauptsächlich Performance-Verbesserungen und Weiterentwicklung
der Kryptographie in Richtung Post-Quanten-Krypto.

18.12.2026 - [Popeye](https://github.com/derailed/popeye)
scannt Kubernetes Cluster nach Konfigurationsfehlern, blockierten
Ressourcen und anderem Optimierungspotenzial.

13.12.2026 - Auf der größten europäischen Open Source Entwicklerkonferenz
[FOSDEM](https://fosdem.org/) am 30./31.1.2027 gibt es auch 2027 wieder einen
[Go Devroom](https://fosdem.org/2027/schedule/track/go/).

13.12.2026 - [LCM (Linux Centralized Management)](https://gitlab.techeve.de/techeve/lcm)
ist ein freies (AGPLv3) webbasiertes Tool in Go zur zentralen Verwaltung von
Paketinstallationen und Updates von Linux Systemen. Es werden verschiedene
Paketmanager wie DPKG/APT, RPM/DNF, APK oder Pacman unterstützt.

09.12.2026 - Datadog hat den PostgreSQL Verbindungsproxy
[pg-proxy](https://github.com/DataDog/pg-proxy) als freie Software (Apache 2
Lizenz) veröffentlicht. Der Proxy bildet kurzlebige einzelne Verbindungen
von Client-Applikationen auf einen Connection Pool ab und entlastet damit
den Datenbankserver vom häufigen Auf- und Abbau von Verbindungen.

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
