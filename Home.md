# Die Programmiersprache Go

Go (golang) ist eine relativ junge Programmiersprache, deren Entwicklung
maßgeblich von Google getragen wird.
Seit März 2012 steht Go in Version 1 als freie Software mit einem
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat) zur Verfügung.

Go tst eine imperative und modulare Programmiersprache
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

08.09.2022 - [Die Ergebnisse der Go Entwicklerbefragung 2021 sind
da.](https://go.dev/blog/survey2022-q2-results)
Ein wichtiges Resultat ist. dass Generics gut angenommen werden, während
Fuzzying und Go Workspaces eher wenig genutzt werden. Die weiteren Ergebnisse
entsprechend weitgehend denen der Vorjahre.

07.09.2022 - Ein [Artikel auf Heise online](https://heise.de/-7255474) erläutert
die Aktivitäten zum [Schwachstellenmanagement für Go](https://go.dev/blog/vuln).

06.09.2022 - Die Updates Go 1.19.1 und 1.18.6 wurden freigegeben.
Die Sicherheitslücken betreffen einen potenziellen DoS Angriff gegen HTTP/2
sowie einen kleinen Fehler in der Funktion TrimPath() im Package net/url.

01.09.2022 - Am kommenden Dienstag (6.9.) soll Go 1.19.1 und 1.18.6 veröffentlicht
werden und bisher unbekannte Sicherheitsprobleme in der Standard Library beheben.

26.08.2022 - Nach der erfolgreichen Einführung von Generics diskutiert die Go
Entwickler-Community über ein
[Standard-Interface für Iteration](https://github.com/golang/go/discussions/54245).

26.08.2022 - [Easy Memory-Saving Tricks in Go](https://www.ribice.ba/golang-memory-savings/)
gibt leicht umzusetzende Tipps zur Einsparung von Speicher.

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
