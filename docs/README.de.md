# DecoStretch 2.5.2

**Dekorrelationsstreckung zur Erforschung von Felskunst · Windows 10 und 11 x64**

Version 2.5.2 · Ilya Starkov (Старков Илья)

[Русский](README.ru.md) · [English](../README.md) · [Español](README.es.md) · **Deutsch** · [Français](README.fr.md) · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [हिन्दी](README.hi.md)

DecoStretch ist ein kostenloses Programm zur digitalen Untersuchung von Felskunst mittels Dekorrelationsstreckung (Decorrelation Stretch). Es richtet sich an Archäologen, Restauratoren, Heimatforscher und Forschende des Kulturerbes. Es verstärkt schwache Farbunterschiede und macht Pigmentspuren, verblasste Bilder und Merkmale von Gesteinsoberflächen sichtbar.

Oberfläche, Kommandozeile und Verarbeitung sind in Rust implementiert. CUDA benötigt einen kompatiblen NVIDIA-Treiber.

![Arbeitsfenster von DecoStretch](../image/decostretch_work_window.webp)

*Arbeitsfenster von DecoStretch*

Öffnen Sie ein Foto oder ziehen Sie es in die Ansicht „Original“. Wählen Sie den Farbraum, stellen Sie die Verarbeitung ein, vergleichen Sie die Bilder und speichern Sie eine separate Kopie. Die Ergebnisfarben helfen bei der Interpretation des Fotos.

Funktionen:

- 24 Verarbeitungsmodi.
- Vorverarbeitung: Beleuchtungsausgleich (Gauß-Hintergrund, Bandpassfilter, gleitendes Paraboloid, rollende Kugel), Autokontrast mit einstellbarer Beschneidung und Farbabgleich (graue Welt, Weißpunkt oder manuelle Temperatur und Farbton).
- Zusatzverarbeitung: RGB-, LAB-Helligkeits- oder Einzelkanalinversion; Farbtonverschiebung (±180°); Quick Fix (lokaler CLAHE-Kontrast und erhöhte Sättigung).
- Seitenleiste mit Bereichen für Einstellungen, Korrektur und Analyse; ROI zur Berechnung der Dekorrelation anhand eines ausgewählten Bereichs, RGB-Histogramme, Kanalstatistik, Kovarianz- und Korrelationsmatrizen, Pixelinspektor.
- Einstellbare Intensität, Zielstandardabweichung, Rauschunterdrückung und Kanalnormalisierung.
- Synchroner Vergleich, Mausrad-Zoom, Verschieben mit der linken Maustaste und Einpassen mit der rechten.
- Stapelverarbeitung.
- Export wissenschaftlicher Berichte als HTML, CSV und JSON. Speichern und Wiederherstellen von Verarbeitungseinstellungen aus JSON.
- Optimierung der CPU-Berechnungen und Beschleunigung der sRGB-Umwandlung (LUT).
- Neun Verarbeitungsvorgaben zur Untersuchung verschiedener Pigmente.
- Mehrsprachige Benutzeroberfläche.
- Automatisierte mathematische und technische Validierung.
- Vergleich der Verarbeitungsergebnisse von CPU und CUDA.
- Vergleich von Bildern mit unabhängigen Referenzen.
- Quantitative Bildqualitätsmetriken.
- Prüfung der Genauigkeit von Pigmentannotationen.

![Automatische Profilwahl in DecoStretch](../image/decostretch_automatic.webp)

*Automatische Profilwahl in DecoStretch*

![Synchroner Zoom in beiden Ansichten](../image/decostretch_zoom.webp)

*Synchroner Zoom in beiden Ansichten*

![Bis zu sechs Verarbeitungsmodi mit synchronem Zoom vergleichen](../image/decostretch_compare.webp)

*Bis zu sechs Verarbeitungsmodi mit synchronem Zoom vergleichen*

## Installation

