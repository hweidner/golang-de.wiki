# Die Programmiersprache Go

Go (golang) ist eine neue Programmiersprache, deren Entwicklung
maßgeblich von Google getragen wird. Die Sprache ist imperativ und
modular, mit Anleihen aus der Objektorientierung und funktionalen
Sprachen. In die Entwicklung flossen Erfahrungen mit zahlreichen
Sprachen ein, darunter C, C++, Java, Perl, Python und Algol.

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

12.05.2020 - In der aktuellen Version 5.0 des Monitoring-Systems [Zabbix](https://www.zabbix.com/)
wird der alte, in C geschriebene [Agent durch einen neuen in Go ersetzt](https://heise.de/-4719486).

02.05.2020 - Brad Fitzpatrick, ehemaliger Kernentwickler von Go und Autor vieler Packages der
Standardbibliothek, weist auf eine mehr als 50%ige Reduktion der Binary-Größe zwischen Go 1.14
und 1.15 hin. Zwar gilt die Erkenntnis nur bei einer
[bestimmten Kombination importierter Packages](https://groups.google.com/forum/#!topic/golang-dev/OsIaUW3MYg8);
dennoch eine gute Leistung der Entwickler!

20.04.2020 - Heute wurde die
[Auswertung der Go-Entwicklerbefragung 2019](https://blog.golang.org/survey2019-results)
veröffentlicht. Die Überraschungen halten sich in Grenzen, im wesentlichen werden Trends der
Vorjahre bestätigt.

14.04.2020 - Die Bibliothek [dbr](https://github.com/gocraft/dbr) (database records) bietet eine
komfortable Schnittstelle zu SQL-Datenbanken. Verglichen mit dem populären
[sqlx](https://github.com/jmoiron/sqlx) ist sie etwas schneller und speicherfreundlicher, läuft
allerdings nur mit MySQL/MariaDB, Postgres und SQLite.

13.04.2020 - [Unik](https://git.sr.ht/~eliasnaur/unik) ist ein Uni-Kernel Modul, mit dem man Go-Programme ohne
einen Kernel (wie Linux) direkt in einer virtuellen Maschine mit KVM laufen lassen kann.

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

- [Deutschsprachige Artikel, Vorträge, Community](LinksDE)
- [Deutschsprachige Bücher und eBooks](Books)

## Internationale Links

- Links in englischer Sprache (wird noch überarbeitet)
- [Go und andere Sprachen (größtenteils englisch)](Other)
