# DecoStretch 2.5.2

**Decorrelation stretch for rock art research · Windows 10 and 11 x64**

Version 2.5.2 · Ilya Starkov (Старков Илья)

[Русский](docs/README.ru.md) · **English** · [Español](docs/README.es.md) · [Deutsch](docs/README.de.md) · [Français](docs/README.fr.md) · [Português (Portugal)](docs/README.pt-PT.md) · [Português (Brasil)](docs/README.pt-BR.md) · [简体中文](docs/README.zh-CN.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [हिन्दी](docs/README.hi.md)

DecoStretch is a free application for the digital study of rock art using decorrelation stretch. It is intended for archaeologists, conservators, local historians and cultural heritage researchers. It amplifies subtle color differences, revealing traces of pigments, faded images and features of stone surfaces.

The GUI, CLI and processing engine are written in Rust. CUDA requires a compatible NVIDIA driver.

![DecoStretch workspace](image/decostretch_work_window.webp)

*DecoStretch workspace*

Open a photograph or drag it onto the “Original” panel. Choose a color space, configure processing, compare the images and save a separate copy. The resulting colors help interpret the photograph.

Features:

- 24 processing modes.
- Preprocessing: illumination flattening (Gaussian background, bandpass filter, sliding paraboloid, rolling ball), auto contrast with adjustable clipping and color balance (gray world, white patch or manual temperature and tint).
- Additional processing: RGB, LAB lightness or single-channel inversion; hue shift (±180°); Quick Fix (CLAHE local contrast and saturation boost).
- Sidebar with settings, correction and analysis sections; ROI for calculating decorrelation from the selected area, RGB histograms, channel statistics, covariance and correlation matrices, pixel inspector.
- Adjustable strength, target standard deviation, noise control and channel normalization.
- Synchronized before-and-after views with mouse-wheel zoom, left-button panning and right-click fit to window.
- Batch processing.
- Export research reports in HTML, CSV and JSON. Save and restore processing settings from JSON.
- CPU optimization and accelerated sRGB conversion (LUT).
- Nine processing presets for investigating different pigments.
- Multilingual interface.
- Automated mathematical and technical validation.
- Comparison of CPU and CUDA processing results.
- Comparison of images with independent references.
- Quantitative image quality metrics.
- Assessment of pigment annotation accuracy.

![Automatic profile selection in DecoStretch](image/decostretch_automatic.webp)

*Automatic profile selection in DecoStretch*

![Synchronized zoom in both panels](image/decostretch_zoom.webp)

*Synchronized zoom in both panels*

![Compare up to six processing modes with synchronized zoom](image/decostretch_compare.webp)

*Compare up to six processing modes with synchronized zoom*

## Installation

Download the installer from GitHub Releases. For the portable ZIP, extract it and run `decostretch-gui.exe`. [GitHub Releases](https://github.com/ipbatman/DecoStretch/releases)

Settings are saved automatically. The status bar shows the active preset or Custom. File → Reset preferences restores defaults.

## Principle of operation

In a typical photograph, color channels are often correlated: a change in illumination or hue produces similar changes in several color components. Decorrelation stretch uses pixel statistics to separate these interrelated changes and amplify differences that are difficult to see in the original.

1. The application converts RGB to the selected working color space.
2. It calculates channel means and the covariance or correlation matrix.
3. It uses principal component analysis (PCA) to identify the directions of maximum and minimum spread.
4. It scales the components according to the target standard deviation and noise suppression.
5. It blends the stretch result with the original values in the working color space according to the selected strength and converts back to RGB.

For fixed-matrix modes, the application uses predefined coefficients instead of calculating PCA.

## Processing settings

| Parameter | Purpose |
|---|---|
| Color space | Selects the mathematical representation of color and the enhancement profile. |
| Strength | Determines how much the decorrelation result is blended with the image before decorrelation. 0% disables the stretch itself; 100% applies it fully. |
| Target standard deviation | Determines the desired spread of principal-component values in the working space. Increasing it generally increases color contrast and the risk of saturation. |
| Noise suppression | Limits amplification of directions with very low variance, where camera or compression noise may dominate. |
| Channel normalization | Accounts for relative channel spread when constructing the correlation matrix. Mandatory in ASTER. |

Select an ROI to calculate the statistics for the transformation. The result still covers the full frame. In the CLI, a fitting mask can narrow the sample further.

### DecoStretch processing modes

CRGB, RGB0 and LABI use fixed matrices; their scale replaces target deviation. Hue labels help choose profiles for visual comparison. Identifying pigments requires independent methods.
The application supports 24 modes, including dynamic decorrelation stretch and fixed matrices.

| Mode | Characteristics and applications |
|---|---|
| **RGB** | Processing takes place directly in the RGB color space, consisting of red, green and blue channels. This mode amplifies differences between color channels and is suitable for initial photographic analysis, examining mineral inclusions, stone irregularities and traces of pigments of unknown origin. |
| **LAB** | Uses the CIE L*a*b* color space, consisting of three components: L* is lightness, a* is the green–red axis, and b* is the blue–yellow axis. Separating lightness and color characteristics allows effective analysis of subtle color differences. LAB is suitable for most rock art photographs and is the default mode in DecoStretch. |
| **YDS** | A modified YUV color space designed for general enhancement of color differences and detection of faint yellow pigments. Applications: yellow ochre, faint rock art images, traces of faded colorants, and initial analysis of stone surfaces. |
| **YBR** | A modified YUV space aimed at revealing red and reddish-brown tones. Applications: red ochre, iron-containing pigments, traces of hematite and ancient red drawings. |
| **YBK** | A modified YUV space that highlights certain differences among dark, blue and yellow tones. Applications: traces of charcoal, black and blue pigments, yellow ochre and dark drawings on uneven surfaces. |
| **LDS** | A modified LAB color space. Suitable for general photographic analysis and detection of faint yellow tones. LDS is especially useful for examining faded drawings and pigments close in color to the surrounding rock. |
| **LRE** | A modified LAB space aimed at enhancing red tones. Intended for studying red ochre, hematite, reddish-brown drawings and poorly preserved traces of ancient painting. |
| **ASTER** | Based on the decorrelation stretch method developed for processing multispectral Earth remote-sensing data. The method is described in the NASA/JPL Algorithm Theoretical Basis Document for Decorrelation Stretch, version 2.2, August 15, 1996. |
| **YRE** | An intensive red enhancement profile based on modified YUV. Intended for finding faint red traces on stone; excessive enhancement may cause saturation and amplify noise. |
| **YRD** | A red pigment profile in modified YUV. An alternative to YRE for red ochre, reddish-brown lines and patches; uses different transformation coefficients. |
| **LRD** | A red pigment profile in modified LAB. Changes the relationship between lightness and color components; useful for comparing red traces against uneven rock backgrounds. |
| **YYE** | A yellow and yellow-brown profile in modified YUV. Used to examine faint traces of yellow ochre and brownish drawings. |
| **LYE** | A yellow and yellow-brown profile in modified LAB. Changes the scale of color components and their relationship with lightness, offering an alternative representation of yellow pigments. |
| **YWE** | A white and light pigment profile in modified YUV. Helps compare subtle color differences between pale strokes and the surrounding surface. |
| **LWE** | A white pigment profile in modified LAB. Uses the relationship between lightness and chroma to find light traces on uneven stone; useful as a complement to YWE. |
| **YBL** | A black and green tone profile in modified YUV. Used to examine dark lines, faint greenish traces and their boundaries against rock. |
| **YBG** | A green tone profile in modified YUV. An alternative transformation for detecting faint greenish differences; may also enhance natural deposits. |
| **LBK** | A black and dark pigment profile in modified LAB. Used to compare dark traces and backgrounds with varying illumination. |
| **LBL** | An alternative black pigment profile in modified LAB. Differs from LBK in its lightness–chroma relationship coefficients; useful for comparative analysis of low-contrast dark details. |
| **YUV** | General-purpose decorrelation stretch in a variant of the luminance and color-difference component space. Suitable for initial investigation of unknown hues and comparison with RGB and LAB. |
| **LAX** | A general-purpose LAB variant with reduced color component scale in the working space. Provides an alternative distribution of lightness and color enhancement compared with standard LAB. |
| **CRGB** | A fixed RGB matrix for faint red tones. Uses predefined channel mixing coefficients; suitable for comparing faded red paintings in different photographs. |
| **RGB0** | A fixed RGB matrix for enhancing red tones. An alternative to CRGB with different coefficients; useful for comparing visibility of red details. |
| **LABI** | A special fixed matrix in LAB aimed at inversion-like color representation. Used for additional visual analysis and identifying differences between regions; not equivalent to a conventional RGB negative. |

CRGB, RGB0 and LABI use fixed-matrix scale (15 by default) instead of target deviation; normalization and noise suppression do not apply.

## Local adaptive stretch and 16-bit processing

Enable local adaptive stretch (L-DCS) to blend interpolated local transformations with the global result. The window spans 16–2048 source pixels (default 256), with a default local blend of 0.65. L-DCS supports 21 adaptive profiles.

For 16-bit PNG/TIFF, View → Preview bit depth switches between 8 and 16 bits and recalculates the preview with a progress indicator. The 8-bit path rounds the inputs before processing. Export and research reports preserve the source depth. Save RGB16 as PNG or TIFF.

The application holds decoded images in RAM. Global processing uses one adjustment matrix. CUDA local statistics require the full input frame in video memory.

## Image correction

Correction parameters are applied automatically when valid values change.

| Tool | Purpose |
|---|---|
| Gaussian background | Compensates for gradual illumination variations. |
| Bandpass filter | Reduces large-scale background and fine noise variations. |
| Sliding paraboloid / rolling ball | Approximates uneven background using morphological opening. |
| Gray world | Balances channels based on their means. |
| White point | Balances using the upper percentiles of channel distributions. |
| Manual balance | Adjusts temperature, tint and correction strength. |
| Auto contrast | Expands the brightness range with adjustable clipping of extreme values. |
| Inversion | RGB negative, LAB lightness inversion or individual channel inversion. |
| Hue Shift | Cyclic hue rotation from -180° to +180°. |
| Quick Fix | Local CLAHE contrast enhancement on LAB lightness followed by saturation enhancement. |

Sequence: illumination leveling → color balance → auto contrast → inversion → decorrelation stretch → Quick Fix → hue shift. If corrections are disabled, the application performs only the selected stretch mode.

## Analysis tools

- **ROI (Region of Interest).** Select a rectangle on the original to calculate transformation statistics for the area of interest. The application applies the calculated transformation to the entire frame. This is useful when surrounding rock or uneven areas affect global statistics.
- **RGB histograms.** Show the distribution of red, green and blue channel levels in the original and result.
- **Channel statistics.** Allow comparison of means, standard deviations, covariance and correlation.
- **Pixel inspector.** Displays coordinates and RGB values under the pointer in the original and processed images.

### CUDA benchmark on Windows

On a 5472 × 3648 TIFF with an RTX 5070, median end-to-end times were 1.410 s (CPU) and 1.125 s (CUDA) for LAB, and 1.636 s and 1.163 s for LAB + L-DCS. The RGB8/RGB16 self-test recorded 24 successful CPU checks and 90 CPU/CUDA comparisons with a maximum channel difference of zero. [TIFF · Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cerro_Pach%C3%B3n_Petrogplyphs_(2025_05_05_Pachon_Petroglyphs_1-CC).tiff)

| Mode | CPU | CUDA | Speedup |
|---|---:|---:|---:|
| LAB | 1.410 s | 1.125 s | 1.25× |
| LAB + L-DCS | 1.636 s | 1.163 s | 1.41× |

## Research tools

Paint pigment and background masks with a brush or eraser, clear both with undo, and export PNG masks. Save named rectangular regions as JSON and include their statistics in reports.

Automatic selection evaluates 24 global or 21 local profiles for five research goals. Browse with ↑/↓ and apply a profile at full resolution. In comparison view, choose 2, 4 or 6 panels with synchronized zoom and export a PNG contact sheet. RGB Δ and ΔE00 show color differences.

[AUTO_SELECTION.md](docs/AUTO_SELECTION.md) · [COMPARISON.md](docs/COMPARISON.md)

## Release notes

| Version | Main changes |
|---|---|
| 2.5.2 | Automatic settings persistence, active preset and reset command. |
| 2.5.1 | CUDA support for RGB16 and L-DCS, plus 8/16-bit preview recalculation. |
| 2.5.0 | L-DCS and end-to-end RGB16 processing. |
| 2.4.1–2.4.7 | Interface and usability improvements |
| 2.4.0 | Mask editor, multiple regions of interest and local statistics. |
| 2.3.5 | Automatic profile selection<br>Region selection in automatic analysis; zoom and pan of results<br>Comparative view, contact sheets and difference maps<br>Compact interface<br>Simplified Help and View menus; bounded settings scrolling |
| 2.1.2 | Release verification and distribution security |
| 2.1.1 | Research batch processing |
| 2.1.0 | Comparative validation against external implementations (in progress) |
| 2.0.0 | Scientific validation and comprehensive testing (in progress) |

## Technical requirements

| Component | Minimum recommended configuration | Recommended configuration |
|---|---|---|
| Operating system | Windows 10 and 11 x64 | Windows 10 and 11 x64 |
| Processor | Intel / AMD, 2 cores | 4–8 cores or more |
| RAM | 8 GB | 16–32 GB or more |
| Free space | 1 GB | 5 GB or more, SSD |
| Display | 1280 × 900 | 1920 × 1080 or higher |

## Limitations of the method

Decorrelation stretch can amplify noise, natural deposits, mineral inclusions and compression artifacts. Processing results alone do not establish the chemical composition, origin or age of a pigment.

## Validation of results

DecoStretch 2.0.0 has undergone internal mathematical and technical validation, including 230 automated checks, testing of 24 processing modes, analysis of 200 synthetic images, and comparison with independent mathematical references. The application provides tools for reproducible research and further independent scientific validation.

- [Scientific validation protocol](docs/VALIDATION.md)
- [Automated check results](docs/validation-results/DecoStretch-2.0.0-suite.html)

Independent scientific validation is ongoing. Internal technical checks do not replace expert assessment of the results.

## Research reproducibility

DecoStretch saves processing settings in JSON and exports statistical indicators and analysis results in JSON, CSV and HTML. SHA-256 hashes make it possible to verify the identity of decoded RGB pixels in the original and processed images when repeating the computations.

## Research batch processing

Research batches generate full-resolution PNGs using 24 global profiles, plus JSON and HTML reports. Paired masks enable CNR and SNR. Separate reports can also use CSV.

## Installer verification

`DecoStretch-Setup-2.5.2.exe` · No detections for this installer in the scan dated 2026-12-12.

[VirusTotal · 0/69](https://www.virustotal.com/gui/file/df48edf7209ae9e8b6f3694c7f387833f03b624e47d89d3dcdf46483805df62f/detection) · [SHA-256](SHA256SUMS.txt) · [SECURITY_REPORT.md](SECURITY_REPORT.md)

- [Security policy](SECURITY.md)
- [Privacy policy](PRIVACY.md)
- [Security verification report](SECURITY_REPORT.md)

## Citation, Licenses, Feedback

When using DecoStretch in scientific work, specify the author, application name, version and processing settings. Bibliographic information is provided in [CITATION.cff](CITATION.cff).

Example:
> Starkov, I. (2026). DecoStretch (Version 2.5.2) [Computer software].

Information on third-party libraries, sources of mathematical transformations and applicable licenses is provided in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

[License](LICENSE.md)

You can report a bug, suggest a new feature or share research results in the Issues section on GitHub.

Author: Ilya Starkov
Email: [ipbatman69@gmail.com](mailto:ipbatman69@gmail.com)

## References

- Ronald E. Alley, *Algorithm Theoretical Basis Document for Decorrelation Stretch*, version 2.2, NASA/JPL, 1996.
- Jon Harman, [DStretch algorithm description](https://dstretch.com/AlgorithmDescription.html).
- Víctor Méndez, [PyDecorrelation Stretch](https://github.com/arqueomendez/pydecorrelation-stretch), color-space transformation parameters (CC BY-NC 4.0).
- NASA, [ASTER Validation Plan](https://eospso.gsfc.nasa.gov/sites/default/files/atbd/val-ast-full.pdf), methodological principles of algorithm validation.
- G. Sharma, W. Wu, E. N. Dalal, [The CIEDE2000 color-difference formula: Implementation notes and supplementary test data](https://www.hajim.rochester.edu/ece/sites/gsharma/ciede2000/).

## ❤️ Support the project
This project is free and is developed in spare time.

If you have found it useful, you can support its further development:
[❤️ Support on Boosty](https://boosty.to/ipbatman/donate)

Thank you for your support!
