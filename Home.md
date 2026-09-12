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

12.09.2026 - [pg_migrate](https://gitlab.com/dalibo/pg_migrate) ist ein in Go
geschriebenes Tool zur Migration von Oracle und MySQL/MariaDB Datenbanken nach
PostgreSQL. Es hat jetzt [die Version 1.0
erreicht](https://www.postgresql.org/about/news/postgresql-migrator-10-first-stable-release-3377/).

01.09.2026 - Mit Go 1.27.1 (und 1.26.8) gibt es das erste Update für Go 1.27,
in dem kleinere Fehler in allen Subsystemen behoben werden.

19.08.2026 - Heute wurden [Go 1.27.0](https://go.dev/doc/go1.27),
1.26.6 und 1.25.14 veröffentlicht.
Letzteres dürfte damit das letzte Release der Version 1.25 gewesen sein.

11.07.2026 - Der Artikel [Socket-Activation for a Go HTTP service. Part 1: On Linux with
systemd.](https://poweruser.blog/socket-activation-for-a-go-http-service-part-1-on-linux-with-systemd-0e530ed463a3)
erklärt, wie man einen Go Service implementiert, der nur bei Bedarf läuft
und Speicher verbraucht. Die Aktivierung geschieht über Systemd, die Terminierung
bei Nichtnutzung programmatisch im Service selber.

11.07.2026 - [Gickup](https://github.com/cooperspencer/gickup) ist ein
Backup-Tool für Git Repositories.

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
