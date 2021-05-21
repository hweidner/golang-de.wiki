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

21.05.2021 - [godocs.io six months later](https://drewdevault.com/2021/05/07/godocs.io-six-months-later.html)
beschreibt die Neuerungen von [godocs.io](https://godocs.io/) im ersten halben
Jahr nach dem Fork von godoc.org. U.a. werden jetzt auch Go Moduls unterstützt.

18.05.2021 - Eine (bisher) sechsteilige Artikelserie beschreibt das Erstellen von
[REST Servers in Go](https://eli.thegreenplace.net/2021/rest-servers-in-go-part-1-standard-library/).

18.05.2021 - Ein kurzes [Go Modules Cheat Sheet](https://encore.dev/guide/go.mod)
enthält das Wichtigste zur Arbeit mit Go Modules.

06.05.2021 - Heute wurden Go 1.16.4 und 1.15.12 veröffentlicht.
Die Releases beheben verschiedene Fehler, darunter auch
[einen sicherheitsrelevanten](https://golang.org/issue/45710).
Entsprechend der neuen [Security Policy](https://golang.org/issue/44918)
wurde das Release nicht mehr, wie bisher, eine Woche vorher angekündigt.

01.05.2021 - Zu den zu erwartenden Änderungen in Go 1.17 gehört die Umstellung
auf eine
[registerbasierte Parameterübergabe](https://github.com/golang/go/issues/40724)
bei Funktionsaufrufen, vorerst nur auf der amd64 Plattform. Der erste Prototyp
verspricht eine mittlere Verbesserung der Performance von 6,5%. Einige Projekte
kommen auf deutlich höhere Werte.

17.04.2021 - Ein immer wiederkehrendes Thema ist die Größe compilierter
Go-Programme. [Eine Analyse von
CockroachDB](https://www.cockroachlabs.com/blog/go-file-size-update/)
zeigt den aktuellen Stand und einige Merkwürdigkeiten auf.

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
