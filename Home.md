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

13.04.2024 - [Dolt](https://github.com/dolthub/dolt) ist ein in Go geschriebenes
MySQL-kompatibles Datenbankmanagementsystem. Zudem ermöglicht es das Versionieren
von Tabellen, vergleichbar mit Git.

30.03.2024 - Am kommenden Mittwoch (3.4.) steht die Veröffentlichung von Go
1.22.2 und 1.21.9 an. Damit wird die offensichtlich schon im letzten Jahr
entdeckte, aber bisher unveröffentlichte Sicherheitslücke
[CVE-2023-45288](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-45288)
behoben.

29.03.2024 - Das webbasierte Git-Frontend [Gogs](https://github.com/gogs/gogs)
war im März 2014 eine der frühen Vorzeigeanwendungen in Go.
2016 wurde mit [Gitea](https://github.com/go-gitea/gitea) ein Fork gestartet,
um die Community stärker in die Entwicklung einzubinden und schneller neue
Features zu implementieren. Nach der Gründung der Gitea Ltd. kam es zu einem
Soft-Fork [Forgejo](https://codeberg.org/forgejo/forgejo), auf dem auch die
Plattform [Codeberg](https://codeberg.org/) basiert.
[Nun wurde Forgejo zu einem Hard Fork](https://forgejo.org/2024-02-forking-forward/).

29.03.2024 - Das in Go geschriebene Tool [Grype](https://github.com/anchore/grype)
ermittelt Schwachstellen in Softwareprojekten, die als Sourcecode oder Docker
Image vorliegen. Neben Go unterstützt es die Paketmanageer von Linux-Distributionen
wie Debian oder Red Hat sowie verschiedener Programmiersprachen.

28.03.2024 - [Syft](https://github.com/anchore/syft) ist ein Tool zum Ermitteln
der _Software Bill of Materials (SBOM)_, einer rekursiven Liste von Abhängigkeiten
eines Softwareprojektes. Syft ist selber in Go geschrieben, "versteht" aber auch
zahlreiche andere Software-Ökosysteme und Paketverwaltungen wie DEB/RPM, Python,
Java oder Rust.

27.03.2024 - Vom 11. bis 20. Juni 2024 findet in Berlin die
[GopherCon Europe](https://gophercon.eu/) statt.
Das [Programm](https://gophercon.eu/schedule/) wurde jetzt veröffentlicht.

26.03.2024 - Ein Blogartikel beschreibt, wie man auf GitHub automatisiert [Binaries zu Releases
von Go-Programmen](https://akrabat.com/using-github-actions-to-add-go-binaries-to-a-release/)
anbietet.

25.03.2024 - Der Webserver [Caddy](https://caddyserver.com/) ist eine der
Vorzeigeanwendungen in Go.
[Try / Caddy in Y minutes](https://codapi.org/try/caddy/) gibt eine kurze
interaktive Einführung. Alle Beispiele können im Browser ausprobiert werden.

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
