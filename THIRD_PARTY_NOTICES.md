# DecoStretch 2.5.2 — Third-party notices

Copyright in original DecoStretch contributions: Ilya Starkov (Старков Илья), 2026. See [LICENSE.md](LICENSE.md) for the terms governing the original contributions.

## Decorrelation stretch profiles

DecoStretch's Rust implementation uses adapted profile parameters and fixed matrices from Víctor Méndez's [PyDecorrelation Stretch](https://github.com/arqueomendez/pydecorrelation-stretch/tree/8d30b47330b2205076ce25e99b84191a85eb943b), revision `8d30b47330b2205076ce25e99b84191a85eb943b`. DecoStretch integrates these parameters into its own Rust processing engine. Please retain this attribution when redistributing the adapted material.

The notice included with the DecoStretch Rust source identifies the applicable terms for this material as [Creative Commons Attribution-NonCommercial 4.0 International](https://creativecommons.org/licenses/by-nc/4.0/legalcode). Consult the [upstream license at the referenced revision](https://github.com/arqueomendez/pydecorrelation-stretch/blob/8d30b47330b2205076ce25e99b84191a85eb943b/LICENSE). The Rust source distribution includes an attribution notice at `licenses/PyDecorrelation-Stretch-LICENSE.txt`.

Scientific references include Ronald E. Alley, NASA/JPL, *Algorithm Theoretical Basis Document for Decorrelation Stretch* (1996), and Jon Harman, [DStretch algorithm description](https://dstretch.com/AlgorithmDescription.html).

## Rust dependencies and bundled assets

| Component | License or attribution reference |
|---|---|
| Rust crates, including egui and eframe | The source build resolves crate versions in `Cargo.lock`. [egui/eframe](https://github.com/emilk/egui) offers MIT or Apache-2.0 licensing. Other crates and their bundled assets carry their own terms. |
| Noto Sans CJK Regular | [SIL Open Font License 1.1](https://github.com/notofonts/noto-cjk/blob/main/Sans/LICENSE). The Rust source carries the font attribution in `licenses/Noto-Sans-CJK.txt`. |
| Rust standard library and LLVM-MinGW runtime | The Rust Windows cross-build materials provide notices at `licenses/Rust-COPYRIGHT-library.html` and `licenses/LLVM-MinGW-LICENSE.txt`. Apply the notices for the toolchain used to build the distributed binaries. |
| Simplified Chinese installer translation | Zhenghan Yang, [Inno Setup Simplified Chinese translation](https://github.com/jrsoftware/issrc/blob/is-6_7_3/Files/Languages/Unofficial/ChineseSimplified.isl). The Rust source materials carry its notice at `licenses/Inno-Setup-Translations-LICENSE.txt`. |

For redistribution, use the license files and component inventory supplied with the exact binaries. This notice records attribution and points to license texts. A release SBOM requires the resolved dependencies and the contents of the final package.

## Build and runtime environment

The Windows installer uses [Inno Setup](https://jrsoftware.org/isinfo.php), which has its own terms. The Rust compiler, linker and installer compiler are build tools. CUDA acceleration uses a compatible NVIDIA driver supplied separately. The Rust release does not require the Python runtime or the optional CuPy installation used by earlier releases.

Third-party components retain their respective rights and licenses.
