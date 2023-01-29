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

29.01.2023 - Ein [Artikel auf
Golem](https://www.golem.de/news/programmiersprache-das-aendert-sich-in-go-1-20-2301-171447.html)
beschreibt die Änderungen von Go 1.20, das im Februar veröffentlicht werden soll.

24.01.2023 - Das Go Team ruft zur
[Teilnahme an der Go Entwicklerbefragung 2023](https://go.dev/blog/survey2023-q1)
auf, was noch bis zum 8. Februar möglich ist. Die Ergebnisse sollen im März
verfügbar sein.

23.01.2023 - In einem
[Paper](https://media.defense.gov/2022/Nov/10/2003112742/-1/-1/0/CSI_SOFTWARE_MEMORY_SAFETY.PDF)
fordert die NSA dazu auf, nur noch speichersichere Programmiersprachen einzusetzen.
Dabei werden explizit  C#, Go, Java, Ruby, Rust und Swift genannt, als Negativbeispiele
sind C und C++ aufgeführt.

18.01.2023 - Anlässlich der JetBrains Entwicklerbefragung analysiert das GoLand Blog den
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
