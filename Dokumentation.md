# GuitarNotes
Das Dateiinformations-Plugin für moziloCMS

## Funktionalität
Das GuitarNotes Plugin ist ein Tool zur Darstellung verschiedener Notationen von Gitarrennoten mit Hilfe von CSS.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das GuitarNotes Plugin notwendig:
- moziloCMS ab Version 2.0

## Download
[GuitarNotes-master.zip](https://github.com/devmount-mozilo/GuitarNotes/archive/master.zip) [~33 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte GuitarNotes Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner GuitarNotes in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte GuitarNotes Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {GuitarNotes|tab|<syntax>}

Mit dem Typ _tab_ kann ein Gitarren-Tab mithilfe einer spezifischen Syntax eingefügt werden. Dabei können Noten über ihre Position auf dem Griffbrett und ihren Wert spezifiziert werden.

1. Parameter `<syntax>`: Mindestens eine Zahl zwischen 1 und 6 (entsprechende Gitarrensaite) oder eine 0 (Pause) stellen die Noten dar, gefolgt von einem Buchstaben, welcher den Notenwert kodiert. Mögliche Notenwerte sind dabei:
    - w = Ganze Note
    - h = Halbe Note
    - q = Viertel Note
    - e = Achtel Note
    - s = Sechzehntel Note

Noten werden durch Leerzeichen getrennt, Takte durch Zeilenumbruch. Außerdem kann für jeden Takt ein Akkord definiert werden, indem an das Zeilenende ein Gedankenstrich gesetzt wird, gefolgt von der Akkordbezeichnung. 

    {GuitarNotes|pluck|<syntax>}

Mit dem Typ _pluck_ kann ein Gitarrenanschlag mithilfe einer spezifischen Syntax eingefügt werden.
1. Parameter `<syntax>`: Die Syntax besteht aus vier verschiedenen Elementen:
    - . = Basssaite anschlagen
    - - = Ab- oder Aufschlag ohne Saitenberührung
    - A = Abschlag (von tiefen zu hohen Saiten)
    - V = Aufschlag (von hohen zu tiefen Saiten)

Takte werden durch Zeilenumbruch getrennt.

    {GuitarNotes|legend|<type>}

Mit dem Typ _legend_ kann eine Legende (Zeichenerklärung) zum jeweiligen Typ eingeblendet werden.
1. Parameter `<type>`: Einer der verfügbaren Typen:
    - tab
    - pluck

## Administratoreinstellungen
Für dieses Plugin sind keine Administratoreinstellungen verfügbar.

## Beispiel

#### Tab

    {GuitarNotes|tab|
        6w 1h 2q 3e 1s 2e 3e 1e - C
        4e 1e 2e 3e 1q 2e 3e 1e - F
        5e 1e 2e 3e 1q 2e 3e 1e - G
        0e 0e 2e 3e 1q 2e 3e 1e - C
    }
    {GuitarNotes|tab|
        654w - E
        42h 1h - A
        5q 1q 2q 3q - H7
        0q 0e 2e 3e 1e 2e 3s 3s - E
    }

Ausgabe:

![guitarnotes1](https://cloud.githubusercontent.com/assets/5441654/24461128/870c38a0-14a0-11e7-9702-6df0d964b7f7.jpg)

#### Pluck

    {GuitarNotes|pluck|
        .-.-A-AV
        AV.-AVAV
    }

Ausgabe:

![guitarnotes2](https://cloud.githubusercontent.com/assets/5441654/24461129/87294c42-14a0-11e7-8d7d-a1b49f0c4a22.jpg)

#### Legende

    [ueber3|Tab Legende]
    {GuitarNotes|legend|tab}
    [ueber3|Pluck Legende]
    {GuitarNotes|legend|pluck}

Ausgabe:

![guitarnotes3](https://cloud.githubusercontent.com/assets/5441654/24461130/87374acc-14a0-11e7-925e-afbd518d8124.jpg)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>