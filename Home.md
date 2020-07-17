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

17.07.2020 - Kurz nach dem Security Update folgt das nächste Release von
[Go 1.14.6 und 1.13.14](https://groups.google.com/forum/#!topic/golang-announce/9KNZ5g9tv4o).
Wie immer werden kleinere Probleme in allen Subsystemen behoben.

17.07.2020 - In einem [Benchmark von gRPC
Bibliotheken](https://medium.com/@Rustling_gopher/benchmarking-grpc-in-rust-go-184545e7688a)
liegt Go bei Durchsatz und Latenzen deutlich vor Rust und Node.js.

16.07.2020 - Eine Präsentation gibt Tipps und Erfahrungswerte zur
[Strukturierung von Go-Projekten](https://bencane.com/stories/2020/07/06/how-i-structure-go-packages/).

14.07.2020 - Die angekündigten neuen Releases
[Go 1.14.5 und 1.13.13](https://groups.google.com/forum/#!topic/golang-announce/XZNfaiwgt2w)
sind heute erschienen. Sie beheben eine Race Condition im HTTP Server sowie ein
Zertifikatsproblem unter Windows.

10.07.2020 - Mit [Go+](https://github.com/goplus/gop) gibt es eine von Go abgeleitete Sprache,
die sich an den Bedürfnissen von Data Science orientiert. Die Sprache bietet eine vereinfachte
Syntax für Zuweisungen, die aus Python bekannten List Comprehensions, Rationale Zahlen und
vieles mehr.

09.07.2020 - In der aktuellen Ausgabe des [TIOBE-Index](https://tiobe.com/tiobe-index/)
ist Go auf den 12. Platz geklettert. Andere moderne Programmiersprachen in dem 50 Einträge
umfassenden Ranking sind Swift (10), Rust (18), Dart (25), D (26), Kotlin (27) und Julia (36).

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
