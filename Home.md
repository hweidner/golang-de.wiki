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

01.03.2024 - Nächsten Dienstag (5. März) sollen Go 1.22.1 und 1.21.8 veröffentlicht
werden. Darin werden Sicherheitsprobleme für die Advisories
[CVE-2024-24783](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-24783),
[CVE-2023-45290](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-45290) und
[CVE-2023-45289](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-45289)
behoben. Weiterhin soll es einen Fix für das Package
[google.golang.org/protobuf](https://pkg.go.dev/google.golang.org/protobuf)
geben, der die Lücke
[CVE-2024-24786](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-24786)
beseitigt.

01.03.2024 - Das Go-Blog
[erklärt die neuen Funktionen](https://go.dev/blog/generic-slice-functions)
aus dem Package [slices](https://pkg.go.dev/slices). Die Funktionen Delete()
und Compact() verkürzen nicht nur den Slice, sondern nullen auch die entfernten
Elemente aus, so dass der Garbage Collector diese ggf. entfernen kann.

22.02.2024 - Ansible hat sich als System für das Konfigurationsmanagement gegen die
anderen Produkte durchgesetzt. Das offizielle graphische Verwaltungstool
[Ansible AWX](https://ansible.readthedocs.io/projects/awx/en/latest/) gilt vielen
jedoch als zu schwerfällig. Mit [Semaphore](https://www.semui.co/) etabliert sich
eine schlanke und leichtgewichtige Alternative.

20.02.2024 - In der Februar-Ausgabe des [TIOBE Index](https://www.tiobe.com/tiobe-index/)
erreicht Go Platz 8 und damit die bislang beste Platzierung. TIOBE nimmt dies zum Anlass
für einen langen Absatz über die Geschichte von Go.

19.02.2024 - [DBShield](https://github.com/nim4/DBShield) und
[Acra](https://github.com/cossacklabs/acra)
sind in Go geschriebene freie SQL Firewalls für MariaDB/MySQL und PostgreSQL.
DBShield unterstützt außerdem auch Oracle und DB2.

17.02.2024 - Ein Beitrag im Go Blog erläutert die
[Verbesserungen im URL Routing net/http](https://go.dev/blog/routing-enhancements)
in Go 1.22.

13.02.2024 - Auf den [Chemnitzer Linuxtagen 2024](https://chemnitzer.linux-tage.de/2024/)
gibt es einen dreistündigen Einführungsworkshop in das
[Programmieren mit Go](https://chemnitzer.linux-tage.de/2024/de/programm/beitrag/308).
Daneben behandeln die Vorträge
[RocketLang - Mein eigener kleiner BER](https://chemnitzer.linux-tage.de/2024/de/programm/beitrag/112)
und
[Static Website am Beispiel Hugo](https://chemnitzer.linux-tage.de/2024/de/programm/beitrag/249)
sowie der Workshop
[Kubernetes Architektur: Wie man eine Distribution baut](https://chemnitzer.linux-tage.de/2024/de/programm/beitrag/207)
in Go geschriebene Software.

07.02.2024 - Fast zeitgleich wurden heute Go 1.22.0, 1.21.7 und 1.20.14 veröffentlicht.
Wie immer fasst ein [Blogartikel die Neuerungen von Go 1.22](https://go.dev/blog/go1.22)
zusammen, die [Release Notes](https://go.dev/doc/go1.22) beschreiben sie ausführlicher.
1.20.14 dürfte die letzte Version der 1.20er Serie sein, da mit dem Erscheinen einer
neuen Version der Support für die vorletzte endet.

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
