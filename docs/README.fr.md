# DecoStretch

**Étirement par décorrélation pour l’étude de l’art rupestre · Windows 11 x64**

Version 2.3.5 · Ilya Starkov (Старков Илья)

[Русский](README.ru.md) · [English](../README.md) · [Español](README.es.md) · [Deutsch](README.de.md) · **Français** · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [हिन्दी](README.hi.md)

DecoStretch est un logiciel gratuit pour l’étude numérique de l’art rupestre par étirement par décorrélation (Decorrelation Stretch). Il s’adresse aux archéologues, restaurateurs, historiens locaux et chercheurs du patrimoine culturel. Il permet de rehausser les faibles différences chromatiques et de révéler les traces de pigments, les images délavées et les particularités des surfaces rocheuses.

<img src="../image/DecoStretch.webp" alt="Exemple de fonctionnement de l’algorithme ASTER" width="100%">

Ouvrez une photographie ou déposez-la dans le panneau « Original ». Choisissez l’espace colorimétrique, réglez le traitement, comparez les images et enregistrez une copie séparée. Les couleurs du résultat aident à interpréter la photographie.

Fonctionnalités:
- 24 modes de traitement.
- Prétraitement : uniformisation de l’éclairage (fond gaussien, filtre passe-bande, paraboloïde glissant, boule roulante), contraste automatique avec écrêtage réglable et balance des couleurs (monde gris, point blanc ou température et teinte manuelles).
- Traitement supplémentaire : inversion RGB, de clarté LAB ou d’un canal ; décalage de teinte (±180°) ; Quick Fix (contraste local CLAHE et saturation renforcée).
- Panneau latéral avec sections de réglages, correction et analyse ; ROI pour calculer la décorrélation à partir de la zone sélectionnée, histogrammes RGB, statistiques des canaux, matrices de covariance et de corrélation, inspecteur de pixels.
- Intensité, écart type cible, réduction du bruit et normalisation des canaux réglables.
- Comparaison synchronisée, zoom à la molette, déplacement avec le bouton gauche et ajustement à la fenêtre avec le bouton droit.
- Aperçu rapide et analyse en pleine résolution, export PNG, JPEG et TIFF aux dimensions originales.
- Traitement par blocs des grandes images sur CPU et CUDA : matrice globale unique, tableaux intermédiaires limités et réduction automatique des blocs si la mémoire vidéo manque.
- Traitement par lots.
- Memory Mapping pour le traitement des grandes images.
- Export de rapports scientifiques en HTML, CSV et JSON. Enregistrement et restauration des paramètres de traitement depuis JSON.
- Optimisation des calculs sur CPU et accélération de la conversion sRGB (LUT).
- Neuf préréglages de traitement pour étudier différents pigments.
- Prise en charge de TIFF et BigTIFF.
- Interface multilingue.
- Validation mathématique et technique automatisée.
- Comparaison des résultats de traitement CPU et CUDA.
- Comparaison des images avec des références indépendantes.
- Métriques quantitatives de qualité d’image.
- Évaluation de la précision des annotations de pigments.

Pour les très grandes images, TIFF ou BigTIFF et un SSD ayant suffisamment d’espace libre sont recommandés. Le décodage de certains formats et l’export JPEG peuvent nécessiter davantage de mémoire vive.

## Installation

Téléchargez la version actuelle dans Releases sur GitHub et lancez l’installateur DecoStretch-Setup-2.3.5.exe.

Le logiciel ne nécessite pas d’installation séparée de Python. Avec une carte graphique NVIDIA compatible, vous pouvez installer en option les composants CUDA.

