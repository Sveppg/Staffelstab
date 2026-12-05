# Staffelstab – Simulation eines Fitnessgeräts

![C++](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus)
![Qt](https://img.shields.io/badge/Qt-6-41CD52?logo=qt)
![CMake](https://img.shields.io/badge/CMake-3.19%2B-064F8C?logo=cmake)

## Projektübersicht
<img width="1200" height="958" alt="Screenshot from 2026-06-17 14-31-54" src="https://github.com/user-attachments/assets/1f1a98aa-08b0-4c50-9d7c-d293938e080e" />

Staffelstab ist ein im Rahmen einer Semesterarbeit von einem vierköpfigen Team entwickeltes Softwareprojekt. Ziel ist die Simulation eines intelligenten Fitnessgeräts in Form eines Staffelstabs, das Sensordaten verarbeitet und Funktionen zur Laufkoordination, Ortung und Kommunikation modelliert.

Die Anwendung wurde objektorientiert in C++ mit dem Qt-Framework umgesetzt. Im Mittelpunkt stehen sowohl die technische Implementierung als auch die strukturierte Anwendung von Methoden des Software Engineerings – von der Planung über den Entwurf bis zur Qualitätssicherung.

## Funktionsumfang

- Simulation von Herzfrequenz-, Trittfrequenz-, Beschleunigungs- und Gyroskopsensoren
- Modellierung der Ortung mittels GPS
- Kommunikationsmodule für Bluetooth, WLAN, ANT+ und Nahfeldkommunikation
- Hardwaresteuerung mit LED-Ring, Display, Vibrationsmotor und Bedienelementen
- Laufkoordination und übergeordnetes Laufsystem
- Simulationslogik mit Physik-Engine und Uhr
- Grafische Benutzeroberfläche auf Basis von Qt Widgets

Die genannten Komponenten bilden das simulierte Gerät softwareseitig ab; reale Hardwareanbindung wird damit nicht vorausgesetzt.

## Entwicklungsprozess

Das Projekt wurde nach dem **Wasserfallmodell** geplant und umgesetzt. Die Entwicklung orientierte sich an aufeinander aufbauenden Phasen:

| Phase | Inhalt |
| --- | --- |
| Anforderungsanalyse | Ermittlung und Definition der Anforderungen an das simulierte Fitnessgerät |
| Systementwurf | Aufteilung des Systems in Komponenten und Festlegung ihrer Verantwortlichkeiten |
| Detailentwurf | Modellierung der Klassenstruktur und Interaktionen mithilfe von UML-Diagrammen |
| Implementierung | Umsetzung des Entwurfs in C++ und Qt |
| Test und Qualitätssicherung | Überprüfung der Klassen und ihrer Zusammenarbeit durch automatisierte Tests |

### UML-Modellierung

Vor der Implementierung wurden **Klassendiagramme** und **Sequenzdiagramme** erstellt. Diese dienten als Grundlage für die Umsetzung des Systems.

- **Klassendiagramme:** Modellierung von Klassen, Attributen, Methoden, Beziehungen und Verantwortlichkeiten.
- **Sequenzdiagramme:** Darstellung zeitlicher Abläufe, Methodenaufrufe und der Kommunikation zwischen den beteiligten Objekten.

Dadurch wurde die Architektur bereits vor der Implementierung strukturiert geplant und die Zusammenarbeit der einzelnen Komponenten nachvollziehbar beschrieben.

## Softwarearchitektur und Projektstruktur

Die Anwendung trennt Fachlogik, Simulation und grafische Benutzeroberfläche. Header- und Implementierungsdateien sind in eigenen Verzeichnissen organisiert.

```text
Staffelstab/
├── app/
│   ├── include/
│   │   ├── logic/          # Fachlogik und Hardwarekomponenten
│   │   └── simulation/     # Schnittstellen der Simulation
│   ├── src/
│   │   ├── logic/          # Implementierung der Fachlogik
│   │   └── simulation/     # Physik-Engine und Uhr
│   ├── mainwindow.ui       # Qt-Benutzeroberfläche
│   └── CMakeLists.txt
├── Testing/                # Testbereich
├── CMakeLists.txt          # Zentrale Build-Konfiguration
└── README.md
```

Zu den zentralen Komponenten zählen die Hardwaresteuerung, der KommunikationController, die Ortung, die Laufkoordination und das Laufsystem.

## Tests und Qualitätssicherung

Für die Qualitätssicherung wurden **Klassentests (Unit-Tests)** und **Mocking** eingesetzt. Qt Test und CTest dienen als Grundlage für die Testkonfiguration.

- **Klassentests:** Überprüfung einzelner Klassen und ihrer Methoden hinsichtlich des erwarteten Verhaltens.
- **Mocking:** Ersatz von Abhängigkeiten durch kontrollierbare Testobjekte, um Komponenten isoliert und unabhängig von realer Hardware testen zu können.
- **Integrations- und Systemtests:** Ergänzend sieht die CMake-Konfiguration Tests für das Zusammenspiel der Hardwaresteuerung und das gesamte Laufsystem vor.

In der Build-Konfiguration sind folgende Testbereiche vorgesehen:

| Testbereich | Testart |
| --- | --- |
| KommunikationController | Unit-Test |
| Ortung | Unit-Test |
| Laufkoordination | Unit-Test |
| Hardwaresteuerung | Unit- und Integrationstest |
| Laufsystem | Systemtest |

## Technologien

| Technologie | Verwendung |
| --- | --- |
| C++20 | Objektorientierte Implementierung |
| Qt 6 | Anwendungsframework und GUI |
| Qt Core / Qt Widgets | Anwendungslogik und Benutzeroberfläche |
| Qt Test / CTest | Testframework und Testausführung |
| CMake | Build-System |
| UML | Softwareentwurf |
| Git / GitHub | Versionsverwaltung |

## Installation und Ausführung

### Voraussetzungen

- C++20-kompatibler Compiler
- Qt 6 mit den Modulen Core, Widgets und Test sowie Unterstützung für `qt_standard_project_setup()`
- CMake (mindestens Version 3.19 laut Projektkonfiguration; die verwendete Qt-Version kann eine neuere Version erfordern)
- Optional: Qt Creator

### Repository klonen

```bash
git clone https://github.com/Sveppg/Staffelstab.git
cd Staffelstab
```

### Mit Qt Creator

1. Die zentrale `CMakeLists.txt` in Qt Creator öffnen.
2. Ein geeignetes Qt-6-Kit auswählen.
3. Das Projekt konfigurieren und kompilieren.
4. Das Anwendungsziel `se_2_dragon_slayer_2` auswählen und starten.

### Über die Kommandozeile

```bash
cmake -S . -B build
cmake --build build
```

Falls Qt nicht automatisch gefunden wird, muss der Installationspfad über `CMAKE_PREFIX_PATH` angegeben werden.

Die ausführbare Anwendung ist laut Build-Konfiguration im Verzeichnis `build/dist/` vorgesehen.

### Tests ausführen

Nach erfolgreicher Konfiguration und Kompilierung:

```bash
ctest --test-dir build --output-on-failure
```

> **Hinweis zum aktuellen Repository-Stand:** Die zentrale `CMakeLists.txt` referenziert mehrere Testverzeichnisse direkt im Projektstamm, während die sichtbare Repository-Struktur einen Ordner `Testing/` enthält. Falls CMake fehlende Testverzeichnisse meldet, müssen die `add_subdirectory()`-Pfade an die tatsächliche Verzeichnisstruktur angepasst werden.

## Akademischer Hintergrund

Das Projekt entstand im Rahmen einer Semesterarbeit mit vier Teammitgliedern. Neben der Entwicklung einer funktionsorientierten Simulation lag der Schwerpunkt auf einem systematischen Softwareentwicklungsprozess, der objektorientierten Modellierung mit UML sowie der testgestützten Qualitätssicherung.
