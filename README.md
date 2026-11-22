\# IMDS – Industrial Machine Monitoring \& Diagnostics System



\*\*Modulares Embedded-System zur Maschinenüberwachung und Diagnose auf Basis von STM32\*\*



\## 1. Projektübersicht



IMDS ist ein privates, praxisorientiertes Embedded-Systems-Projekt zur Entwicklung eines modularen Mess-, Überwachungs- und Diagnosesystems für Maschinen.



Das System soll langfristig Vibrationen, Temperaturen und Betriebszustände erfassen, Messdaten verarbeiten und an eine PC-Anwendung übertragen.



Als Demonstrationsobjekt ist ein kleiner Elektrolüfter vorgesehen.



Das Projekt dient dem systematischen Aufbau praktischer Kompetenzen in der professionellen Embedded-Softwareentwicklung.



\## 2. Projektziele



\- Entwicklung von Firmware für STM32-Mikrocontroller

\- Programmierung in Embedded C und Embedded C++

\- Integration von Sensoren über SPI und I²C

\- Verwendung von GPIO, Timern, Interrupts, ADC und DMA

\- Entwicklung robuster Kommunikationsschnittstellen

\- Echtzeitverarbeitung und systematische Fehlerdiagnose

\- Entwicklung einer Python-Anwendung zur Datenerfassung und Visualisierung

\- Automatisierte Tests und reproduzierbare Messungen

\- Dokumentation einer modularen, erweiterbaren Softwarearchitektur



Die Funktionen werden schrittweise implementiert und getestet.



\## 3. Hardware



| Komponente | Verwendung |

|---|---|

| STM32 NUCLEO-G474RE | Zentrale Entwicklungsplattform |

| ST-LINK (integriert) | Programmierung und Debugging |

| LIS3DH (geplant) | Beschleunigungs- und Vibrationsmessung |

| TMP117 (geplant) | Temperaturmessung |

| 12-V-Lüfter (geplant) | Demonstrationsobjekt |



Weitere Hardware wird erst bei Bedarf ergänzt.



\## 4. Technologien



\*\*Embedded C\*\*

\- STM32-HAL und hardwarenahe Programmierung

\- GPIO und Peripherieinitialisierung

\- Interrupts, Timer und DMA

\- Hardwaretreiber und Kommunikationsschnittstellen



\*\*Embedded C++\*\*

\- Modulare Firmwarearchitektur

\- Klassen und Schnittstellen

\- Zustandsautomaten

\- Wiederverwendbare Softwarekomponenten



\*\*Python\*\*

\- Kommunikation mit dem Mikrocontroller

\- Messdatenerfassung

\- Datenanalyse und Visualisierung

\- Automatisierte Tests



\*\*Entwicklungswerkzeuge\*\*

\- STM32CubeIDE

\- STM32CubeMX

\- Git und GitHub

\- ST-LINK-Debugger



\## 5. Entwicklungsstand



\### v0.1 – STM32 Bring-up



Erste Entwicklungsstufe zur Inbetriebnahme des Mikrocontrollers und der Entwicklungsumgebung.



\*\*Bisher durchgeführt:\*\*

\- STM32CubeIDE und STM32CubeMX eingerichtet

\- Projekt für das NUCLEO-G474RE erstellt

\- GPIO für die Onboard-LED konfiguriert

\- Firmware erfolgreich kompiliert

\- Firmware über ST-LINK auf den Mikrocontroller übertragen

\- LED-Funktion getestet

\- Git-Repository mit Entwicklungsbranch `develop` eingerichtet



\*\*Nächste Aufgaben:\*\*

\- LED-Blinkverhalten überprüfen und dokumentieren

\- Weitere GPIO- und Timer-Grundlagen erarbeiten

\- Messbare Tests für die Firmware definieren



\## 6. Repository-Struktur



```text

IMDS/

├── IMDS\_v0\_1\_BringUp/    # STM32-Firmwareprojekt

├── documentation/        # Technische Dokumentation

├── tests/                # Tests

├── tools/                # Hilfsprogramme und Werkzeuge

├── README.md             # Projektübersicht

└── .gitignore            # Git-Ausschlussregeln

```



Der lokale STM32CubeIDE-Workspace wird nicht versioniert.



\## 7. Versionsverwaltung



Das Projekt verwendet Git und GitHub.



\- `develop`: laufende Entwicklung und Integration

\- `main`: zukünftig für geprüfte, stabile Versionen

\- `feature/...`: bei Bedarf für einzelne neue Funktionen



Commit-Nachrichten werden auf Deutsch mit standardisierten Präfixen geschrieben, beispielsweise `feat:`, `fix:`, `docs:` und `test:`.



\## 8. Langfristige Perspektive



IMDS soll schrittweise zu einer Embedded-Plattform ausgebaut werden, die mehrere Sensoren, Echtzeit-Datenverarbeitung, industrielle Kommunikation und eine Python-basierte Diagnoseoberfläche miteinander verbindet.



Technische Entscheidungen, Testergebnisse und Leistungskennzahlen sollen nachvollziehbar dokumentiert werden.



\---



\*\*Projektstatus:\*\* In aktiver Entwicklung



\*\*Aktuelle Entwicklungsstufe:\*\* v0.1 – STM32 Bring-up



