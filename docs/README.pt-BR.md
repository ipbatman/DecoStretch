# DecoStretch 2.5.2

**Realce por decorrelação para pesquisa de arte rupestre · Windows 10 e 11 x64**

Versão 2.5.2 · Ilya Starkov (Старков Илья)

[Русский](README.ru.md) · [English](../README.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português (Portugal)](README.pt-PT.md) · **Português (Brasil)** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [हिन्दी](README.hi.md)

O DecoStretch é um programa gratuito para pesquisa digital de arte rupestre por meio da expansão por decorrelação (Decorrelation Stretch). Destina-se a arqueólogos, restauradores, historiadores locais e pesquisadores do patrimônio cultural. Permite realçar diferenças sutis de cor e revelar vestígios de pigmentos, imagens desbotadas e características de superfícies rochosas.

A interface, a linha de comando e o motor de processamento foram escritos em Rust. CUDA requer um driver NVIDIA compatível.

![Janela de trabalho do DecoStretch](../image/decostretch_work_window.webp)

*Janela de trabalho do DecoStretch*

Abra uma foto ou arraste-a para o painel «Original». Escolha o espaço de cor, ajuste o processamento, compare as imagens e salve uma cópia separada. As cores do resultado ajudam a interpretar a foto.

Funcionalidades:

- 24 modos de processamento.
- Pré-processamento: correção da iluminação (fundo gaussiano, filtro passa-banda, paraboloide deslizante, bola rolante), contraste automático com corte ajustável e equilíbrio de cor (mundo cinza, ponto branco ou temperatura e matiz manuais).
- Processamento adicional: inversão RGB, da luminosidade LAB ou de um canal; deslocamento de matiz (±180°); Quick Fix (contraste local CLAHE e aumento de saturação).
- Painel lateral com seções de configurações, correção e análise; ROI para calcular a decorrelação a partir da área selecionada, histogramas RGB, estatísticas dos canais, matrizes de covariância e correlação, inspetor de pixels.
- Ajustes de intensidade, desvio-padrão alvo, controle de ruído e normalização de canais.
- Comparação sincronizada, zoom pela roda do mouse, deslocamento com o botão esquerdo e ajuste à janela com o direito.
- Processamento em lote.
- Exportação de relatórios científicos em HTML, CSV e JSON. Salvamento e restauração de configurações de processamento a partir de JSON.
- Otimização dos cálculos em CPU e aceleração da conversão sRGB (LUT).
- Nove predefinições de processamento para investigar diferentes pigmentos.
- Interface multilíngue.
- Validação matemática e técnica automatizada.
- Comparação de resultados de processamento em CPU e CUDA.
- Comparação de imagens com referências independentes.
- Métricas quantitativas de qualidade de imagem.
- Avaliação da precisão da anotação de pigmentos.

![Seleção automática de perfis no DecoStretch](../image/decostretch_automatic.webp)

*Seleção automática de perfis no DecoStretch*

![Zoom sincronizado nos dois painéis](../image/decostretch_zoom.webp)

*Zoom sincronizado nos dois painéis*

![Comparação de até seis modos de processamento com zoom sincronizado](../image/decostretch_compare.webp)

*Comparação de até seis modos de processamento com zoom sincronizado*

## Instalação

