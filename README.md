<!--
author:   Jihad Hyadi

language: de
narrator: German Female
mode: presentation

repository: https://github.com/jh-488/edrys-intro

icon: https://raw.githubusercontent.com/edrys-labs/documentation/refs/heads/main/images/logo.png

comment:  Eine Einführung in edrys-Lite – Kernkomponenten und Lab-Erstellung.
-->

# edrys-Lite: Interaktive Remote-Labore im Browser

                    --{{0}}--
Willkommen zu dieser Einführung in edrys-Lite! edrys-Lite ist eine browserbasierte Plattform für Remote-Labore und interaktive Klassenzimmer – ganz ohne kompliziertes Server-Setup. In dieser Präsentation lernen Sie die wichtigsten Komponenten kennen und wie Sie selbst ein Labor erstellen.
[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://raw.githubusercontent.com/jh-488/edrys-intro/main/README.md)

> 🔬 **Fernzugriff auf Labore – direkt im Browser**
>
> Keine Installation. Keine Serverkonfiguration. Nur ein Browser.

                      {{1}}
********************************************************************************

```ascii
  Universität:                     Zuhause:

👨‍🏫 Lehrende                       👨‍🎓 Studierender     
      |                                |
  🔌 Arduino                           |
      |                                |
  🌐 Browser (Station-Modus)  <------> 🌐 Browser (Student)
      |                                |
      '----------- edrys-Lite ---------'
```

********************************************************************************

## Rollen

                    --{{0}}--
In edrys-Lite gibt es drei Rollen. Jede Rolle hat unterschiedliche Rechte und Aufgaben im Klassenzimmer.

                      {{1}}
********************************************************************************

**Teacher (Lehrende/r)**

- Erstellt und konfiguriert das Klassenzimmer
- Fügt Module hinzu und verwaltet Einstellungen
- Kann weitere Teacher und Studierende einladen
- Kann Stationen öffnen

********************************************************************************

                      {{2}}
********************************************************************************

**Student (Studierende/r)**

- Interagiert mit den bereitgestellten Modulen
- Arbeitet in Echtzeit mit anderen zusammen
- Standardmäßig kann jeder mit der URL beitreten
- Schreibrechte können auf bestimmte Nutzer-IDs eingeschränkt werden

********************************************************************************

                      {{3}}
********************************************************************************

**Station**

- Repräsentiert einen Hardware-Knoten (z.B. Arduino, Raspberry Pi)
- Läuft als eigener Browser-Tab im Station-Modus
- Verschwindet automatisch, wenn der Tab geschlossen wird
- Kann auf jedem Gerät mit Browser betrieben werden

********************************************************************************

## Räume

                    --{{0}}--
Ein Klassenzimmer in edrys-Lite besteht aus mehreren Räumen. Der wichtigste davon ist die Lobby.

                      {{1}}
********************************************************************************

**Die Lobby**

- Der zentrale Einstiegsraum für alle Teilnehmenden
- Hier werden allgemeine Module angezeigt, z.B. Aufgabenbeschreibungen
- Jeder Nutzer landet zunächst in der Lobby

********************************************************************************

                      {{2}}
********************************************************************************

**Weitere Räume**

- Lehrende können zusätzliche Räume anlegen
- Studierende können zwischen Räumen wechseln
- Jeder Raum hat seinen eigenen Zustand und seine eigenen Nachrichten
- Module lassen sich gezielt für bestimmte Räume konfigurieren

********************************************************************************

### Stationen

                    --{{0}}--
Stationen sind ein besonderes Konzept in edrys-Lite. Sie erlauben es, physische Hardware in das Klassenzimmer einzubinden – zum Beispiel einen Arduino oder einen Roboter.

                      {{1}}
********************************************************************************

**Was ist eine Station?**

- Eine edrys-Lite-Instanz, die im Station-Modus läuft
- Erscheint als eigener Raum im Klassenzimmer
- Studierende interagieren mit der Station, indem sie den Raum betreten
- Mehrere Stationen können gleichzeitig geöffnet sein

********************************************************************************

                      {{2}}
********************************************************************************

**Wofür werden Stationen verwendet?**

- Remote-Zugriff auf Hardware (Arduino, Sensoren, Kameras)
- Automatisierte Code-Ausführung
- Bereitstellung spezieller Dienste oder Ressourcen

```ascii
  +---------------------------+
  |         Klassenzimmer     |
  |                           |
  |  +---------------------+  |
  |  |       Lobby 🏠      |  |
  |  | (für alle sichtbar) |  |
  |  +---------------------+  |
  |                           |
  |  +---------+ +---------+  |
  |  | Raum 1  | | Raum 2  |  |
  |  +---------+ +---------+  |
  |                           |
  |  +---------------------+  |
  |  |    Station 🖥️       |  |
  |  | (Hardware-Knoten)   |  |
  |  +---------------------+  |
  +---------------------------+
```

********************************************************************************

## Module

                    --{{0}}--
Module sind die eigentlichen Bausteine eines edrys-Lite-Klassenzimmers. Jedes Modul ist eine HTML-Seite, die in einem iframe geladen wird und eine bestimmte Funktion erfüllt.

                      {{1}}
********************************************************************************

**Was ist ein Modul?**

- Eine eigenständige, konfigurierbare Komponente
- Wird als iframe in das Klassenzimmer eingebettet
- Kann je nach Rolle unterschiedlich konfiguriert werden
- Kommuniziert in Echtzeit mit anderen Modulen und Nutzern

********************************************************************************

                      {{2}}
********************************************************************************

**Wo kann ein Modul angezeigt werden?**

| Anzeigeort | Beschreibung |
|------------|-------------|
| `*` (überall) | In der Lobby und allen Räumen |
| `lobby` | Nur in der Lobby und normalen Räumen |
| `station` | Nur auf Stationen |
| `room 1` | Nur in Raum 1 |

********************************************************************************

                      {{3}}
********************************************************************************

**Modulkonfiguration**

Jedes Modul kann mit verschiedenen Konfigurationen ausgestattet werden:

- **config** – für alle Rollen sichtbar
- **studentConfig** – nur für Studierende
- **teacherConfig** – nur für Lehrende
- **stationConfig** – nur auf Stationen

********************************************************************************

                      {{4}}
********************************************************************************

**Grösse und Layout**

Module können in ihrer Darstellung angepasst werden:

- Breite: `Full` / `Half` / `Quarter` (oder eigener Wert)
- Höhe: `Huge` / `Tall` / `Medium` / `Short` (oder eigener Wert)
- Reihenfolge per Drag-and-Drop änderbar

********************************************************************************

### Häufig verwendete Module

                    --{{0}}--
Es gibt eine wachsende Sammlung vorgefertigter Module für verschiedene Anwendungsfälle.

                      {{1}}
********************************************************************************

**Code Editor**

- Unterstützt mehrere Programmiersprachen
- Studierende schreiben Code, der an eine Station gesendet werden kann
- https://github.com/edrys-labs/module-editor

********************************************************************************

                      {{2}}
********************************************************************************

**PyxTerm.js Terminal**

- Ein vollständiges Terminal im Browser
- Führt Code aus, der vom Editor empfangen wird
- Ideal für die Interaktion mit Hardware auf einer Station
- https://github.com/edrys-labs/module-pyxtermjs

********************************************************************************

                      {{3}}
********************************************************************************

**Station Stream**

- Überträgt einen Video- oder Audio-Stream von einer Station
- Studierende können die Hardware live beobachten
- https://github.com/edrys-labs/module-streaming

********************************************************************************

                      {{4}}
********************************************************************************

**Markdown-It**

- Zeigt formatierten Markdown-Text an
- Ideal für Aufgabenbeschreibungen und Anleitungen
- Unterstützt Formeln, ASCII-Art und Videos
- https://github.com/edrys-labs/module-markdown-it

********************************************************************************

                      {{5}}
********************************************************************************

> Weitere Module finden Sie unter:
> https://github.com/topics/edrys-module

********************************************************************************

## Demo: Ein Labor erstellen

> 🌐 https://edrys-labs.github.io

## Weiterführende Links

- **📚 Dokumentation:** https://liascript.github.io/course/?https://raw.githubusercontent.com/edrys-labs/documentation/refs/heads/main/README.md
- **🧩 Module entdecken:** https://github.com/topics/edrys-module
- **🔬 Fertige Labs:** https://github.com/topics/edrys-lab
- **💬 Kontakt:** Jihad.Hyadi@informatik.tu-freiberg.de