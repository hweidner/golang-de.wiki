# Die Programmiersprache Go

Go (golang) ist eine neue Programmiersprache, deren Entwicklung
maßgeblich von Google getragen wird. Die Sprache ist imperativ und
modular, mit Anleihen aus der Objektorientierung und funktionalen
Sprachen. In die Entwicklung flossen Erfahrungen mit zahlreichen
Sprachen ein, darunter C, C++, Java, Perl, Python und Algol.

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

27.01.2022 - Das Go-Team hat einen
[Hinweis veröffentlicht](https://groups.google.com/g/golang-announce/c/NCaUuUkdUIk),
wonach morgen viele von LetsEncrypt erteilte Zertifikate widerrufen werden, für
deren Verifikation die Methode TLS-ALPN-01 verwendet wurde, und gibt Hinweise,
wie diese vorzeitig neu ausgestellt werden können. Das Problem
[betrifft insgesamt nur ca. 1% der aktuell genutzten
Zertifikate](https://www.bleepingcomputer.com/news/security/lets-encrypt-is-revoking-lots-of-ssl-certificates-in-two-days/),
aber überdurchschnittlich viele in Go-Software, da TLS-ALPN-01 die standardmäßig
vom Package [golang.org/x/crypto/acme/autocert](https://golang.org/x/crypto/acme/autocert)
genutzte Methode ist.

20.01.2022 - Das Programm der [FOSDEM'22](https://fosdem.org/2022/) und des
[Go Developer Rooms](https://fosdem.org/2022/schedule/track/go/) ist jetzt
online. Es gibt acht Fachvorträge, darunter traditionell "The State of Go"
über die Neuerungen der letzten und der nächsten Go-Version.

16.01.2022 - Zur Vorbereitung auf Go 1.18, dessen Veröffentlichung im Februar
geplant ist, gibt es im Go Blog bereits
[zwei neue Tutorials](https://go.dev/blog/tutorials-go1.18) zu den beiden
neuen Features: Generics und Fuzzing.

12.01.2022 - Das Open Source Framework für Experimente zur Chaos-Theorie
[LitmusChaos](https://docs.litmuschaos.io/) hat bei der CNCF den
[Inkubator-Status erhalten](https://www.cncf.io/blog/2022/01/11/litmuschaos-becomes-a-cncf-incubating-project/).
Das Framework ist in Go geschrieben, Schnittstellen zum Bereitstellen
eigener Experimente gibt es in Go und Python.

14.12.2021 - Seite heute gibt es eine erste 
[Betaversion von Go 1.18](https://tip.golang.org/doc/go1.18).
Wichtigste Änderung gegenüber 1.17 ist die Einführung von Generics.
Daneben gibt es viele kleinere Verbesserungen in Compiler, Runtime,
Standardbibliothek und Runtime. Go 1.18 soll im Februar veröffentlicht
werden.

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
