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

25.05.2024 - Mit Go alte Software recyclen:
[cpmulator](https://github.com/skx/cpmulator) ist ein Emulator für das
Betriebssystem CP/M auf Basis des Z80 Prozessors, mit dem Anwendungsprogramme
und Spiele ausgeführt werden können.

24.05.2024 - Der Feature Freeze für Go 1.23 hat begonnen, die neue Version soll
planmäßig im August 2024 veröffentlicht werden.
Die [Draft Release Notes](https://tip.golang.org/doc/go1.23) geben einen ersten
Überblick über die Neuerungen. Dazu gehört das neue Package
[`iter`](https://pkg.go.dev/iter@master), das Interatoren in Go einführt.

20.05.2024 - Mit dem Release von Go 1.20 wurden Anfang 2023 die Profile
Guided Optimizations (PGO) eingehührt. In einem
[Blogbeitrag](https://blog.cloudflare.com/reclaiming-cpu-for-free-with-pgo)
berichtet Cloudflare von den dadurch gewonnenen substanziellen Einsparungen
an CPU Leistung.

18.05.2024 - Auch PHP-Entwickler profitieren von Go: Der in Go geschriebene
PHP Application Server [FrankenPHP](https://frankenphp.dev/) bietet
[hohe Performance und moderne Features](https://heise.de/-9570404) und
[unterstützt nun auch das beliebte PHP Framework
Laravel](https://laravel-news.com/frankenphp-octane-out-of-beta).

11.05.2024 - [Lego](https://github.com/go-acme/lego) ist ein in Go geschriebener
Client und eine Library für das Anfordern von LetsEncrypt Zertifikaten. Für die
DNS-basierten Challenges, die man z.B. zum Ausstellen von Wildcard-Zertifikaten
benötigt, unterstützt Lego eine Vielzahl von DNS-Providern.

11.05.2024 - Die Diskussionen um Rust als Alternative zu Go hält seit
Jahren an. Mit [Borgo](https://github.com/borgo-lang/borgo) gibt es nun eine
neue Sprache, die die Einfachheit von Go mit den syntaktischen Möglichkeiten
von Rust kombinieren soll. Der Compiler ist ein Transpiler nach Go.

09.05.2024 - [go-libyear](https://github.com/nieomylnieja/go-libyear) ist ein Tool,
das den [Alterungszustand](https://libyear.com/) eines Go-Moduls berechnet.
Es ermittelt bei den direkten Abhängigkeiten, wie weit die aktuelle von der in der 
`go.mod` referenzierten Version auseinanderliegen, und summiert die Differenzen
(in Jahren) auf.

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
