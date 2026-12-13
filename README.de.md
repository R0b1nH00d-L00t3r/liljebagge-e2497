# IKEA LILJEBAGGE E2497 – Hardware-Teardown und Reverse Engineering

[English](README.md) | **Deutsch**

![Status](https://img.shields.io/badge/status-early%20hardware%20research-lightgrey)
![SoC](https://img.shields.io/badge/SoC-EFR32MG24-0969da)
![Protocol](https://img.shields.io/badge/protocol-Matter%20over%20Thread-555555)
![SWD access](https://img.shields.io/badge/SWD%20access-not%20yet%20tested-9a6700)
![Firmware dump](https://img.shields.io/badge/firmware%20dump-none-9a6700)
![Docs licence](https://img.shields.io/badge/docs-CC%20BY%204.0-555555)
![Code licence](https://img.shields.io/badge/code-MIT-555555)

Hardware-Teardown, Debug-Schnittstellen und Reverse Engineering des IKEA LILJEBAGGE E2497, eines Heizkörperthermostats mit Matter over Thread.

Dies ist ein unabhängiges Forschungsprojekt. Es besteht keine Verbindung zu IKEA oder Silicon Labs, und es wird von diesen weder unterstützt noch autorisiert.

> [!WARNING]
> Das Öffnen des Geräts, das Anschließen von Debug-Hardware oder Änderungen an der Firmware können das Thermostat dauerhaft beschädigen und gerätespezifische Daten löschen. Ein fehlerhaftes Heizkörperthermostat kann Überhitzung, Frost- oder Wasserschäden verursachen. Lies den [Haftungsausschluss](#haftungsausschluss), bevor du einen Schritt aus diesem Repository nachvollziehst.

> [!NOTE]
> **Stand (13. Dezember 2026):** Das Gerät wurde zerstörungsfrei geöffnet, beide Platinen wurden fotografiert und dokumentiert. Durchgangs- und Spannungsmessungen an den Testpads sind erfolgt ([Messprotokoll](docs/measurements.md)): Der Logikpegel beträgt 3,3 V. Ein ESP32 als SWD-Debugger ist eingerichtet, aber noch nicht angeschlossen. **Es wurden bisher keine SWD- oder UART-Verbindung zum Thermostat, kein Firmware-Dump und keine alternative Firmware versucht.** Signalfunktionen beruhen weiterhin auf Bestückungsdruck und Datenblättern.

## Verifikationsstufen

Jede technische Aussage in diesem Repository trägt eine dieser Kennzeichnungen. Die englischen Begriffe werden in beiden Sprachversionen einheitlich verwendet:

| Kennzeichnung | Bedeutung |
|---|---|
| **Visually confirmed** | Direkt auf den Originalfotos des untersuchten Exemplars sichtbar (Beschriftung, Bauteil, Steckverbinder). |
| **Datasheet verified** | Aus einer sichtbaren Beschriftung abgeleitet und mit einem offiziellen Herstellerdokument bestätigt. |
| **Hypothesis** | Plausible Deutung (z. B. aufgrund eines Bestückungsdrucks), noch nicht überprüft. |
| **Measured** | Durch eine elektrische Messung am untersuchten Exemplar bestätigt; Messgerät und Bedingungen im [Messprotokoll](docs/measurements.md). |
| **Not yet tested** | Erfordert eine elektrische Messung oder Verbindung, die noch nicht durchgeführt wurde. |

## Inhalt

1. [Projektübersicht und Motivation](#1-projektübersicht-und-motivation)
2. [Technische Eigenschaften des Thermostats](#2-technische-eigenschaften-des-thermostats)
3. [Zerstörungsfreie Demontage](#3-zerstörungsfreie-demontage)
4. [Interner Hardwareaufbau](#4-interner-hardwareaufbau)
5. [Analyse der Hauptplatine](#5-analyse-der-hauptplatine)
6. [Silicon Labs EFR32MG24 Mikrocontroller](#6-silicon-labs-efr32mg24-mikrocontroller)
7. [Displayplatine und Displaycontroller](#7-displayplatine-und-displaycontroller)
8. [Identifizierte Testpunkte](#8-identifizierte-testpunkte)
9. [SWD-Debug-Schnittstelle](#9-swd-debug-schnittstelle)
10. [UART-Schnittstelle](#10-uart-schnittstelle)
11. [I²C-Kommunikation](#11-ic-kommunikation)
12. [Mögliche Entwicklung alternativer Firmware](#12-mögliche-entwicklung-alternativer-firmware)
13. [Geplante Untersuchungen](#13-geplante-untersuchungen)
14. [Offene technische Fragen](#14-offene-technische-fragen)
15. [Mitwirkung durch die Community](#15-mitwirkung-durch-die-community)
16. [Quellen und technische Referenzen](#16-quellen-und-technische-referenzen)
- [Haftungsausschluss](#haftungsausschluss)
- [Lizenz](#lizenz)
- [Aufbau des Repositorys](#aufbau-des-repositorys)

Detaillierte Notizen (Englisch): [Hardware](docs/hardware.md) · [Demontage](docs/teardown.md) · [Debug-Schnittstellen](docs/debug-interface.md) · [Firmware-Analyse](docs/firmware-analysis.md) · [Messprotokoll](docs/measurements.md) · [Matter-Schnittstelle und Ventilschließen](docs/matter-and-valve-closing.md) · [Recherchenotizen und Verifikationsprotokoll](docs/research-notes.md)

---

## 1. Projektübersicht und Motivation

Der LILJEBAGGE (Typ E2497) ist ein batteriebetriebenes smartes Heizkörperthermostat von IKEA. Er nutzt Matter over Thread und lässt sich direkt am Gerät oder über einen Matter-Controller bedienen. Seit der Firmware 1.1.6 berichten Nutzer in öffentlichen Diskussionen über Probleme bei der Ventilkalibrierung und beim Schließen des Ventils (siehe [Home-Assistant-Issue 196913](https://github.com/home-assistant/core/issues/196913)). Hintergrund, aktuelle Erklärung und mögliche Gegenmaßnahmen (Englisch): [docs/matter-and-valve-closing.md](docs/matter-and-valve-closing.md).

Das Repository verfolgt drei Ziele:

- die Hardware des Thermostats anhand von Originalfotos präzise und nachvollziehbar dokumentieren;
- die Debug-Schnittstellen (SWD, UART, I²C) identifizieren und gefahrlos charakterisieren;
- prüfen, ob eine alternative oder verbesserte Firmware technisch machbar ist, ohne gerätespezifische Daten zu zerstören.

Das Projekt richtet sich an Entwickler, Hardware-Hacker und Home-Assistant-Nutzer, die das Gerät verstehen oder auf dieser Arbeit aufbauen möchten.

## 2. Technische Eigenschaften des Thermostats

| Eigenschaft | Wert | Quelle / Status |
|---|---|---|
| Produkt | IKEA LILJEBAGGE Thermostat für Heizkörper, smart | IKEA-Produktseite |
| Typbezeichnung | E2497 | Typenschild im Batteriefach – **Visually confirmed**; zudem Teilenummer in der CSA-DCL |
| IKEA-Artikelnummer (DE) | 806.220.62 | IKEA-Produktseite |
| Konnektivität | Matter over Thread; für die App-Steuerung ist ein Thread-Border-Router erforderlich | IKEA-Produktseite |
| Matter Vendor-/Product-ID | VID 0x117C (4476, IKEA of Sweden AB) / PID 0x5000 (20480) | CSA Distributed Compliance Ledger |
| Matter-Gerätetyp | 769 (0x0301, Thermostat) | CSA-DCL-Modelleintrag |
| In der DCL gelistete Firmware | 1.1.0 und 1.1.6 (1.1.6 mit öffentlichem OTA-Image) | CSA DCL |
| Versorgung | 2 × AA, „Input: 2x1.2/1.5V AA“ | Typenschild – **Visually confirmed** |
| Abmessungen | Ø 50 mm, Länge 83 mm | IKEA-Produktseite |
| Funk-SoC | Silicon Labs EFR32MG24B010F1536IM48 | Gehäusebeschriftung – **Datasheet verified** |
| Hauptplatine | `P-XTRV-A1` `V2.0` | Bestückungsdruck – **Visually confirmed** |
| Displayplatine | `P-XTRV-A2` `V2.0` | Bestückungsdruck – **Visually confirmed** |
| Displaytreiber | `SM16020T` (U2), laut Herstellerseite LED-Matrixtreiber | Beschriftung – **Visually confirmed**; Funktion laut Herstellerseite |
| Datumscodes am Exemplar | SoC `2612`, Hauptplatine `2611`, Gehäuseetikett `2632` | **Visually confirmed**; Deutung als JJWW = Hypothese, außer beim SoC (Datenblatt) |

Die Fotos zeigen ein einzelnes Exemplar. Andere Produktionschargen oder Hardware-Revisionen können abweichen.

## 3. Zerstörungsfreie Demontage

Das Gehäuse ließ sich ohne sichtbare Beschädigungen öffnen. Die Frontplatte (Display und Taster) wird von zwei beweglichen Verriegelungen am vorderen Ende des Batteriefachs gehalten; diese bewegten sich bei Betätigung der vorderen Taster. Werden sie eingedrückt, gibt die Frontplatte nach und kann vorsichtig herausgezogen werden. Die vollständige Anleitung mit Hinweisen zum Zusammenbau steht in [docs/teardown.md](docs/teardown.md).

**Werkzeug:** Kunststoff-Öffnungswerkzeug oder Spudger, kleiner Kreuzschlitzschraubendreher, ESD-Unterlage. Hitze oder das Lösen von Klebstoff ist nicht erforderlich.

| Schritt | Vorgehen |
|---|---|
| 1 | Thermostat vom Heizkörper abnehmen. Batteriefachdeckel und beide AA-Zellen entfernen. |
| 2 | Die Verriegelung am vorderen Ende des Batteriefachs suchen (Abb. 2b). |
| 3 | Die Verriegelungen eindrücken und die runde Frontplatte gleichmäßig nach vorn ziehen, zunächst nur wenige Millimeter. |
| 4 | Anhalten, sobald sich der Spalt öffnet: Die Displayplatine in der Frontplatte ist über ein 6-adriges Flachbandkabel mit der Hauptplatine verbunden (Abb. 3). |
| 5 | Den Flachbandstecker vorsichtig lösen, bevor die Frontplatte vollständig abgenommen wird. |
| 6 | Die Hauptplatine ist nun sichtbar (Abb. 5). Die sichtbare Schraube entfernen und die Platine vorsichtig anheben. Ein zweiadriges Kabel (rot/schwarz) führt vom Steckverbinder M1 in die Antriebseinheit (Abb. 6) – nicht daran ziehen. |

<table>
<tr>
<td width="50%"><a href="images/original/01-front-panel-assembled.jpg"><img src="images/optimized/01-front-panel-assembled.jpg" alt="Zusammengebautes Thermostat, Frontplatte mit Plus- und Minus-Markierung"></a></td>
<td width="50%"><a href="images/original/02-battery-compartment.jpg"><img src="images/optimized/02-battery-compartment.jpg" alt="Geöffnetes Batteriefach mit Typenschild"></a></td>
</tr>
<tr>
<td><em>Abb. 1 – Zusammengebautes Gerät, Frontplatte mit „+“- und „–“-Markierung.</em></td>
<td><em>Abb. 2a – Batteriefach mit Typenschild (LILJEBAGGE, TYPE: E2497). Matter-QR-Code geschwärzt.</em></td>
</tr>
<tr>
<td><a href="images/annotated/02-battery-compartment-latch-annotated.jpg"><img src="images/optimized/02-battery-compartment-latch-annotated.jpg" alt="Annotierte Verriegelung im Batteriefach"></a></td>
<td><a href="images/original/03-front-panel-released.jpg"><img src="images/optimized/03-front-panel-released.jpg" alt="Teilweise gelöste Frontplatte, Flachbandkabel im Spalt sichtbar"></a></td>
</tr>
<tr>
<td><em>Abb. 2b – Annotiert: schwenkbare Verriegelung (1). Die zweite Verriegelung ist auf diesem Foto nicht eindeutig erkennbar.</em></td>
<td><em>Abb. 3 – Teilweise gelöste Frontplatte; Flachbandkabel und Stecker im Spalt sichtbar.</em></td>
</tr>
</table>

Ein Klick auf ein Bild öffnet die hochaufgelöste Fassung.

## 4. Interner Hardwareaufbau

Die Elektronik besteht aus zwei Platinen: der Hauptplatine `P-XTRV-A1 V2.0` im Gehäuse (Funk-SoC, Taster, Versorgungs- und Motorschaltung, Testpads) und der Displayplatine `P-XTRV-A2 V2.0` in der Frontplatte (Displaytreiber). Beide sind über ein 6-adriges Flachbandkabel (FFC) zwischen CON1 und CON2 verbunden (**Visually confirmed**).

<p align="center"><a href="diagrams/hardware-architecture.svg"><img src="diagrams/hardware-architecture.svg" alt="Blockdiagramm der Hardwarearchitektur" width="900"></a></p>

<p align="center"><a href="diagrams/board-interconnect.svg"><img src="diagrams/board-interconnect.svg" alt="Verbindung zwischen Haupt- und Displayplatine" width="900"></a></p>

Die Anordnung der Blöcke ist schematisch. Gestrichelte Verbindungen sind Annahmen; Leiterbahnen wurden nicht verfolgt und kein Durchgang gemessen. Die Diagramme sind auf Englisch beschriftet.

## 5. Analyse der Hauptplatine

### Oberseite (SoC-Seite)

<table>
<tr>
<td width="50%"><a href="images/original/04-main-pcb-top-soc-side.jpg"><img src="images/optimized/04-main-pcb-top-soc-side.jpg" alt="Hauptplatine, Oberseite"></a></td>
<td width="50%"><a href="images/annotated/04-main-pcb-top-soc-side-annotated.jpg"><img src="images/optimized/04-main-pcb-top-soc-side-annotated.jpg" alt="Hauptplatine, Oberseite, annotiert"></a></td>
</tr>
<tr>
<td><em>Abb. 5a – Hauptplatine P-XTRV-A1 V2.0, Oberseite, im Gehäuse eingebaut.</em></td>
<td><em>Abb. 5b – Annotierte Bauteile. Ein Produktions-2D-Code am Platinenrand wurde geschwärzt.</em></td>
</tr>
</table>

| Ref. | Beobachtung | Status |
|---|---|---|
| U4 | SoC im QFN48-Gehäuse, Beschriftung `MG24 / B010VI / B02K1Q / 2612` | Visually confirmed; dekodiert – Datasheet verified |
| Y1 | Quarz, Beschriftung `R39.0` (passt zu einem 39-MHz-HFXO-Quarz) | Beschriftung visually confirmed; Frequenz = Hypothese |
| L2–L8, C20–C36 | Passives Netzwerk neben dem SoC, vermutlich HF-Anpassung und Entkopplung | Hypothesis |
| CON1 | 6-poliger FFC-Steckverbinder zur Displayplatine | Visually confirmed |
| SW2, SW3 | Taster mit Messingstößel | Visually confirmed |
| SW1 | Schalter anderer Bauart, betätigt durch ein Kunststoffteil des Gehäuses | Visually confirmed; Funktion unbekannt |
| 4 durchkontaktierte Schlitze | Eingelötete Laschen, vermutlich durchgeführte Batteriekontakte | Hypothesis |
| Aufdrucke | `E324220 JS T-1`, UL-Zeichen, `94V-0`, `2611` | Visually confirmed |

### Unterseite (Batterie-/Testpunktseite)

<table>
<tr>
<td width="50%"><a href="images/original/06-main-pcb-bottom-test-points.jpg"><img src="images/optimized/06-main-pcb-bottom-test-points.jpg" alt="Hauptplatine, Unterseite mit Testpads"></a></td>
<td width="50%"><a href="images/annotated/06-main-pcb-bottom-test-points-annotated.jpg"><img src="images/optimized/06-main-pcb-bottom-test-points-annotated.jpg" alt="Hauptplatine, Unterseite, annotierte Testpads"></a></td>
</tr>
<tr>
<td><em>Abb. 6a – Unterseite der Hauptplatine mit Batteriekontakten, Testpads und dem zweiadrigen Kabel am Steckverbinder M1.</em></td>
<td><em>Abb. 6b – Annotierte Testpads (1–16) und Bauteile (17–22). Funktionen sind Hypothesen.</em></td>
</tr>
</table>

| Ref. | Beobachtung | Status |
|---|---|---|
| M1 | 2-poliger Steckverbinder mit rot/schwarzem Kabel in die Antriebseinheit; vermutlich der Ventilmotor | Steckverbinder visually confirmed; Motor = Hypothese |
| L1 | Leistungsinduktivität, Aufdruck `2R2` | Visually confirmed |
| U1 | 8-poliges IC neben L1; zusammen mit L1 vermutlich ein DC/DC-(Aufwärts-)Wandler | Hypothesis |
| U5, Q1, Q2, Q6, Q8, Q9 | Kleine 3-polige Bauteile; Q6/Q8/Q9 als Gruppe, möglicherweise eine Motortreiberstufe | Hypothesis |
| Weißes 2-poliges Bauteil (22) | Oberer Rand der Rückseite; leuchtet rot, wenn die Platine ohne Displayplatine versorgt wird – eine LED | LED **Measured** (leuchtend beobachtet); Bedeutung des roten Zustands unbekannt |
| BA+ / BA– | Batterie-Federkontakte | Visually confirmed |
| Kreisförmige Kontur | Bestückungsdruck-Kreis in Platinenmitte; Zweck unbekannt | Visually confirmed |
| Testpads | GND, VCC_MCU (teilweise lesbar), RST, RF, CLK, DIO, TX, RX, I2C-SDA, I2C-SCL, BAT+, BAT–, Power_EN, K1, K2, eine unleserliche Beschriftung | Siehe [Abschnitt 8](#8-identifizierte-testpunkte) |

Auf den Fotos wurde bisher kein Temperatursensor-IC identifiziert (siehe [offene Fragen](#14-offene-technische-fragen)).

## 6. Silicon Labs EFR32MG24 Mikrocontroller

<table>
<tr>
<td width="50%"><a href="images/original/05-efr32mg24-package-marking.jpg"><img src="images/optimized/05-efr32mg24-package-marking.jpg" alt="Nahaufnahme der EFR32MG24-Beschriftung"></a></td>
<td width="50%"><a href="images/annotated/05-efr32mg24-package-marking-annotated.jpg"><img src="images/optimized/05-efr32mg24-package-marking-annotated.jpg" alt="Dekodierte EFR32MG24-Beschriftung"></a></td>
</tr>
<tr>
<td><em>Abb. 7a – Gehäusebeschriftung von U4, hochaufgelöste Fassung verfügbar.</em></td>
<td><em>Abb. 7b – Beschriftung mithilfe des EFR32MG24-Datenblatts dekodiert.</em></td>
</tr>
</table>

Die Gehäusebeschriftung wurde mit dem EFR32MG24-Datenblatt dekodiert (Rev. 1.2, Abschnitt 8.3 „QFN48 Package Marking“ und Abbildung 2.1 „Ordering Code Key“):

| Zeile | Beschriftung | Bedeutung (Datenblatt) |
|---|---|---|
| 1 | `MG24` | Produktfamilie EFR32MG24 |
| 2 | `B010VI` | `B` = Secure Vault High · `010` = Feature-Code (Basiskonfiguration, 10-dBm-PA, kein HFCLKOUT) · `V` = 1536 kB Flash · `I` = –40 bis +125 °C |
| 3 | `B02K1Q` | Trace-/Fertigungscode; der erste Buchstabe ist die Bausteinrevision (B) |
| 4 | `2612` | Montagejahr und Kalenderwoche: 2026, KW 12 |

**Ergebnis: EFR32MG24B010F1536IM48** – aus der Beschriftung **Datasheet verified**; die elektronische Identifikation (Geräteinformation über SWD) ist **Not yet tested**.

> Korrektur der ursprünglichen Notizen: Zeile 2 lautet `B010VI`, nicht `B010V1` – das letzte Zeichen ist der Temperaturbereichs-Buchstabe `I`. Zeile 3 lautet auf der Nahaufnahme `B02K1Q`, nicht `B02K1A`.

| Parameter (Datenblatt, Bestelltabelle) | Wert |
|---|---|
| Kern | Arm Cortex-M33 mit DSP und FPU, bis 78 MHz |
| Flash / RAM | 1536 kB / 256 kB |
| Max. Sendeleistung | 10 dBm (Feature-Code `x1x`) |
| Sicherheit | Secure Vault High |
| Gehäuse | QFN48, 6 × 6 mm, 32 GPIO |
| Versorgungsbereich | 1,71 V bis 3,8 V (einzelne Versorgung) |
| Protokolle | Matter, OpenThread, Zigbee, Bluetooth LE, proprietär 2,4 GHz |
| Debug-Pins | PA01 = SWCLK (Pin 27), PA02 = SWDIO (Pin 28), PA03 = SWV (Pin 29), RESETn = Pin 13 |

**Bedeutung für die Sicherheit.** Secure Vault High bietet Secure Boot mit Root of Trust und Secure Loader (RTSL), sichere Debug-Sperre/-Entsperrung, sichere Schlüsselspeicherung und Manipulationsschutz. Das sind *Fähigkeiten* des Chips. Welche davon IKEA aktiviert hat (Debug-Lock, Secure Boot, permanente Sperre), ist **unbekannt** und muss als Erstes ermittelt werden – ausschließlich lesend. Siehe [Abschnitt 9](#9-swd-debug-schnittstelle) und [docs/firmware-analysis.md](docs/firmware-analysis.md).

## 7. Displayplatine und Displaycontroller

<table>
<tr>
<td width="50%"><a href="images/annotated/07-display-pcb-annotated.jpg"><img src="images/optimized/07-display-pcb-annotated.jpg" alt="Displayplatine, annotiert"></a></td>
<td width="50%"><a href="images/original/08-display-pcb-sm16020t-detail.jpg"><img src="images/optimized/08-display-pcb-sm16020t-detail.jpg" alt="Nahaufnahme des Displaycontrollers SM16020T"></a></td>
</tr>
<tr>
<td><em>Abb. 8a – Displayplatine P-XTRV-A2 V2.0 in der Frontplatte, annotiert. Ein Produktions-2D-Code wurde geschwärzt. <a href="images/original/07-display-pcb.jpg">Original ohne Annotation</a>.</em></td>
<td><em>Abb. 8b – U2 SM16020T, CON2 und die beschrifteten Pads I2C_SCL / I2C_SDA.</em></td>
</tr>
</table>

| Ref. | Beobachtung | Status |
|---|---|---|
| U2 | 20-poliges TSSOP, Beschriftung `SM16020T` / `AQCXRQAA06D` | Visually confirmed |
| Funktion von U2 | Konstantstrom-LED-Matrixtreiber (8 Segmente × 8 Stellen), 2,7–5,5 V, „Quasi-SPI (Zweidraht)“-Schnittstelle | Produktseite des Herstellers; Datenblatt noch nicht ausgewertet |
| Q3 | 3-poliges Bauteil mit Aufdruck `3407`; möglicherweise ein P-Kanal-MOSFET zum Schalten der Displayversorgung | Aufdruck visually confirmed; Funktion = Hypothese |
| CON2 | 6-poliger FFC-Steckverbinder, 6-adriges Kabel | Visually confirmed |
| Pads | `GND`, `3.3V`, `I2C_SCL`, `I2C_SDA`, ein Pad, dessen Beschriftung vom Flachbandkabel verdeckt ist | Visually confirmed |
| R8–R35 | Reihe von acht Widerständen neben U2 | Visually confirmed |
| Befestigung | Platine mit thermisch verstemmten Kunststoffzapfen befestigt | Visually confirmed |

> Korrektur der ursprünglichen Notizen: Der Hersteller beschreibt den SM16020T als **LED**-Matrixtreiber mit einer Zweidraht-Schnittstelle („Quasi-SPI“), nicht als I²C-LCD-Controller. Der Bestückungsdruck bezeichnet die Leitungen dennoch als `I2C_SCL` / `I2C_SDA`. Eine Beschriftung `POW_EN` war auf dem vorliegenden Foto der Displayplatine nicht zu finden; das Pad unter dem Flachbandkabel könnte sie tragen (**Hypothesis**).

## 8. Identifizierte Testpunkte

Alle folgenden Beschriftungen sind auf den Fotos **Visually confirmed**. Funktionszuordnungen sind eine **Hypothesis**, sofern nicht als **Measured** gekennzeichnet. Die Nummern beziehen sich auf Abb. 6b und Abb. 8a.

### Hauptplatine `P-XTRV-A1 V2.0`, Unterseite

| # | Beschriftung | Vermutete Funktion | Hinweise |
|---|---|---|---|
| 1 | `CLK` | SWD-Takt (SWCLK, PA01) | Ruhepegel ≈ 0 V (gemessen). Vierergruppe am Platinenrand mit DIO, TX, RX |
| 2 | `DIO` | SWD-Daten (SWDIO, PA02) | Ruhepegel 3,3 V (gemessen) |
| 3 | `RST` | SoC-Reset (RESETn) | Ruhepegel **1,8 V** (gemessen) – nicht mit 3,3 V treiben. Einzelnes Pad nahe dem oberen Rand |
| 4 | `GND` | Masse – **Measured**: Durchgang zum Batterie-Minuskontakt (BA–) | Beschriftung teilweise lesbar |
| 5 | `VCC_MCU` (?) | SoC-Versorgung, Kandidat für VTref | 3,3 V (gemessen, in dieser Messung gleich BAT+). Beschriftung teilweise lesbar |
| 6 | `TX` | UART Senden (vom SoC) | Ruhepegel 3,3 V (gemessen); Richtung nicht überprüft |
| 7 | `RX` | UART Empfangen (zum SoC) | Ruhepegel 3,3 V (gemessen); Richtung nicht überprüft |
| 8 | `I2C-SDA` | Busdaten, vermutlich zur Displayplatine | |
| 9 | `I2C-SCL` | Bustakt, vermutlich zur Displayplatine | |
| 10 | `BAT+` | Batterie plus | 3,3 V mit den verwendeten Zellen (gemessen) |
| 11 | `BAT-` | Batterie minus | |
| 12 | `Power_EN` | Versorgungsfreigabe (Display oder Peripherie?) | |
| 13 | `K2` | Unbekannt – möglicherweise Taster- oder Motor-Sensorleitung | |
| 14 | `K1` | Unbekannt – möglicherweise Taster- oder Motor-Sensorleitung | |
| 15 | unleserlich | Unbekannt | Neben dem weißen 2-poligen Bauteil |
| 16 | `RF` | HF-Testpunkt | **Kein Debug-Pad. Nicht anschließen.** |

**Measured (stromlos):** `CLK`, `DIO`, `RST`, `VCC_MCU?`, `TX` und `RX` haben keinen Durchgang zu `GND`. Ein direkter Kurzschluss gegen Masse ist damit ausgeschlossen, die Signale sind damit aber nicht identifiziert. **Measured (versorgt, Display nicht angeschlossen):** Ruhepegel wie oben angegeben. Siehe [Messprotokoll](docs/measurements.md).

### Displayplatine `P-XTRV-A2 V2.0`

| # | Beschriftung | Vermutete Funktion |
|---|---|---|
| 4 | `GND` | Masse |
| 5 | `3.3V` | Displayversorgung (nominal 3,3 V – nicht gemessen) |
| 6 | verdeckt | Unbekannt; Beschriftung vom Flachbandkabel verdeckt |
| 7 | `I2C_SCL` | Taktleitung der SM16020T-Schnittstelle |
| 8 | `I2C_SDA` | Datenleitung der SM16020T-Schnittstelle |

## 9. SWD-Debug-Schnittstelle

Die Pads `CLK`, `DIO`, `RST` und `GND` entsprechen dem SWD-Signalsatz des EFR32MG24. Die Zuordnung zu den SoC-Pins zeigt das folgende Diagramm; sie beruht ausschließlich auf Beschriftungen und Datenblatt.

<p align="center"><a href="diagrams/swd-pinout.svg"><img src="diagrams/swd-pinout.svg" alt="Vermutete SWD-Padbelegung" width="900"></a></p>

**Status:** Pads **Visually confirmed**; Funktionen der SoC-Pins **Datasheet verified**; Verbindung Pad ↔ Pin **Hypothesis**; Debug-Zugriff **Not yet tested**.

### Geplanter Anschluss eines J-Link

<p align="center"><a href="diagrams/jlink-connection.svg"><img src="diagrams/jlink-connection.svg" alt="Geplante J-Link-Verdrahtung" width="900"></a></p>

### Alternative: ESP32 als CMSIS-DAP-Debugger mit OpenOCD

<p align="center"><a href="diagrams/esp32-cmsis-dap-openocd.svg"><img src="diagrams/esp32-cmsis-dap-openocd.svg" alt="Verdrahtung ESP32 CMSIS-DAP und OpenOCD" width="900"></a></p>

**Stand des Debuggers:** Ein ESP32 wurde mit dieser Firmware beschrieben; OpenOCD (elaphureLink-Build v0.4.0, enthält `target/silabs/xg24.cfg`) verbindet sich per WLAN ohne usbip-Treiber mit ihm. Die Verbindung zum Thermostat ist **Not yet tested**. Details (Englisch): [docs/debug-interface.md](docs/debug-interface.md#probe-setup-in-use-verified-without-target).

OpenOCD 0.12.0 (das aktuelle Release) unterstützt das Flash der Series 2 nicht. Der Hauptzweig (master) von OpenOCD hat im Januar/Februar 2026 Unterstützung für Silicon Labs Series 2 erhalten, einschließlich `tcl/target/silabs/xg24.cfg`; erforderlich ist daher ein selbst gebautes OpenOCD aus master. Simplicity Commander, das Herstellerwerkzeug zum Auslesen von Sicherheitsstatus und OTP-Konfiguration, arbeitet nur mit J-Link-Adaptern.

### Sicheres Vorgehen

1. Zuerst messen (Batterien eingelegt, nichts angeschlossen): Spannung an `VCC_MCU?`, `CLK`, `DIO`, `RST`, `TX`, `RX` gegen `GND`. Beim untersuchten Exemplar: 3,3-V-Logik, `RST` bei 1,8 V ([Messprotokoll](docs/measurements.md)).
2. Zuerst GND verbinden, dann SWCLK und SWDIO. `RST` zunächst nicht anschließen – der Pin liegt im Ruhezustand bei 1,8 V und darf nicht mit 3,3 V getrieben werden. Niemals einen Versorgungsausgang des Adapters anschließen.
3. Nur lesen: Debug-Port identifizieren, Geräteinformationen und Status der Secure Engine auslesen (`commander device info`, `commander security status` oder in OpenOCD `dap info` und `silabs_s2_dci_read_se_status`).
4. Ergebnis dokumentieren, bevor irgendetwas anderes geschieht.

> [!CAUTION]
> **Keinen Mass Erase / Device Erase / Unlock ausführen.** Bei einem per Debug-Lock gesperrten Series-2-Baustein löscht „Erase Device“ den gesamten Haupt-Flash und RAM, bevor der Debug-Port wieder geöffnet wird. Bei Silicon-Labs-Matter-Geräten liegen im Haupt-Flash die Attestierungsdaten (DAC, PAI, Certification Declaration), die Inbetriebnahmedaten in NVM3 (u. a. Setup-Payload und SPAKE2+-Parameter) sowie Kalibrierdaten. Diese Daten sind gerätespezifisch und **nicht wiederherstellbar** – das Thermostat würde seine Matter-Identität dauerhaft verlieren. Werkzeuge wie J-Link *bieten* bei einem gesperrten Baustein unter Umständen automatisch einen Mass Erase an: ablehnen. Befehle wie `disabledeviceerase`, `writeconfig`, `writekey` oder `silabs_s2_dci_device_lock` sind irreversibel.

Details (Englisch): [docs/debug-interface.md](docs/debug-interface.md).

## 10. UART-Schnittstelle

Neben den SWD-Pads befinden sich zwei Pads mit der Beschriftung `TX` und `RX` (**Visually confirmed**). Beim EFR32MG24 lassen sich USART-/EUSART-Signale auf nahezu jeden GPIO legen; die Pins lassen sich daher nicht aus dem Datenblatt ableiten, die Funktion ist eine **Hypothesis**.

Geplant ist zunächst ein passives Vorgehen: Ruhepegel an `TX` messen, dann mit einem Logikanalysator beim Einschalten und bei Tastendrücken aufzeichnen, die Baudrate bestimmen und erst danach einen 3,3-V-tauglichen USB-UART-Adapter anschließen (TX/RX gekreuzt, gemeinsame Masse, keine Versorgung). Ob die Serien-Firmware ein Boot-Log ausgibt, eine Kommandozeile bietet oder ob im Gecko Bootloader eine UART-Schnittstelle aktiv ist, ist **Not yet tested**.

## 11. I²C-Kommunikation

Die Hauptplatine trägt `I2C-SDA` und `I2C-SCL`, die Displayplatine `I2C_SDA` und `I2C_SCL` (**Visually confirmed**). Wahrscheinlich handelt es sich um den Bus SoC ↔ Displaytreiber über das Flachbandkabel (**Hypothesis**). Der Hersteller des SM16020T beschreibt dessen Schnittstelle als „Quasi-SPI (Zweidraht)“. Das Protokoll kann daher I²C ähneln (Start/Stopp, Takt und Daten), ohne I²C-konform zu sein (Adressierung, ACK).

Geplant: passiver Mitschnitt mit einem Logikanalysator an den Displaypads bei Displaywechseln, Dekodierung mit einem generischen Zweidraht-/I²C-Decoder, Zuordnung der Befehle zu den Segmenten und Prüfung, ob weitere Teilnehmer am Bus hängen.

## 12. Mögliche Entwicklung alternativer Firmware

Die Machbarkeit hängt von noch offenen Ergebnissen ab:

| Voraussetzung | Status |
|---|---|
| SWD über die identifizierten Pads erreichbar | Not yet tested |
| Zustand der Debug-Sperre (offen / Standard-Lock / Secure-Lock / permanent) | Not yet tested |
| Secure Boot (RTSL) aktiv, und mit welchem Schlüssel | Not yet tested |
| Original-Firmware auslesbar und gesichert | Not yet tested |
| Motorsteuerung, Endlagen-/Stromerkennung und Ventilkalibrierung verstanden | Not yet tested |
| Displayprotokoll verstanden | Not yet tested |

Technische Optionen, sobald die Hardware verstanden ist (alle **Hypothesis**):

- **Matter over Thread** auf Basis des Silicon Labs Simplicity SDK oder **Zephyr** (unterstützt EFR32xG24). Eine Ersatz-Firmware kann die Attestierungsdaten von IKEA nicht legitim nutzen; die Inbetriebnahme bräuchte Entwicklungs-/Test-Attestierung, die nicht jeder Matter-Controller akzeptiert.
- **Zigbee** (vom EFR32MG24 unterstützt), etwa für Zigbee2MQTT oder ZHA.
- Eigene **OpenThread**-basierte Firmware mit Home-Assistant-Integration.

Einschränkungen: Ist Secure Boot mit einem IKEA-Schlüssel aktiv, startet unsignierte Firmware nicht, und ein „Erase Device“ entfernt die Secure-Boot-Konfiguration im OTP nicht. Ventilsteuerung und thermisches Verhalten müssen zunächst außerhalb des Heizkörpers validiert werden.

## 13. Geplante Untersuchungen

| # | Untersuchung | Status |
|---|---|---|
| 1 | Elektrische Verifikation der SWD-Testpunkte (Durchgang Pad ↔ SoC-Pin) | In Arbeit – GND bestätigt, keine Kurzschlüsse gegen GND |
| 2 | Messung der tatsächlichen Logikspannung (VCC_MCU, IOVDD, 3.3V-Pad) | Für die Hauptplatine erledigt: 3,3-V-Logik, RST 1,8 V; `3.3V`-Pad der Displayplatine noch nicht gemessen |
| 3 | Analyse der UART-Boot-Ausgaben | Geplant |
| 4 | ESP32 als CMSIS-DAP-Debugger | Debugger eingerichtet, ohne Zielgerät geprüft |
| 5 | Verbindung mittels OpenOCD (Build aus master, `target/silabs/xg24.cfg`) | Geplant |
| 6 | Identifikation des Debug-Port-Status (DAP-IDCODE, AP-Zugriff) | Geplant |
| 7 | Untersuchung der Secure-Boot-Konfiguration (nur lesend) | Geplant |
| 8 | Untersuchung des Debug-Lock-Status (nur lesend) | Geplant |
| 9 | Sicherung der Original-Firmware, sofern technisch möglich | Geplant |
| 10 | Analyse des Bootloaders | Geplant |
| 11 | Analyse der I²C-/Zweidraht-Displaykommunikation | Geplant |
| 12 | Analyse der Motorsteuerung | Geplant |
| 13 | Analyse der Ventilkalibrierung | Begonnen – [Matter-Sicht und Analyse des Ventilschließens](docs/matter-and-valve-closing.md) |
| 14 | Untersuchung der Temperaturregelung | Geplant |
| 15 | Machbarkeitsstudie für eine alternative Firmware | Geplant |
| 16 | Integration zusätzlicher Funktionen für Home Assistant | Geplant |

> [!CAUTION]
> Ein Mass Erase löscht möglicherweise individuelle Matter-Zertifikate, Kalibrierungsdaten und andere nicht wiederherstellbare Informationen. Die Schritte 6–9 erfolgen ausschließlich lesend.

## 14. Offene technische Fragen

- Ist SWD bei Seriengeräten offen, per Standard-Lock gesperrt, per Secure-Lock gesperrt oder permanent gesperrt?
- Ist Secure Boot aktiv? Ist das Anwendungsimage signiert, und verlangt der Gecko Bootloader signierte bzw. verschlüsselte GBL-Images?
- Ist das OTA-Image (`.ota` / GBL) verschlüsselt?
- Wo wird die Raumtemperatur gemessen – SoC-interner Sensor, ein bisher nicht gefundener externer Sensor oder ein NTC?
- Welche Funktion haben `K1`, `K2` und `Power_EN`? Was ist das unleserlich beschriftete Pad neben dem weißen 2-poligen Bauteil?
- Wie wird die Ventil-Endlage erkannt (Motorstrom, Schalter SW1, Encoder)?
- Wie ist die Pinbelegung des 6-adrigen Flachbandkabels, und welches Pad liegt auf der Displayplatine darunter verborgen?
- Ist der Displaybus echtes I²C oder das „Quasi-SPI“-Protokoll des SM16020T?
- Welche Hardware-Version meldet das Exemplar über Matter (Basic Information Cluster)? Wie hängt sie mit den `V2.0`-Platinen zusammen?
- Woraus wird die `3.3V`-Schiene versorgt – aus dem Wandler um L1/U1?

## 15. Mitwirkung durch die Community

Beiträge sind willkommen – insbesondere Messungen, Fotos anderer Exemplare oder Hardware-Revisionen, Logikanalysator-Mitschnitte und Quellen. Bitte [CONTRIBUTING.md](CONTRIBUTING.md) beachten: Für jede Aussage die Verifikationsstufe angeben, vor dem Hochladen von Fotos EXIF-Daten entfernen sowie QR-Codes, Setup-Codes und Seriennummern schwärzen und niemals Zugangsdaten oder Zertifikate von Geräten veröffentlichen.

## 16. Quellen und technische Referenzen

**Silicon Labs – EFR32MG24 und Series-2-Sicherheit**
- [EFR32MG24 Wireless SoC Family Data Sheet](https://www.silabs.com/documents/public/data-sheets/efr32mg24-datasheet.pdf) (Rev. 1.2, Oktober 2024) – Bestellcode-Schlüssel, QFN48-Pinbelegung, alternative Funktionen, Gehäusebeschriftung
- [EFR32xG24 Wireless SoC Reference Manual](https://www.silabs.com/documents/public/reference-manuals/efr32xg24-rm.pdf)
- [Secure Vault – Übersicht](https://www.silabs.com/security/secure-vault)
- [AN1190: Series 2 Secure Debug](https://www.silabs.com/documents/public/application-notes/an1190-efr32-secure-debug.pdf) · aktuelle Online-Fassung: [Series 2 and Series 3 Secure Debug](https://docs.silabs.com/zigbee/9.1.1/series2-secure-debug)
- [AN1218: Series 2 Secure Boot with RTSL](https://www.silabs.com/documents/public/application-notes/an1218-secure-boot-with-rtsl.pdf) · [Online-Fassung](https://docs.silabs.com/btmesh/9.1.0/series2-secure-boot-with-rtsl)
- [Programmierung von Series-2-Bausteinen über DCI und SWD](https://docs.silabs.com/zigbee/9.1.1/efr32-dci-swd-programming) (ersetzt AN1303)
- [UG489: Gecko Bootloader User's Guide for GSDK 4.0 and Higher](https://www.silabs.com/documents/public/user-guides/ug489-gecko-bootloader-user-guide-gsdk-4.pdf)
- [UG162: Simplicity Commander Reference Guide](https://www.silabs.com/documents/public/user-guides/ug162-simplicity-commander-reference-guide.pdf) · [Online-Dokumentation Simplicity Commander](https://docs.silabs.com/simplicity-commander/latest) · [Security-Befehle](https://docs.silabs.com/simplicity-commander/1.25.0/simplicity-commander-commands/security-commands)
- [Matter Provisioning – Speicherort von Attestierungs- und Inbetriebnahmedaten](https://docs.silabs.com/matter/2.8.1/matter-provisioning/matter-provisioning)

**Debug-Werkzeuge**
- [SEGGER J-Link Interface Description (20-polige Belegung)](https://www.segger.com/products/debug-probes/j-link/technology/interface-description/)
- [SEGGER Knowledge Base: Silicon Labs EFR32xG24](https://kb.segger.com/Silicon_Labs_EFR32xG24) · [EFx32 Series 2](https://kb.segger.com/Silicon_Labs_EFx32_Series_2)
- [OpenOCD-Dokumentation der Flash-Treiber (efm32)](https://openocd.org/doc/html/Flash-Commands.html) · [OpenOCD-Quellcode, `tcl/target/silabs/`](https://github.com/openocd-org/openocd/tree/master/tcl/target/silabs)
- [knieriem/openocd-efm32-series2](https://github.com/knieriem/openocd-efm32-series2) – früherer, separater Series-2-Flash-Treiber
- [windowsair/wireless-esp8266-dap](https://github.com/windowsair/wireless-esp8266-dap) – CMSIS-DAP-Firmware für ESP8266/ESP32/ESP32-C3/ESP32-S3
- [espressif/esp-usb-bridge](https://github.com/espressif/esp-usb-bridge) – CMSIS-DAP-SWD-Brücke für ESP32-S2/ESP32-S3

**Gerät, Firmware-Verteilung und Community**
- [IKEA-Produktseite LILJEBAGGE (DE)](https://www.ikea.com/de/de/p/liljebagge-thermostat-fuer-heizkoerper-weiss-smart-80622062/)
- [CSA DCL: Herstellereintrag IKEA](https://on.dcl.csa-iot.org/dcl/vendorinfo/vendors/4476) · [Modelleintrag LILJEBAGGE](https://on.dcl.csa-iot.org/dcl/model/models/4476/20480) · [Softwareversionen](https://on.dcl.csa-iot.org/dcl/model/versions/4476/20480)
- [Produktseite des Herstellers zum SM16020T](https://www.chinaasic.com/en/chipDetails/detail_570.html)
- [Home Assistant Core Issue 196913: LILJEBAGGE Firmware- und Matter-Interoperabilitätsprobleme](https://github.com/home-assistant/core/issues/196913)
- [Testbericht zu zehn LILJEBAGGE-Geräten, Firmware 1.1.6 (GitHub Gist)](https://gist.github.com/MaxRink/3723a6af762038f9d293b038a1cd3f54)
- [smarthomeassistent.de: LILJEBAGGE-Ventil schließt nicht](https://www.smarthomeassistent.de/ikea-liljebagge-firmware-ventil-schliesst-nicht/)
- [IKEA TIMMERFLOTTE Teardown (Home Assistant Community)](https://community.home-assistant.io/t/ikea-timmerflotte-teardown-matter-over-thread/1036715) – verwandtes IKEA-Matter-Gerät, ebenfalls mit EFR32MG24

Ein Verifikationsprotokoll, welche Quelle welche Aussage belegt, befindet sich in [docs/research-notes.md](docs/research-notes.md).

## Haftungsausschluss

Dieses Repository dokumentiert unabhängige Forschung zu Bildungs- und Interoperabilitätszwecken. **Die Nutzung sämtlicher Informationen erfolgt ausschließlich auf eigene Gefahr.**

- Das Öffnen des Geräts, das Anschließen von Mess- oder Debug-Geräten sowie das Verändern oder Ersetzen der Firmware kann das Thermostat dauerhaft beschädigen, unbrauchbar machen und gerätespezifische Daten wie Matter-Zertifikate und Kalibrierwerte unwiederbringlich löschen. Gewährleistungs- und Garantieansprüche werden dadurch in der Regel beeinträchtigt.
- Ein geöffnetes, verändertes oder mit experimenteller Firmware betriebenes Thermostat kann das Ventil fehlerhaft steuern. Dies kann zu Überhitzung, Frostschäden, Wasserschäden, erhöhten Energiekosten oder sonstigen Sachschäden führen. Veränderte Geräte nicht unbeaufsichtigt am Heizkörper betreiben.
- Alle Inhalte werden ohne Gewähr bereitgestellt, insbesondere ohne Gewähr für Richtigkeit, Vollständigkeit oder Eignung für einen bestimmten Zweck. Als Hypothese oder ungetestet gekennzeichnete Angaben können falsch sein.
- Soweit gesetzlich zulässig, übernehmen die Autoren und Mitwirkenden keine Haftung für unmittelbare oder mittelbare Schäden, Datenverluste oder Folgeschäden, die aus der Nutzung dieser Informationen entstehen. Die zwingende gesetzliche Haftung – insbesondere bei Vorsatz, grober Fahrlässigkeit sowie bei Verletzung von Leben, Körper oder Gesundheit – bleibt unberührt.
- Ein verändertes Gerät entspricht möglicherweise nicht mehr der Konformitätserklärung des Herstellers oder funkrechtlichen Vorschriften. Für die Einhaltung geltenden Rechts ist jeder selbst verantwortlich.
- IKEA, LILJEBAGGE, Silicon Labs, EFR32, Matter, Thread, J-Link und weitere Bezeichnungen sind Marken ihrer jeweiligen Inhaber. Sie werden hier ausschließlich zur Identifikation der Hardware und Werkzeuge verwendet.

Der vollständige zweisprachige Text steht in [DISCLAIMER.md](DISCLAIMER.md).

## Lizenz

| Inhalt | Lizenz |
|---|---|
| Dokumentation, Fotos (`images/`) und Diagramme (`diagrams/`) | [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](LICENSE-docs) |
| Quellcode (Skripte, Werkzeuge, Firmware), sofern hinzugefügt | [MIT](LICENSE) |

Vorgeschlagene Namensnennung: *„IKEA LILJEBAGGE E2497 – Hardware Teardown and Reverse Engineering“, R0b1nH00d-L00t3r, https://github.com/R0b1nH00d-L00t3r/liljebagge-e2497, CC BY 4.0.*

Die Lizenzen gewähren keine Rechte an Marken oder Logos Dritter (zum Beispiel IKEA oder Silicon Labs), die auf den Fotos sichtbar oder im Text genannt sind. Rechtlich maßgeblich sind die englischen Lizenztexte.

## Aufbau des Repositorys

```
liljebagge-e2497/
├── README.md / README.de.md     Hauptdokumentation (EN / DE)
├── DISCLAIMER.md                Haftungsausschluss (EN / DE)
├── LICENSE                      MIT-Lizenz für Code
├── LICENSE-docs                 CC BY 4.0 für Dokumentation, Bilder, Diagramme
├── CONTRIBUTING.md              Mitwirkung, Regeln für Fotos und Daten
├── CHANGELOG.md
├── docs/                        Detaillierte technische Notizen (Englisch)
├── images/
│   ├── original/                Volle Auflösung, Metadaten entfernt, Codes geschwärzt
│   ├── optimized/               Zugeschnittene und optimierte Fassungen für die READMEs
│   └── annotated/               Annotierte Fassungen in voller Auflösung
└── diagrams/                    SVG-Diagramme
```

