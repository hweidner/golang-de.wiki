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

13.08.2025 - Heute Nacht wurde [Go 1.25.0 veröffentlicht](https://go.dev/blog/go1.25).

02.08.2025 - Microsoft pflegt seit einiger Zeit einen eigenen Build von Go.
Dieser unterscheidet sich in einigen Details von offiziellen Builds. Jetzt
verwendet er per Default die
[Kryptographie-Funktionen des Betriebssystems](https://devblogs.microsoft.com/go/microsoft-go-defaults-to-system-crypto/)
anstelle der von Go mitgelieferten `crypto` Libraries.

01.08.2025 - Am kommenden Mittwoch (6. August) sollen Go 1.24.6 und 1.23.12
veröffentlicht werden und einen Fix für das unter
[CVE-2025-47907](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-47907)
beschriebene Sicherheitsproblem beinhalten.
Außerdem wird es einen weiteren Release Candidate Go 1.25RC3 geben.
Das fertige Go 1.25.0 soll noch im August erscheinen.

26.07.2025 - Das Identity Management System Keycloak gilt als leistungsfähig,
aber komplex und ressourcenintensiv. Mit dem (teilweise) in Go geschriebenen
[Authentik](https://github.com/goauthentik/authentik) gibt es eine schlanke
Alternative mit geringerer Einstiegshürde. Ähnliches gilt für
[Authelia](https://github.com/authelia/authelia), das speziell für Reverse
Proxies zur Abicherung von Web-Applikationen gedacht ist.

01.07.2025 - Am 16. und 17. August 2025 findet in St. Augustin die
[FrOSCon](https://froscon.org/) statt. Das
[Programm](https://programm.froscon.org/) beinhaltet mit
[OpenCloud: Unsere Learnings für eine einfache, stabile Filecloud](https://programm.froscon.org/2025/events/3287.html),
[Incus - The Poweful system container and virtual machine manager](https://programm.froscon.org/2025/events/3286.html),
[Open Source overlay network](https://programm.froscon.org/2025/events/3240.html),
[Bootable containers](https://programm.froscon.org/2025/events/3245.html),
[Föderiertes Forgejo](https://programm.froscon.org/2025/events/3275.html),
[Immutable Turtles All the Way Down](https://programm.froscon.org/2025/events/3330.html),
[Develop Secure Software - The DevGuard Project](https://programm.froscon.org/2025/events/3322.html) und
[Scale Your Monitoring Solution With the VictoriaMetrics Ecosystem](https://programm.froscon.org/2025/events/3368.html)
zahlreiche Vorträge über Software in Go.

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
