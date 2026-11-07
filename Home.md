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

07.11.2026 - [Node64](https://github.com/ipv64net/node64) ist ein freies
(Apache 2 Lizenz), in Go geschriebenes Dashboard für das Heimnetz. Es bietet
DNS mit Adblocker, ReverseProxy und Monitoring eigener Dienste. Die optionale
Kopplung mit dem DynDNS Provider IPv64 ermöglicht externes Monitoring, VPN
Tunnels und einen verteilten Honeypot.

06.11.2026 - Es sind wieder Security Updates in Form von Go 1.27.4 und
1.16.11 angekündigt, die am kommenden Dienstag (10.11.) erscheinen sollen
und zwölf CVEs behandeln.

25.10.2026 - Nächsten Dienstag (27.10.) wird es ein Update für das Go-Modul
[golang.org/x/net](https://pkg.go.dev/golang.org/x/net) geben,
bei dem im Package golang.org/x/net/html das Sicherheitsproblem
[CVE-2026-97045](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97045)
behoben wird. Die Module und Packages unter golang.org/x gehören nicht zum
Kern von Go, der dem
[sechsmonatigen Veröffentlichungszyklus](https://go.dev/wiki/Go-Release-Cycle)
und dem
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat) unterliegt,
sind aber offizielle Ressourcen des Go Projektes, für die der
[Go Sicherheitsprozess](https://go.dev/doc/security/policy) gilt.

20.10.2026 - Heute wurden ohne vorherige Ankündigung Go 1.27.3 und 1.26.10
freigegeben. Die
[einzige Änderung](https://github.com/golang/go/issues?q=milestone%3AGo1.27.3+label%3ACherryPickApproved)
ist die Einführung einer Blockliste mit acht [offenbar komprommittierten
Intermediate-Zertifikaten](https://www.golem.de/news/web-zertifikate-kompromittierte-schluessel-gefaehrden-tls-verbindungen-2610-214314.html),
die von der x509 Zertifikatskettenvalidierung ausgeschlossen werden.
([Artikel bei Heise](https://heise.de/-11494412))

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
