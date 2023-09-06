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

06.09.2023 - Heute sollen Go 1.21.1 und 1.20.8 veröffentlicht werden. Die Releases
beheben die Sicherheitslücken, die (später) in
[CVE-2023-39318](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-39318),
[CVE-2023-39319](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-39319) und
[CVE-2023-39320](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-39320)
dokumentiert werden.

01.09.2023 - Im [IEEE Top Programming Languages 2023
Ranking](https://spectrum.ieee.org/the-top-programming-languages-2023)
belegt Go den achten Platz. Das Ranking bewertet Programmiersprachen nach
verschiedenen Kriterien wie Verbreitung, Erwähnung in den Medien und
Stellenangeboten.

25.08.2023 - Die Infrastructure-as-Code Plattform Terraform gehörte zeitweise zu
den Vorzeigeprojekten, die in Go geschrieben sind. Nach dem kurzfristigen
[Lizenzwechsel](https://heise.de/-9243497) weg von Open Source
wurde nun ein Fork [OpenTF](https://opentf.org/announcement)
angekündigt, der auf der letzten Open Source (MPLv2) Version beruht.

15.08.2023 - Eine [Diskussion auf GitHub](https://github.com/golang/go/issues/61372)
hat den Vorschlag von Russ Cox zur Einführung einer neuen, vordefinieren Konstante
`zero` angenommen. `zero` soll für den Defaultwert (zero value) einer Variablen
stehen und genau dann nutzbar sein, wenn es keinen expliziten Defaultwert wie
`0`, `0.0`, `""` oder `nil` gibt. Das schließt insbesondere generische Typparameter
mit dem Contraint `any` ein.

14.08.2023 - In einem [Beitrag im Go-Blog](https://go.dev/blog/compat) erläutert
Go-Teammitglied Russ Cox seine Erfahrungen mit dem
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat), wie API-Änderungen
abwärtskompatibel eingeführt werden und warum es keinen kompletten Neuanfang in
Form eines Go 2 geben wird.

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
