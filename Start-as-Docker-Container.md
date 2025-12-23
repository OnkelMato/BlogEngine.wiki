# Getting started

Für eine produktives System kann der Blog wie folgt mit Docker gestartet werden.

`docker run -p 9999:8080 thomasley/onkelmatoblogengineweb`

Beim Start wird ein leerer Blog angelegt und ausgewählt. Der Blog kann über [localhost:9999](http://localhost:9999) aufgerufen werden.

Im nächsten Schritt fügen wir noch ein Zertifikat für den Import hinzu und machen ein Volume-Mapping um die Daten zu persistieren. Das öffentliche Zerfitikat wird in den persistenten Ordner kopiert.

`docker run -v "C:\\Users\\Thomas Ley\\data-demo\\:/data" -e "ImportExport__JwtPublicCertificates__0=/data/demo.crt" -p 9999:8080 thomasley/onkelmatoblogengineweb`


# todo


Um den Blog zu starten, gibt es grundsätzlich zwei Konfigurationen: Eine für einen produktiven Betrieb und eine für das Schreiben von Artikeln. Der Grund hierfür liegt in der Architekturentscheidung, statt einer Benutzerverwaltung die Posts über einen signierten Export zu importieren.

## Integration (Schreiben von Artikeln)

In der Integrationsumgebung sind zwei Dinge wichtig:

* Das Schreiben und Bearbeiten von Artikeln und Bildern
* Das Exportieren von einzelnen Artikeln oder dem ganzen Blog

Für Letzteres werden auch Zertifikate notwendig, um den Export zu signieren.

