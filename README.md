# DecoStretch

**Decorrelation stretch for rock art research · Windows 11 x64**

Version 2.3.5 · Ilya Starkov (Старков Илья)

[Русский](docs/README.ru.md) · **English** · [Español](docs/README.es.md) · [Deutsch](docs/README.de.md) · [Français](docs/README.fr.md) · [Português (Portugal)](docs/README.pt-PT.md) · [Português (Brasil)](docs/README.pt-BR.md) · [简体中文](docs/README.zh-CN.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [हिन्दी](docs/README.hi.md)

DecoStretch is a free application for the digital study of rock art using decorrelation stretch. It is intended for archaeologists, conservators, local historians and cultural heritage researchers. It amplifies subtle color differences, revealing traces of pigments, faded images and features of stone surfaces.

<img src="image/DecoStretch.webp" alt="Example of the ASTER algorithm in action" width="100%">

Open a photograph or drag it onto the “Original” panel. Choose a color space, configure processing, compare the images and save a separate copy. The resulting colors help interpret the photograph.

Features:
- 24 processing modes.
- Preprocessing: illumination flattening (Gaussian background, bandpass filter, sliding paraboloid, rolling ball), auto contrast with adjustable clipping and color balance (gray world, white patch or manual temperature and tint).
- Additional processing: RGB, LAB lightness or single-channel inversion; hue shift (±180°); Quick Fix (CLAHE local contrast and saturation boost).
- Sidebar with settings, correction and analysis sections; ROI for calculating decorrelation from the selected area, RGB histograms, channel statistics, covariance and correlation matrices, pixel inspector.
- Adjustable strength, target standard deviation, noise control and channel normalization.
- Synchronized before-and-after views with mouse-wheel zoom, left-button panning and right-click fit to window.
- Fast preview and analysis at full resolution; PNG, JPEG and TIFF export at the original frame dimensions.
- Block processing of large images on CPU and CUDA: a single global matrix, bounded intermediate arrays, automatic reduction of block size when video memory is insufficient.
- Batch processing.
- Memory Mapping for processing large images.
- Export research reports in HTML, CSV and JSON. Save and restore processing settings from JSON.
- CPU optimization and accelerated sRGB conversion (LUT).
- Nine processing presets for investigating different pigments.
- TIFF and BigTIFF support.
- Multilingual interface.
- Automated mathematical and technical validation.
- Comparison of CPU and CUDA processing results.
- Comparison of images with independent references.
- Quantitative image quality metrics.
- Assessment of pigment annotation accuracy.

For very large images, TIFF or BigTIFF and an SSD with sufficient free space are recommended. Decoding some formats and exporting JPEG may require additional RAM.

## Installation

Download the latest version from Releases on GitHub and run the DecoStretch-Setup-2.3.5.exe installer.

The application does not require a separate Python installation. With a compatible NVIDIA graphics card, CUDA components can be installed optionally.

[Download DecoStretch](https://github.com/ipbatman/DecoStretch/releases/latest)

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
| Full resolution | Analyzes and processes the original frame without reducing it for preview. |

The target standard deviation does not guarantee the specified standard deviation of the final eight-bit RGB channels: regularization, strength, inverse conversion and gamut clipping affect the result.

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

Statistical tools analyze the displayed RGB image. Enable full resolution for accurate analysis of all original pixels.

## Performance and CUDA

DecoStretch uses two-pass block processing. In the first pass, the program calculates a single set of global statistics; in the second, it applies the resulting matrix in blocks of 262,144 pixels. The single matrix prevents seams at block boundaries.

With a compatible NVIDIA graphics card and CuPy, GPU computation is available. If video memory is insufficient, the application reduces the block size; if CUDA computation cannot continue, it switches to CPU. For images of 40 megapixels or more, DecoStretch automatically uses Memory Mapping. It stores source data, intermediate arrays and the result in temporary disk files, reducing RAM consumption.

## Practical workflow

1. Open the original photograph.
2. Start with LAB or RGB, then compare specialized profiles for the suspected pigment hue.
3. Adjust strength, target deviation and noise suppression. Use illumination correction if necessary.
4. Compare the result with the original.

Synchronized zoom makes it possible to compare the same areas. The mouse wheel zooms in or out, dragging pans the image, and the right mouse button resets the scale to fit the window.

### DecoStretch processing modes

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

## Technical requirements

| Component | Minimum recommended configuration | Recommended configuration |
|---|---|---|
| Operating system | Windows 11 x64 | Windows 11 x64 |
| Processor | Intel / AMD, 2 cores | 4–8 cores or more |
| RAM | 8 GB | 16–32 GB or more |
| Free space | 1 GB | 5 GB or more, SSD |
| Display | 1280 × 900 | 1920 × 1080 or higher |
| Graphics card | Optional | NVIDIA with a CUDA 12-compatible driver, at least 4 GB VRAM recommended. |
| Internet | For initial CUDA installation | For update checks and CUDA installation |

## Logging in case of errors

| Log | Location |
|---|---|
| Installation | `%ProgramData%\DecoStretch\logs\setup-*` |
| Uninstallation | `%ProgramData%\DecoStretch\logs\uninstall-*` |
| CUDA installation | `%ProgramData%\DecoStretch\logs\cuda-install-*.log` |
| Application | `%LOCALAPPDATA%\DecoStretch\logs\application.log` |

## Validation of results

DecoStretch 2.0.0 has undergone internal mathematical and technical validation, including 230 automated checks, testing of 24 processing modes, analysis of 200 synthetic images, and comparison with independent mathematical references. The application provides tools for reproducible research and further independent scientific validation.

- [Scientific validation protocol](docs/VALIDATION.md)
- [Automated check results](docs/validation-results/DecoStretch-2.0.0-suite.html)

Independent scientific validation is ongoing. Internal technical checks do not replace expert assessment of the results.

## Research reproducibility

DecoStretch saves processing settings in JSON and exports statistical indicators and analysis results in JSON, CSV and HTML. SHA-256 hashes make it possible to verify the identity of decoded RGB pixels in the original and processed images when repeating the computations.

## Research batch processing

DecoStretch automatically processes a set of photographs in all 24 modes according to a common research protocol. It saves full-resolution PNG results, calculates quantitative metrics and generates comparative HTML, CSV and JSON reports. When masks of the regions of interest and background are supplied, it also calculates CNR and SNR.

## Limitations of the method

Decorrelation stretch can amplify noise, natural deposits, mineral inclusions and compression artifacts. Processing results alone do not establish the chemical composition, origin or age of a pigment.

## Citation

When using DecoStretch in scientific work, specify the author, application name, version and processing settings. Bibliographic information is provided in [CITATION.cff](CITATION.cff).

Example:
> Starkov, I. (2026). DecoStretch (Version 2.3.5) [Computer software].

## Licenses

Information on third-party libraries, sources of mathematical transformations and applicable licenses is provided in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

[License](LICENSE.md)

## Security and privacy

DecoStretch processes photographs locally on the user's computer.

Starting with version 2.1.2, each release includes SHA-256 checksums, a CycloneDX software bill of materials (SBOM) and a build contents report.

- [Security policy](SECURITY.md)
- [Privacy policy](PRIVACY.md)
- [Security verification report](SECURITY_REPORT.md)
- [VirusTotal scan results — 2.3.5 · 0/65](https://www.virustotal.com/gui/file/2b0dbb382f83aa38e3f71fc1d120fd5aecf7e9854420b91c2cfce0fc4ee3756e/detection)

## Changelog

| Version | Main changes |
|---|---|
| 2.0.0 | Scientific validation and comprehensive testing (in progress) |
| 2.1.0 | Comparative validation against external implementations (in progress) |
| 2.1.1 | Research batch processing |
| 2.1.2 | Release verification and distribution security |
| 2.3.5 | Automatic profile selection<br>Region selection in automatic analysis; zoom and pan of results<br>Comparative view, contact sheets and difference maps<br>Compact interface<br>Simplified Help and View menus; bounded settings scrolling |

Compare up to six results per page with synchronized zoom and pan. Export contact sheets and maps of CIEDE2000 or absolute RGB differences. See [comparative view](docs/COMPARISON.md).

## Automatic profile selection

All 24 profiles are ranked on a preview for a selected research goal; the top five are highlighted. Optional masks enable CNR scoring. Apply a selected profile at full resolution or export the ranking. Scores are heuristic and require visual verification.

- [Automatic profile selection](docs/AUTO_SELECTION.md)

## Feedback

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
