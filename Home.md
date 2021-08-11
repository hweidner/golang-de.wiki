# Die Programmiersprache Go

Go (golang) ist eine neue Programmiersprache, deren Entwicklung
maßgeblich von Google getragen wird. Die Sprache ist imperativ und
modular, mit Anleihen aus der Objektorientierung und funktionalen
Sprachen. In die Entwicklung flossen Erfahrungen mit zahlreichen
Sprachen ein, darunter C, C++, Java, Perl, Python und Algol.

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

11.08.2021 - Bei der diesjährigen
[Entwicklerbefragung](https://insights.stackoverflow.com/survey/2021)
von Stackoverflow belegt Go hinter Python, Java- und Typescript den vierten Platz in
der Kategorie "Most wanted technologies" sowie den zehnten Platz bei den "Most loved
technologies".

06.08.2021 - Die neuen Go Releases 1.16.7 und 1.15.15 beinhalten neben kleinen Bugfixes
einen Security-relevanten Patch in der Bibliothek net/http/httputil.

13.07.2021 - Heute wurden
[Go 1.16.6 und 1.15.14](https://groups.google.com/g/golang-announce/c/n9FxMelZGAQ)
veröffentlicht. Die Releases beheben ein
[Sicherheitsproblem im Umgang mit TLS-Zertifikaten](https://github.com/golang/go/issues/47143).

30.06.2021 - In seinem Blog [research!rsc](https://research.swtch.com/hwmm) diskutiert
Russ Cox aus dem Go Kernteam die unterschiedlichen Garantien von CPU-Architekturen in
Bezug auf parallele Speicherzugriffe (hardware memory models). Im zweiten Teil soll es
um andere Programmiersprachen, im dritten Teil dann speziell um Go gehen.

24.06.2021 - Das Go Blog kündigt die Einführung des [Go Collective auf
Stackoverflow](https://blog.golang.org/stackoverflow) an. Dabei handelt es sich
um eine Einstiegsseite für Fragen und Antworten zu Go.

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