[Télécharger DecoStretch](https://github.com/ipbatman/DecoStretch/releases/latest)

## Principe de fonctionnement

Dans une photographie ordinaire, les canaux de couleur sont souvent corrélés : une variation d’éclairage ou de teinte provoque des changements similaires dans plusieurs composantes. L’étirement par décorrélation utilise les statistiques des pixels pour séparer ces changements liés et amplifier les différences difficiles à percevoir sur l’original.

1. Le programme convertit le RGB dans l’espace colorimétrique de travail choisi.
2. Il calcule les moyennes des canaux et la matrice de covariance ou de corrélation.
3. Par analyse en composantes principales (ACP/PCA), il détermine les directions de dispersion maximale et minimale.
4. Il met les composantes à l’échelle en tenant compte de l’écart type cible et de la réduction du bruit.
5. Il mélange le résultat de l’étirement avec les valeurs originales de l’espace de travail selon l’intensité choisie, puis reconvertit en RGB.

Pour les modes à matrices fixes, le programme utilise des coefficients prédéfinis au lieu de calculer l’ACP.

## Réglages du traitement

| Paramètre | Fonction |
|---|---|
| Espace colorimétrique | Sélectionne la représentation mathématique de la couleur et le profil de rehaussement. |
| Intensité | Détermine la proportion du résultat de décorrélation mélangée à l’image avant décorrélation. 0% désactive l’étirement ; 100% l’applique intégralement. |
| Écart type cible | Définit la dispersion souhaitée des valeurs des composantes principales dans l’espace de travail. L’augmenter accroît généralement le contraste chromatique et le risque de saturation. |
| Réduction du bruit | Limite l’amplification des directions à très faible variance, où le bruit de l’appareil ou de la compression peut prédominer. |
| Normalisation des canaux | Prend en compte la dispersion relative des canaux lors de la construction de la matrice de corrélation. Obligatoire dans ASTER. |
| Pleine résolution | Analyse et traite l’image originale sans la réduire pour l’aperçu. |

L’écart-type cible ne garantit pas l’écart-type spécifié des canaux RGB finaux sur huit bits : la régularisation, l’intensité, la conversion inverse et l’écrêtage du gamut influencent le résultat.

## Correction de l’image

Les paramètres de correction s’appliquent automatiquement lorsque les valeurs valides changent.

| Outil | Fonction |
|---|---|
| Fond gaussien | Compensation des variations progressives d’éclairage. |
| Filtre passe-bande | Atténuation du fond à grande échelle et des fines variations de bruit. |
| Paraboloïde glissant / boule roulante | Estimation approximative du fond irrégulier par ouverture morphologique. |
| Monde gris | Équilibrage des canaux à partir de leurs moyennes. |
| Point blanc | Équilibrage selon les percentiles supérieurs des distributions des canaux. |
| Balance manuelle | Réglage de la température, de la teinte et de la force de correction. |
| Contraste automatique | Extension de la plage de luminosité avec écrêtage réglable des valeurs extrêmes. |
| Inversion | Négatif RGB, inversion de la clarté LAB ou de canaux individuels. |
| Hue Shift | Décalage cyclique de teinte de -180° à +180°. |
| Quick Fix | Rehaussement local du contraste CLAHE sur la clarté LAB, suivi d’une augmentation de saturation. |

Séquence : uniformisation de l’éclairage → balance des couleurs → contraste automatique → inversion → étirement par décorrélation → Quick Fix → décalage de teinte. Si les corrections sont désactivées, le programme exécute uniquement le mode d’étirement choisi.

## Outils d’analyse

- **ROI (Region of Interest).** Sélectionnez un rectangle sur l’original pour calculer les statistiques de transformation dans la région d’intérêt. Le programme applique la transformation calculée à toute l’image. C’est utile lorsque les roches environnantes ou les zones hétérogènes influencent les statistiques globales.
- **Histogrammes RGB.** Montrent la distribution des niveaux des canaux rouge, vert et bleu de l’original et du résultat.
- **Statistiques des canaux.** Permettent de comparer moyennes, écarts types, covariance et corrélation.
- **Inspecteur de pixels.** Affiche les coordonnées et les valeurs RGB sous le pointeur dans les images originale et traitée.

Les outils statistiques analysent l’image RGB affichée. Activez la pleine résolution pour analyser précisément tous les pixels originaux.

## Performances et CUDA

DecoStretch utilise un traitement par blocs en deux passages. Au premier, le programme calcule des statistiques globales uniques ; au second, il applique la matrice obtenue par blocs de 262 144 pixels. La matrice unique évite les raccords visibles entre blocs.

Avec une carte NVIDIA compatible et CuPy, le calcul sur GPU est disponible. Si la mémoire vidéo manque, le programme réduit la taille des blocs et, si le calcul CUDA ne peut continuer, bascule sur CPU. À partir de 40 mégapixels, DecoStretch utilise automatiquement Memory Mapping. Les données originales, tableaux intermédiaires et résultat sont placés dans des fichiers temporaires sur disque, réduisant la consommation de mémoire vive.

## Utilisation pratique

1. Ouvrez la photographie originale.
2. Commencez par LAB ou RGB, puis comparez les profils spécialisés pour la teinte de pigment supposée.
3. Ajustez l’intensité, l’écart cible et la réduction du bruit. Si nécessaire, utilisez la correction de l’éclairage.
4. Comparez le résultat à l’original.

Le zoom synchronisé permet de comparer les mêmes zones. La molette agrandit ou réduit l’image, le glissement la déplace et le bouton droit rétablit l’échelle adaptée à la fenêtre.

### Modes de traitement de DecoStretch

Le programme prend en charge 24 modes, dont l’étirement dynamique par décorrélation et les matrices fixes.

| Mode | Caractéristiques et applications |
|---|---|
| **RGB** | Le traitement s’effectue directement dans l’espace RGB, composé des canaux rouge, vert et bleu. Ce mode amplifie les différences entre canaux et convient à l’analyse initiale de photographies, d’inclusions minérales, d’irrégularités de la pierre et de traces de pigments d’origine inconnue. |
| **LAB** | Utilise l’espace CIE L*a*b*, composé de trois éléments : L* clarté, a* axe vert-rouge et b* axe bleu-jaune. La séparation de la clarté et des caractéristiques chromatiques permet d’analyser efficacement les faibles différences de couleur. LAB convient à la plupart des photographies d’art rupestre et constitue le mode par défaut de DecoStretch. |
| **YDS** | Espace YUV modifié destiné au rehaussement général des différences chromatiques et à la détection des pigments jaunes discrets. Applications : ocre jaune, images rupestres peu visibles, traces de colorants délavés et analyse initiale des surfaces rocheuses. |
| **YBR** | Espace YUV modifié orienté vers la révélation des tons rouges et brun-rouge. Applications : ocre rouge, pigments ferrugineux, traces d’hématite et dessins anciens rouges. |
| **YBK** | Espace YUV modifié qui souligne certaines différences entre tons foncés, bleus et jaunes. Applications : traces de charbon de bois, pigments noirs et bleus, ocre jaune et dessins foncés sur des surfaces hétérogènes. |
| **LDS** | Espace LAB modifié. Convient à l’analyse générale des photographies et à la détection de tons jaunes discrets. Particulièrement utile pour les dessins délavés et pigments dont la couleur est proche de la roche environnante. |
| **LRE** | Espace LAB modifié destiné au rehaussement des rouges. Convient à l’étude de l’ocre rouge, de l’hématite, des dessins brun-rouge et des traces mal conservées de peintures anciennes. |
| **ASTER** | Basé sur la méthode d’étirement par décorrélation développée pour les données multispectrales de télédétection terrestre. La méthode est décrite dans le document NASA/JPL Algorithm Theoretical Basis Document for Decorrelation Stretch, version 2.2 du 15 août 1996. |
| **YRE** | Profil intense des rouges basé sur YUV modifié. Destiné à rechercher des traces rouges discrètes sur la pierre ; un rehaussement excessif peut provoquer saturation et amplification du bruit. |
| **YRD** | Profil des pigments rouges en YUV modifié. Alternative à YRE pour l’ocre rouge, les lignes et taches brun-rouge ; utilise d’autres coefficients de transformation. |
| **LRD** | Profil des pigments rouges en LAB modifié. Modifie le rapport entre clarté et composantes chromatiques ; utile pour comparer des traces rouges à un fond rocheux hétérogène. |
| **YYE** | Profil des tons jaunes et jaune-brun en YUV modifié. Sert à examiner les traces discrètes d’ocre jaune et les dessins brunâtres. |
| **LYE** | Profil des tons jaunes et jaune-brun en LAB modifié. Modifie l’échelle des composantes chromatiques et leur rapport à la clarté, offrant une représentation alternative des pigments jaunes. |
| **YWE** | Profil des pigments blancs et clairs en YUV modifié. Aide à comparer les faibles différences chromatiques entre les traits clairs et la surface environnante. |
| **LWE** | Profil des pigments blancs en LAB modifié. Utilise le rapport entre clarté et chromaticité pour rechercher des traces claires sur une pierre hétérogène ; complète YWE. |
| **YBL** | Profil des tons noirs et verts en YUV modifié. Sert à examiner les lignes sombres, les traces verdâtres discrètes et leurs limites sur la roche. |
| **YBG** | Profil des tons verts en YUV modifié. Transformation alternative pour rechercher de faibles différences verdâtres ; peut également renforcer les dépôts naturels. |
| **LBK** | Profil des pigments noirs et foncés en LAB modifié. Sert à comparer les traces sombres et les fonds soumis à différents éclairages. |
| **LBL** | Profil alternatif de pigments noirs en LAB modifié. Diffère de LBK par les coefficients reliant clarté et chromaticité ; utile à l’analyse comparative des détails foncés peu contrastés. |
| **YUV** | Étirement général par décorrélation dans une variante de l’espace de luminance et des composantes de différence chromatique. Convient à l’examen initial des teintes inconnues et à la comparaison avec RGB et LAB. |
| **LAX** | Variante générale de LAB avec une échelle réduite des composantes chromatiques dans l’espace de travail. Permet une répartition différente du rehaussement de lumière et de couleur par rapport à LAB ordinaire. |
| **CRGB** | Matrice RGB fixe pour les rouges discrets. Utilise des coefficients prédéfinis de mélange des canaux ; convient à la comparaison de peintures rouges délavées sur différentes photographies. |
| **RGB0** | Matrice RGB fixe pour rehausser les tons rouges. Alternative à CRGB avec d’autres coefficients ; utile pour comparer la visibilité des détails rouges. |
| **LABI** | Matrice fixe spéciale en LAB visant une représentation des couleurs similaire à une inversion. Sert à l’analyse visuelle complémentaire et à la détection des différences entre zones ; ne correspond pas à un négatif RGB classique. |

CRGB, RGB0 et LABI utilisent l’échelle de la matrice fixe (15 par défaut) au lieu de l’écart cible ; normalisation et réduction du bruit ne s’appliquent pas.

## Configuration requise

| Composant | Configuration minimale recommandée | Configuration recommandée |
|---|---|---|
| Système d’exploitation | Windows 11 x64 | Windows 11 x64 |
| Processeur | Intel / AMD, 2 cœurs | 4–8 cœurs ou plus |
| Mémoire vive | 8 Go | 16–32 Go ou plus |
| Espace libre | 1 Go | 5 Go ou plus, SSD |
| Écran | 1280 × 900 | 1920 × 1080 ou supérieur |
| Carte graphique | Facultative | NVIDIA avec pilote compatible CUDA 12, au moins 4 Go de VRAM recommandés. |
| Internet | Pour la première installation de CUDA | Pour rechercher les mises à jour et installer CUDA |

## Journaux en cas de panne

| Journal | Emplacement |
|---|---|
| Installation | `%ProgramData%\DecoStretch\logs\setup-*` |
| Désinstallation | `%ProgramData%\DecoStretch\logs\uninstall-*` |
| Installation de CUDA | `%ProgramData%\DecoStretch\logs\cuda-install-*.log` |
| Application | `%LOCALAPPDATA%\DecoStretch\logs\application.log` |

## Validation des résultats

DecoStretch 2.0.0 a passé une validation mathématique et technique interne comprenant 230 vérifications automatisées, des tests de 24 modes de traitement, l’analyse de 200 images synthétiques et la comparaison avec des références mathématiques indépendantes. Le programme propose des outils pour la recherche reproductible et une validation scientifique indépendante ultérieure.

- [Protocole de validation scientifique](VALIDATION.md)
- [Résultats des vérifications automatisées](validation-results/DecoStretch-2.0.0-suite.html)

La validation scientifique indépendante se poursuit. Les vérifications techniques internes ne remplacent pas l’évaluation des résultats par des spécialistes.

## Reproductibilité des recherches

DecoStretch enregistre les paramètres de traitement en JSON et exporte les indicateurs statistiques et les résultats d’analyse en JSON, CSV et HTML. Les empreintes SHA-256 permettent de vérifier l’identité des pixels RGB décodés de l’original et du résultat lors de nouveaux calculs.

## Traitement scientifique par lot

DecoStretch permet de traiter automatiquement un ensemble de photographies dans les 24 modes selon un protocole de recherche commun. Le programme enregistre les résultats en PNG à pleine résolution, calcule des métriques quantitatives et génère des rapports comparatifs en HTML, CSV et JSON. Lorsque des masques des zones étudiées et du fond sont fournis, il calcule également le CNR et le SNR.

## Limites de la méthode

L’étirement par décorrélation peut amplifier le bruit, les dépôts naturels, les inclusions minérales et les artefacts de compression. Les résultats du traitement seuls ne confirment ni la composition chimique, ni l’origine, ni l’âge d’un pigment.

## Citation

Lorsque vous utilisez DecoStretch dans des travaux scientifiques, indiquez l’auteur, le nom du logiciel, sa version et les paramètres de traitement. Les informations bibliographiques figurent dans [CITATION.cff](../CITATION.cff).

Exemple :
> Starkov, I. (2026). DecoStretch (Version 2.3.5) [Computer software].

## Licences

Les informations sur les bibliothèques tierces, les sources des transformations mathématiques et les licences applicables figurent dans [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

[Licence](../LICENSE.md)

## Sécurité et confidentialité

DecoStretch traite les photographies localement sur l’ordinateur de l’utilisateur.

À partir de la version 2.1.2, chaque version est accompagnée de sommes de contrôle SHA-256, d’une nomenclature des composants logiciels CycloneDX (SBOM) et d’un rapport sur le contenu de la compilation.

- [Politique de sécurité](../SECURITY.md)
- [Politique de confidentialité](../PRIVACY.md)
- [Rapport de vérification de la sécurité](../SECURITY_REPORT.md)
- [Résultats de l’analyse VirusTotal — 2.3.5 · 0/65](https://www.virustotal.com/gui/file/2b0dbb382f83aa38e3f71fc1d120fd5aecf7e9854420b91c2cfce0fc4ee3756e/detection)

## Historique des modifications

| Version | Principales modifications |
|---|---|
| 2.0.0 | Validation scientifique et tests complets (en cours) |
| 2.1.0 | Validation comparative avec des implémentations externes (en cours) |
| 2.1.1 | Traitement scientifique par lot |
| 2.1.2 | Vérification des versions et sécurité de la distribution |
| 2.3.5 | Sélection automatique des profils<br>Sélection de région pour l’analyse automatique, zoom et déplacement des résultats<br>Vue comparative, planches-contact et cartes des différences<br>Interface compacte<br>Menus Aide et Affichage simplifiés ; défilement corrigé |

Comparez jusqu’à six résultats par page avec zoom et déplacement synchronisés. Exportez des planches-contact et des cartes de ΔE00 ou de différences absolues RGB. [Instructions](COMPARISON.md).

## Sélection automatique des profils

Les 24 profils sont classés sur un aperçu selon l’objectif de recherche. Les cinq premiers sont mis en évidence. Des masques facultatifs permettent d’évaluer le CNR. Le profil choisi peut être appliqué en pleine résolution et le classement exporté. Le score heuristique exige une vérification visuelle.

- [Sélection automatique des profils](AUTO_SELECTION.md)

## Retours et contact

Signalez une erreur, proposez une fonctionnalité ou partagez des résultats de recherche dans la section Issues sur GitHub.

Auteur : Ilya Starkov
Courriel : [ipbatman69@gmail.com](mailto:ipbatman69@gmail.com)

## Références

- Ronald E. Alley, *Algorithm Theoretical Basis Document for Decorrelation Stretch*, version 2.2, NASA/JPL, 1996.
- Jon Harman, [DStretch algorithm description](https://dstretch.com/AlgorithmDescription.html).
- Víctor Méndez, [PyDecorrelation Stretch](https://github.com/arqueomendez/pydecorrelation-stretch), color-space transformation parameters (CC BY-NC 4.0).
- NASA, [ASTER Validation Plan](https://eospso.gsfc.nasa.gov/sites/default/files/atbd/val-ast-full.pdf), principes méthodologiques de validation des algorithmes.
- G. Sharma, W. Wu, E. N. Dalal, [The CIEDE2000 color-difference formula: Implementation notes and supplementary test data](https://www.hajim.rochester.edu/ece/sites/gsharma/ciede2000/).

## ❤️ Soutenir le projet
Ce projet est gratuit et développé sur le temps libre.

S’il vous a été utile, vous pouvez soutenir son développement :
[❤️ Soutenir sur Boosty](https://boosty.to/ipbatman/donate)

Merci pour votre soutien !
