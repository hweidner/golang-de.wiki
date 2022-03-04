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

04.03.2022 - Heute wurden Go 1.17.8 und 1.16.15 freigegeben. Die Releases beheben ein
kleineres Sicherheitsproblem bei der Verarbeitung regulärer Ausdrücke.

17.02.2022 - Es gibt einen ersten Release Candidate von Go 1.18.

11.02.2022 - Heute wurden Go 1.17.7 und 1.16.14 veröffentlicht. Darin sind drei
kleinere Fehler mit potenzell sicherheitsrelevanten Auswirkungen in den Packages
[crypto/elliptic](https://pkg.go.dev/crypto/elliptic) und
[math/big](https://pkg.go.dev/math/big) sowie im `go get` Kommando behoben.

10.02.2022 - Seit heute ist das [Programm der Chemnitzer Linux-Tage
2022](https://chemnitzer.linux-tage.de/2022/de/programm/vortraege)
veröffentlicht. Es gibt mehrere Vorträge, die direkt oder indirekt mit
Go zu tun haben, darunter
[Die Programmiersprache Go](https://chemnitzer.linux-tage.de/2022/de/programm/beitrag/182)
und
[Welche Programmiersprache für mein nächstes Uni-Projekt?](https://chemnitzer.linux-tage.de/2022/de/programm/beitrag/159).
Daneben handeln mehrere Vorträge von Docker, Podman, Kubernetes, Terraform oder
ownCloud Infinite Scale, die alle in Go geschrieben sind.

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
