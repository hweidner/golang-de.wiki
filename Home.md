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

19.02.2021 - Ein Artikel im Go-Blog informiert über die [Weiterentwicklung der
Modulunterstützung](https://blog.golang.org/go116-module-changes) in Go 1.16

16.02.2021 - Heute wurde [Go 1.16 veröffentlicht](https://blog.golang.org/go1.16).
Das Release bietet viele kleine Verbesserungen, aber kaum auffällige Neuerungen.
Die sichtbarste Änderung dürfte `go embed` sein, mit dem sich Dateien in Go
Binaries einbetten lassen.

12.02.2021 - Der
[Designvorschlag für Generics in Go](https://github.com/golang/go/issues/43651)
wurde nun in GitHub mit dem Tag "Proposal-Accepted" versehen. Gemäß Planung sind
Generics frühestens Go 1.18 zu erwarten.

07.02.2021 - Die bekannte, auf BSD Unix basierende Firewall-Distribution
[pfSense](https://www.pfsense.org/) hat angekündigt, [ihr webbasiertes GUI von PHP nach Go zu
migrieren](https://www.netgate.com/blog/pfsense-plus-pfsense-ce-dev-insights-direction.html).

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
