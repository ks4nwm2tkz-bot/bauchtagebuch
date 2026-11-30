# Bauch- und Zyklustagebuch

Eine kleine Web-App, um Bauchbeschwerden (Reizdarm), Stuhlgang, Essen, Trinkmenge und Zyklus festzuhalten und Zusammenhänge zu erkennen.

## Funktionen

- Bauchschmerz, Blähbauch und Regelschmerz auf einer Skala von 0 bis 10
- Schmerz-Episoden, Stuhlgang (Bristol-Skala) und Mahlzeiten mit Uhrzeit
- Trinkmenge nach Getränkeart, mit Tagesziel
- Blutung, LH-Test und weitere Beschwerden, Medikamente, Schlaf, Stress, Bewegung
- Kalender als Wärmekarte
- Auswertungen: Zykluslängen, Schmerz im Zyklusverlauf, Beschwerden nach Zyklusphase, Essen und Schmerz, Trinkmenge und Stuhl, Tageszeit der Schmerzen
- Bericht für den Arzttermin, Export als CSV, Sicherung als JSON

## Datenschutz

Alle Einträge bleiben im Browser des Geräts, auf dem die App geöffnet wird (localStorage). Die App lädt nichts von fremden Servern und verschickt keine Daten. Dieses Repository enthält nur das Programm, keine Tagebuchdaten.

Weil die Daten nur im Browser liegen, regelmässig unter «Daten» eine Sicherung speichern.

## Benutzung

Die App ist eine einzelne Datei (`index.html`) ohne Abhängigkeiten. Über GitHub Pages veröffentlicht, lässt sie sich im Browser öffnen und auf dem iPhone über «Teilen → Zum Home-Bildschirm» wie eine App starten.

Die Auswertungen zeigen Zusammenhänge in den eigenen Einträgen, keine Diagnosen.