Baixe o instalador na seção Releases do GitHub. Para a versão portátil, extraia o ZIP e execute `decostretch-gui.exe`. [GitHub Releases](https://github.com/ipbatman/DecoStretch/releases)

As configurações são salvas automaticamente. A barra de status mostra a predefinição ativa ou Personalizado. Arquivo → Redefinir configurações restaura os valores padrão.

## Princípio de funcionamento

Em uma foto comum, os canais de cor estão frequentemente correlacionados: uma mudança de iluminação ou matiz provoca alterações semelhantes em vários componentes de cor. A expansão por decorrelação utiliza estatísticas dos pixels para separar essas alterações interligadas e reforçar diferenças difíceis de perceber no original.

1. O programa converte RGB para o espaço de cor de trabalho selecionado.
2. Calcula as médias dos canais e a matriz de covariância ou correlação.
3. Através da análise de componentes principais (PCA), identifica as direções de dispersão máxima e mínima.
4. Ajusta a escala dos componentes de acordo com o desvio-padrão alvo e a supressão de ruído.
5. Mistura o resultado da expansão com os valores originais no espaço de cor de trabalho segundo a intensidade escolhida e reconverte para RGB.

Nos modos de matriz fixa, o programa utiliza coeficientes predefinidos em vez de calcular a PCA.

## Configurações de processamento

| Parâmetro | Finalidade |
|---|---|
| Espaço de cor | Seleciona a representação matemática da cor e o perfil de realce. |
| Intensidade | Determina o grau de mistura do resultado da decorrelação com a imagem anterior à decorrelação. 0% desativa a expansão; 100% aplica-a integralmente. |
| Desvio-padrão alvo | Define a dispersão desejada dos valores das componentes principais no espaço de trabalho. O aumento do valor geralmente aumenta o contraste cromático e o risco de saturação. |
| Supressão de ruído | Limita a amplificação de direções com variância muito pequena, nas quais pode predominar o ruído da câmera ou da compressão. |
| Normalização dos canais | Considera a dispersão relativa dos canais na construção da matriz de correlação. Obrigatória em ASTER. |

A região de interesse limita a amostra estatística. A transformação vale para toda a imagem. Na linha de comando, uma máscara pode restringir ainda mais a amostra.

### Modos de processamento do DecoStretch

CRGB, RGB0 e LABI usam matrizes fixas com escala ajustável. Os nomes das cores ajudam na escolha dos perfis. A identificação de pigmentos exige métodos independentes.
O programa suporta 24 modos, incluindo a expansão dinâmica por decorrelação e matrizes fixas.

| Modo | Características e aplicação |
|---|---|
| **RGB** | O processamento é realizado diretamente no espaço RGB, composto pelos canais vermelho, verde e azul. O modo reforça as diferenças entre canais e é adequado para a análise inicial de fotos, inclusões minerais, heterogeneidades da pedra e vestígios de pigmentos de origem desconhecida. |
| **LAB** | Utiliza o espaço CIE L*a*b*, composto por três componentes: L* luminosidade, a* eixo verde-vermelho e b* eixo azul-amarelo. Separar a luminosidade das características cromáticas permite analisar eficazmente diferenças sutis de cor. LAB é adequado à maioria das fotos de arte rupestre e é o modo predefinido do DecoStretch. |
| **YDS** | Espaço YUV modificado para o reforço geral das diferenças de cor e detecção de pigmentos amarelos fracos. Aplicações: ocre amarelo, imagens rupestres pouco visíveis, vestígios de corantes desbotados e análise inicial de superfícies pétreas. |
| **YBR** | Espaço YUV modificado orientado para revelar tons vermelhos e marrom-avermelhados. Aplicações: ocre vermelho, pigmentos com ferro, vestígios de hematita e desenhos antigos vermelhos. |
| **YBK** | Espaço YUV modificado que realça algumas diferenças entre tons escuros, azuis e amarelos. Aplicações: vestígios de carvão vegetal, pigmentos pretos e azuis, ocre amarelo e desenhos escuros em superfícies heterogêneas. |
| **LDS** | Espaço LAB modificado. Adequado para análise geral de fotos e detecção de tons amarelos fracos. LDS é particularmente útil para desenhos desbotados e pigmentos de cor próxima da rocha circundante. |
| **LRE** | Espaço LAB modificado orientado para reforçar os tons vermelhos. Destina-se ao estudo de ocre vermelho, hematita, desenhos marrom-avermelhados e vestígios mal preservados de pintura antiga. |
| **ASTER** | Baseia-se no método de expansão por decorrelação desenvolvido para o processamento de dados multiespectrais de detecção remota da Terra. O método é descrito no documento NASA/JPL Algorithm Theoretical Basis Document for Decorrelation Stretch, versão 2.2 de 15 de agosto de 1996. |
| **YRE** | Perfil intenso de tons vermelhos baseado em YUV modificado. Destina-se à procura de vestígios vermelhos fracos na pedra; o reforço excessivo pode causar saturação e amplificar o ruído. |
| **YRD** | Perfil de pigmentos vermelhos em YUV modificado. Alternativa a YRE para ocre vermelho, linhas e manchas castanho-avermelhadas; utiliza outros coeficientes de transformação. |
| **LRD** | Perfil de pigmentos vermelhos em LAB modificado. Altera a relação entre luminosidade e componentes cromáticos; útil para comparar vestígios vermelhos com fundos rochosos heterogêneos. |
| **YYE** | Perfil de tons amarelos e marrom-amarelados em YUV modificado. Utilizado para examinar vestígios fracos de ocre amarelo e desenhos amarronzados. |
| **LYE** | Perfil de tons amarelos e marrom-amarelados em LAB modificado. Altera a escala dos componentes cromáticos e a sua relação com a luminosidade, oferecendo uma representação alternativa dos pigmentos amarelos. |
| **YWE** | Perfil de pigmentos brancos e claros em YUV modificado. Ajuda a comparar diferenças de cor sutis entre traços claros e a superfície circundante. |
| **LWE** | Perfil de pigmentos brancos em LAB modificado. Utiliza a relação entre luminosidade e cromaticidade para procurar vestígios claros em pedra heterogênea; útil como complemento de YWE. |
| **YBL** | Perfil de tons pretos e verdes em YUV modificado. Utilizado para examinar linhas escuras, vestígios esverdeados fracos e os seus limites sobre a rocha. |
| **YBG** | Perfil de tons verdes em YUV modificado. Transformação alternativa para detectar diferenças esverdeadas fracos; também pode reforçar depósitos naturais. |
| **LBK** | Perfil de pigmentos pretos e escuros em LAB modificado. Utilizado para comparar vestígios escuros e fundos com diferentes iluminações. |
| **LBL** | Perfil alternativo de pigmentos pretos em LAB modificado. Difere de LBK nos coeficientes que relacionam luminosidade e cromaticidade; útil para análise comparativa de detalhes escuros de baixo contraste. |
| **YUV** | Expansão por decorrelação de uso geral em uma variante do espaço de luminância e componentes de diferença cromática. Adequada ao estudo inicial de matizes desconhecidos e à comparação com RGB e LAB. |
| **LAX** | Variante geral de LAB com escala reduzida dos componentes cromáticos no espaço de trabalho. Permite uma distribuição alternativa do reforço de luz e cor em relação ao LAB normal. |
| **CRGB** | Matriz RGB fixa para tons vermelhos fracos. Utiliza coeficientes predefinidos de mistura dos canais; adequada para comparar pinturas vermelhas desbotadas em diferentes fotos. |
| **RGB0** | Matriz RGB fixa para reforçar tons vermelhos. Alternativa a CRGB com outros coeficientes; útil para comparar a visibilidade de detalhes vermelhos. |
| **LABI** | Matriz fixa especial em LAB orientada para uma representação da cor semelhante à inversão. Utilizada para análise visual complementar e detecção de diferenças entre áreas; não equivale ao negativo RGB convencional. |

Nos modos CRGB, RGB0 e LABI, utiliza-se a escala da matriz fixa (15 por padrão) em vez do desvio alvo; a normalização e a supressão de ruído não se aplicam.

## Realce adaptativo local e processamento de 16 bits

O L-DCS combina transformações locais interpoladas com o resultado global. A janela ocupa de 16 a 2048 pixels da origem (256 por padrão). O peso local inicial é 0,65. O L-DCS aceita 21 perfis adaptativos.

Para PNG/TIFF de 16 bits, Exibir → Profundidade da prévia alterna entre 8 e 16 bits e recalcula a prévia com um indicador de progresso. No modo de 8 bits, os valores são arredondados antes do processamento. Exportações e relatórios preservam a profundidade original. Salve RGB16 como PNG ou TIFF.

As imagens decodificadas ficam na RAM. O processamento global usa uma matriz. As estatísticas locais em CUDA precisam do quadro inteiro na memória de vídeo.

## Correção da imagem

Os parâmetros de correção são aplicados automaticamente quando os valores válidos são alterados.

| Ferramenta | Finalidade |
|---|---|
| Fundo gaussiano | Compensação de variações graduais de iluminação. |
| Filtro passa-banda | Atenuação do fundo de grande escala e de pequenas variações de ruído. |
| Paraboloide deslizante / bola rolante | Estimativa aproximada do fundo irregular através da abertura morfológica. |
| Mundo cinza | Equilíbrio dos canais com base nas suas médias. |
| Ponto branco | Equilíbrio pelos percentis superiores das distribuições dos canais. |
| Equilíbrio manual | Ajuste de temperatura, matiz e intensidade da correção. |
| Contraste automático | Expansão da faixa de luminosidade com corte ajustável dos valores extremos. |
| Inversão | Negativo RGB, inversão da luminosidade LAB ou de canais individuais. |
| Hue Shift | Deslocamento cíclico do matiz de -180° a +180°. |
| Quick Fix | Reforço local do contraste CLAHE na luminosidade LAB seguido de reforço da saturação. |

Sequência: uniformização da iluminação → equilíbrio de cor → contraste automático → inversão → expansão por decorrelação → Quick Fix → deslocamento de matiz. Se as correções estiverem desativadas, o programa executa apenas o modo de expansão escolhido.

## Ferramentas de análise

- **ROI (Region of Interest).** Selecione um retângulo no original para calcular as estatísticas da transformação na área de interesse. O programa aplica a transformação calculada a toda a imagem. Isso é útil quando as rochas circundantes ou áreas heterogêneas influenciam as estatísticas globais.
- **Histogramas RGB.** Mostram a distribuição dos níveis dos canais vermelho, verde e azul no original e no resultado.
- **Estatísticas dos canais.** Permitem comparar médias, desvios-padrão, covariância e correlação.
- **Inspetor de pixels.** Apresenta as coordenadas e os valores RGB na posição do ponteiro nas imagens original e processada.

### Desempenho CUDA no Windows

Em um TIFF de 5472 × 3648, com uma RTX 5070, as medianas do ciclo completo foram 1,410 s (CPU) e 1,125 s (CUDA) para LAB, e 1,636 s e 1,163 s para LAB + L-DCS. O autoteste RGB8/RGB16 concluiu 24 verificações de CPU e 90 comparações CPU/CUDA com diferença máxima zero. [TIFF · Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cerro_Pach%C3%B3n_Petrogplyphs_(2025_05_05_Pachon_Petroglyphs_1-CC).tiff)

| Modo | CPU | CUDA | Aceleração |
|---|---:|---:|---:|
| LAB | 1,410 s | 1,125 s | 1,25× |
| LAB + L-DCS | 1,636 s | 1,163 s | 1,41× |

## Ferramentas de pesquisa

Marque pigmento e fundo com pincel ou borracha. É possível limpar as duas máscaras, desfazer a limpeza e exportá-las em PNG. Salve regiões retangulares nomeadas em JSON e inclua as estatísticas nos relatórios.

A seleção automática avalia 24 perfis globais ou 21 locais para cinco objetivos. Use ↑/↓ e aplique um perfil em resolução total. Compare em 2, 4 ou 6 painéis com zoom sincronizado e exporte uma folha de contatos PNG. RGB Δ e ΔE00 mostram diferenças de cor.

[AUTO_SELECTION.md](AUTO_SELECTION.md) · [COMPARISON.md](COMPARISON.md)

## Histórico de versões

| Versão | Principais alterações |
|---|---|
| 2.5.2 | Salvamento automático, indicação da predefinição ativa e redefinição. |
| 2.5.1 | CUDA para RGB16 e L-DCS e recálculo da prévia em 8/16 bits. |
| 2.5.0 | L-DCS e processamento RGB16 de ponta a ponta. |
| 2.4.1–2.4.7 | Melhorias de interface e usabilidade |
| 2.4.0 | Editor de máscaras, várias regiões de interesse e estatísticas locais. |
| 2.3.5 | Seleção automática de perfis<br>Seleção de região para análise automática, zoom e deslocamento dos resultados<br>Visualização comparativa, folhas de contato e mapas de diferenças<br>Interface compacta<br>Menus Ajuda e Exibir simplificados; rolagem corrigida |
| 2.1.2 | Verificação de versões e segurança da distribuição |
| 2.1.1 | Processamento científico em lote |
| 2.1.0 | Validação comparativa com implementações externas (em andamento) |
| 2.0.0 | Validação científica e testes abrangentes (em andamento) |

## Requisitos técnicos

| Componente | Configuração mínima recomendada | Configuração recomendada |
|---|---|---|
| Sistema operacional | Windows 10 e 11 x64 | Windows 10 e 11 x64 |
| Processador | Intel / AMD, 2 núcleos | 4–8 núcleos ou mais |
| Memória RAM | 8 GB | 16–32 GB ou mais |
| Espaço livre | 1 GB | 5 GB ou mais, SSD |
| Tela | 1280 × 900 | 1920 × 1080 ou superior |

## Limitações do método

A expansão por decorrelação pode amplificar ruído, depósitos naturais, inclusões minerais e artefatos de compressão. Os resultados do processamento, por si sós, não confirmam a composição química, a origem ou a idade do pigmento.

## Validação dos resultados

O DecoStretch 2.0.0 passou por uma validação matemática e técnica interna que inclui 230 verificações automatizadas, testes de 24 modos de processamento, análise de 200 imagens sintéticas e comparação com referências matemáticas independentes. O programa inclui ferramentas para pesquisa reprodutível e futura validação científica independente.

- [Protocolo de validação científica](VALIDATION.md)
- [Resultados das verificações automatizadas](validation-results/DecoStretch-2.0.0-suite.html)

A validação científica independente continua. As verificações técnicas internas não substituem a avaliação dos resultados por especialistas.

## Reprodutibilidade da pesquisa

O DecoStretch permite salvar configurações de processamento em JSON e exportar indicadores estatísticos e resultados de análise em JSON, CSV e HTML. Os hashes SHA-256 permitem verificar a identidade dos pixels RGB decodificados das imagens original e processada ao repetir os cálculos.

## Processamento científico em lote

O lote de pesquisa gera PNG em resolução total com 24 perfis globais e relatórios JSON e HTML. Um par de máscaras permite calcular CNR e SNR. Relatórios individuais também podem usar CSV.

## Verificação do instalador

`DecoStretch-Setup-2.5.2.exe` · A análise de 12 de dezembro de 2026 registrou zero detecções para este instalador.

[VirusTotal · 0/69](https://www.virustotal.com/gui/file/df48edf7209ae9e8b6f3694c7f387833f03b624e47d89d3dcdf46483805df62f/detection) · [SHA-256](../SHA256SUMS.txt) · [SECURITY_REPORT.md](../SECURITY_REPORT.md)

- [Política de segurança](../SECURITY.md)
- [Política de privacidade](../PRIVACY.md)
- [Relatório de verificação de segurança](../SECURITY_REPORT.md)

## Citação, Licenças, Contato e sugestões

Ao utilizar o DecoStretch em trabalhos científicos, indique o autor, nome do programa, versão e configurações de processamento. As informações bibliográficas estão em [CITATION.cff](../CITATION.cff).

Exemplo:
> Starkov, I. (2026). DecoStretch (Version 2.5.2) [Computer software].

As informações sobre bibliotecas de terceiros, fontes das transformações matemáticas e licenças aplicáveis estão em [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

[Licença](../LICENSE.md)

Você pode relatar erros, sugerir novas funcionalidades ou compartilhar resultados de pesquisa na seção Issues do GitHub.

Autor: Ilya Starkov
E-mail: [ipbatman69@gmail.com](mailto:ipbatman69@gmail.com)

## Referências

- Ronald E. Alley, *Algorithm Theoretical Basis Document for Decorrelation Stretch*, version 2.2, NASA/JPL, 1996.
- Jon Harman, [DStretch algorithm description](https://dstretch.com/AlgorithmDescription.html).
- Víctor Méndez, [PyDecorrelation Stretch](https://github.com/arqueomendez/pydecorrelation-stretch), color-space transformation parameters (CC BY-NC 4.0).
- NASA, [ASTER Validation Plan](https://eospso.gsfc.nasa.gov/sites/default/files/atbd/val-ast-full.pdf), princípios metodológicos de validação de algoritmos.
- G. Sharma, W. Wu, E. N. Dalal, [The CIEDE2000 color-difference formula: Implementation notes and supplementary test data](https://www.hajim.rochester.edu/ece/sites/gsharma/ciede2000/).

## ❤️ Apoiar o projeto
Este projeto é gratuito e desenvolvido no tempo livre.

Se ele foi útil para você, pode apoiar seu desenvolvimento futuro:
[❤️ Apoiar no Boosty](https://boosty.to/ipbatman/donate)

Obrigado pelo apoio!
