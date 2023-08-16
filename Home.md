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

15.08.2023 - Eine [Diskussion auf GitHub](https://github.com/golang/go/issues/61372)
hat den Vorschlag von Russ Cox zur Einführung einer neuen, vordefinieren Konstante
`zero` angenommen. `zero` soll für den Defaultwert (zero value) einer Variablen
stehen und genau dann nutzbar sein, wenn es keinen expliziten Defaultwert wie
`0`, `0.0`, `""` oder `nil` gibt. Das schließt insbesondere generische Typparameter
mit dem Contraint `any` ein.

14.08.2023 - In einem [Beitrag im Go-Blog](https://go.dev/blog/compat) erläutert
Go-Teammitlied Russ Cox seine Erfahrungen mit dem
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat), wie API-Änderungen
abwärtskompatibel eingeführt werden und warum es keinen kompletten Neuanfang in
Form eines Go 2 geben wird.

09.08.2023 - Gestern wurde [Go 1.21.0 freigegeben](https://go.dev/blog/go1.21).
Anders als bei früheren Releases (z.B. Go 1.20) hat ab jetzt auch die "nullte"
Veröffentlichung eine aus drei Zahlen bestehende Versionsnummer.

27.07.2023 - Am kommenden Dienstag (1. August) sollen Go 1.20.7 und 1.19.12
freigegeben werden. Darin sind Sicherheitsprobleme rund um den
[CVE-2023-29409](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-29409)
behoben. Am gleichen Tag sollen auch Fixes für die Packages
[golang.org/x/net/html](https://pkg.go.dev/golang.org/x/net/html) (Schwachstelle 
[CVE-2023-3978](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-3978))
sowie [golang.org/x/image/tiff](https://pkg.go.dev/golang.org/x/image/tiff)
([CVE-2023-29407](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-29407)
und [CVE-2023-29408](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-29408))
erscheinen.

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