Laden Sie das Installationsprogramm aus den GitHub-Releases herunter. Entpacken Sie für die portable Version das ZIP und starten Sie `decostretch-gui.exe`. [GitHub Releases](https://github.com/ipbatman/DecoStretch/releases)

Einstellungen werden automatisch gespeichert. Die Statusleiste zeigt die aktive Voreinstellung oder Benutzerdefiniert. Datei → Einstellungen zurücksetzen stellt die Standardwerte wieder her.

## Funktionsprinzip

In einem gewöhnlichen Foto sind Farbkanäle häufig korreliert: Änderungen der Beleuchtung oder des Farbtons verursachen ähnliche Änderungen mehrerer Farbkomponenten. Die Dekorrelationsstreckung nutzt Pixelstatistiken, um diese zusammenhängenden Änderungen zu trennen und im Original schwer erkennbare Unterschiede zu verstärken.

1. Das Programm wandelt RGB in den ausgewählten Arbeitsfarbraum um.
2. Es berechnet die Kanalmittelwerte und die Kovarianz- oder Korrelationsmatrix.
3. Mithilfe der Hauptkomponentenanalyse (PCA) bestimmt es die Richtungen maximaler und minimaler Streuung.
4. Es skaliert die Komponenten unter Berücksichtigung der Zielstandardabweichung und Rauschunterdrückung.
5. Es mischt das Streckungsergebnis entsprechend der gewählten Intensität mit den ursprünglichen Werten im Arbeitsfarbraum und wandelt zurück in RGB.

Für Modi mit festen Matrizen verwendet das Programm vordefinierte Koeffizienten anstelle einer PCA-Berechnung.

## Verarbeitungseinstellungen

| Parameter | Zweck |
|---|---|
| Farbraum | Wählt die mathematische Farbdarstellung und das Verstärkungsprofil. |
| Intensität | Bestimmt den Mischungsgrad des Dekorrelationsergebnisses mit dem Bild vor der Dekorrelation. 0% deaktiviert die Streckung; 100% wendet sie vollständig an. |
| Zielstandardabweichung | Bestimmt die gewünschte Streuung der Hauptkomponentenwerte im Arbeitsfarbraum. Eine Erhöhung verstärkt meist den Farbkontrast und erhöht das Sättigungsrisiko. |
| Rauschunterdrückung | Begrenzt die Verstärkung von Richtungen mit sehr geringer Varianz, in denen Kamera- oder Kompressionsrauschen dominieren kann. |
| Kanalnormalisierung | Berücksichtigt die relative Streuung der Kanäle bei der Berechnung der Korrelationsmatrix. In ASTER obligatorisch. |

Ein ROI begrenzt die Stichprobe für die Statistik. Die Transformation wirkt auf das gesamte Bild. Auf der Kommandozeile kann eine Maske die Stichprobe weiter eingrenzen.

### Verarbeitungsmodi von DecoStretch

CRGB, RGB0 und LABI verwenden feste Matrizen mit einer einstellbaren Skalierung anstelle der Zielabweichung. Farbnamen helfen bei der Profilwahl. Pigmente müssen mit unabhängigen Verfahren bestimmt werden.
Das Programm unterstützt 24 Modi, darunter dynamische Dekorrelationsstreckung und feste Matrizen.

| Modus | Eigenschaften und Anwendungen |
|---|---|
| **RGB** | Die Verarbeitung erfolgt direkt im RGB-Farbraum aus Rot-, Grün- und Blaukanälen. Der Modus verstärkt Unterschiede zwischen Farbkanälen und eignet sich zur ersten Fotoanalyse, Untersuchung mineralischer Einschlüsse, Gesteinsunregelmäßigkeiten und Spuren von Pigmenten unbekannter Herkunft. |
| **LAB** | Verwendet den CIE L*a*b*-Farbraum mit drei Komponenten: L* Helligkeit, a* Grün-Rot-Achse und b* Blau-Gelb-Achse. Die Trennung von Helligkeit und Farbmerkmalen ermöglicht eine wirksame Analyse schwacher Farbunterschiede. LAB eignet sich für die meisten Felskunstfotos und ist der Standardmodus in DecoStretch. |
| **YDS** | Modifizierter YUV-Farbraum zur allgemeinen Verstärkung von Farbunterschieden und Erkennung schwacher gelber Pigmente. Anwendungen: gelber Ocker, schwer erkennbare Felsbilder, verblasste Farbstoffspuren und erste Analyse von Gesteinsoberflächen. |
| **YBR** | Modifizierter YUV-Farbraum zur Hervorhebung roter und rotbrauner Töne. Anwendungen: roter Ocker, eisenhaltige Pigmente, Hämatitspuren und alte rote Zeichnungen. |
| **YBK** | Modifizierter YUV-Farbraum, der bestimmte Unterschiede zwischen dunklen, blauen und gelben Tönen hervorhebt. Anwendungen: Holzkohlespuren, schwarze und blaue Pigmente, gelber Ocker und dunkle Bilder auf ungleichmäßigen Oberflächen. |
| **LDS** | Modifizierter LAB-Farbraum. Geeignet zur allgemeinen Fotoanalyse und Erkennung schwacher Gelbtöne. Besonders nützlich für verblasste Bilder und Pigmente, deren Farbe dem umgebenden Gestein ähnelt. |
| **LRE** | Modifizierter LAB-Farbraum zur Verstärkung roter Töne. Dient zur Untersuchung von rotem Ocker, Hämatit, rotbraunen Zeichnungen und schlecht erhaltenen Spuren alter Malerei. |
| **ASTER** | Basiert auf der Dekorrelationsstreckung zur Verarbeitung multispektraler Fernerkundungsdaten der Erde. Beschrieben im NASA/JPL-Dokument Algorithm Theoretical Basis Document for Decorrelation Stretch, Version 2.2 vom 15. August 1996. |
| **YRE** | Intensives Rotprofil auf Basis modifizierten YUV. Dient zur Suche nach schwachen roten Spuren auf Stein; übermäßige Verstärkung kann Sättigung und Rauschen erhöhen. |
| **YRD** | Rotpigmentprofil im modifizierten YUV. Alternative zu YRE für roten Ocker, rotbraune Linien und Flecken; verwendet andere Transformationskoeffizienten. |
| **LRD** | Rotpigmentprofil im modifizierten LAB. Verändert die Beziehung zwischen Helligkeit und Farbkomponenten; nützlich zum Vergleich roter Spuren mit ungleichmäßigem Gesteinshintergrund. |
| **YYE** | Profil gelber und gelbbrauner Töne im modifizierten YUV. Zur Untersuchung schwacher Spuren gelben Ockers und bräunlicher Zeichnungen. |
| **LYE** | Profil gelber und gelbbrauner Töne im modifizierten LAB. Verändert die Skalierung der Farbkomponenten und deren Helligkeitsbezug und bietet eine alternative Darstellung gelber Pigmente. |
| **YWE** | Profil weißer und heller Pigmente im modifizierten YUV. Hilft beim Vergleich schwacher Farbunterschiede zwischen hellen Strichen und der umgebenden Oberfläche. |
| **LWE** | Weißpigmentprofil im modifizierten LAB. Nutzt den Zusammenhang zwischen Helligkeit und Buntheit zur Suche nach hellen Spuren auf ungleichmäßigem Stein; ergänzt YWE. |
| **YBL** | Profil schwarzer und grüner Töne im modifizierten YUV. Dient zur Untersuchung dunkler Linien, schwacher grünlicher Spuren und ihrer Grenzen zum Gestein. |
| **YBG** | Grünprofil im modifizierten YUV. Alternative Transformation zur Suche nach schwachen grünlichen Unterschieden; kann auch natürliche Beläge verstärken. |
| **LBK** | Profil schwarzer und dunkler Pigmente im modifizierten LAB. Dient zum Vergleich dunkler Spuren und unterschiedlich beleuchteter Hintergründe. |
| **LBL** | Alternatives Schwarzpigmentprofil im modifizierten LAB. Unterscheidet sich von LBK durch andere Koeffizienten der Helligkeits-Buntheits-Beziehung; nützlich zum Vergleich kontrastarmer dunkler Details. |
| **YUV** | Universelle Dekorrelationsstreckung in einer Variante des Luminanz- und Farbdifferenzraums. Geeignet zur ersten Untersuchung unbekannter Farbtöne und zum Vergleich mit RGB und LAB. |
| **LAX** | Universelle LAB-Variante mit verringerter Skalierung der Farbkomponenten im Arbeitsfarbraum. Ermöglicht eine alternative Verteilung der Licht- und Farbverstärkung gegenüber gewöhnlichem LAB. |
| **CRGB** | Feste RGB-Matrix für schwache Rottöne. Nutzt vordefinierte Kanalmischkoeffizienten; geeignet zum Vergleich verblasster roter Malerei auf verschiedenen Fotos. |
| **RGB0** | Feste RGB-Matrix zur Verstärkung roter Töne. Alternative zu CRGB mit anderen Koeffizienten; nützlich zum Vergleich der Sichtbarkeit roter Details. |
| **LABI** | Spezielle feste LAB-Matrix zur inversionsähnlichen Farbdarstellung. Dient zur zusätzlichen visuellen Analyse und Erkennung von Unterschieden zwischen Bereichen; entspricht nicht einem gewöhnlichen RGB-Negativ. |

CRGB, RGB0 und LABI verwenden statt der Zielabweichung die Skalierung der festen Matrix (standardmäßig 15); Normalisierung und Rauschunterdrückung entfallen.

## Lokale adaptive Streckung und 16-Bit-Verarbeitung

L-DCS kombiniert interpolierte lokale Transformationen mit dem globalen Ergebnis. Die Fenstergröße beträgt 16–2048 Quellpixel (Standard 256), der lokale Anteil standardmäßig 0,65. L-DCS unterstützt 21 adaptive Profile.

Für 16-Bit-PNG/TIFF schaltet Ansicht → Vorschau-Bittiefe zwischen 8 und 16 Bit um und berechnet die Vorschau mit Fortschrittsanzeige neu. Im 8-Bit-Modus werden die Eingangswerte vor der Berechnung gerundet. Export und Forschungsberichte verwenden die ursprüngliche Bittiefe. Speichern Sie RGB16 als PNG oder TIFF.

Dekodierte Bilder liegen im RAM. Die globale Verarbeitung verwendet eine Matrix. CUDA benötigt für die lokale Statistik den gesamten Eingabeframe im Grafikspeicher.

## Bildkorrektur

Korrekturparameter werden automatisch angewendet, sobald gültige Werte geändert werden.

| Werkzeug | Zweck |
|---|---|
| Gauß-Hintergrund | Ausgleich sanfter Beleuchtungsunterschiede. |
| Bandpassfilter | Abschwächung großflächiger Hintergrundstrukturen und feiner Rauschschwankungen. |
| Gleitendes Paraboloid / rollende Kugel | Näherungsweise Schätzung eines ungleichmäßigen Hintergrunds mittels morphologischer Öffnung. |
| Graue Welt | Kanalausgleich anhand ihrer Mittelwerte. |
| Weißpunkt | Ausgleich anhand der oberen Perzentile der Kanalverteilungen. |
| Manueller Abgleich | Einstellung von Temperatur, Farbton und Korrekturstärke. |
| Autokontrast | Erweiterung des Helligkeitsbereichs mit einstellbarer Beschneidung von Extremwerten. |
| Inversion | RGB-Negativ, Inversion der LAB-Helligkeit oder einzelner Kanäle. |
| Hue Shift | Zyklische Farbtonverschiebung von -180° bis +180°. |
| Quick Fix | Lokale CLAHE-Kontrastverstärkung der LAB-Helligkeit mit anschließender Sättigungsverstärkung. |

Reihenfolge: Beleuchtungsausgleich → Farbabgleich → Autokontrast → Inversion → Dekorrelationsstreckung → Quick Fix → Farbtonverschiebung. Sind Korrekturen deaktiviert, führt das Programm nur den gewählten Streckungsmodus aus.

## Analysewerkzeuge

- **ROI (Region of Interest).** Markieren Sie ein Rechteck im Original, um die Transformationsstatistik für den interessierenden Bereich zu berechnen. Das Programm wendet die berechnete Transformation auf das gesamte Bild an. Das ist nützlich, wenn umgebendes Gestein oder ungleichmäßige Bereiche die globale Statistik beeinflussen.
- **RGB-Histogramme.** Zeigen die Verteilung der Rot-, Grün- und Blaukanalwerte im Original und Ergebnis.
- **Kanalstatistik.** Ermöglicht den Vergleich von Mittelwerten, Standardabweichungen, Kovarianz und Korrelation.
- **Pixelinspektor.** Zeigt Koordinaten und RGB-Werte unter dem Zeiger im Original und im verarbeiteten Bild.

### CUDA-Benchmark unter Windows

Bei einem TIFF mit 5472 × 3648 Pixeln und einer RTX 5070 betrugen die Medianzeiten für LAB 1,410 s (CPU) und 1,125 s (CUDA), für LAB + L-DCS 1,636 s und 1,163 s. Der RGB8/RGB16-Selbsttest ergab 24 erfolgreiche CPU-Prüfungen und 90 CPU/CUDA-Vergleiche ohne Kanalabweichung. [TIFF · Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cerro_Pach%C3%B3n_Petrogplyphs_(2025_05_05_Pachon_Petroglyphs_1-CC).tiff)

| Modus | CPU | CUDA | Beschleunigung |
|---|---:|---:|---:|
| LAB | 1,410 s | 1,125 s | 1,25× |
| LAB + L-DCS | 1,636 s | 1,163 s | 1,41× |

## Forschungswerkzeuge

Markieren Sie Pigment und Hintergrund mit Pinsel oder Radierer. Beide Masken lassen sich löschen, wiederherstellen und als PNG exportieren. Speichern Sie benannte Rechtecke als JSON und übernehmen Sie ihre Statistik in Berichte.

Die Automatik bewertet 24 globale oder 21 lokale Profile für fünf Forschungsziele. Wählen Sie mit ↑/↓ und wenden Sie das Profil in voller Auflösung an. Die Vergleichsansicht bietet 2, 4 oder 6 synchron skalierbare Felder und PNG-Kontaktbögen. RGB Δ und ΔE00 zeigen Farbunterschiede.

[AUTO_SELECTION.md](AUTO_SELECTION.md) · [COMPARISON.md](COMPARISON.md)

## Versionshinweise

| Version | Wichtigste Änderungen |
|---|---|
| 2.5.2 | Automatische Speicherung, aktive Voreinstellung und Zurücksetzen. |
| 2.5.1 | CUDA für RGB16 und L-DCS sowie Neuberechnung der 8-/16-Bit-Vorschau. |
| 2.5.0 | L-DCS und durchgängige RGB16-Verarbeitung. |
| 2.4.1–2.4.7 | Verbesserungen an Oberfläche und Bedienung |
| 2.4.0 | Maskeneditor, mehrere Interessensbereiche und lokale Statistik. |
| 2.3.5 | Automatische Profilwahl<br>Bereichsauswahl für die automatische Analyse, Zoomen und Verschieben der Ergebnisse<br>Vergleichsansicht, Kontaktbögen und Differenzkarten<br>Kompakte Oberfläche<br>Vereinfachte Hilfe- und Ansichtsmenüs; korrigiertes Scrollen |
| 2.1.2 | Release-Überprüfbarkeit und Sicherheit der Verteilung |
| 2.1.1 | Forschungs-Stapelverarbeitung |
| 2.1.0 | Vergleichende Validierung mit externen Implementierungen (laufend) |
| 2.0.0 | Wissenschaftliche Validierung und umfassende Tests (laufend) |

## Systemanforderungen

| Komponente | Empfohlene Mindestkonfiguration | Empfohlene Konfiguration |
|---|---|---|
| Betriebssystem | Windows 10 und 11 x64 | Windows 10 und 11 x64 |
| Prozessor | Intel / AMD, 2 Kerne | 4–8 Kerne oder mehr |
| Arbeitsspeicher | 8 GB | 16–32 GB oder mehr |
| Freier Speicherplatz | 1 GB | 5 GB oder mehr, SSD |
| Bildschirm | 1280 × 900 | 1920 × 1080 oder höher |

## Grenzen der Methode

Dekorrelationsstreckung kann Rauschen, natürliche Beläge, mineralische Einschlüsse und Kompressionsartefakte verstärken. Verarbeitungsergebnisse allein belegen weder die chemische Zusammensetzung noch Herkunft oder Alter eines Pigments.

## Validierung der Ergebnisse

DecoStretch 2.0.0 hat eine interne mathematische und technische Validierung durchlaufen, die 230 automatisierte Prüfungen, die Prüfung von 24 Verarbeitungsmodi, die Analyse von 200 synthetischen Bildern und den Vergleich mit unabhängigen mathematischen Referenzen umfasst. Das Programm bietet Werkzeuge für reproduzierbare Forschung und weitere unabhängige wissenschaftliche Validierung.

- [Protokoll der wissenschaftlichen Validierung](VALIDATION.md)
- [Ergebnisse der automatisierten Prüfungen](validation-results/DecoStretch-2.0.0-suite.html)

Die unabhängige wissenschaftliche Validierung läuft weiter. Interne technische Prüfungen ersetzen keine fachliche Bewertung der Ergebnisse.

## Reproduzierbarkeit der Forschung

DecoStretch speichert Verarbeitungseinstellungen in JSON und exportiert statistische Kennzahlen und Analyseergebnisse in JSON, CSV und HTML. SHA-256-Prüfsummen ermöglichen die Überprüfung der Identität dekodierter RGB-Pixel von Original und verarbeitetem Bild bei wiederholten Berechnungen.

## Forschungs-Stapelverarbeitung

Forschungsstapel erzeugen PNG in voller Auflösung mit 24 globalen Profilen und Berichte in JSON und HTML. Maskenpaare liefern CNR und SNR. Einzelberichte sind auch als CSV verfügbar.

## Prüfung des Installationsprogramms

`DecoStretch-Setup-2.5.2.exe` · Bei der Prüfung vom 12.12.2026 meldeten die Scanner keinen Fund für dieses Installationsprogramm.

[VirusTotal · 0/69](https://www.virustotal.com/gui/file/df48edf7209ae9e8b6f3694c7f387833f03b624e47d89d3dcdf46483805df62f/detection) · [SHA-256](../SHA256SUMS.txt) · [SECURITY_REPORT.md](../SECURITY_REPORT.md)

- [Sicherheitsrichtlinie](../SECURITY.md)
- [Datenschutzrichtlinie](../PRIVACY.md)
- [Sicherheitsprüfbericht](../SECURITY_REPORT.md)

## Zitieren, Lizenzen, Rückmeldungen

Geben Sie bei wissenschaftlicher Nutzung von DecoStretch Autor, Programmname, Version und Verarbeitungseinstellungen an. Bibliografische Angaben stehen in [CITATION.cff](../CITATION.cff).

Beispiel:
> Starkov, I. (2026). DecoStretch (Version 2.5.2) [Computer software].

Informationen zu Bibliotheken Dritter, Quellen der mathematischen Transformationen und den entsprechenden Lizenzen finden sich in [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

[Lizenz](../LICENSE.md)

Im Bereich Issues auf GitHub können Sie Fehler melden, neue Funktionen vorschlagen oder Forschungsergebnisse teilen.

Autor: Ilya Starkov
E-Mail: [ipbatman69@gmail.com](mailto:ipbatman69@gmail.com)

## Quellen

- Ronald E. Alley, *Algorithm Theoretical Basis Document for Decorrelation Stretch*, version 2.2, NASA/JPL, 1996.
- Jon Harman, [DStretch algorithm description](https://dstretch.com/AlgorithmDescription.html).
- Víctor Méndez, [PyDecorrelation Stretch](https://github.com/arqueomendez/pydecorrelation-stretch), color-space transformation parameters (CC BY-NC 4.0).
- NASA, [ASTER Validation Plan](https://eospso.gsfc.nasa.gov/sites/default/files/atbd/val-ast-full.pdf), methodische Grundlagen der Algorithmusvalidierung.
- G. Sharma, W. Wu, E. N. Dalal, [The CIEDE2000 color-difference formula: Implementation notes and supplementary test data](https://www.hajim.rochester.edu/ece/sites/gsharma/ciede2000/).

## ❤️ Projekt unterstützen
Dieses Projekt ist kostenlos und wird in der Freizeit entwickelt.

Wenn es Ihnen geholfen hat, können Sie die Weiterentwicklung unterstützen:
[❤️ Auf Boosty unterstützen](https://boosty.to/ipbatman/donate)

Vielen Dank für Ihre Unterstützung!
