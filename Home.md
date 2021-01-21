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

21.01.2021 - [ownCloud](https://owncloud.com/) hat eine erste Demoversion
seines neuen Produktes
[ownCloud Infinite Scale veröffentlicht](https://heise.de/-5029244).
Im Gegensatz zum klassischen ownCloud wurde OCIS in Go statt PHP
geschrieben, basiert auf Microservices und einer skaliarbaren Infrastruktur.
Die Abhängigkeit von einer externen Datenbank wurde entfernt.

21.01.2021 - Russ Cox vom Go-Team [schlägt vor, das Package `io/ioutil`
abzukündigen](https://github.com/golang/go/issues/40025). Der Grund für seine
Existenz war die Vermeidung zyklischer Abhängigkeiten zwischen den Packages
`io` und `os`. Es hat sich aber gezeigt, dass keine Abhängigkeiten zu `os`
mehr nötig sind und alle Funktionen nach `io` verschoben werden können.

21.01.2021 - In einem [Blog-Artikel](https://blog.golang.org/path-security)
beschreibt das Go-Team die gestern geschlossene Sicherheitslücke im Zusammenhang
mit `go get`.

19.01.2021 - Die angekündigten Sicherheitsupdates Go 1.15.7 und 1.14.14 wurden
freigegeben. Darin wurde ein Fehler behoben, der dazu führte, dass beim Kommando
`go get` möglicherweise fremder Programmcode ausgeführt wurde. Das Problem
betrifft hauptsächlich Windows, unter speziellen Umständen aber auch Linux.

13.01.2021 - Am kommenden Dienstag wird es zwei neue Go Minor-Releases 1.15.7
und 1.14.14 geben. Darin werden bisher nicht näher benannte Sicherheitsprobleme
behoben.

12.01.2021 - Generics in Go werden konkret. Das Go Team hat ein formales
[Proposal für generics in Go](https://blog.golang.org/generics-proposal)
eingereicht. Im günstigsten Fall könnten Generics bereits in Go 1.18
aufgenommen sein.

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
