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

04.05.2026 - Am kommenden Donnerstag (7.5.) sollen Go 1.26.3 und 1.15.10
freigegeben werden. Darin sind die Sicherheitsprobleme
[CVE-2026-39836](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-39836) und
[CVE-2026-42501](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-42501)
behoben.

24.04.2026 - [lfk](https://github.com/janosmiko/lfk) ist ein freies (Apache 2
Lizenz) TUI Tool zum Management von Kubernetes-Ressourcen in Go.
Wie k9s erlaubt lfk eine Navigation durch die Kubernetes-Objekte.
Die Hierarchieebenen sind in drei Spalten angeordnet, was bei hinreichend
großem Terminal eine sehr übersichtliche Darstellung ermöglicht.

24.04.2026 - CLI Programme in Go werden meist statisch mit den benötigten
Libraries und der Go-Runtime gebaut und sind dementsprechend groß.
[Go Busybox](https://github.com/u-root/gobusybox) kann mehrere CLI Programme
in ein gemeinsames Binary packen und dadurch Platz sparen.

11.04.2026 - [sops](https://github.com/getsops/sops) ist ein freies Tool (MPLv2)
zur verschlüsselten Speicherung und dem sicheren Austausch von Informationen.

06.04.2026 - [Vinkuja](https://vikunja.io/) ist ein webbasiertes Tool zur
Aufgabenverwaltung in Go.

06.04.2026 - Das Go-Team diskutiert über den Vorschlag,
[UUID als eigenen Datentyp in die Standardbibliothek
aufzunehmen](https://github.com/golang/go/issues/62026#issuecomment-4041188661).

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
