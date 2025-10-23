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

23.10.2025 - [lazyssh](https://github.com/Adembc/lazyssh) ist ein in Go
geschriebenes TUI zum Mamagement von SSH Verbindungen.

03.10.2025 - Für den kommenden Dienstag (07.10.25) sind Go 1.25.2, 1.24.8
sowie eine neue Version der Lib [golang.org/x/net](https://golang.org/x/net)
angekündigt. Darin werden zahlreiche Sicherheitsprobleme behoben, die wie
immer im Vorfeld nicht näher benannt sind.

21.09.2025 - Das Go-Blog ruft zur Teilnahme an der
[Go-Entwicklerbefragung 2025](https://go.dev/blog/survey2025-announce) auf.

15.09.2025 - Knapp ein Jahr nach der Vorstellung der ersten Alpha-Version
veröffentlicht Google die [Version 1.0 seines GenKit
Go](https://developers.googleblog.com/en/announcing-genkit-go-10-and-enhanced-ai-assisted-development/),
mit dem sich KI-Funktionen in Go nutzen lassen
([Artikel bei Heise](https://heise.de/-10644009)).

13.09.2025 - Der Artikel
[A new experimental Go API for JSON](https://go.dev/blog/jsonv2-exp)
im Go Blog erläutert die Motivation und Umsetzung des neuen JSON
Packages in Go 1.25.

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
