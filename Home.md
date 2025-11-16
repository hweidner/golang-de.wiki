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

16.11.2025 - Am nächsten Mittwoch (19.11.) wird es ein Update für das
Package [golang.org/x/crypto/ssh](https://golang.org/x/crypto/ssh) geben.
Darin werden die Sicherheitsprobleme
[CVE-2025-58181](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-58181) und
[CVE-2025-47914](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-47914)
behoben.

08.11.2025 - Zu den ältesten Vorzeige-Anwendungen in Go gehört der von Google
initiierte und bei Youtube verwendete Datenbank-Proxy
[Vitess](https://vitess.io/).
Er ist mittlerweile ein Projekt der Cloud Native Foundation und wurde gestern
in der neuen Major-Version 23
[veröffentlicht](https://www.cncf.io/blog/2025/11/04/announcing-vitess-23-0-0/).

06.11.2025 - Gestern wurden Go 1.25.4 und 1.24.10
[freigegeben](https://go.dev/doc/devel/release#go1.25.4). Darin sind kleinere
[Fehler](https://github.com/golang/go/issues?q=milestone%3AGo1.25.4+label%3ACherryPickApproved)
in Compiler, Runtime und Standardbibliothek behoben.

03.11.2025 - [gopass](https://github.com/gopasspw/gopass) ist ein freies
Tool (MIT Lizenz) zur Verwaltung von Passwörtern mit GnuPG Verschlüsselung und
Git-Versionierung.

28.10.2025 - Das wegen seines Lizenzwechsels in Ungnade gefallene IaC Tool
Terraform bekommt Konkurrenz durch
[formae](https://github.com/platform-engineering-labs/formae), das allerdings
ebenfalls unter einer proprietären source-available Lizenz steht.
Eine echte Open Source Alternative ist der Terraform-Fork
[OpenTofu](https://opentofu.org/). Allen dreien ist gemeinsam, dass sie in
Go geschrieben sind.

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
