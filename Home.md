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

28.06.2026 - Beim Compilieren für die AMD64 Architektur erzeugt der Go Compiler
standardmäßig Code für die älteste x86_64 Microarchitektur v1, was sich aber
mit der Environment-Variablen GOAMD64 steuern lässt.. Ein
[Artikel](https://lemire.me/blog/2026/06/06/how-much-do-amd64-microarchitecture-levels-help-in-go/)
beleuchtet die möglichen Performancegewinn bei verschiedenen CPU-intensiven
Aufgaben.

16.06.2026 - Fast alle Frameworks zu GUI Programmierung in Go nutzen CGO
zum Aufruf nativer Grafikprimitive der jeweiligen Plattform,
was plattformübergreifende Entwicklung und Cross Compiling erschwert.
[GoGPU](https://github.com/gogpu) bietet GUI und GPU Computing und kommt
vollständig ohne CGO aus.

14.06.2026 - In etwa zwei Monaten soll Go 1.27 freigegeben werden. Die
[vorläufigen Release Notes](https://tip.golang.org/doc/go1.27) geben eine
Einstimmung auf die zu erwartenden Changes, unter denen sich auch drei
kleinere Sprachänderungen befinden.

05.06.2026 - Diese Woche wurden Go 1.26.4 und 1.25.11 veröffentlicht. Darin
sind Sicherheitsprobleme in den Bibliotheken
[mime](https://pkg.go.dev/mime),
[crypto/x509](https://pkg.go.dev/crypto/x509) und
[net/textproto](https://pkg.go.dev/net/textproto) behoben.

31.05.2026 - [Scorecard](https://github.com/ossf/scorecard) ist ein Tool für
Security Checks von Open Source Projekten.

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
