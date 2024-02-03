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

03.02.2024 - [RIP](https://github.com/dolanor/rip) vereinfacht das Schreiben von
RESTful APIs und erspart das Ausformulieren von Boilerplate-Code.

06.01.2024 - [Gotenberg](https://github.com/gotenberg/gotenberg) ist ein in Go
geschriebener API-Server zum Konvertieren verschiedenster Dokumentenformate nach
PDF. Die Anwendung ist vollständig stateless und kann somit je nach Bedarf beliebig
horizontal skaliert werden.

01.01.2024 - Das [Programm des Go Developer Room](https://fosdem.org/2024/schedule/track/go/)
auf der [FOSDEM 2024](https://fosdem.org/2024/) ist online.

20.12.2023 - Heute wurde ein erster Release Candidate von Go 1.22 veröffentlicht.
Die Neuerungen werden nach und nach in den
[vorläufigen Release Notes](https://tip.golang.org/doc/go1.22) dokumentiert.

19.12.2023 - [SCC](https://github.com/boyter/scc) ist ein in Go geschriebenes
Werkzeug zum Ermitteln der Codegröße eines Projektes.
Neben der Anzahl an Codezeilen werden
auch die Code-Komplexität und der "Wert" des Projektes nach der
[COCOMO](https://de.wikipedia.org/wiki/COCOMO) Methode berechnet.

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
