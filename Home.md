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

28.02.2025 - Am kommenden Dienstag (4.3.) sollen Go 1.24.1 und 1.23.7 sowie
neue Versionen der Packages
[golang.org/x/net/proxy](https://pkg.go.dev/golang.org/x/net/proxy) und
[golang.org/x/net/http/httpproxy](https://pkg.go.dev/golang.org/x/net/http/httpproxy)
erscheinen. Darin wird die Sicherheitslücke
[CVE-2025-22870](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-22870)
behoben.

25.02.2025 - Die Filesharing- und Kollaborationsplattform
[OpenCloud](https://github.com/opencloud-eu) wurde in Version 1.0 unter der
Apache 2 Lizenz veröffentlicht. OpenCloud ist ein Fork von
[ownCloud infinite scale (oCIS)](https://owncloud.dev/ocis/),
einer vollständigen Neuimplementierung von ownCloud in Go auf Basis von
Microservices.

24.02.2025 - IRC ist eine der ältesten Chat-Standards im Internet.
Mit [ErGo](https://github.com/ergochat/ergo) steht ein moderner, in Go
geschriebener Server zur Verfügung.

19.02.2025 - Am nächsten Montag (24.2.) werden neue Versionen der Packages
[golang.org/x/crypto/ssh](https://golang.org/x/crypto/ssh) und
[golang.org/x/uaoth2/jws](https://golang.org/x/uaoth2/jws)
veröffentlicht, in denen die Sicherheitsschwächen
[CVE-2025-22869](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-22869)
respektive
[CVE-2025-22868](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-22868)
beseitigt werden.

15.02.2025 - Der Telemetrie-Anbieter dagger.io
berichtet in seinem Blog von der Migration seiner Web-Frontends auf
[Go und Web Assembly](https://dagger.io/blog/replaced-react-with-go).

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
