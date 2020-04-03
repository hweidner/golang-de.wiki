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

03.04.2020 - Ein [Blogbeitrag](https://www.bacancytechnology.com/blog/golang-best-programming-language-for-web-development-in-2020)
analysiert den Erfolg von Go bei der Web-Entwicklung.

25.03.2020 - Go ist im [TIOBE Programmiersprachen-Index](https://www.tiobe.com/tiobe-index/)
auf den zehnten Platz geklettert. In den letzten Jahren lag Go meistens zwischen den Plätzen
15 und 20.

19.03.2020 - Drei Wochen nach dem letzten Go Release 1.14 gibt es ein erstes Patch Release in Form
von [Go 1.14.1 und 1.13.9](https://groups.google.com/forum/#!topic/golang-announce/Ix2U_8WWmXo).
Darin werden Fehler in der Toolchain, der Runtime und der Kryptographie-Bibliothek behoben.

19.03.2020 - Nach zehn Jahren ihres Bestehens wurde eine
[neue API für Protocol Buffers](https://blog.golang.org/protobuf-apiv2)
entwickelt. Sie ermöglicht mehr Dynamik bei der Nutzung von Protocol
Buffers, u.a. bei der Reflection.

25.02.2020 - Soeben wurde
[Go 1.14 veröffentlicht](https://groups.google.com/forum/#!topic/golang-announce/AYd4cXYG8qk).
Neben einer minimalen Sprachänderung bei den Interfaces gibt es Überarbeitungen an
Compiler, Toolchain und Standardbibliothek. Das ```defer``` Statement wird performanter,
der Goroutinen-Scheduler ist nun immer präemptiv und SSLv3 wurde abgeschafft.

22.02.2020 - Gemäß eines
[Artikels der IEEE](https://spectrum.ieee.org/view-from-the-valley/at-work/tech-careers/go-language-tops-list-of-indemand-software-skills?fbclid=IwAR1uk9pJ_9h-rt5PmlUbJs2fnMEb3rsppDDSisiitViFs54w_WMJI5aZZHI)
gehören Kenntnisse in Go zu den gefragtesten Skills auf dem Arbeitsmarkt.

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
