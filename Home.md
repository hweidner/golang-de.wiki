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

20.10.2026 - Heute wurden ohne vorherige Ankündigung Go 1.27.3 und 1.26.10
freigegeben. Die
[einzige Änderung](https://github.com/golang/go/issues?q=milestone%3AGo1.27.3+label%3ACherryPickApproved)
ist die Einführung einer Blockliste mit acht [offenbar komprommittierten
Intermediate-Zertifikaten](https://www.golem.de/news/web-zertifikate-kompromittierte-schluessel-gefaehrden-tls-verbindungen-2610-214314.html),
die von der x509 Zertifikatskettenvalidierung ausgeschlossen werden.
([Artikel bei Heise](https://heise.de/-11494412))

06.10.2026 - Am kommenden Donnerstag (8.10.) werden Go 1.27.2 und 1.26.9 veröffentlicht.
Darin werden Sicherheitsprobleme aus zehn CVEs beseitigt,
deren Inhalt wie immer nicht im Vorfeld bekannt ist.

20.09.2026 - Das ehemals beliebte webbasierte Docker Management-Tool Portainer
wird die neue Version 3 nicht mehr als Freie Software anbieten, sondern auf
eine Source Available Lizenz (BSL 1.1) setzen.
[Arcane](https://github.com/getarcaneapp/arcane) ist eine vielversprechende
Alternative in Go unter BSD Lizenz.

12.09.2026 - [pg_migrate](https://gitlab.com/dalibo/pg_migrate) ist ein in Go
geschriebenes Tool zur Migration von Oracle und MySQL/MariaDB Datenbanken nach
PostgreSQL. Es hat jetzt [die Version 1.0
erreicht](https://www.postgresql.org/about/news/postgresql-migrator-10-first-stable-release-3377/).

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
