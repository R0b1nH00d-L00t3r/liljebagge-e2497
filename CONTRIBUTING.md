# Contributing

[English](#english) | [Deutsch](#deutsch)

## English

Contributions are welcome: measurements, photographs of other samples and hardware revisions, logic-analyser captures, corrections and references.

### Ground rules

1. **State the verification level** of every technical claim: *Visually confirmed*, *Datasheet verified*, *Measured*, *Hypothesis* or *Not yet tested* (see the [README](README.md#verification-levels)). Describe how you measured something (instrument, conditions).
2. **Cite sources.** Link original documents (manufacturer data sheets, application notes, source code). Do not add unverified claims as facts.
3. **No destructive steps without a clear warning.** Do not propose mass erase, unlock or OTP-writing commands as part of a procedure.
4. **Keep the two README languages equivalent.** If you change `README.md`, change `README.de.md` accordingly (or say in the pull request that a translation is still needed).

### Photos

Before uploading a photo:

- remove all EXIF/XMP metadata (GPS position, camera serial number);
- redact the Matter QR code, the numeric setup code, serial numbers, MAC/EUI-64 addresses and any other device-specific code – with a solid fill, not with blur;
- add the full-resolution file to `images/original/` and, if it is shown in a README, a version at most 1000 px wide to `images/optimized/`;
- use descriptive file names: `NN-board-or-part-description.jpg`.

### Data you must never publish

Firmware dumps or memory reads from a device (they contain device-specific attestation keys and certificates), Matter setup codes, Thread network credentials, or any private keys.

### Workflow

Open an issue to discuss larger changes. For pull requests, keep one topic per pull request and describe what was verified and how.

### Licensing of contributions

By submitting a contribution you agree that documentation, photographs and diagrams are licensed under [CC BY 4.0](LICENSE-docs) and code under the [MIT licence](LICENSE), and you confirm that you have the right to do so (for example, that you took the photographs yourself).

---

## Deutsch

Beiträge sind willkommen: Messungen, Fotos weiterer Exemplare und Hardware-Revisionen, Logikanalysator-Mitschnitte, Korrekturen und Quellen.

### Grundregeln

1. **Verifikationsstufe angeben** für jede technische Aussage: *Visually confirmed*, *Datasheet verified*, *Measured*, *Hypothesis* oder *Not yet tested* (siehe [README.de.md](README.de.md#verifikationsstufen)). Messungen nachvollziehbar beschreiben (Messgerät, Bedingungen).
2. **Quellen angeben.** Originaldokumente verlinken (Datenblätter, Application Notes, Quellcode). Keine ungeprüften Angaben als Tatsachen aufnehmen.
3. **Keine destruktiven Schritte ohne deutliche Warnung.** Mass Erase, Unlock oder OTP-Schreibbefehle nicht als Teil einer Anleitung vorschlagen.
4. **Beide README-Sprachfassungen gleichwertig halten.** Änderungen an `README.md` auch in `README.de.md` übernehmen (oder im Pull Request vermerken, dass die Übersetzung noch fehlt).

### Fotos

Vor dem Hochladen:

- sämtliche EXIF-/XMP-Metadaten entfernen (GPS-Position, Kameraseriennummer);
- Matter-QR-Code, numerischen Setup-Code, Seriennummern, MAC-/EUI-64-Adressen und sonstige gerätespezifische Codes schwärzen – mit vollflächiger Füllung, nicht mit Weichzeichner;
- die hochaufgelöste Datei in `images/original/` ablegen und, falls sie in einer README erscheint, eine höchstens 1000 px breite Fassung in `images/optimized/`;
- aussagekräftige Dateinamen verwenden: `NN-platine-oder-bauteil-beschreibung.jpg` (Dateinamen auf Englisch).

### Daten, die niemals veröffentlicht werden dürfen

Firmware-Dumps oder Speicherauszüge eines Geräts (sie enthalten gerätespezifische Attestierungsschlüssel und Zertifikate), Matter-Setup-Codes, Thread-Netzwerkzugangsdaten oder private Schlüssel jeglicher Art.

### Ablauf

Größere Änderungen bitte zuerst in einem Issue besprechen. Pro Pull Request ein Thema; beschreiben, was wie überprüft wurde.

### Lizenzierung von Beiträgen

Mit dem Einreichen eines Beitrags erklärst du dich damit einverstanden, dass Dokumentation, Fotos und Diagramme unter [CC BY 4.0](LICENSE-docs) und Code unter der [MIT-Lizenz](LICENSE) stehen, und bestätigst, dass du dazu berechtigt bist (zum Beispiel, weil du die Fotos selbst aufgenommen hast).
