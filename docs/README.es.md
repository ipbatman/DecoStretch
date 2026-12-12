# DecoStretch 2.5.2

**Expansión por decorrelación para el estudio del arte rupestre · Windows 10 y 11 x64**

Versión 2.5.2 · Ilya Starkov (Старков Илья)

[Русский](README.ru.md) · [English](../README.md) · **Español** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [हिन्दी](README.hi.md)

DecoStretch es un programa gratuito para el estudio digital del arte rupestre mediante estiramiento por decorrelación (Decorrelation Stretch). Está destinado a arqueólogos, restauradores, historiadores locales e investigadores del patrimonio cultural. Permite realzar diferencias cromáticas tenues, revelar rastros de pigmentos, imágenes desvanecidas y características de superficies pétreas.

La interfaz, la CLI y el motor están escritos en Rust. CUDA requiere un controlador NVIDIA compatible.

![Ventana de trabajo de DecoStretch](../image/decostretch_work_window.webp)

*Ventana de trabajo de DecoStretch*

Abre una fotografía o arrástrala al panel «Original». Selecciona el espacio de color, configura el procesamiento, compara las imágenes y guarda una copia aparte. Los colores del resultado ayudan a interpretar la fotografía.

Funciones:

- 24 modos de procesamiento.
- Preprocesamiento: corrección de iluminación (fondo gaussiano, filtro de paso de banda, paraboloide deslizante, bola rodante), contraste automático con recorte ajustable y balance de color (mundo gris, punto blanco o temperatura y matiz manuales).
- Procesamiento adicional: inversión RGB, de luminosidad LAB o de un canal; desplazamiento de tono (±180°); Quick Fix (contraste local CLAHE y aumento de saturación).
- Panel lateral con secciones de ajustes, corrección y análisis; ROI para calcular la decorrelación a partir de una región seleccionada, histogramas RGB, estadísticas de canales, matrices de covarianza y correlación e inspector de píxeles.
- Intensidad, desviación estándar objetivo, control de ruido y normalización de canales ajustables.
- Comparación sincronizada, zoom con la rueda, desplazamiento con el botón izquierdo y ajuste a la ventana con el derecho.
- Procesamiento por lotes.
- Exportación de informes científicos en HTML, CSV y JSON. Guardado y restauración de ajustes de procesamiento desde JSON.
- Optimización de cálculos en CPU y aceleración de la conversión sRGB (LUT).
- Nueve preajustes de procesamiento para estudiar distintos pigmentos.
- Interfaz multilingüe.
- Validación matemática y técnica automatizada.
- Comparación de resultados de procesamiento en CPU y CUDA.
- Comparación de imágenes con referencias independientes.
- Métricas cuantitativas de calidad de imagen.
- Evaluación de la precisión de la anotación de pigmentos.

![Selección automática de perfiles en DecoStretch](../image/decostretch_automatic.webp)

*Selección automática de perfiles en DecoStretch*

![Zoom sincronizado en ambos paneles](../image/decostretch_zoom.webp)

*Zoom sincronizado en ambos paneles*

![Comparación de hasta seis modos con zoom sincronizado](../image/decostretch_compare.webp)

*Comparación de hasta seis modos con zoom sincronizado*

## Instalación

