# DecoStretch

**Dekorrelationsstreckung zur Erforschung von Felskunst · Windows 11 x64**

Version 2.3.5 · Ilya Starkov (Старков Илья)

[Русский](README.ru.md) · [English](../README.md) · [Español](README.es.md) · **Deutsch** · [Français](README.fr.md) · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [हिन्दी](README.hi.md)

DecoStretch ist ein kostenloses Programm zur digitalen Untersuchung von Felskunst mittels Dekorrelationsstreckung (Decorrelation Stretch). Es richtet sich an Archäologen, Restauratoren, Heimatforscher und Forschende des Kulturerbes. Es verstärkt schwache Farbunterschiede und macht Pigmentspuren, verblasste Bilder und Merkmale von Gesteinsoberflächen sichtbar.

<img src="../image/DecoStretch.webp" alt="Beispiel für die Anwendung des ASTER-Algorithmus" width="100%">

Öffnen Sie ein Foto oder ziehen Sie es in die Ansicht „Original“. Wählen Sie den Farbraum, stellen Sie die Verarbeitung ein, vergleichen Sie die Bilder und speichern Sie eine separate Kopie. Die Ergebnisfarben helfen bei der Interpretation des Fotos.

Funktionen:
- 24 Verarbeitungsmodi.
- Vorverarbeitung: Beleuchtungsausgleich (Gauß-Hintergrund, Bandpassfilter, gleitendes Paraboloid, rollende Kugel), Autokontrast mit einstellbarer Beschneidung und Farbabgleich (graue Welt, Weißpunkt oder manuelle Temperatur und Farbton).
- Zusatzverarbeitung: RGB-, LAB-Helligkeits- oder Einzelkanalinversion; Farbtonverschiebung (±180°); Quick Fix (lokaler CLAHE-Kontrast und erhöhte Sättigung).
- Seitenleiste mit Bereichen für Einstellungen, Korrektur und Analyse; ROI zur Berechnung der Dekorrelation anhand eines ausgewählten Bereichs, RGB-Histogramme, Kanalstatistik, Kovarianz- und Korrelationsmatrizen, Pixelinspektor.
- Einstellbare Intensität, Zielstandardabweichung, Rauschunterdrückung und Kanalnormalisierung.
- Synchroner Vergleich, Mausrad-Zoom, Verschieben mit der linken Maustaste und Einpassen mit der rechten.
- Schnelle Vorschau und Analyse in voller Auflösung, Export als PNG, JPEG und TIFF in Originalgröße.
- Blockweise Verarbeitung großer Bilder auf CPU und CUDA: eine einheitliche globale Matrix, begrenzte Zwischenarrays und automatische Verkleinerung der Blöcke bei knappem Grafikspeicher.
- Stapelverarbeitung.
- Memory Mapping zur Verarbeitung großer Bilder.
- Export wissenschaftlicher Berichte als HTML, CSV und JSON. Speichern und Wiederherstellen von Verarbeitungseinstellungen aus JSON.
- Optimierung der CPU-Berechnungen und Beschleunigung der sRGB-Umwandlung (LUT).
- Neun Verarbeitungsvorgaben zur Untersuchung verschiedener Pigmente.
- Unterstützung von TIFF und BigTIFF.
- Mehrsprachige Benutzeroberfläche.
- Automatisierte mathematische und technische Validierung.
- Vergleich der Verarbeitungsergebnisse von CPU und CUDA.
- Vergleich von Bildern mit unabhängigen Referenzen.
- Quantitative Bildqualitätsmetriken.
- Prüfung der Genauigkeit von Pigmentannotationen.

Für sehr große Bilder werden TIFF oder BigTIFF sowie eine SSD mit ausreichend freiem Speicherplatz empfohlen. Das Dekodieren einiger Formate und der JPEG-Export können zusätzlichen RAM erfordern.

## Installation

Laden Sie die aktuelle Version unter Releases auf GitHub herunter und starten Sie das Installationsprogramm DecoStretch-Setup-2.3.5.exe.

Für das Programm ist keine separate Python-Installation erforderlich. Bei einer kompatiblen NVIDIA-Grafikkarte können CUDA-Komponenten zusätzlich installiert werden.

