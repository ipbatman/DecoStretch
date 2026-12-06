# DecoStretch

**Realce por decorrelação para pesquisa de arte rupestre · Windows 11 x64**

Versão 2.3.5 · Ilya Starkov (Старков Илья)

[Русский](README.ru.md) · [English](../README.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português (Portugal)](README.pt-PT.md) · **Português (Brasil)** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [हिन्दी](README.hi.md)

O DecoStretch é um programa gratuito para pesquisa digital de arte rupestre por meio da expansão por decorrelação (Decorrelation Stretch). Destina-se a arqueólogos, restauradores, historiadores locais e pesquisadores do patrimônio cultural. Permite realçar diferenças sutis de cor e revelar vestígios de pigmentos, imagens desbotadas e características de superfícies rochosas.

<img src="../image/DecoStretch.webp" alt="Exemplo de funcionamento do algoritmo ASTER" width="100%">

Abra uma foto ou arraste-a para o painel «Original». Escolha o espaço de cor, ajuste o processamento, compare as imagens e salve uma cópia separada. As cores do resultado ajudam a interpretar a foto.

Funcionalidades:
- 24 modos de processamento.
- Pré-processamento: correção da iluminação (fundo gaussiano, filtro passa-banda, paraboloide deslizante, bola rolante), contraste automático com corte ajustável e equilíbrio de cor (mundo cinza, ponto branco ou temperatura e matiz manuais).
- Processamento adicional: inversão RGB, da luminosidade LAB ou de um canal; deslocamento de matiz (±180°); Quick Fix (contraste local CLAHE e aumento de saturação).
- Painel lateral com seções de configurações, correção e análise; ROI para calcular a decorrelação a partir da área selecionada, histogramas RGB, estatísticas dos canais, matrizes de covariância e correlação, inspetor de pixels.
- Ajustes de intensidade, desvio-padrão alvo, controle de ruído e normalização de canais.
- Comparação sincronizada, zoom pela roda do mouse, deslocamento com o botão esquerdo e ajuste à janela com o direito.
- Prévia rápida e análise em resolução completa, exportação PNG, JPEG e TIFF nas dimensões originais.
- Processamento em blocos de imagens grandes em CPU e CUDA: matriz global única, matrizes intermediárias limitadas e redução automática dos blocos quando falta memória de vídeo.
- Processamento em lote.
- Memory Mapping para o processamento de imagens grandes.
- Exportação de relatórios científicos em HTML, CSV e JSON. Salvamento e restauração de configurações de processamento a partir de JSON.
- Otimização dos cálculos em CPU e aceleração da conversão sRGB (LUT).
- Nove predefinições de processamento para investigar diferentes pigmentos.
- Suporte a TIFF e BigTIFF.
- Interface multilíngue.
- Validação matemática e técnica automatizada.
- Comparação de resultados de processamento em CPU e CUDA.
- Comparação de imagens com referências independentes.
- Métricas quantitativas de qualidade de imagem.
- Avaliação da precisão da anotação de pigmentos.

Para imagens muito grandes, recomenda-se TIFF ou BigTIFF e SSD com espaço livre suficiente. A decodificação de alguns formatos e a exportação JPEG podem exigir memória RAM adicional.

## Instalação

Baixe a versão atual em Releases no GitHub e execute o instalador DecoStretch-Setup-2.3.5.exe.

O programa não requer uma instalação separada de Python. Com uma placa de vídeo NVIDIA compatível, é possível instalar adicionalmente os componentes CUDA.

