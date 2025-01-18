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

19.01.2025 - Der zweite Teil der Serie
[What To Expect From Go 1.24](https://golangnugget.com/p/what-to-expect-from-go-1-24-part-2-finializer-and-weak-pointers)
beshäftigt sich mit zwei Neuerungen in der Standard Library: runtime.AddCleanup()
als Alternative zum Finalizer für Go Objekte und Weak Pointer für Objekte, die vom
Garbage Collector weggeräumt werden können.

19.01.2025 - [Karmada](https://karmada.io/) ist ein Open Source (Apache 2.0 Lizenz)
Tool zur Verteilung von Anwendungen auf mehrere Kubernetes Cluster.

19.01.2025 - In der Januar-Ausgabe des [Tiobe-Index](https://www.tiobe.com/tiobe-index/)
behält Go seinen stabilen siebten Platz. Programmiersprache des Jahres 2024 ist Python
mit über 9% Wachsum gegenüber dem Januar 2024, mit 1,24% belegt Go hier den vierten Platz.

16.01.2025 - Heute wurden Go 1.23.5 und 1.22.11 freigegeben. Diese enthalten
Fixes zu den beiden Sicherheitsproblemen
[CVE-2024-45341](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-45341) und
[CVE-2024-45336](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-45336).
Zudem gibt es einen zweiten Release Candidate für Go 1.24, das Mitte Februar
finalisiert werden soll.

11.01.2025 - [boring](https://github.com/alebeck/boring) ist ein in Go geschriebenes
Management-Tool für SSH Tunnels.

09.01.2025 - Am kommenden Montag (13.1.) soll es ein Security Update für das
Package [github.com/golang/glog](github.com/golang/glog), einer Logging Library,
geben, in dem die Sicherheitsschwäche
[CVE-2024-45339](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-45339)
behoben wird.

30.12.2024 - Zum [Go Devroom](https://fosdem.org/2025/schedule/track/go/)
auf der [FOSDEM 2025](https://fosdem.org/2025/) wurde das Vortragsprogramm
bekannt gegeben.

30.12.2024 - Im Februar soll Go 1.24 veröffentlicht werden. Eine
[Präsentation](https://docs.google.com/presentation/d/1jvc0RzrshOOjkeEnsyea2jwjs_zVOcyETG558pqPOK0/edit#slide=id.g550f852d27_228_0)
gibt eine Übersicht über die neuen Features und Änderungen. Ein
[Blogbeitrag](https://golangnugget.com/p/what-to-expect-from-go-1-24-part-1)
beschreibt die Hintergründe zu Type Aliases und Tool-Abhängigkeiten,
weitere Teile sollen folgen.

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
