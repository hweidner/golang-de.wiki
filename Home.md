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

28.12.2020 - Eine der auffälligsten Neuerungen von Go 1.16 ist das Tool
"go embed" zum Einbetten von Dateien in Go Builds. Ein
[Tutorial](https://golangtutorial.dev/tips/embed-files-in-go/) zeigt, wie
es gemacht wird.

27.12.2020 - Für lange Winterabende: die [Playlist der Gophercon
2020](https://www.youtube.com/playlist?list=PL2ntRZ1ySWBfUint2hCE1JRxRWChloasB)
auf Youtube.

20.12.2020 - Gemäß Ankündigung auf der Seite [godoc.org](https://godoc.org/) wird
diese im Frühjahr 2021 abgeschaltet und alle Zugriffe auf [pkg.go.dev](https://pkg.go.dev/)
umgeleitet. Diese Seite hat jedoch weiterhin konzeptionelle und technische Mängel und ist
kein vollwertiger Ersatz für godoc.org. Als Konsequenz wurde nun die Seite
[godocs.io](https://godocs.io/) ins Leben gerufen, die mit einer Version der godoc.org
Software von kurz vor der Veröffentlichung von pkg.go.dev arbeitet. Ein
[Blogartikel](https://drewdevault.com/2020/12/18/godocs.io.html) erläutert die
Hintergründe.

18.12.2020 - In einem
[Blogartikel](https://mattermost.com/blog/coordinated-disclosure-go-xml-vulnerabilities/)
bei Mattermost wird eine Schwachstelle im XML Handling von Go und geeignete
Gegenmaßnahmen diskutiert. Mattermost ist eine Open Source Teamchat Software,
vergleicbar zu Slack.

18.12.2020 - Es gibt eine erste Betaversion von Go 1.16. Somit sind auch die
[vorläufigen Release Notes zu Go 1.16](https://tip.golang.org/doc/go1.16)
verfügbar.

08.12.2020 - Im Februar 2021 findet die [FOSDEM](https://fosdem.org/) erstmals
als reine Online-Konferenz statt. Für den Go Developer Room gibt es jetzt einen
[Call for Papers](https://github.com/go-devroom/cfp).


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