[Baixar DecoStretch](https://github.com/ipbatman/DecoStretch/releases/latest)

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
| Resolução completa | Analisa e processa a imagem original sem redução para prévia. |

O desvio-padrão alvo não garante o desvio-padrão especificado dos canais RGB finais de oito bits: a regularização, a intensidade, a conversão inversa e o recorte da gama de cores influenciam o resultado.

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

As ferramentas estatísticas analisam a imagem RGB apresentada. Ative a resolução completa para analisar com precisão todos os pixels originais.

## Desempenho e CUDA

O DecoStretch utiliza processamento por blocos em duas passagens. Na primeira, calcula estatísticas globais únicas; na segunda, aplica a matriz resultante em blocos de 262 144 pixels. A matriz única evita descontinuidades nas fronteiras dos blocos.

Com uma placa de vídeo NVIDIA compatível e CuPy, o cálculo na GPU está disponível. Se a memória de vídeo for insuficiente, o programa reduz o tamanho do bloco e, se não puder continuar a calcular com CUDA, passa para CPU. A partir de 40 megapixels, o DecoStretch usa automaticamente Memory Mapping. Armazena dados originais, matrizes intermediárias e resultado em arquivos temporários no disco, reduzindo o consumo de RAM.

## Uso prático

1. Abra a foto original.
2. Comece com LAB ou RGB e compare depois os perfis especializados para o matiz presumido do pigmento.
3. Ajuste a intensidade, o desvio alvo e a supressão de ruído. Se necessário, utilize a correção da iluminação.
4. Compare o resultado com o original.

O zoom sincronizado permite comparar as mesmas áreas. A roda do mouse amplia ou reduz a imagem, arrastar desloca-a e o botão direito repõe a escala para a ajustar à janela.

### Modos de processamento do DecoStretch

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

## Requisitos técnicos

| Componente | Configuração mínima recomendada | Configuração recomendada |
|---|---|---|
| Sistema operacional | Windows 11 x64 | Windows 11 x64 |
| Processador | Intel / AMD, 2 núcleos | 4–8 núcleos ou mais |
| Memória RAM | 8 GB | 16–32 GB ou mais |
| Espaço livre | 1 GB | 5 GB ou mais, SSD |
| Tela | 1280 × 900 | 1920 × 1080 ou superior |
| Placa de vídeo | Opcional | NVIDIA com driver compatível com CUDA 12, recomenda-se pelo menos 4 GB de VRAM. |
| Internet | Para a primeira instalação do CUDA | Para verificar atualizações e instalar CUDA |

## Logs em caso de falhas

| Log | Localização |
|---|---|
| Instalação | `%ProgramData%\DecoStretch\logs\setup-*` |
| Desinstalação | `%ProgramData%\DecoStretch\logs\uninstall-*` |
| Instalação do CUDA | `%ProgramData%\DecoStretch\logs\cuda-install-*.log` |
| Aplicativo | `%LOCALAPPDATA%\DecoStretch\logs\application.log` |

## Validação dos resultados

O DecoStretch 2.0.0 passou por uma validação matemática e técnica interna que inclui 230 verificações automatizadas, testes de 24 modos de processamento, análise de 200 imagens sintéticas e comparação com referências matemáticas independentes. O programa inclui ferramentas para pesquisa reprodutível e futura validação científica independente.

- [Protocolo de validação científica](VALIDATION.md)
- [Resultados das verificações automatizadas](validation-results/DecoStretch-2.0.0-suite.html)

A validação científica independente continua. As verificações técnicas internas não substituem a avaliação dos resultados por especialistas.

## Reprodutibilidade da pesquisa

O DecoStretch permite salvar configurações de processamento em JSON e exportar indicadores estatísticos e resultados de análise em JSON, CSV e HTML. Os hashes SHA-256 permitem verificar a identidade dos pixels RGB decodificados das imagens original e processada ao repetir os cálculos.

## Processamento científico em lote

O DecoStretch permite processar automaticamente um conjunto de fotografias nos 24 modos segundo um protocolo de pesquisa comum. O programa salva os resultados em PNG na resolução completa, calcula métricas quantitativas e gera relatórios comparativos em HTML, CSV e JSON. Quando são fornecidas máscaras das áreas de estudo e do fundo, também calcula CNR e SNR.

## Limitações do método

A expansão por decorrelação pode amplificar ruído, depósitos naturais, inclusões minerais e artefatos de compressão. Os resultados do processamento, por si sós, não confirmam a composição química, a origem ou a idade do pigmento.

## Citação

Ao utilizar o DecoStretch em trabalhos científicos, indique o autor, nome do programa, versão e configurações de processamento. As informações bibliográficas estão em [CITATION.cff](../CITATION.cff).

Exemplo:
> Starkov, I. (2026). DecoStretch (Version 2.3.5) [Computer software].

## Licenças

As informações sobre bibliotecas de terceiros, fontes das transformações matemáticas e licenças aplicáveis estão em [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

[Licença](../LICENSE.md)

## Segurança e privacidade

O DecoStretch processa as fotografias localmente no computador do usuário.

A partir da versão 2.1.2, cada versão inclui somas de verificação SHA-256, uma lista de componentes de software CycloneDX (SBOM) e um relatório do conteúdo da compilação.

- [Política de segurança](../SECURITY.md)
- [Política de privacidade](../PRIVACY.md)
- [Relatório de verificação de segurança](../SECURITY_REPORT.md)
- [Resultados da análise VirusTotal — 2.3.5 · 0/65](https://www.virustotal.com/gui/file/2b0dbb382f83aa38e3f71fc1d120fd5aecf7e9854420b91c2cfce0fc4ee3756e/detection)

## Histórico de alterações

| Versão | Principais alterações |
|---|---|
| 2.0.0 | Validação científica e testes abrangentes (em andamento) |
| 2.1.0 | Validação comparativa com implementações externas (em andamento) |
| 2.1.1 | Processamento científico em lote |
| 2.1.2 | Verificação de versões e segurança da distribuição |
| 2.3.5 | Seleção automática de perfis<br>Seleção de região para análise automática, zoom e deslocamento dos resultados<br>Visualização comparativa, folhas de contato e mapas de diferenças<br>Interface compacta<br>Menus Ajuda e Exibir simplificados; rolagem corrigida |

Compare até seis resultados por página com zoom e deslocamento sincronizados. Exporte folhas de contato e mapas de ΔE00 ou de diferenças absolutas RGB. [Instruções](COMPARISON.md).

## Seleção automática de perfis

Os 24 perfis são classificados em uma prévia conforme o objetivo de pesquisa. Os cinco primeiros são destacados. Máscaras opcionais permitem avaliar CNR. O perfil escolhido pode ser aplicado em resolução completa e a classificação exportada. A avaliação heurística exige verificação visual.

- [Seleção automática de perfis](AUTO_SELECTION.md)

## Contato e sugestões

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
