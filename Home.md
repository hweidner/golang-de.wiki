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

22.11.2020 - Das Ausflösen von Abhängigkeiten mit `go get` sollte theoretisch
Code herunterladen und compilieren, ohne ihn auszuführen. In der Praxis fanden
sich jedoch immer wieder Methoden, um doch etwas auszuführen, und entsprechende
Sicherheitslücken. Ein [Artikel auf
Medium](https://medium.com/tempus-ex/gos-recurring-security-problem-2b5339f19216)
gibt einen Überblick.

12.11.2020 - Das angekündigte [Security Update Go 1.15.5 und
1.14.12](https://groups.google.com/g/golang-announce/c/NpBGTTmKzpM)
wurde veröffentlicht. Es behebt einen sicherheitsrelevanten Fehler in der
Langzahlarithmetik-Bibliothek math/big. Betroffen sind indirekt auch Public Key
Verfahren wie crypto/rsa, crypto/dsa und crypto/ecdsa sowie das
Zertifikatshandling mit crypto/x509.

12.11.2020 - Anlässlich des 11. Geburtstags von Go beleuchtet ein
[Artikel im Go-Blog](https://blog.golang.org/11years) die Neuerungen der letzten
12 Monate. Hauptsächlich geht es um Go modules, aber auch die Arbeiten an Generics
und andere Aktivitäten werden beleuchtet.

10.11.2020 - Am kommenden Donnerstag (12. Nov.) werden zwei neue Go-Versionen 1.15.5
und 1.14.12 veröffentlicht. Darin werden bisher nicht näher genannte Sicherheitsprobleme
beseitigt.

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
