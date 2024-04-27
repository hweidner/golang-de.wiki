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

26.04.2024 - Docker-Container gelten als eine schlanke und leichtgewichtige Lösung
für die Kapselung von Workloads unter Linux, aber die bekannten Implementierungen
wie Docker und Podman sind groß und ihr Quelltext schwer durchschaubar.
[Gocker](https://github.com/shuveb/containers-the-hard-way) ist eine minimale
Container-Engine mit dem Ziel, die Konzepte und ihre Implementierung verständlich
zu machen.

24.04.2024 - [Microsoft startet ein Blog über
Go](https://devblogs.microsoft.com/go/welcome-to-the-microsoft-for-go-developers-blog/).

24.04.2024 - Spiele waren bisher noch nicht eine Domäne von Go. Immerhin
gibt es mit [fyne-mines](https://github.com/mevdschee/fyne-mines) einen
[Minesweeper in Go](https://tqdev.com/2024-minesweeper-in-go-using-fyne) auf
Basis der [Fyne GUI Library](https://fyne.io/).

23.04.2024 - Ein [Performancevergleich von Go 1.0 bis
1.22](https://benhoyt.com/writings/go-version-performance-2024/)
zeigt anschaulich die Entwicklung bei zwei ausgewählten Benchmarks.
Die deutlichsten Verbesserungen brachten Go 1.3, 1.5, 1.7 und 1.12
für diesen Workload.

16.04.2024 - Ein weiteres Mal ist Go die Sprache der Wahl für Datenbanken:
[Redka](https://github.com/nalgeon/redka) ist eine
Open Source Alternative zu Redis, basiert auf [SQLite](https://www.sqlite.org/)
und bietet echte ACID Transaktionen.

15.04.2024 - In der April-Ausgabe des [TIOBE Index](https://www.tiobe.com/tiobe-index/)
belegt Go Platz 7 und erreicht damit eine neue Bestmarke.

14.04.2024 - [Die Ergebnisse der Go Entwicklerbefragung 2024 sind
online.](https://go.dev/blog/survey2024-h1-results)

13.04.2024 - [Dolt](https://github.com/dolthub/dolt) ist ein in Go geschriebenes
MySQL-kompatibles Datenbankmanagementsystem. Zudem ermöglicht es das Versionieren
von Tabellen, vergleichbar mit Git.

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
