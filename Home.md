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

14.12.2021 - Seite heute gibt es eine erste 
[Betaversion von Go 1.18](https://tip.golang.org/doc/go1.18).
Wichtigste Änderung gegenüber 1.17 ist die Einführung von Generics.
Daneben gibt es viele kleinere Verbesserungen in Compiler, Runtime,
Standardbibliothek und Runtime. Go 1.18 soll im Februar veröffentlicht
werden.

09.12.2021 - Die neuen Go Versionen 1.17.5 und 1.16.12 beheben zwei
sicherheitsrelevante Fehler in den Packages `net/http` und `syscall`.

05.12.2021 - Auf der [FOSDEM 2022](https://fosdem.org/2022/) am 5./6. Februar
wird es wieder einen Go Developer Room geben. Der
[Call for Papers](https://github.com/go-devroom/cfp) wurde heute veröffentlicht.
Die FOSDEM ist die größte europäische Entwicklerkonferenz für freie Software
und findet traditionell am ersten Wochenende im Februar in Brüssel statt; 2022
wegen der anhaltenden COVID-19 Pandemie weiterhin online.

04.12.2021 - Gestern wurden Go 1.17.4 und 1.16.11 veröffentlicht. Es handelt
sich um reguläre Minor Releases, die kleinere Fehler in allen Subsystemen
beheben.

02.12.2021 - Die Libraries unter [golang.org/x](https://golang.org/x) fallen nicht
unter den halbjährlichen Releasezyklus von Go und das Go 1 Kompatibilitätsversprechen.
Dennoch kommen sie vom Go-Team und unterliegen dem Sicherheitsprozess von Go.
Heute wurde nach vorheriger Ankündigung eine
[Sicherheitslücke](https://github.com/golang/go/issues/49932) in der
Bibliothek [golang.org/x/crypto/ssh](https://golang.org/x/crypto/ssh)
veröffentlicht, bei der von außen auch ohne Authentifizierung ein SSH-Server
zum Absturz gebracht werden kann.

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
