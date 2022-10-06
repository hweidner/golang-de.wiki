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

06.10.2022 - Die [Go Security Policy](https://go.dev/security/policy) gilt nicht nur für den
offiziellen Go Lieferumfang (Compiler, Runtime, Toolchain und Standard-Library),
sondern auch für die experimentellen Packages unterhalb von
[golang.org/x](https://pkg.go.dev/golang.org/x),
die nicht dem halbjährlichen Releasezyklus und dem
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat) unterliegen.
Am kommenden Dienstag soll ein Fix für ein Sicherheitsproblem im Package
[golang.org/x/text/language](https://pkg.go.dev/golang.org/x/text/language)
veröffentlicht werden.

04.10.2022 - Die neuen
[Go-Versionen 1.19.2 und 1.18.7](https://go.dev/doc/devel/release#go1.19.2)
enthalten neben kleineren Korrekturen auch Fixes für drei Sicherheitsprobleme
in den Packages `archive/tar`, `net/http/httputil` und `regexp`.

30.09.2022 - Am kommenden Dienstag (4. Oktober) sollen die neuen Go Versionen
1.19.2 und 1.18.7 veröffentlicht werden. Darin werden bislang nicht näher benannte
Sicherheitsprobleme in der Standard Library beseitigt.

29.09.2022 - Das Go-Team blickt zurück auf die
[Verbesserungen an der der Go Runtime](https://go.dev/blog/go119runtime) in den
letzten vier Jahren und erklärt das neue Soft Memory Limit.

26.09.2022 - Der Artikel
[Statically compiling Go programs](https://www.arp242.net/static-go.html) gibt
einen Überblick über das Erzeugen statisch und dynamisch gelinkter Go-Programme
und beschreibt, inwieweit man das selber beeinflussen kann.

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
