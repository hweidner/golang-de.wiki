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

14.03.2021 - Im Blog von Tailscale beschreibt Brad Fitzpatrick den für
Tailscale geschriebenen
[Datentyp für IP-Adressen](https://tailscale.com/blog/netaddr-new-ip-type-for-go/)
in Go. Das Posting erklärt nicht nur den Zweck und die Vorteile des neuen
Typs, sondern liefert ganz generell eine Checkliste für gutes Design von
Datentypen.

10.03.2021 - Die angekündigten Security Releases Go 1.16.1 und 1.15.9 sind jetzt
verfügbar. Darin sind zwei Probleme in der Standard Library behoben:
`encoding/xml` konnte unter bestimmten Umständen beim Decodieren von XML
Strukturen geraten, `archive/zip` mit einer Panic abstürzen.

05.03.2021 - Am kommenden Mittwoch werden die Go Releases 1.16.1 und 1.15.9
veröffentlicht. Darin sollen bisher nicht benannte sicherheitskritische Fehler
behoben werden.

03.03.2021 - Laut WinFuture ist Go in den letzten vier Jahren zum
[Lieblings-Tools der Malware-Entwickler](https://winfuture.de/news,121508.html)
geworden. Als Gründe werden die gute Portabilität von Go-Code und die Schwierigkeiten
beim Reverse Engineering eines Go-Binaries genannt.

19.02.2021 - Ein Artikel im Go-Blog informiert über die [Weiterentwicklung der
Modulunterstützung](https://blog.golang.org/go116-module-changes) in Go 1.16

16.02.2021 - Heute wurde [Go 1.16 veröffentlicht](https://blog.golang.org/go1.16).
Das Release bietet viele kleine Verbesserungen, aber kaum auffällige Neuerungen.
Die sichtbarste Änderung dürfte `go embed` sein, mit dem sich Dateien in Go
Binaries einbetten lassen.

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
