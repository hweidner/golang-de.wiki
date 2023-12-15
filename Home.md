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

15.12.2023 - Das Tool [Deadcode](https://go.dev/blog/deadcode) findet
unerreichbare Codeteile in Go-Quelltexten.

14.12.2023 - Am kommenden Montag (18.12.) soll eine neue Version des Package
[golang.org/x/crypto/ssh](https://pkg.go.dev/golang.org/x/crypto/ssh)
veröffentlicht werden, um die (wie immer bisher nicht näher beschriebene)
Sicherheitslücke
[CVE-2023-48795](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-48795)
zu beheben. Packages unterhalb von golang.org/x gehören nicht zum Lieferumfang
der Go Kerndistribution und unterliegen nicht deren Versionsnummerierung und
Releasezyklus, sind aber Projektbestandteil und vom
[Go Security Process](https://go.dev/doc/security/policy)
abgedeckt.

13.12.2023 - Fehler in der Speicherverwaltung sind die häufigsten Ursachen von
Sicherheitsproblemen. Sicherheitsbehörden in den USA fordern deshalb nun den
[Umstieg auf speichersichere Sprachen](https://heise.de/-9573379) wie Go, Rust
oder Swift.

01.12.2023 - Am kommenden Dienstag (05.12.2023) soll wieder ein Security Update
in Form der Go Versionen 1.21.5 und 1.20.12 erscheinen.
Darin wird die (wie immer bisher dahin nicht näher benannte) Schwachstelle
[CVE-2023-39326](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-39326)
behoben sein. Die kleine CVE-Nummer deutet darauf hin, dass das Problem schon seit
längerer Zeit bekannt ist.

25.11.2023 - Anlässlich des 14. Jahrestages der ersten Open Source Veröffentlichung
von Go blickt Russ Cox vom Go Team bei Google auf die [Ereignisse des letzten Jahres
und die beiden letzten Releases 1.21 und 1.20](https://go.dev/blog/14years) zurück.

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
