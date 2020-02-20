Go Laufzeitumgebung
===================

Environment-Variablen
---------------------

Das Verhalten von Go-Programmen kann über die folgenden
Environment-Variablen gesteuert werden:

-   GOMAXPROCS: Anzahl der (OS-)Threads, die bei der Ausführung maximal
    erzeugt werden. (Dokumentation
    [hier](http://golang.org/doc/effective_go.html#parallel) oder
    [hier](http://golang.org/doc/go_faq.html#Why_no_multi_CPU))
-   GOPATH: Suchpfad für importierte Bibliotheken
    ([Dokumentation](http://golang.org/doc/code.html#GOPATH)).
-   GOROOT: Installationsverzeichnis der Go-Distribution. Die Variable
    wird nur benötigt, wenn Go nicht als Paket aus der Distribution
    installiert wird (Paket golang in Debian) und nicht der
    Default-Installationspfad (unter Linux `/usr/local/go`) verwendet
    wird
    ([Dokumentation](http://golang.org/doc/install/source#environment)).
-   CGO\_ENABLED: Option für den Compiler, vgl.
    [hier](http://golang.org/src/make.bash#L26).

Weitere Informationen zu Environment-Variablen gibt es
[hier](http://tip.golang.org/doc/install/source#environment).
