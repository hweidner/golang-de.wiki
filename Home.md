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

11.04.2026 - [sops](https://github.com/getsops/sops) ist ein freies Tool (MPLv2)
zur verschlüsselten Speicherung und dem sicheren Austausch von Informationen.

06.04.2026 - [Vinkuja](https://vikunja.io/) ist ein webbasiertes Tool zur
Afgabenverwaltung in Go.

06.04.2026 - Das Go-Team diskutiert über den Vorschlag,
[UUID als eigenen Datentyp in die Standardbibliothek
aufzunehmen](https://github.com/golang/go/issues/62026#issuecomment-4041188661).

05.04.2026 - Im Rahmen einer Artikelserie über die Interna der Go Runtime wird der
[Scheduler für Goroutinen](https://internals-for-interns.com/posts/go-runtime-scheduler/)
beleuchtet.

04.04.2026 - Content Management Systeme waren lange Zeit eine Domäne von
Skriptsprachen, vor allem PHP. Mit [spurtCMS](https://github.com/spurtcms)
gibt es eine interessante Open Source Alternative in Go.

03.04.2026 - Am kommenden Dienstag (7. April) wird es wieder Security Updates in
Form der Versionen 1.26.2 und 1.25.9 geben. Die betroffenen Sicherheitsschwächen sind
[CVE-2026-32282](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-32282),
[CVE-2026-32289](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-32289),
[CVE-2026-33810](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33810),
[CVE-2026-27144](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27144),
[CVE-2026-27143](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27143),
[CVE-2026-32288](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-32288),
[CVE-2026-32283](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-32283) und
[CVE-2026-27140](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27140).

26.03.2026 - Canonical hat den
[MicroCloud Cluster Manager](https://github.com/canonical/microcloud-cluster-manager)
in einem [Blogartikel](https://ubuntu.com//blog/introducing-microcloud-cluster-manager)
vorgestellt. Dabei handelt es sich um eine zentrale Verwaltungssoftware für Instanzen
der [MicroCloud](https://canonical.com/microcloud).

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
