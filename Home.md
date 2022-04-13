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

13.04.2022 - Die neuen Go-Versionen 1.18.1 und 1.17.9 beheben [drei potenziell
sicherheitskritische Fehler](https://go.dev/doc/devel/release#go1.18.minor)
in den Bibliotheken `encoding/pem`, `crypto/elliptic` und `crypto/x509`.

25.03.2022 - Laut des [2022 State of Software Engineers](https://hired.com/2022-state-of-software-engineers/)
des Karriereportals Hired sind Go-Kenntnisse die am meisten von Arbeitgebern gesuchten Skills; unter
den Entwicklern steht Go dagegen nur auf Platz sechs der beliebtesten Sprachen. Die Ergebnisse beziehen
sich auf den englischsprachigen Raum.

15.03.2022 - Ab sofort steht **Go 1.18** zum Download bereit. Die [Release Notes](https://go.dev/doc/go1.18)
informieren über die Neuerungen. Mit der Einführung von **Generics** gibt es die größte Sprachänderung in
den neun Jahren seit Go 1.0. Daneben wurde die Toolchain um Support für Fuzzying erweitert und
die registerbasieren Calling Conventions von Go 1.17 auf andere CPU-Architekturen als AMD64 ausgedehnt.
Bei den Go Modules gibt es weitere kleinere Verbesserungen.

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
