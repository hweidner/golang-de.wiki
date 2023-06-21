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

22.06.2023 - Ein erster Release Candidate für Go 1.21 steht bereit. Go 1.21 soll
planmäßig im August 2023 erscheinen.
Die [vorläufigen Release Notes](https://tip.golang.org/doc/go1.21) geben einen
Vorgeschmack auf die Neuerungen, sind allerdings noch lückenhaft.

21.06.2023 - Das Go-Team
[diskutiert über ein Vorschlag](https://github.com/golang/go/discussions/60751) von
Kernentwickler Russ Cox, das Package [math/rand](https://pkg.go.dev/math/rand) in
inkompatibler Weise zu überarbeiten und unter dem Namen math/rand/v2 der
Standardbibliothek hinzuzufügen. Neben den sachlichen Verbesserungen wäre dies
das erste Package der Standard Library, das in einer neuen Version veröffentlicht
wird; die alte bleibt wegen des [Go 1 Kompatibilitätsversprechens](https://go.dev/doc/go1compat)
weiterhin vorhanden.

06.06.2023 - Die angekündigten Go Releases 1.20.5 und 1.19.10 sind verfügbar.
Die Sicherheitsprobleme betreffen das CGO Subsystem sowie das Verhalten der
Runtime bei setuid/setgid Programmen.

01.06.2023 - Das Go-Team hat die Veröffentlichung von Go 1.20.5 and Go 1.19.10
am kommenden Dienstag (6. Juni) angekündigt. Darin sollen Sicherheitslücken betreffend
der (noch nicht öffentlichen) CVEs
[CVE-2023-29402](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-29402),
[CVE-2023-29403](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-29403),
[CVE-2023-29404](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-29404) und
[CVE-2023-29405](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-29405)
behoben sein.

22.05.2023 - Paypal hat seine eigene in Go geschriebene verteilte Key-Value-Datenbank
[JunoDB](https://github.com/paypal/junodb) als Open Source Software unter der
Apache-2 Lizenz [veröffentlicht](https://heise.de/-9061549). JunoDB kann als Cache DB
vergleichbar zu Redis, aber auch für persistente Datenspeicherung genutzt werden.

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
