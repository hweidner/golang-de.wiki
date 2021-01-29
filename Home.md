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

29.01.2021 - Neben dem Einbetten von Dateien ist das neue
Package [`io/fs`](https://tip.golang.org/pkg/io/fs/) eine der auffälligsten
Änderungen in Go 1.16. Ein
[Blogartikel](https://benjamincongdon.me/blog/2021/01/21/A-Tour-of-Go-116s-iofs-package)
erläutert die Anwendung.

29.01.2021 - Die [Tour of Go](https://tour.golang.org/) ist ein
niederschwelliger Einstieg in Go, muss aber, da sie im Go Playground
stattfindet, viele Themen auslassen: Arbeit mit Dateien, Projektstruktur
und die vielen Kommandos der Go Toolchain. Ein alternativer Einstieg ist
[Learn Go in ~5mins](https://gist.github.com/prologic/5f6afe9c1b98016ca278f4d507e65510)
mit Beispielen auf dem eigenen Rechner.

28.01.2021 - Das
[Progamm für den Go Devroom](https://fosdem.org/2021/schedule/track/go/)
bei der [FOSDEM 2021](https://fosdem.org/2021/) ist nun online.

28.01.2021 - Es gibt einen ersten Release Candidate für Go 1.16. Die
[vorläufigen Release Notes](https://tip.golang.org/doc/go1.16) beschreiben
die Neuerungen.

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
