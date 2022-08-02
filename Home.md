# Die Programmiersprache Go

Go (golang) ist eine relativ junge Programmiersprache, deren Entwicklung
maßgeblich von Google getragen wird.
Seit März 2012 steht Go in Version 1 als freie Software mit einem
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat) zur Verfügung.

Go tst eine imperative und modulare Programmiersprache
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

02.08.2022 -  [Go 1.19 ist da.](https://go.dev/blog/go1.19) Nachdem sich Go 1.18
wegen releasekritischer Fehler um fast einen Monat verzögerte, folgt man mit Go 1.19
wieder dem geplanten Zyklus. Dieser sieht zwei Minor-Versionen im Jahr vor, die im
Februar und im August veröffentlicht werden. In Go 1.19 werden Generics nochmal
beschleunigt, außerdem gibt es Verbesserungen bei der automatischen Dokumentationserstellung
mit `go doc`, ein überarbeitetes Go Memory Model, Soft Memory Limits und viele
weitere Detailverbesserungen.

02.08.2022 - Heute wurden Go 1.18.5 und 1.17.13 veröffentlicht. Die Releases beheben
ein kleineres Sicherheitsproblem in den Packages encoding/gob und math/big, das im
CVE-2022-32189 beschrieben ist.

13.07.2022 - Zu den Neuerungen von Go 1.19 gehören auch zwei wichtige Dokumentationen:
Das [Go Memory Model](https://tip.golang.org/ref/mem) wurde überarbeitet und ist jetzt
besser mit denen von anderen Programmiersprachen vergleichbar.
Der [Go Garbage Collector Guide](https://tip.golang.org/doc/gc-guide) beschreibt
ausführlich die Arbeitsweise des Garbage Collectors und gibt Tipps zur Optimierung
der GC und Vermeidung von Memory Allocations.

04.07.2022 - Dem in Go geschriebenen verteilten Storagesystem
[CubeFS](https://github.com/cubeFS/cubefs) wurde der
[Incubator-Status](https://www.cncf.io/blog/2022/07/03/cubefs-accepted-as-a-cncf-incubating-project/)
der Cloud Native Computing Foundation verliehen.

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
