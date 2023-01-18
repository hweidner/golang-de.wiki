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

18.01.2023 - Anläßlich der JetBrains Entwicklerbefragung analysiert das GoLand Blog den
[aktuellen Stand](https://blog.jetbrains.com/go/2023/01/17/what-s-new-in-go-the-developer-ecosystem-report-2022/)
der Sprache Go.

18.01.2023 - Laut der [JetBrains Entwicklerbefragung](https://www.jetbrains.com/lp/devecosystem-2022/)
von 2022 ist Go nach künstlicher Intelligenz, Rust und dem Javascript-Ökosystem die
vielversprechndste Technologie für Softwareentwickler.

13.01.2023 - Eines der bekanntesten 3rd-party Packages für die Entwicklung webbasierter
Anwendungen ist das [Gorilla Toolkit](https://www.gorillatoolkit.org/).
Mangels Manpower wurde es seit einiger Zeit nicht mehr weiter entwickelt.
Da sich kein neuer Maintainer gefunden hat, wurden Ende 2022 die entsprechenden
[Repositories auf Github](https://github.com/gorilla) nun in den Archivmodus versetzt.

13.01.2023 - Seit heute gibt es einen dritten Release Candidate für Go 1.20.
Das Release soll planmäßig im Februar ferig sein.

11.01.2023 - In der Januar-Ausgabe des [Tiobe-Index](https://www.tiobe.com/tiobe-index/)
wird C++ zur Programmiersprache des Jahres 2022 gekürt. Go belegt einen respektablen
zwölften Platz, steigt aber gegenüber Januar 2022 nur um einen Platz.

10.01.2023 - Heute wurden Go 1.19.5 und 1.18.10 veröffentlicht. Die Releases beheben
eine Reihe kleinerer Fehler in allen Subsystemen.

10.01.2023 - In einem [Blogposting](https://sourcehut.org/blog/2023-01-09-gomodulemirror/)
kündigt der Open-Source-Hoster Sourcehut an, künftig Zugriffe des
[Go Module Mirror](https://proxy.golang.org/) zu sperren. Grund sei der exorbitante
Traffic, den der Mirror erzeugt. Um weiterhin Module von SourceHut zu laden, muss
`git.sr.ht` in die GOPRIVATE Environment-Variable aufgenommen werden.

18.12.2022 - Das Programm des [Go Developer Room](https://fosdem.org/2023/schedule/track/go/)
auf der [FOSDEM 2023](https://fosdem.org/2023/) ist online. Der Track findet am Samstag 4.
Februar 2023 von 10:30 bis 19:00 Uhr statt.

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
