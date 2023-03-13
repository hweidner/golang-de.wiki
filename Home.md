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

14.03.2023 - Die NoSQL Datenbank MongoDB ist durch die Abkehr von ihrer Open Source
Lizenz in Ungnade gefallen. Mit [PolygonDB](https://github.com/JewishLewish/PolygonDB)
gibt es einen schlanken und ressourcensparenden Ersatz.

13.03.2023 - Zu den prominenten abgekündigten Go-Libraries zählt das
[Gorilla Toolkit](https://www.gorillatoolkit.org/).
[GRRT](https://pkg.go.dev/github.com/GolangToolKits/grrt) ist ein Drop-In
Ersatz für den Gorilla Router [mux](https://github.com/gorilla/mux).

12.03.2023 - Im [TIOBE Index](https://www.tiobe.com/tiobe-index/) für März 2023
ist Go in die TOP 10 zurückgekehrt.

07.03.2023 - Die neuen Go-Versionen 1.20.2 und 1.19.7 beheben ein kleineres Sicherheitsproblem
im Package [crypto/elliptic](https://pkg.go.dev/crypto/elliptic).

17.02.2023 - Der bisher inoffizielle [Go Client für Redis](https://github.com/redis/go-redis) ist
jetzt [offizieller Bestandteil von Redis](https://redis.com/blog/go-redis-official-redis-client/).

15.02.2023 - Die angekündigten Patch Releases Go 1.20.1 und 1.19.6 wurden freigegeben.
Die behobenen Sicherheitsprobleme befinden sich in den Packages
[path/filepath](https://pkg.go.dev/path/filepath),
[net/http](https://pkg.go.dev/net/http),
[mime/multipart](https://pkg.go.dev/mime/multipart) und
[crypto/tls](https://pkg.go.dev/crypto/tls).

09.02.2023 - Das Go-Team
[diskutiert über die Frage](https://github.com/golang/go/discussions/58409),
ob die Go Toolchain zukünftig Nutzungsstatistiken sammeln und an das Go-Projekt
übertragen soll, und ob dies als Opt-In oder Opt-Out geschehen soll.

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
