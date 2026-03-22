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

22.03.2026 - [Kubara](https://github.com/kubara-io/kubara) ist ein freies
(Apache 2 Lizenz) CLI Tool zum Aufsetzen und Verwalten einer Kubernetes-Umgebung
und passendem GitOps Workflow.

28.02.2026 - Am kommenden Donnerstag (5. März) wird es wieder ein Sicherheitsupdate
für Go geben: Go 1.26.1 und 1.25.8 beheben die Schwachstellen
[CVE-2026-27137](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27137), 
[CVE-2026-27138](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27138), 
[CVE-2026-25679](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-25679) und 
[CVE-2026-27142](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27142).

14.01.2026 - Auf den [Chemnitzer Linuxtagen](https://chemnitzer.linux-tage.de/2026/)
am 28./29. März gibt es den Vortrag
[Easy Going: Programmierung mit Go](https://chemnitzer.linux-tage.de/2026/de/programm/beitrag/185).

11.02.2026 - Heute wurde [Go 1.26.0 freigegeben](https://go.dev/blog/go1.26).
Zu den Neuerungen gehören zwei Sprachänderungen:
Anonyme Objekte können mit `new()` nicht mehr nur erzeugt, sondern auch direkt
initialisiert werden, und bei generischen Typen können die Typparameter sich
selber referenzieren. Eine Übersicht über alle Änderungen geben die
[Release Notes](https://go.dev/doc/go1.26).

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
