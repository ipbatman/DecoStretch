# DecoStretch

**用于岩画研究的去相关拉伸 · Windows 11 x64**

版本 2.1.2 · Ilya Starkov (Старков Илья)

[Русский](README.ru.md) · [English](../README.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [हिन्दी](README.hi.md)

DecoStretch 是一款利用去相关拉伸（Decorrelation Stretch）进行岩画数字化研究的免费软件，面向考古学家、修复人员、地方史研究者及文化遗产研究人员。它可以增强微弱色差，揭示颜料痕迹、褪色图像和岩石表面特征。

<img src="../image/DecoStretch.webp" alt="ASTER 算法处理效果示例" width="100%">

打开照片或将其拖入“原图”面板。选择色彩空间，调整处理设置，对比图像并另存副本。结果颜色有助于解读照片。

功能:
- 24 种处理模式。
- 预处理：光照均衡（高斯背景、带通滤波、滑动抛物面、滚动球）、可调裁剪的自动对比度，以及色彩平衡（灰度世界、白点或手动色温和色调）。
- 附加处理：RGB、LAB 明度或单通道反相；色相偏移（±180°）；Quick Fix（CLAHE 局部对比度和饱和度增强）。
- 侧边栏包含设置、校正和分析区段；ROI 用于根据所选区域计算去相关，另有 RGB 直方图、通道统计、协方差和相关矩阵及像素检查器。
- 可调节增强强度、目标标准差、降噪和通道归一化。
- 原图与增强图同步对比；滚轮缩放，左键平移，右键适应窗口。
- 快速预览和全分辨率分析，按原始尺寸导出 PNG、JPEG 和 TIFF。
- CPU 和 CUDA 大图像分块处理：统一的全局矩阵、受限的中间数组，以及显存不足时自动缩小分块。
- 批量处理。
- 实现了用于大图像处理的 Memory Mapping（内存映射）。
- 导出 HTML、CSV 和 JSON 科学报告；通过 JSON 保存和恢复处理参数。
- CPU 计算优化及 sRGB 转换加速（LUT）。
- 九种处理预设，适用于不同颜料的研究。
- 支持 TIFF 和 BigTIFF。
- 多语言界面。
- 自动化数学与技术验证。
- 比较 CPU 和 CUDA 的处理结果。
- 将图像与独立参考结果进行比较。
- 定量图像质量指标。
- 评估颜料标注的准确性。

对于超大图像，建议使用 TIFF 或 BigTIFF，并配备具有足够可用空间的 SSD。解码某些格式和导出 JPEG 可能需要额外内存。

## 安装

从 GitHub 的 Releases 下载最新版本并运行 DecoStretch-Setup-2.1.2.exe 安装程序。

该软件无需单独安装 Python。拥有兼容 NVIDIA 显卡时，可选择安装 CUDA 组件。

[下载 DecoStretch](https://github.com/ipbatman/DecoStretch/releases/latest)

## 工作原理

普通照片中的颜色通道通常存在相关性：光照或色调的变化会引起多个颜色分量的相似变化。去相关拉伸利用像素统计来分离这些相互关联的变化，并增强原图中难以察觉的差异。

1. 程序将 RGB 转换为所选的工作色彩空间。
2. 计算通道均值和协方差矩阵或相关矩阵。
3. 使用主成分分析（PCA）确定离散程度最大和最小的方向。
4. 根据目标标准差和降噪对分量进行缩放。
5. 按所选强度将拉伸结果与工作色彩空间中的原始值混合，并逆向转换为 RGB。

对于固定矩阵模式，程序使用预先设定的系数代替 PCA 计算。

## 处理设置

| 参数 | 用途 |
|---|---|
| 色彩空间 | 选择颜色的数学表示方式和增强配置。 |
| 强度 | 决定去相关结果与去相关前图像的混合程度。0% 禁用拉伸本身；100% 完全应用拉伸。 |
| 目标标准差 | 确定工作空间中主成分值的期望离散程度。增大该值通常会提高色彩对比度以及饱和风险。 |
| 降噪 | 限制极低方差方向的增强，这些方向可能以相机噪声或压缩噪声为主。 |
| 通道归一化 | 构建相关矩阵时考虑通道的相对离散程度。ASTER 模式必须启用。 |
| 全分辨率 | 分析和处理原始画面，不为预览缩小图像。 |

目标标准差不应理解为最终八位 RGB 通道的保证方差；正则化、强度、逆变换和色域限制都会影响它。

## 图像校正

有效的校正参数发生变化时，程序会自动应用校正。

| 工具 | 用途 |
|---|---|
| 高斯背景 | 补偿平缓的光照变化。 |
| 带通滤波 | 减弱大尺度背景和细微噪声变化。 |
| 滑动抛物面 / 滚动球 | 通过形态学开运算近似估计不均匀背景。 |
| 灰度世界 | 根据各通道均值进行平衡。 |
| 白点 | 根据通道分布的高百分位数进行平衡。 |
| 手动平衡 | 调整色温、色调和校正强度。 |
| 自动对比度 | 扩展亮度范围，可调节对极端值的裁剪。 |
| 反相 | RGB 负片、LAB 明度反相或单独通道反相。 |
| Hue Shift | 在 -180° 至 +180° 范围内循环改变色相。 |
| Quick Fix | 对 LAB 明度进行 CLAHE 局部对比度增强，然后提高饱和度。 |

处理顺序：光照均衡 → 色彩平衡 → 自动对比度 → 反相 → 去相关拉伸 → Quick Fix → 色相偏移。关闭校正时，程序仅执行所选拉伸模式。

## 分析工具

- **ROI (Region of Interest).** 在原图上框选矩形，以计算感兴趣区域的变换统计量。程序将所得变换应用于整个画面。当周围岩石或不均匀区域影响全局统计时，此功能很有用。
- **RGB 直方图。** 显示原图和结果中红、绿、蓝通道的数值分布。
- **通道统计。** 可比较均值、标准差、协方差和相关性。
- **像素检查器。** 显示原图和处理图像中指针所在位置的坐标和 RGB 值。

统计工具分析当前显示的 RGB 图像。要准确分析所有原始像素，请启用全分辨率。

## 性能与 CUDA

DecoStretch 使用两遍分块处理。第一遍计算统一的全局统计量，第二遍按每块 262 144 个像素应用所得矩阵。统一矩阵可避免分块边界出现接缝。

配备兼容的 NVIDIA 显卡和 CuPy 时可使用 GPU 计算。显存不足时程序缩小分块；无法继续 CUDA 计算时切换至 CPU。对于 4000 万像素及以上图像，DecoStretch 自动使用 Memory Mapping。源数据、中间数组和结果存储在磁盘临时文件中，从而降低内存消耗。

## 实际操作

1. 打开原始照片。
2. 从 LAB 或 RGB 开始，然后比较针对推测颜料色调的专用配置。
3. 调整强度、目标偏差和降噪。必要时使用光照校正。
4. 将结果与原图比较

同步缩放可以对比相同区域。鼠标滚轮放大或缩小图像，拖动可移动图像，右键将缩放重置为适应窗口。

### DecoStretch 处理模式

程序支持 24 种模式，包括动态去相关拉伸和固定矩阵。

| 模式 | 特点与应用 |
|---|---|
| **RGB** | 直接在由红、绿、蓝通道组成的 RGB 色彩空间中处理。该模式增强通道间差异，适用于照片初步分析、矿物包裹体、岩石不均匀性及未知来源颜料痕迹的研究。 |
| **LAB** | 使用由三个分量组成的 CIE L*a*b* 色彩空间：L* 为明度，a* 为绿—红轴，b* 为蓝—黄轴。将明度与颜色特征分离，可有效分析微弱色差。LAB 适用于大多数岩画照片，并作为 DecoStretch 的默认模式。 |
| **YDS** | 修改的 YUV 色彩空间，用于普遍增强色差并识别微弱的黄色颜料。应用：黄赭石、难以辨认的岩画、褪色染料痕迹和岩石表面的初步分析。 |
| **YBR** | 修改的 YUV 空间，旨在揭示红色及红棕色调。应用：红赭石、含铁颜料、赤铁矿痕迹及古代红色图画。 |
| **YBK** | 修改的 YUV 空间，可突出深色、蓝色与黄色之间的某些差异。应用：木炭痕迹、黑色和蓝色颜料、黄赭石及不均匀表面上的深色图画。 |
| **LDS** | 修改的 LAB 色彩空间，适用于照片的一般分析和微弱黄色调的识别。尤其适合研究褪色图画及颜色与周围岩石相近的颜料。 |
| **LRE** | 修改的 LAB 空间，旨在增强红色调。用于研究红赭石、赤铁矿、红棕色图画及保存不佳的古代绘画痕迹。 |
| **ASTER** | 基于为处理地球遥感多光谱数据而开发的去相关拉伸方法。该方法见 NASA/JPL 的 Algorithm Theoretical Basis Document for Decorrelation Stretch，1996 年 8 月 15 日第 2.2 版。 |
| **YRE** | 基于修改 YUV 的强红色增强配置。用于寻找岩石上微弱的红色痕迹；过度增强可能导致饱和并放大噪声。 |
| **YRD** | 修改 YUV 的红色颜料配置。是 YRE 的替代方案，用于红赭石、红棕色线条和斑点；使用不同的变换系数。 |
| **LRD** | 修改 LAB 的红色颜料配置。改变明度与彩色分量的关系；适用于将红色痕迹与不均匀岩石背景进行比较。 |
| **YYE** | 修改 YUV 的黄色和黄棕色配置。用于检查微弱黄赭石痕迹和棕色图画。 |
| **LYE** | 修改 LAB 的黄色和黄棕色配置。改变彩色分量的尺度及其与明度的关系，以其他方式呈现黄色颜料。 |
| **YWE** | 修改 YUV 的白色和浅色颜料配置。帮助比较浅色笔迹与周围表面的微弱色差。 |
| **LWE** | 修改 LAB 的白色颜料配置。利用明度与色度的关系寻找不均匀岩石上的浅色痕迹；可作为 YWE 的补充。 |
| **YBL** | 修改 YUV 的黑色和绿色配置。用于检查深色线条、微弱绿色痕迹及其与岩石背景的边界。 |
| **YBG** | 修改 YUV 的绿色配置。用于寻找微弱绿色差异的另一种变换；也可能增强天然沉积物。 |
| **LBK** | 修改 LAB 的黑色和深色颜料配置。用于比较深色痕迹和不同光照下的背景。 |
| **LBL** | 修改 LAB 的另一种黑色颜料配置。明度与色度的关联系数不同于 LBK；适合对比分析低对比度的深色细节。 |
| **YUV** | 在亮度与色差分量空间的一个变体中进行通用去相关拉伸。适合初步研究未知色调，并与 RGB、LAB 对比。 |
| **LAX** | 通用 LAB 变体，降低工作空间中色彩分量的尺度。与普通 LAB 相比，提供不同的亮度和色彩增强分布。 |
| **CRGB** | 用于微弱红色调的固定 RGB 矩阵。采用预定的通道混合系数；适合比较不同照片中的褪色红色绘画。 |
| **RGB0** | 增强红色调的固定 RGB 矩阵。采用与 CRGB 不同的系数；可比较红色细节的显现程度。 |
| **LABI** | LAB 中用于类似反相颜色呈现的特殊固定矩阵。用于补充视觉分析和发现区域间差异；不等同于普通 RGB 负片。 |

CRGB、RGB0 和 LABI 模式使用固定矩阵缩放系数（默认 15）代替目标偏差；不应用归一化和降噪。

## 系统要求

| 组件 | 建议最低配置 | 推荐配置 |
|---|---|---|
| 操作系统 | Windows 11 x64 | Windows 11 x64 |
| 处理器 | Intel / AMD, 2 核 | 4–8 核 或更多 |
| 内存 | 8 GB | 16–32 GB 或更多 |
| 可用空间 | 1 GB | 5 GB 或更多, SSD |
| 屏幕 | 1280 × 900 | 1920 × 1080 或更高 |
| 显卡 | 可选 | NVIDIA，驱动兼容 CUDA 12，建议至少 4 GB 显存。 |
| 网络 | 首次安装 CUDA 时需要 | 用于检查更新及安装 CUDA |

## 故障日志

| 日志 | 位置 |
|---|---|
| 安装 | `%ProgramData%\DecoStretch\logs\setup-*` |
| 卸载 | `%ProgramData%\DecoStretch\logs\uninstall-*` |
| CUDA 安装 | `%ProgramData%\DecoStretch\logs\cuda-install-*.log` |
| 应用运行 | `%LOCALAPPDATA%\DecoStretch\logs\application.log` |

## 结果验证

DecoStretch 2.0.0 已通过内部数学与技术验证，包括 230 项自动化检查、24 种处理模式测试、200 张合成图像分析，以及与独立数学参考结果的比较。该程序提供用于可复现研究和后续独立科学验证的工具。

- [科学验证协议](VALIDATION.md)
- [自动化检查结果](validation-results/DecoStretch-2.0.0-suite.html)

## 研究可复现性

DecoStretch 可将处理参数保存为 JSON，并将统计指标和分析结果导出为 JSON、CSV 与 HTML。SHA-256 哈希可在重复计算时验证原图和处理图像的解码 RGB 像素是否一致。

## 研究批量处理

DecoStretch 可以按照统一的研究协议自动对一组照片执行全部 24 种模式的处理。程序以全分辨率 PNG 格式保存结果，计算定量指标，并生成 HTML、CSV 和 JSON 格式的比较报告。提供研究区域和背景的掩膜时，还会计算 CNR 和 SNR。

## 方法的局限性

去相关拉伸可能增强噪声、天然沉积物、矿物包裹体和压缩伪影。仅凭处理结果无法确认颜料的化学成分、来源或年代。

## 引用

在科学研究中使用 DecoStretch 时，请注明作者、软件名称、版本及处理参数。书目信息见 [CITATION.cff](../CITATION.cff)。

示例：
> Starkov, I. (2026). DecoStretch (Version 2.1.2) [Computer software].

## 许可证

第三方库、数学变换来源和适用许可证的信息见 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)。

[许可证](../LICENSE.md)

## 安全与隐私

DecoStretch 在用户计算机上本地处理照片。

从 2.1.2 版开始，每个发布版本均附带 SHA-256 校验和、CycloneDX 软件物料清单（SBOM）及构建内容报告。

- [安全政策](../SECURITY.md)
- [隐私政策](../PRIVACY.md)
- [安全验证报告](../SECURITY_REPORT.md)
- [VirusTotal 扫描结果 — 0/66](https://www.virustotal.com/gui/file/ebbce4127c24545639dbe0cb9c885003b8fb8fc110fa5400a14525e9af5b2fed/detection)

## 更新历史

| 版本 | 主要变更 |
|---|---|
| 2.0.0 | 科学验证与综合测试（进行中） |
| 2.1.0 | 与外部实现的比较验证（进行中） |
| 2.1.1 | 研究批量处理 |
| 2.1.2 | 发布版本验证与分发安全 |

## 反馈

可在 GitHub Issues 中报告错误、建议新功能或分享研究结果。

作者：Ilya Starkov
电子邮箱：[ipbatman69@gmail.com](mailto:ipbatman69@gmail.com)

## 参考资料

- Ronald E. Alley, *Algorithm Theoretical Basis Document for Decorrelation Stretch*, version 2.2, NASA/JPL, 1996.
- Jon Harman, [DStretch algorithm description](https://dstretch.com/AlgorithmDescription.html).
- Víctor Méndez, [PyDecorrelation Stretch](https://github.com/arqueomendez/pydecorrelation-stretch), color-space transformation parameters (CC BY-NC 4.0).
- NASA, [ASTER Validation Plan](https://eospso.gsfc.nasa.gov/sites/default/files/atbd/val-ast-full.pdf), 算法验证的方法原则。
- G. Sharma, W. Wu, E. N. Dalal, [The CIEDE2000 color-difference formula: Implementation notes and supplementary test data](https://www.hajim.rochester.edu/ece/sites/gsharma/ciede2000/).

## ❤️ 支持项目
本项目免费，由作者利用业余时间开发。

如果本项目对您有帮助，欢迎支持后续开发：
[❤️ 在 Boosty 上支持](https://boosty.to/ipbatman/donate)

感谢您的支持！
