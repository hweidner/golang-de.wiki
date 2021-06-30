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

30.06.2021 - In seinem Blog [research!rsc](https://research.swtch.com/hwmm) diskutiert
Russ Cox aus dem Go Kernteam die unterschiedlichen Garantien von CPU-Architekturen in
Bezug auf parallele Speicherzugriffe (hardware memory models). Im zweiten Teil soll es
um andere Programmiersprachen, im dritten Teil dann speziell um Go gehen.

24.06.2021 - Das Go Blog kündigt die Einführung des [Go Collective auf
Stackoverflow](https://blog.golang.org/stackoverflow) an. Dabei handelt es sich
um eine Einstiegsseite für Fragen und Antworten zu Go.

05.06.2021 - Für das kürzlich offiziell standardisiere neue Internet-Transportprotokoll
[QUIC](https://heise.de/-6058718) gibt es mit [Quiwi](https://github.com/goburrow/quic)
bereits eine Implementierung in Go.

05.06.2021 - Das
[Go Performance Tools Cheat Sheet](https://steveazz.xyz/blog/go-performance-tools-cheat-sheet/)
gibt einen schnellen Überblick über die Möglichkeiten zum Performance Tuning in Go
Entwicklungsprojekten.

03.06.2021 - Heute wurden Go 1.16.5 und 1.15.13 veröffentlicht. Die Releases beheben
mehrere kleinere Sicherheitsschwäche in den Bibliotheken für Langzahlen, Netzwerkfunktionen
und der Behandlung von ZIP-Dateien.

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
