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

08.04.2025 - Der Artikel
[Cutting 70% of Infra Costs with Go: A benchmark between Go, NextJS, Java and GraalVM](https://medium.com/@lucas01/insights-and-optimizations-from-benchmarking-frameworks-a089bf44320)
vergleicht die Performance mehrerer Web-Frameworks in Javascript, Java und Go
bezüglich CPU-Auslastung, Memory-Verbrauch und Antwortzeiten. Klarer Sieger
ist Go mit dem [Chi Framework](https://github.com/go-chi/chi).

08.04.2025 - Ein
[Blogartikel](https://hewi.blog/a-backend-engineer-lost-in-the-devops-world-making-a-kubernetes-operator-with-go)
erklärt das Schreiben eines Kubernetes Operators in Go.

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
