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

14.09.2024 - Wie jedes Jahr bittet das Go Team die Nutzer wieder um die Teilnahme an der
jährlichen [Go Entwicklerbefragung](https://go.dev/blog/survey2024-h2).

30.08.2024 - Am kommenden Donnerstag (5. September) sollen die neuen Go-Versionen 1.23.1
und 1.22.7 veröffentlicht werden. Darin werden Sicherheitsprobleme zu den Advisories
[CVE-2024-34155](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-34155),
[CVE-2024-34156](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-34156) und
[CVE-2024-34158](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-34158) behoben.

27.08.2024 - Im aktuellen
[IEEE Programmiersprachen-Ranking](https://spectrum.ieee.org/top-programming-languages-2024)
belegt Go in den Kategorien "Spectrum", "Trending" und "Jobs" die Plätze 8, 7 und 14.
Die Bewertungen setzen sich aus mehreren, jeweils unterschiedlich gewichteten Kriterien
zusammen und sollen die Verbreitung, Beliebtheit und Nachfrage auf dem Arbeitsmarkt
widerspiegeln.

22.08.2024 - Ein [Beitrag im Go Blog](https://go.dev/blog/range-functions)
erklärt die Nutzung von Iteratoren, einem neuen Feature in Go 1.23.

13.08.2024 - Heute wurde Go 1.23 veröffentlicht. Die [Release Notes](https://go.dev/doc/go1.23)
informieren über die Neuerungen, deren wichtigste wahrscheinlich die Unterstützung von
Iteratoren ist. Weitere Informationen gibt es im [Go Blog](https://go.dev/blog/go1.23)
und bei [Heise](https://heise.de/-9834099).

02.08.2024 - In einer
[E-Mail an die Liste golang-dev](https://groups.google.com/g/golang-dev/c/0OqBkS2RzWw)
hat Russ Cox nach 12 Jahren seinen Abschied als Leiter des Go-Projektes und des
Go-Teams bei Google bekannt gegeben. Seine Aufgaben übernimmt Austin Clemens,
bisher Leiter des Go Core Teams, in dem die Kernbestandteile Compiler, Runtime,
Toolchain und Standard Library entwickelt werden, für die der sechsmonatige
Releasezyklus gilt. Neuer Leiter des Core Teams wird Cherry Mui.
Russ Cox wird sich vemehrt in das Projekt [Oscar](https://go.dev/s/oscar) einbringen,
ein KI-gestütztes Assistenzsystem für die Open Source Entwicklung.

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
