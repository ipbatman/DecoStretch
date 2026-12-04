# DecoStretch — Third-party notices

Copyright in original DecoStretch contributions: Ilya Starkov (Старков Илья), 2026. This notice is not a grant of a license for the original contributions.

## Decorrelation stretch profiles

The profile parameters and fixed matrices in `dstretch.py` are adapted from Víctor Méndez, [PyDecorrelation Stretch](https://github.com/arqueomendez/pydecorrelation-stretch/tree/8d30b47330b2205076ce25e99b84191a85eb943b). The implementation was adapted to the DecoStretch NumPy/CuPy processing pipeline, including blocked processing and ROI.

The upstream [LICENSE](https://github.com/arqueomendez/pydecorrelation-stretch/blob/8d30b47330b2205076ce25e99b84191a85eb943b/LICENSE) and README identify **Creative Commons Attribution-NonCommercial 4.0 International** ([license text](https://creativecommons.org/licenses/by-nc/4.0/legalcode)). The upstream package metadata instead says MIT; obtain written clarification before relying on MIT or commercially distributing the derived material. Preserve attribution and the applicable noncommercial restriction where copyright applies. No endorsement by the upstream author is implied.

The upstream notice is reproduced in `licenses/PyDecorrelation-Stretch-LICENSE.txt`.

The scientific methodology is referenced in Ronald E. Alley, NASA/JPL, *Algorithm Theoretical Basis Document for Decorrelation Stretch* (1996), and Jon Harman, [DStretch algorithm description](https://dstretch.com/AlgorithmDescription.html). References to research methods do not imply that proprietary DStretch code is distributed.

## Runtime components

| Component | License / reference |
|---|---|
| CPython 3.12 | [PSF license and accompanying notices](https://docs.python.org/3.12/license.html); installed in `runtime/LICENSE.txt` |
| NumPy 2.3.5 | [BSD-3-Clause and bundled component notices](https://github.com/numpy/numpy/blob/main/LICENSE.txt) |
| SciPy 1.17.0 | [BSD-3-Clause and bundled component notices](https://github.com/scipy/scipy/blob/main/LICENSE.txt) |
| Pillow 12.0.0 | [HPND and accompanying notices](https://github.com/python-pillow/Pillow/blob/main/LICENSE) |
| tifffile 2025.5.10 | [BSD-3-Clause](https://pypi.org/project/tifffile/2025.5.10/) |
| threadpoolctl 3.6.0 | [BSD-3-Clause](https://pypi.org/project/threadpoolctl/3.6.0/) |
| TkinterDnD2 0.6.4 | [MIT and bundled TkDND notices](https://github.com/pmgagne/tkinterdnd2); check exact wheel metadata |
| Tcl/Tk and TkDND | [Tcl/Tk license](https://www.tcl-lang.org/software/tcltk/license.html) and [TkDND project](https://github.com/petasis/tkdnd) |
| pip | [MIT](https://github.com/pypa/pip/blob/main/LICENSE.txt), with bundled dependencies and notices |
| CuPy 14.x (optional) | [MIT and other notices](https://github.com/cupy/cupy/blob/main/LICENSE) |
| Optional NVIDIA CUDA component wheels | [NVIDIA CUDA EULA](https://docs.nvidia.com/cuda/eula/index.html) and each downloaded component's license |

The CPU installer packages wheel metadata and the Python runtime intact, including `.dist-info` license files. The optional GPU packages remain in the shared CUDA package directory with their metadata. The precise license texts supplied with the actual installed versions prevail; inspect bundled DLLs and transitive dependencies as well. Do not remove those notices when repackaging the runtime.

## Build tools

Nuitka ([license](https://github.com/Nuitka/Nuitka/blob/develop/LICENSE.txt)), PyInstaller ([license and exception](https://pyinstaller.org/en/stable/license.html)), Microsoft Visual Studio Build Tools and [Inno Setup](https://jrsoftware.org/inno-setup) are subject to their own terms. Check actual compiler versions, applicable redistribution permissions for generated binaries and runtimes, and Inno Setup's commercial licensing request where relevant.

Third-party components retain their respective rights and licenses.