Descargue el instalador desde GitHub Releases. Para usar el ZIP portátil, extráigalo y ejecute `decostretch-gui.exe`. [GitHub Releases](https://github.com/ipbatman/DecoStretch/releases)

Los ajustes se guardan automáticamente. La barra de estado muestra el preajuste activo o Personalizado. Archivo → Restablecer ajustes recupera los valores iniciales.

## Principio de funcionamiento

En una fotografía normal, los canales de color suelen estar correlacionados: un cambio de iluminación o de tono provoca cambios similares en varios componentes de color. El estiramiento por decorrelación utiliza estadísticas de los píxeles para separar estos cambios relacionados y realzar diferencias difíciles de percibir en el original.

1. El programa convierte RGB al espacio de color de trabajo seleccionado.
2. Calcula las medias de los canales y la matriz de covarianza o correlación.
3. Mediante el análisis de componentes principales (PCA), determina las direcciones de máxima y mínima dispersión.
4. Ajusta la escala de los componentes según la desviación estándar objetivo y la supresión de ruido.
5. Mezcla el resultado del estiramiento con los valores originales en el espacio de trabajo según la intensidad elegida y vuelve a convertir a RGB.

En los modos de matriz fija, el programa utiliza coeficientes predefinidos en lugar de calcular el PCA.

## Ajustes de procesamiento

| Parámetro | Finalidad |
|---|---|
| Espacio de color | Selecciona la representación matemática del color y el perfil de realce. |
| Intensidad | Determina la proporción de mezcla del resultado de la decorrelación con la imagen anterior. El 0% desactiva el estiramiento; el 100% lo aplica por completo. |
| Desviación estándar objetivo | Determina la dispersión deseada de los valores de los componentes principales en el espacio de trabajo. Aumentarla suele incrementar el contraste cromático y el riesgo de saturación. |
| Supresión de ruido | Limita la amplificación de direcciones de varianza muy baja, donde puede predominar el ruido de cámara o compresión. |
| Normalización de canales | Tiene en cuenta la dispersión relativa de los canales al construir la matriz de correlación. Obligatoria en ASTER. |

La ROI limita la muestra estadística. La transformación se aplica a toda la imagen. La CLI permite delimitar aún más la muestra mediante una máscara de ajuste.

### Modos de procesamiento de DecoStretch

CRGB, RGB0 y LABI usan matrices fijas con un parámetro de escala. Los nombres de colores orientan la selección de perfiles. La identificación del pigmento requiere métodos independientes.
El programa admite 24 modos, incluidos el estiramiento dinámico por decorrelación y las matrices fijas.

| Modo | Características y aplicaciones |
|---|---|
| **RGB** | Procesamiento directo en el espacio RGB, compuesto por los canales rojo, verde y azul. Realza las diferencias entre canales y resulta adecuado para el análisis inicial de fotografías, inclusiones minerales, heterogeneidades de la piedra y rastros de pigmentos de origen desconocido. |
| **LAB** | Utiliza el espacio CIE L*a*b*, con tres componentes: L* luminosidad, a* eje verde-rojo y b* eje azul-amarillo. Separar luminosidad y características cromáticas permite analizar eficazmente diferencias sutiles de color. LAB resulta adecuado para la mayoría de fotografías de arte rupestre y es el modo predeterminado de DecoStretch. |
| **YDS** | Espacio YUV modificado para el realce general de diferencias cromáticas y la detección de pigmentos amarillos tenues. Aplicaciones: ocre amarillo, imágenes rupestres poco visibles, rastros de colorantes desvanecidos y análisis inicial de superficies pétreas. |
| **YBR** | Espacio YUV modificado orientado a revelar tonos rojos y rojizos pardos. Aplicaciones: ocre rojo, pigmentos con hierro, rastros de hematita y dibujos rojos antiguos. |
| **YBK** | Espacio YUV modificado que resalta ciertas diferencias entre tonos oscuros, azules y amarillos. Aplicaciones: rastros de carbón vegetal, pigmentos negros y azules, ocre amarillo y dibujos oscuros en superficies heterogéneas. |
| **LDS** | Espacio LAB modificado, adecuado para el análisis general de fotografías y la detección de tonos amarillos tenues. Es especialmente útil para dibujos desvanecidos y pigmentos de color similar a la roca circundante. |
| **LRE** | Espacio LAB modificado orientado a realzar los rojos. Destinado al estudio de ocre rojo, hematita, dibujos rojizos pardos y rastros mal conservados de pintura antigua. |
| **ASTER** | Basado en el estiramiento por decorrelación desarrollado para procesar datos multiespectrales de teledetección terrestre. El método se describe en el documento NASA/JPL Algorithm Theoretical Basis Document for Decorrelation Stretch, versión 2.2 del 15 de agosto de 1996. |
| **YRE** | Perfil intenso de rojos basado en YUV modificado. Busca rastros rojos tenues en piedra; un realce excesivo puede causar saturación y amplificar el ruido. |
| **YRD** | Perfil de pigmentos rojos en YUV modificado. Alternativa a YRE para ocre rojo, líneas y manchas rojizas pardas; utiliza otros coeficientes de transformación. |
| **LRD** | Perfil de pigmentos rojos en LAB modificado. Cambia la relación de la luminosidad con los componentes cromáticos; ayuda a comparar rastros rojos con fondos rocosos heterogéneos. |
| **YYE** | Perfil de tonos amarillos y amarillos pardos en YUV modificado. Se utiliza para examinar rastros tenues de ocre amarillo y dibujos parduzcos. |
| **LYE** | Perfil de tonos amarillos y amarillos pardos en LAB modificado. Cambia la escala de los componentes cromáticos y su relación con la luminosidad, ofreciendo una representación alternativa de pigmentos amarillos. |
| **YWE** | Perfil de pigmentos blancos y claros en YUV modificado. Ayuda a comparar diferencias cromáticas sutiles entre trazos claros y la superficie circundante. |
| **LWE** | Perfil de pigmentos blancos en LAB modificado. Aprovecha la relación entre luminosidad y cromaticidad para buscar rastros claros sobre piedra heterogénea; complementa YWE. |
| **YBL** | Perfil de tonos negros y verdes en YUV modificado. Se utiliza para examinar líneas oscuras, rastros verdosos tenues y sus límites sobre la roca. |
| **YBG** | Perfil de tonos verdes en YUV modificado. Transformación alternativa para detectar diferencias verdosas tenues; también puede realzar depósitos naturales. |
| **LBK** | Perfil de pigmentos negros y oscuros en LAB modificado. Permite comparar rastros oscuros y fondos con distinta iluminación. |
| **LBL** | Perfil alternativo de pigmentos negros en LAB modificado. Difiere de LBK en los coeficientes que relacionan luminosidad y cromaticidad; útil para el análisis comparativo de detalles oscuros de bajo contraste. |
| **YUV** | Estiramiento general por decorrelación en una variante del espacio de luminancia y componentes de diferencia cromática. Adecuado para el estudio inicial de tonos desconocidos y la comparación con RGB y LAB. |
| **LAX** | Variante general de LAB con escala reducida de los componentes cromáticos en el espacio de trabajo. Ofrece una distribución alternativa del realce de luz y color respecto a LAB normal. |
| **CRGB** | Matriz RGB fija para rojos tenues. Utiliza coeficientes predefinidos de mezcla de canales; adecuada para comparar pinturas rojas desvanecidas en distintas fotografías. |
| **RGB0** | Matriz RGB fija para realzar tonos rojos. Alternativa a CRGB con otros coeficientes; útil para comparar la visibilidad de detalles rojos. |
| **LABI** | Matriz fija especial en LAB orientada a una representación cromática similar a la inversión. Se utiliza para análisis visual complementario y detección de diferencias entre zonas; no equivale al negativo RGB convencional. |

CRGB, RGB0 y LABI utilizan la escala de matriz fija (15 por defecto) en lugar de la desviación objetivo; no se aplican normalización ni supresión de ruido.

## Expansión adaptativa local y procesamiento de 16 bits

L-DCS mezcla las transformaciones locales interpoladas con el resultado global. La ventana abarca entre 16 y 2048 píxeles de origen (256 por defecto) y el peso local inicial es 0,65. L-DCS admite 21 perfiles adaptativos.

Para PNG/TIFF de 16 bits, Vista → Profundidad de la vista previa permite alternar entre 8 y 16 bits y recalcula la vista con un indicador de progreso. En 8 bits se redondean los valores antes del procesamiento. La exportación y los informes conservan la profundidad original. Guarde RGB16 como PNG o TIFF.

Las imágenes decodificadas residen en RAM. El procesamiento global usa una matriz. Las estadísticas locales en CUDA requieren la imagen de entrada completa en la memoria de vídeo.

## Corrección de imagen

Los parámetros de corrección se aplican automáticamente al cambiar los valores válidos.

| Herramienta | Finalidad |
|---|---|
| Fondo gaussiano | Compensación de cambios graduales de iluminación. |
| Filtro de paso de banda | Atenuación del fondo a gran escala y de pequeñas variaciones de ruido. |
| Paraboloide deslizante / bola rodante | Estimación aproximada del fondo irregular mediante apertura morfológica. |
| Mundo gris | Equilibrio de canales según sus medias. |
| Punto blanco | Equilibrio según los percentiles superiores de las distribuciones de canales. |
| Balance manual | Ajuste de temperatura, matiz y fuerza de la corrección. |
| Contraste automático | Ampliación del rango de luminosidad con recorte ajustable de valores extremos. |
| Inversión | Negativo RGB, inversión de luminosidad LAB o de canales individuales. |
| Hue Shift | Desplazamiento cíclico del tono de -180° a +180°. |
| Quick Fix | Realce local del contraste CLAHE en la luminosidad LAB seguido de un aumento de saturación. |

Secuencia: uniformización de iluminación → balance de color → contraste automático → inversión → estiramiento por decorrelación → Quick Fix → desplazamiento de tono. Si las correcciones están desactivadas, el programa ejecuta únicamente el modo de estiramiento elegido.

## Herramientas de análisis

- **ROI (Region of Interest).** Selecciona un rectángulo en el original para calcular las estadísticas de transformación de la región de interés. El programa aplica la transformación calculada a toda la imagen. Es útil cuando las rocas circundantes o áreas heterogéneas afectan a las estadísticas globales.
- **Histogramas RGB.** Muestran la distribución de niveles de los canales rojo, verde y azul del original y del resultado.
- **Estadísticas de canales.** Permiten comparar medias, desviaciones estándar, covarianza y correlación.
- **Inspector de píxeles.** Muestra las coordenadas y los valores RGB bajo el puntero en las imágenes original y procesada.

### Rendimiento CUDA en Windows

En un TIFF de 5472 × 3648 y una RTX 5070, las medianas de extremo a extremo fueron 1,410 s (CPU) y 1,125 s (CUDA) para LAB, y 1,636 s y 1,163 s para LAB + L-DCS. La autoprueba RGB8/RGB16 registró 24 comprobaciones de CPU y 90 comparaciones CPU/CUDA satisfactorias, con diferencia máxima de cero. [TIFF · Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cerro_Pach%C3%B3n_Petrogplyphs_(2025_05_05_Pachon_Petroglyphs_1-CC).tiff)

| Modo | CPU | CUDA | Aceleración |
|---|---:|---:|---:|
| LAB | 1,410 s | 1,125 s | 1,25× |
| LAB + L-DCS | 1,636 s | 1,163 s | 1,41× |

## Herramientas de investigación

Marque pigmento y fondo con pincel o borrador. Puede borrar ambas máscaras, deshacer el borrado y exportarlas en PNG. Guarde regiones rectangulares con nombre en JSON e incluya sus estadísticas en los informes.

La selección automática evalúa 24 perfiles globales o 21 locales para cinco objetivos. Use ↑/↓ y aplique un perfil a resolución completa. Compare en 2, 4 o 6 paneles con zoom sincronizado y exporte una hoja de contactos PNG. RGB Δ y ΔE00 muestran diferencias de color.

[AUTO_SELECTION.md](AUTO_SELECTION.md) · [COMPARISON.md](COMPARISON.md)

## Historial de versiones

| Versión | Cambios principales |
|---|---|
| 2.5.2 | Guardado automático de ajustes, preajuste activo y restablecimiento. |
| 2.5.1 | CUDA para RGB16 y L-DCS, con recálculo de la vista previa de 8/16 bits. |
| 2.5.0 | L-DCS y procesamiento RGB16 de extremo a extremo. |
| 2.4.1–2.4.7 | Mejoras en la interfaz y la facilidad de uso |
| 2.4.0 | Editor de máscaras, varias regiones de interés y estadísticas locales. |
| 2.3.5 | Selección automática de perfiles<br>Selección de región para el análisis automático, zoom y desplazamiento de resultados<br>Vista comparativa, hojas de contacto y mapas de diferencias<br>Interfaz compacta<br>Menús de ayuda y vista simplificados; desplazamiento corregido |
| 2.1.2 | Verificación de versiones y seguridad de distribución |
| 2.1.1 | Procesamiento de investigación por lotes |
| 2.1.0 | Validación comparativa con implementaciones externas (en curso) |
| 2.0.0 | Validación científica y pruebas exhaustivas (en curso) |

## Requisitos técnicos

| Componente | Configuración mínima recomendada | Configuración recomendada |
|---|---|---|
| Sistema operativo | Windows 10 y 11 x64 | Windows 10 y 11 x64 |
| Procesador | Intel / AMD, 2 núcleos | 4–8 núcleos o más |
| Memoria RAM | 8 GB | 16–32 GB o más |
| Espacio libre | 1 GB | 5 GB o más, SSD |
| Pantalla | 1280 × 900 | 1920 × 1080 o superior |

## Limitaciones del método

El estiramiento por decorrelación puede amplificar ruido, depósitos naturales, inclusiones minerales y artefactos de compresión. Los resultados por sí solos no confirman la composición química, el origen ni la antigüedad de un pigmento.

## Validación de resultados

DecoStretch 2.0.0 ha superado una validación matemática y técnica interna que incluye 230 comprobaciones automatizadas, pruebas de 24 modos de procesamiento, análisis de 200 imágenes sintéticas y comparación con referencias matemáticas independientes. El programa proporciona herramientas para investigaciones reproducibles y para una posterior validación científica independiente.

- [Protocolo de validación científica](VALIDATION.md)
- [Resultados de pruebas automáticas](validation-results/DecoStretch-2.0.0-suite.html)

La validación científica independiente continúa. Las comprobaciones técnicas internas no sustituyen la evaluación de los resultados por especialistas.

## Reproducibilidad de la investigación

DecoStretch permite guardar ajustes de procesamiento en JSON y exportar estadísticas y resultados de análisis en JSON, CSV y HTML. Los hashes SHA-256 permiten verificar la identidad de los píxeles RGB decodificados del original y del resultado al repetir los cálculos.

## Procesamiento de investigación por lotes

El lote de investigación genera PNG a resolución completa con 24 perfiles globales e informes JSON y HTML. Un par de máscaras permite calcular CNR y SNR. Los informes individuales también admiten CSV.

## Verificación del instalador

`DecoStretch-Setup-2.5.2.exe` · El análisis del 12 de diciembre de 2026 registró cero detecciones para este instalador.

[VirusTotal · 0/69](https://www.virustotal.com/gui/file/df48edf7209ae9e8b6f3694c7f387833f03b624e47d89d3dcdf46483805df62f/detection) · [SHA-256](../SHA256SUMS.txt) · [SECURITY_REPORT.md](../SECURITY_REPORT.md)

- [Política de seguridad](../SECURITY.md)
- [Política de privacidad](../PRIVACY.md)
- [Informe de verificación de seguridad](../SECURITY_REPORT.md)

## Citación, Licencias, Contacto

Al utilizar DecoStretch en trabajos científicos, indica autor, nombre del programa, versión y ajustes de procesamiento. Los datos bibliográficos figuran en [CITATION.cff](../CITATION.cff).

Ejemplo:
> Starkov, I. (2026). DecoStretch (Version 2.5.2) [Computer software].

La información sobre bibliotecas de terceros, fuentes de las transformaciones matemáticas y licencias aplicables figura en [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

[Licencia](../LICENSE.md)

Puedes comunicar errores, sugerir funciones o compartir resultados de investigación en Issues de GitHub.

Autor: Ilya Starkov
Correo electrónico: [ipbatman69@gmail.com](mailto:ipbatman69@gmail.com)

## Referencias

- Ronald E. Alley, *Algorithm Theoretical Basis Document for Decorrelation Stretch*, version 2.2, NASA/JPL, 1996.
- Jon Harman, [DStretch algorithm description](https://dstretch.com/AlgorithmDescription.html).
- Víctor Méndez, [PyDecorrelation Stretch](https://github.com/arqueomendez/pydecorrelation-stretch), color-space transformation parameters (CC BY-NC 4.0).
- NASA, [ASTER Validation Plan](https://eospso.gsfc.nasa.gov/sites/default/files/atbd/val-ast-full.pdf), principios metodológicos de validación de algoritmos.
- G. Sharma, W. Wu, E. N. Dalal, [The CIEDE2000 color-difference formula: Implementation notes and supplementary test data](https://www.hajim.rochester.edu/ece/sites/gsharma/ciede2000/).

## ❤️ Apoyar el proyecto
Este proyecto es gratuito y se desarrolla en el tiempo libre.

Si te ha resultado útil, puedes apoyar su desarrollo:
[❤️ Apoyar en Boosty](https://boosty.to/ipbatman/donate)

¡Gracias por tu apoyo!
