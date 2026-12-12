# DecoStretch 2.5.2

**用于岩画研究的去相关拉伸 · Windows 10 和 11 x64**

版本 2.5.2 · Ilya Starkov (Старков Илья)

[Русский](README.ru.md) · [English](../README.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [हिन्दी](README.hi.md)

DecoStretch 是一款利用去相关拉伸（Decorrelation Stretch）进行岩画数字化研究的免费软件，面向考古学家、修复人员、地方史研究者及文化遗产研究人员。它可以增强微弱色差，揭示颜料痕迹、褪色图像和岩石表面特征。

图形界面、命令行和处理引擎均使用 Rust。CUDA 需要兼容的 NVIDIA 驱动程序。

![DecoStretch 工作窗口](../image/decostretch_work_window.webp)

*DecoStretch 工作窗口*

打开照片或将其拖入“原图”面板。选择色彩空间，调整处理设置，对比图像并另存副本。结果颜色有助于解读照片。

功能:

- 24 种处理模式。
- 预处理：光照均衡（高斯背景、带通滤波、滑动抛物面、滚动球）、可调裁剪的自动对比度，以及色彩平衡（灰度世界、白点或手动色温和色调）。
- 附加处理：RGB、LAB 明度或单通道反相；色相偏移（±180°）；Quick Fix（CLAHE 局部对比度和饱和度增强）。
- 侧边栏包含设置、校正和分析区段；ROI 用于根据所选区域计算去相关，另有 RGB 直方图、通道统计、协方差和相关矩阵及像素检查器。
- 可调节增强强度、目标标准差、降噪和通道归一化。
- 原图与增强图同步对比；滚轮缩放，左键平移，右键适应窗口。
- 批量处理。
- 导出 HTML、CSV 和 JSON 科学报告；通过 JSON 保存和恢复处理参数。
- CPU 计算优化及 sRGB 转换加速（LUT）。
- 九种处理预设，适用于不同颜料的研究。
- 多语言界面。
- 自动化数学与技术验证。
- 比较 CPU 和 CUDA 的处理结果。
- 将图像与独立参考结果进行比较。
- 定量图像质量指标。
- 评估颜料标注的准确性。

![DecoStretch 自动选择配置](../image/decostretch_automatic.webp)

*DecoStretch 自动选择配置*

![两个面板同步缩放](../image/decostretch_zoom.webp)

*两个面板同步缩放*

![通过同步缩放比较最多六种处理模式](../image/decostretch_compare.webp)

*通过同步缩放比较最多六种处理模式*

## 安装

从 GitHub Releases 下载安装程序。使用便携版时，解压 ZIP 并运行 `decostretch-gui.exe`。 [GitHub Releases](https://github.com/ipbatman/DecoStretch/releases)

设置会自动保存。状态栏显示当前预设或“自定义”。通过“文件 → 重置设置”恢复默认值。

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

感兴趣区域限制统计样本，变换仍应用于整幅图像。命令行还可以用拟合蒙版进一步缩小样本。

### DecoStretch 处理模式

CRGB、RGB0 和 LABI 使用固定矩阵，以矩阵缩放系数代替目标标准差。颜色名称有助于选择配置，颜料鉴定需要独立的方法。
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

## 局部自适应拉伸与 16 位处理

L-DCS 将插值后的局部变换与全局结果混合。窗口范围为 16–2048 个源像素，默认 256；局部权重默认为 0.65。L-DCS 支持 21 个自适应配置。

对于 16 位 PNG/TIFF，通过“视图 → 预览位深”在 8 位和 16 位之间切换并重新计算预览，状态栏显示进度。8 位模式先对输入取整。导出和研究报告保留源位深。RGB16 可保存为 PNG 或 TIFF。

解码后的图像存放在内存中。全局处理使用一个矩阵。CUDA 局部统计需要将整张输入图像载入显存。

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

### Windows 下的 CUDA 基准

使用 RTX 5070 和一张 5472 × 3648 的 TIFF，LAB 全流程耗时中位数为 1.410 秒（CPU）和 1.125 秒（CUDA），LAB + L-DCS 为 1.636 秒和 1.163 秒。RGB8/RGB16 自检通过 24 项 CPU 检查和 90 项 CPU/CUDA 对比，通道最大差值为零。 [TIFF · Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cerro_Pach%C3%B3n_Petrogplyphs_(2025_05_05_Pachon_Petroglyphs_1-CC).tiff)

| 模式 | CPU | CUDA | 加速比 |
|---|---:|---:|---:|
| LAB | 1.410 s | 1.125 s | 1.25× |
| LAB + L-DCS | 1.636 s | 1.163 s | 1.41× |

## 研究工具

使用画笔或橡皮擦标注颜料和背景。可以清空两个蒙版、撤销清空并导出 PNG。将命名的矩形区域保存为 JSON，并在报告中包含其统计信息。

自动选择面向五种研究目标，评估 24 个全局配置或 21 个局部配置。使用 ↑/↓ 浏览，按全分辨率应用配置。对比视图支持 2、4 或 6 个同步缩放的面板，可导出 PNG 联系表。RGB Δ 和 ΔE00 显示色差。

[AUTO_SELECTION.md](AUTO_SELECTION.md) · [COMPARISON.md](COMPARISON.md)

## 版本记录

| 版本 | 主要变更 |
|---|---|
| 2.5.2 | 自动保存设置，显示当前预设，支持重置。 |
| 2.5.1 | RGB16 与 L-DCS 的 CUDA 支持，切换 8/16 位时重新计算预览。 |
| 2.5.0 | L-DCS 和端到端 RGB16 处理。 |
| 2.4.1–2.4.7 | 界面与易用性改进 |
| 2.4.0 | 蒙版编辑器、多个感兴趣区域及局部统计。 |
| 2.3.5 | 自动选择模式<br>自动分析区域选择、结果缩放和平移<br>对比查看、联系表与差异图<br>紧凑界面<br>简化帮助和视图菜单，修复设置滚动 |
| 2.1.2 | 发布版本验证与分发安全 |
| 2.1.1 | 研究批量处理 |
| 2.1.0 | 与外部实现的比较验证（进行中） |
| 2.0.0 | 科学验证与综合测试（进行中） |

## 系统要求

| 组件 | 建议最低配置 | 推荐配置 |
|---|---|---|
| 操作系统 | Windows 10 和 11 x64 | Windows 10 和 11 x64 |
| 处理器 | Intel / AMD, 2 核 | 4–8 核 或更多 |
| 内存 | 8 GB | 16–32 GB 或更多 |
| 可用空间 | 1 GB | 5 GB 或更多, SSD |
| 屏幕 | 1280 × 900 | 1920 × 1080 或更高 |

## 方法的局限性

去相关拉伸可能增强噪声、天然沉积物、矿物包裹体和压缩伪影。仅凭处理结果无法确认颜料的化学成分、来源或年代。

## 结果验证

DecoStretch 2.0.0 已通过内部数学与技术验证，包括 230 项自动化检查、24 种处理模式测试、200 张合成图像分析，以及与独立数学参考结果的比较。该程序提供用于可复现研究和后续独立科学验证的工具。

- [科学验证协议](VALIDATION.md)
- [自动化检查结果](validation-results/DecoStretch-2.0.0-suite.html)

独立科学验证仍在进行中。内部技术检查不能代替专家对结果的评估。

## 研究可复现性

DecoStretch 可将处理参数保存为 JSON，并将统计指标和分析结果导出为 JSON、CSV 与 HTML。SHA-256 哈希可在重复计算时验证原图和处理图像的解码 RGB 像素是否一致。

## 研究批量处理

研究批处理以 24 个全局配置生成全分辨率 PNG，并生成 JSON 和 HTML 报告。成对蒙版可用于计算 CNR 和 SNR。单独的报告也可导出为 CSV。

## 安装程序验证

`DecoStretch-Setup-2.5.2.exe` · 2026 年 12 月 12 日的扫描未对该安装程序报出任何检出结果。

[VirusTotal · 0/69](https://www.virustotal.com/gui/file/df48edf7209ae9e8b6f3694c7f387833f03b624e47d89d3dcdf46483805df62f/detection) · [SHA-256](../SHA256SUMS.txt) · [SECURITY_REPORT.md](../SECURITY_REPORT.md)

- [安全政策](../SECURITY.md)
- [隐私政策](../PRIVACY.md)
- [安全验证报告](../SECURITY_REPORT.md)

## 引用, 许可证, 反馈

在科学研究中使用 DecoStretch 时，请注明作者、软件名称、版本及处理参数。书目信息见 [CITATION.cff](../CITATION.cff)。

示例：
> Starkov, I. (2026). DecoStretch (Version 2.5.2) [Computer software].

第三方库、数学变换来源和适用许可证的信息见 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)。

[许可证](../LICENSE.md)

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
