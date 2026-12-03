# DecoStretch

**Expansión por decorrelación para el estudio del arte rupestre · Windows 11 x64**

Versión 1.15.5 · Ilya Starkov (Старков Илья)

[Русский](../README.md) · [English](README.en.md) · **Español** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [हिन्दी](README.hi.md)

[Apoyar el proyecto](https://boosty.to/ipbatman/donate) · [Contacto](mailto:ipbatman69@gmail.com)

DecoStretch es una aplicación para arqueólogos, investigadores del arte rupestre, conservadores e historiadores locales. La expansión por decorrelación amplifica las diferencias cromáticas sutiles de las fotografías y ayuda a revelar restos de pigmentos, dibujos desvanecidos y variaciones de las superficies pétreas.

<img src="../image/DecoStretch.webp" alt="Ejemplo del algoritmo ASTER en funcionamiento" width="100%">

Abre una fotografía o arrástrala al panel «Original». Selecciona el espacio de color, configura el procesamiento, compara las imágenes y guarda una copia aparte. Los colores del resultado ayudan a interpretar la fotografía.

Funciones:
- 24 modos de procesamiento.
- Preprocesamiento: corrección de iluminación (fondo gaussiano, filtro de paso de banda, paraboloide deslizante, bola rodante), contraste automático con recorte ajustable y balance de color (mundo gris, punto blanco o temperatura y matiz manuales).
- Procesamiento adicional: inversión RGB, de luminosidad LAB o de un canal; desplazamiento de tono (±180°); Quick Fix (contraste local CLAHE y aumento de saturación).
- Panel lateral con secciones de ajustes, corrección y análisis; ROI para calcular la decorrelación a partir de una región seleccionada, histogramas RGB, estadísticas de canales, matrices de covarianza y correlación e inspector de píxeles.
- Intensidad, desviación estándar objetivo, control de ruido y normalización de canales ajustables.
- Comparación sincronizada, zoom con la rueda, desplazamiento con el botón izquierdo y ajuste a la ventana con el derecho.
- Vista previa rápida y análisis a resolución completa; exportación PNG, JPEG y TIFF con las dimensiones originales.
- Procesamiento por bloques de imágenes grandes en CPU y CUDA: matriz global única, matrices intermedias limitadas y reducción automática del tamaño de bloque si falta memoria de vídeo.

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
| Resolución completa | Analiza y procesa la imagen original sin reducirla para la vista previa. |

La desviación estándar objetivo no debe interpretarse como una varianza garantizada de los canales RGB finales de ocho bits: influyen en ella la regularización, la intensidad, la transformación inversa y la limitación de la gama cromática.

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
| Hue Shift | Desplazamiento cíclico del tono de −180° a +180°. |
| Quick Fix | Realce local del contraste CLAHE en la luminosidad LAB seguido de un aumento de saturación. |

Secuencia: uniformización de iluminación → balance de color → contraste automático → inversión → estiramiento por decorrelación → Quick Fix → desplazamiento de tono. Si las correcciones están desactivadas, el programa ejecuta únicamente el modo de estiramiento elegido.

## Herramientas de análisis

- **ROI (Region of Interest).** Selecciona un rectángulo en el original para calcular las estadísticas de transformación de la región de interés. El programa aplica la transformación calculada a toda la imagen. Es útil cuando las rocas circundantes o áreas heterogéneas afectan a las estadísticas globales.
- **Histogramas RGB.** Muestran la distribución de niveles de los canales rojo, verde y azul del original y del resultado.
- **Estadísticas de canales.** Permiten comparar medias, desviaciones estándar, covarianza y correlación.
- **Inspector de píxeles.** Muestra las coordenadas y los valores RGB bajo el puntero en las imágenes original y procesada.

Las herramientas estadísticas analizan la imagen RGB mostrada. Activa la resolución completa para analizar con precisión todos los píxeles originales.

## Rendimiento y CUDA

DecoStretch utiliza procesamiento por bloques en dos pasadas. En la primera calcula estadísticas globales únicas; en la segunda aplica la matriz resultante en bloques de 262 144 píxeles. La matriz única evita costuras entre bloques.

Con una tarjeta NVIDIA compatible y CuPy se puede calcular en GPU. Si falta memoria de vídeo, el programa reduce el tamaño del bloque y, si no puede continuar en CUDA, pasa a CPU. Las imágenes original y final permanecen en RAM, por lo que la resolución máxima depende de su capacidad.

## Uso práctico

1. Abre la fotografía original.
2. Empieza con LAB o RGB y compara luego los perfiles especializados para el tono de pigmento supuesto.
3. Ajusta intensidad, desviación objetivo y supresión de ruido. Si es necesario, utiliza la corrección de iluminación.
4. Compara el resultado con el original

El zoom sincronizado permite comparar las mismas zonas. La rueda amplía o reduce la imagen, arrastrar la desplaza y el botón derecho restablece la escala para ajustarla a la ventana.

### Modos de procesamiento de DecoStretch

El programa admite 24 modos, incluidos el estiramiento dinámico por decorrelación y las matrices fijas.

| Modo | Características y aplicaciones |
|---|---|
| **RGB** | Procesamiento directo en el espacio RGB, compuesto por los canales rojo, verde y azul. Realza las diferencias entre canales y resulta adecuado para el análisis inicial de fotografías, inclusiones minerales, heterogeneidades de la piedra y rastros de pigmentos de origen desconocido. |
| **LAB** | Utiliza el espacio CIE Lab*, con tres componentes: L* luminosidad, a* eje verde-rojo y b* eje azul-amarillo. Separar luminosidad y características cromáticas permite analizar eficazmente diferencias sutiles de color. LAB resulta adecuado para la mayoría de fotografías de arte rupestre y es el modo predeterminado de DecoStretch. |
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

## Requisitos técnicos

| Componente | Configuración mínima recomendada | Configuración recomendada |
|---|---|---|
| Sistema operativo | Windows 11 x64 | Windows 11 x64 |
| Procesador | Intel / AMD, 2 núcleos | 4–8 núcleos o más |
| Memoria RAM | 8 GB | 16–32 GB o más |
| Espacio libre | 1 GB | 5 GB o más, SSD |
| Pantalla | 1280 × 900 | 1920 × 1080 o superior |
| Tarjeta gráfica | Opcional | NVIDIA, desde 4 GB de VRAM |
| Internet | Para la primera instalación de CUDA | Para comprobar actualizaciones e instalar CUDA |

## Registros en caso de fallos

| Registro | Ubicación |
|---|---|
| Instalación | `%ProgramData%\DecoStretch\logs\setup-*` |
| Desinstalación | `%ProgramData%\DecoStretch\logs\uninstall-*` |
| Instalación de CUDA | `%ProgramData%\DecoStretch\logs\cuda-install-*.log` |
| Aplicación | `%LOCALAPPDATA%\DecoStretch\logs\application.log` |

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
