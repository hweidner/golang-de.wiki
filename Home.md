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

02.11.2023 - Am kommenden Dienstag (07.11.23) sollen die Go Versionen 1.21.4
und 1.20.11 veröffentlicht werden. Darin werden die (wie immer bisher noch
nicht näher benannten) Schwachstellen
[CVE-2023-45283](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-45283) und
[CVE-2023-45284](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-45284)
behoben sein.

30.10.2023 - Ein [Blogbeitrag](https://dev.to/eminetto/new-in-go-121-toolchains-5gn0)
erläutert das in Go 1.21 neu hinzugekommene Feature "Toolchains".

30.10.2023 - In einem [Blogartikel](https://research.swtch.com/nih) beleutet Russ
Cox, einer der aktivsten Entwickler des Go-Compilers, die Möglichkeit, eine Backdoor
in den Go-Compiler einzubauen, die anschließend im Quelltext nicht nachvollziehbar
ist, beim Compilieren des Go-Compilers mit sich selbst aber erhalten bleibt.
Die Technik basiert auf einem 40 Jahre alten
[Vortrag](https://dl.acm.org/doi/pdf/10.1145/358198.358210)
von Ken Thompson anlässlich der Verleihung des Turing Award.

05.10.2023 - Unmittelbar nach dem gestrigen Release wurde ein weiteres Security
Update angekündigt: die Go Versionen 1.21.3 und 1.20.10 sollen die später in
[CVE-2023-39325](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-39325)
beschriebene Schwachstelle beheben.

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
