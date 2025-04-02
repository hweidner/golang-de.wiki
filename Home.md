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

02.04.2025 - Gestern wurden Go 1.24.2 und 1.23.8 freigegeben. Die Releases
enthalten neben kleinen Fehlerkorrekturen auch einen Security Fix für den
[CVE-2025-22871](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-22871).

25.03.2025 - Am kommenden Donnerstag (27.3.) wird es ein Security Update für
das Package [golang.org/x/net/html](https://golang.org/x/net/html) geben, um
das Sicherheitsproblem
[CVE-2025-22872](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-22872)
zu beseitigen.

22.03.2025 - Hashicorp Vault ist ein verbreitetes Tool zur Verwaltung von
Credentials und PKI Secrets. Wegen der Lizenzänderung wurde der Fork
[OpenBAO](https://openbao.org/) auf Basis der letzten freien Vault-Version
(unter MPL 2 Lizenz) gestartet.

21.03.2025 - In einem
[Blogbeitrag](https://packagemain.tech/p/different-ways-of-working-with-sql)
werden die verschiedenen Möglichkeiten, in Go mit SQL Datenbanken zu arbeiten,
erläutert.

19.03.2025 - Ein
[Erfahrungsbericht](https://medium.com/@utsavmadaan823/how-we-slashed-api-response-times-by-50-with-go-compiler-optimizations-3c2592c2d241)
auf Medium.com beschreibt Optimierungen an einem Web Service durch Tuning von
Go-Compiler und Speichernutzung.

18.03.2025 - Heise [berichtet](https://heise.de/-10312947) und
[kommentiert](https://heise.de/-10317343) den Plan von Microsoft, den
Compiler und Language Server für Typescript von Javascript nach Go zu
portieren und ihn dadurch um Faktor 10 zu beschleunigen.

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
