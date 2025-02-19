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

11.02.2025 - Soeben wurde [Go 1.24](https://go.dev/doc/go1.24) freigegeben.
([Pressemeldung von Heise](https://heise.de/-10280985))

31.01.2025 - Der dritte Release Candidate für Go 1.24 soll am kommenden Mittwoch
(5.2.) veröffentlicht werden. Darin wird der sicherheitskritische Fehler
[CVE-2024-45341](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-45341)
behoben, der nur in den ersten beiden Go 1.24 RC Versionen vorhanden ist.

19.01.2025 - Der zweite Teil der Serie
[What To Expect From Go 1.24](https://golangnugget.com/p/what-to-expect-from-go-1-24-part-2-finializer-and-weak-pointers)
beschäftigt sich mit zwei Neuerungen in der Standard Library: runtime.AddCleanup()
als Alternative zum Finalizer für Go Objekte und Weak Pointer für Objekte, die vom
Garbage Collector weggeräumt werden können.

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