[DecoStretch herunterladen](https://github.com/ipbatman/DecoStretch/releases/latest)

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
| Volle Auflösung | Analysiert und verarbeitet das Originalbild ohne Verkleinerung für die Vorschau. |

Die Zielstandardabweichung garantiert keine entsprechende Standardabweichung der endgültigen 8-Bit-RGB-Kanäle: Regularisierung, Intensität, Rücktransformation und Farbraumbegrenzung beeinflussen das Ergebnis.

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

Die Statistikwerkzeuge analysieren das angezeigte RGB-Bild. Aktivieren Sie die volle Auflösung zur genauen Analyse aller ursprünglichen Pixel.

## Leistung und CUDA

DecoStretch verarbeitet Bilder blockweise in zwei Durchläufen. Im ersten berechnet es eine einheitliche globale Statistik, im zweiten wendet es die resultierende Matrix in Blöcken von 262 144 Pixeln an. Die einheitliche Matrix verhindert sichtbare Übergänge an Blockgrenzen.

Mit einer kompatiblen NVIDIA-Grafikkarte und CuPy sind GPU-Berechnungen möglich. Bei unzureichendem Grafikspeicher verkleinert das Programm die Blöcke; können CUDA-Berechnungen nicht fortgesetzt werden, wechselt es zur CPU. Ab 40 Megapixeln verwendet DecoStretch automatisch Memory Mapping. Originaldaten, Zwischenarrays und Ergebnis liegen in temporären Dateien auf dem Datenträger, wodurch der RAM-Bedarf sinkt.

## Praktische Anwendung

1. Öffnen Sie das Originalfoto.
2. Beginnen Sie mit LAB oder RGB und vergleichen Sie anschließend spezialisierte Profile für den vermuteten Pigmentfarbton.
3. Stellen Sie Intensität, Zielabweichung und Rauschunterdrückung ein. Verwenden Sie bei Bedarf die Beleuchtungskorrektur.
4. Vergleichen Sie das Ergebnis mit dem Original.

Synchrones Zoomen ermöglicht den Vergleich derselben Bereiche. Das Mausrad vergrößert oder verkleinert, Ziehen verschiebt das Bild, und die rechte Maustaste setzt den Maßstab auf Fenstergröße zurück.

### Verarbeitungsmodi von DecoStretch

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

## Systemanforderungen

| Komponente | Empfohlene Mindestkonfiguration | Empfohlene Konfiguration |
|---|---|---|
| Betriebssystem | Windows 11 x64 | Windows 11 x64 |
| Prozessor | Intel / AMD, 2 Kerne | 4–8 Kerne oder mehr |
| Arbeitsspeicher | 8 GB | 16–32 GB oder mehr |
| Freier Speicherplatz | 1 GB | 5 GB oder mehr, SSD |
| Bildschirm | 1280 × 900 | 1920 × 1080 oder höher |
| Grafikkarte | Optional | NVIDIA mit CUDA-12-kompatiblem Treiber, mindestens 4 GB VRAM empfohlen. |
| Internet | Für die erste CUDA-Installation | Für Updateprüfungen und CUDA-Installation |

## Protokollierung bei Fehlern

| Protokoll | Speicherort |
|---|---|
| Installation | `%ProgramData%\DecoStretch\logs\setup-*` |
| Deinstallation | `%ProgramData%\DecoStretch\logs\uninstall-*` |
| CUDA-Installation | `%ProgramData%\DecoStretch\logs\cuda-install-*.log` |
| Anwendung | `%LOCALAPPDATA%\DecoStretch\logs\application.log` |

## Validierung der Ergebnisse

DecoStretch 2.0.0 hat eine interne mathematische und technische Validierung durchlaufen, die 230 automatisierte Prüfungen, die Prüfung von 24 Verarbeitungsmodi, die Analyse von 200 synthetischen Bildern und den Vergleich mit unabhängigen mathematischen Referenzen umfasst. Das Programm bietet Werkzeuge für reproduzierbare Forschung und weitere unabhängige wissenschaftliche Validierung.

- [Protokoll der wissenschaftlichen Validierung](VALIDATION.md)
- [Ergebnisse der automatisierten Prüfungen](validation-results/DecoStretch-2.0.0-suite.html)

Die unabhängige wissenschaftliche Validierung läuft weiter. Interne technische Prüfungen ersetzen keine fachliche Bewertung der Ergebnisse.

## Reproduzierbarkeit der Forschung

DecoStretch speichert Verarbeitungseinstellungen in JSON und exportiert statistische Kennzahlen und Analyseergebnisse in JSON, CSV und HTML. SHA-256-Prüfsummen ermöglichen die Überprüfung der Identität dekodierter RGB-Pixel von Original und verarbeitetem Bild bei wiederholten Berechnungen.

## Forschungs-Stapelverarbeitung

DecoStretch verarbeitet eine Reihe von Fotografien automatisch in allen 24 Modi nach einem einheitlichen Forschungsprotokoll. Das Programm speichert die Ergebnisse als PNG in voller Auflösung, berechnet quantitative Metriken und erstellt vergleichende Berichte in HTML, CSV und JSON. Wenn Masken für die Untersuchungsbereiche und den Hintergrund vorliegen, werden zusätzlich CNR und SNR berechnet.

## Grenzen der Methode

Dekorrelationsstreckung kann Rauschen, natürliche Beläge, mineralische Einschlüsse und Kompressionsartefakte verstärken. Verarbeitungsergebnisse allein belegen weder die chemische Zusammensetzung noch Herkunft oder Alter eines Pigments.

## Zitieren

Geben Sie bei wissenschaftlicher Nutzung von DecoStretch Autor, Programmname, Version und Verarbeitungseinstellungen an. Bibliografische Angaben stehen in [CITATION.cff](../CITATION.cff).

Beispiel:
> Starkov, I. (2026). DecoStretch (Version 2.3.5) [Computer software].

## Lizenzen

Informationen zu Bibliotheken Dritter, Quellen der mathematischen Transformationen und den entsprechenden Lizenzen finden sich in [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

[Lizenz](../LICENSE.md)

## Sicherheit und Datenschutz

DecoStretch verarbeitet Fotografien lokal auf dem Computer des Benutzers.

Ab Version 2.1.2 enthält jedes Release SHA-256-Prüfsummen, eine Software-Stückliste im CycloneDX-Format (SBOM) und einen Bericht über den Inhalt des Builds.

- [Sicherheitsrichtlinie](../SECURITY.md)
- [Datenschutzrichtlinie](../PRIVACY.md)
- [Sicherheitsprüfbericht](../SECURITY_REPORT.md)
- [VirusTotal-Prüfergebnisse — 2.3.5 · 0/65](https://www.virustotal.com/gui/file/2b0dbb382f83aa38e3f71fc1d120fd5aecf7e9854420b91c2cfce0fc4ee3756e/detection)

## Änderungsverlauf

| Version | Wichtigste Änderungen |
|---|---|
| 2.0.0 | Wissenschaftliche Validierung und umfassende Tests (laufend) |
| 2.1.0 | Vergleichende Validierung mit externen Implementierungen (laufend) |
| 2.1.1 | Forschungs-Stapelverarbeitung |
| 2.1.2 | Release-Überprüfbarkeit und Sicherheit der Verteilung |
| 2.3.5 | Automatische Profilwahl<br>Bereichsauswahl für die automatische Analyse, Zoomen und Verschieben der Ergebnisse<br>Vergleichsansicht, Kontaktbögen und Differenzkarten<br>Kompakte Oberfläche<br>Vereinfachte Hilfe- und Ansichtsmenüs; korrigiertes Scrollen |

Vergleichen Sie bis zu sechs Ergebnisse pro Seite mit synchronisiertem Zoom und Verschieben. Exportieren Sie Kontaktbögen und Karten für ΔE00 oder absolute RGB-Differenzen. [Anleitung](COMPARISON.md).

## Automatische Profilwahl

Alle 24 Profile werden anhand einer Vorschau und des Forschungsziels bewertet. Die ersten fünf werden hervorgehoben. Optionale Masken ermöglichen CNR. Gewählte Profile lassen sich in voller Auflösung anwenden; die Rangfolge ist exportierbar. Die heuristische Bewertung erfordert visuelle Prüfung.

- [Automatische Profilwahl](AUTO_SELECTION.md)

## Rückmeldungen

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
