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

29.12.2022 - [D2](https://github.com/terrastruct/d2) ist ein Interpreter, der Diagramme
zeichnet, die in einer Skriptsprache beschrieben sind. D2 ist in Go geschrieben und kann
standalone oder als Library verwendet werden.

25.12.2022 - [The Go libraries that never failed us: 22 libraries you need to
know](https://threedots.tech/post/list-of-recommended-libraries/) beschreibt eine
kuratierte Liste von Third-Party Bibliotheken in Go, die sich in der Praxis
bewährt haben.

18.12.2022 - Das Programm des [Go Developer Room](https://fosdem.org/2023/schedule/track/go/)
auf der [FOSDEM 2023](https://fosdem.org/2023/) ist online. Der Track findet am Samstag 4.
Februar 2023 von 10:30 bis 19:00 Uhr statt.

07.12.2022 - Es gibt einen ersten Release Candidate von Go 1.20. Die vorläufigen
[Release Notes](https://tip.golang.org/doc/go1.20) informieren über die Neuerungen.

06.12.2022 - Die angeküdigten Go-Versionen 1.19.4 und 1.18.9 sind seit heute verfügbar.
Sie beheben Sicherheitsprobleme in den Packages `os` und `net/http`.

02.12.2022 - Gemäß einer Pressemeldung des Herstellers ist [ownCloud Infinite Scale
(OCIS) produktionsreif](https://heise.de/-7364770). OCIS ist ein Nachfolgeprodukt
von ownCloud, einer webbasierten Dateiablage und Anwendungsplattform, die als
Ersatz für den Cloud Service Dropbox konzipiert war. Es wurde von Grund auf neu
geschrieben und dabei PHP durch Go ersetzt.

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
