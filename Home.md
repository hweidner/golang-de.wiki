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

13.02.2020 - Heute Nacht wurden
[Go 1.13.8 und 1.12.17](https://groups.google.com/forum/#!topic/golang-announce/pYiaiBU6kvs)
veröffentlicht. Darin sind kleinere Fehler in der Runtime und der
Standardbibliothek behoben.

06.02.2020 - Ein erster
[Release Candidate](https://groups.google.com/forum/#!topic/golang-announce/mB1Mp9RlQw8)
von Go 1.14 wurde veröffentlicht. Es gibt eine kleine Sprachänderung bei den
Interfaces, außerdem Performanceverbesserungen beim ```defer``` Statement
und Weiterentwicklung der Go Module.

01.02.2020 - Im [Go-Blog](https://blog.golang.org/pkg.go.dev-2020)
wird über den Stand der Entwickler-Seite
[go.dev](https://go.dev) und der Paketsuchmaschine
[pkg.go.dev](https://pkg.go.dev) berichtet. Geplant ist, die
Paketsuche [godoc.org](https://godoc.org) einzustellen und
auf pkg.go.dev umzuleiten.

30.01.2020 - Ein [Artikel](https://blog.golang.org/go1.15-proposals)
im offiziellen Go Blog beschreibt die geplanten Sprachänderungen für
Go 1.15. Geplant sind drei kleinere Änderungen im Zusammenhang mit
Type Conversions, Type Assertions und Konstanten. Darüber hinaus soll
es eine Standardvorlage für die Einrichung von Proposals geben.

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
