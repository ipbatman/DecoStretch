# DecoStretch 2.5.2

**Étirement par décorrélation pour l’étude de l’art rupestre · Windows 10 et 11 x64**

Version 2.5.2 · Ilya Starkov (Старков Илья)

[Русский](README.ru.md) · [English](../README.md) · [Español](README.es.md) · [Deutsch](README.de.md) · **Français** · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [हिन्दी](README.hi.md)

DecoStretch est un logiciel gratuit pour l’étude numérique de l’art rupestre par étirement par décorrélation (Decorrelation Stretch). Il s’adresse aux archéologues, restaurateurs, historiens locaux et chercheurs du patrimoine culturel. Il permet de rehausser les faibles différences chromatiques et de révéler les traces de pigments, les images délavées et les particularités des surfaces rocheuses.

L’interface, la ligne de commande et le moteur sont écrits en Rust. CUDA requiert un pilote NVIDIA compatible.

![Fenêtre de travail de DecoStretch](../image/decostretch_work_window.webp)

*Fenêtre de travail de DecoStretch*

Ouvrez une photographie ou déposez-la dans le panneau « Original ». Choisissez l’espace colorimétrique, réglez le traitement, comparez les images et enregistrez une copie séparée. Les couleurs du résultat aident à interpréter la photographie.

Fonctionnalités:

- 24 modes de traitement.
- Prétraitement : uniformisation de l’éclairage (fond gaussien, filtre passe-bande, paraboloïde glissant, boule roulante), contraste automatique avec écrêtage réglable et balance des couleurs (monde gris, point blanc ou température et teinte manuelles).
- Traitement supplémentaire : inversion RGB, de clarté LAB ou d’un canal ; décalage de teinte (±180°) ; Quick Fix (contraste local CLAHE et saturation renforcée).
- Panneau latéral avec sections de réglages, correction et analyse ; ROI pour calculer la décorrélation à partir de la zone sélectionnée, histogrammes RGB, statistiques des canaux, matrices de covariance et de corrélation, inspecteur de pixels.
- Intensité, écart type cible, réduction du bruit et normalisation des canaux réglables.
- Comparaison synchronisée, zoom à la molette, déplacement avec le bouton gauche et ajustement à la fenêtre avec le bouton droit.
- Traitement par lots.
- Export de rapports scientifiques en HTML, CSV et JSON. Enregistrement et restauration des paramètres de traitement depuis JSON.
- Optimisation des calculs sur CPU et accélération de la conversion sRGB (LUT).
- Neuf préréglages de traitement pour étudier différents pigments.
- Interface multilingue.
- Validation mathématique et technique automatisée.
- Comparaison des résultats de traitement CPU et CUDA.
- Comparaison des images avec des références indépendantes.
- Métriques quantitatives de qualité d’image.
- Évaluation de la précision des annotations de pigments.

![Sélection automatique des profils dans DecoStretch](../image/decostretch_automatic.webp)

*Sélection automatique des profils dans DecoStretch*

![Zoom synchronisé dans les deux panneaux](../image/decostretch_zoom.webp)

*Zoom synchronisé dans les deux panneaux*

![Comparaison de six modes de traitement au maximum avec zoom synchronisé](../image/decostretch_compare.webp)

*Comparaison de six modes de traitement au maximum avec zoom synchronisé*

## Installation

Téléchargez le programme d’installation depuis GitHub Releases. Pour la version portable, décompressez le ZIP et lancez `decostretch-gui.exe`. [GitHub Releases](https://github.com/ipbatman/DecoStretch/releases)

Les réglages sont enregistrés automatiquement. La barre d’état indique le préréglage actif ou Personnalisé. Fichier → Réinitialiser les réglages rétablit les valeurs par défaut.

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

La région d’intérêt limite l’échantillon statistique. La transformation s’applique à l’image entière. En ligne de commande, un masque peut restreindre l’échantillon.

### Modes de traitement de DecoStretch

CRGB, RGB0 et LABI utilisent des matrices fixes dont l’échelle remplace l’écart type cible. Les noms de teinte orientent le choix des profils. L’identification du pigment nécessite des méthodes indépendantes.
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

## Étirement adaptatif local et traitement 16 bits

L-DCS combine les transformations locales interpolées avec le résultat global. La fenêtre couvre de 16 à 2048 pixels source (256 par défaut), avec un poids local initial de 0,65. L-DCS prend en charge 21 profils adaptatifs.

Pour les PNG/TIFF 16 bits, Affichage → Profondeur de l’aperçu permet de choisir 8 ou 16 bits et recalcule l’aperçu avec un indicateur de progression. En 8 bits, les valeurs d’entrée sont arrondies avant traitement. L’export et les rapports conservent la profondeur source. Enregistrez le RGB16 en PNG ou TIFF.

Les images décodées restent en RAM. Le traitement global utilise une matrice. Les statistiques locales CUDA nécessitent l’image source entière en mémoire vidéo.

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

### Mesures CUDA sous Windows

Pour un TIFF de 5472 × 3648 et une RTX 5070, les durées médianes complètes sont de 1,410 s (CPU) et 1,125 s (CUDA) pour LAB, et de 1,636 s et 1,163 s pour LAB + L-DCS. L’autotest RGB8/RGB16 a validé 24 contrôles CPU et 90 comparaisons CPU/CUDA, avec un écart maximal nul. [TIFF · Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cerro_Pach%C3%B3n_Petrogplyphs_(2025_05_05_Pachon_Petroglyphs_1-CC).tiff)

| Mode | CPU | CUDA | Accélération |
|---|---:|---:|---:|
| LAB | 1,410 s | 1,125 s | 1,25× |
| LAB + L-DCS | 1,636 s | 1,163 s | 1,41× |

## Outils de recherche

Marquez le pigment et le fond au pinceau ou à la gomme. Vous pouvez effacer les deux masques, annuler cet effacement et exporter les masques en PNG. Enregistrez les régions rectangulaires nommées en JSON et incluez leurs statistiques dans les rapports.

La sélection automatique évalue 24 profils globaux ou 21 profils locaux pour cinq objectifs. Parcourez-les avec ↑/↓ et appliquez un profil en pleine résolution. Comparez dans 2, 4 ou 6 panneaux au zoom synchronisé et exportez une planche-contact PNG. RGB Δ et ΔE00 affichent les différences de couleur.

[AUTO_SELECTION.md](AUTO_SELECTION.md) · [COMPARISON.md](COMPARISON.md)

## Historique des versions

| Version | Principales modifications |
|---|---|
| 2.5.2 | Enregistrement automatique, préréglage actif et réinitialisation. |
| 2.5.1 | CUDA pour RGB16 et L-DCS, et recalcul de l’aperçu en 8 ou 16 bits. |
| 2.5.0 | L-DCS et traitement RGB16 de bout en bout. |
| 2.4.1–2.4.7 | Améliorations de l’interface et de son utilisation |
| 2.4.0 | Éditeur de masques, plusieurs régions d’intérêt et statistiques locales. |
| 2.3.5 | Sélection automatique des profils<br>Sélection de région pour l’analyse automatique, zoom et déplacement des résultats<br>Vue comparative, planches-contact et cartes des différences<br>Interface compacte<br>Menus Aide et Affichage simplifiés ; défilement corrigé |
| 2.1.2 | Vérification des versions et sécurité de la distribution |
| 2.1.1 | Traitement scientifique par lot |
| 2.1.0 | Validation comparative avec des implémentations externes (en cours) |
| 2.0.0 | Validation scientifique et tests complets (en cours) |

## Configuration requise

| Composant | Configuration minimale recommandée | Configuration recommandée |
|---|---|---|
| Système d’exploitation | Windows 10 et 11 x64 | Windows 10 et 11 x64 |
| Processeur | Intel / AMD, 2 cœurs | 4–8 cœurs ou plus |
| Mémoire vive | 8 Go | 16–32 Go ou plus |
| Espace libre | 1 Go | 5 Go ou plus, SSD |
| Écran | 1280 × 900 | 1920 × 1080 ou supérieur |

## Limites de la méthode

L’étirement par décorrélation peut amplifier le bruit, les dépôts naturels, les inclusions minérales et les artefacts de compression. Les résultats du traitement seuls ne confirment ni la composition chimique, ni l’origine, ni l’âge d’un pigment.

## Validation des résultats

DecoStretch 2.0.0 a passé une validation mathématique et technique interne comprenant 230 vérifications automatisées, des tests de 24 modes de traitement, l’analyse de 200 images synthétiques et la comparaison avec des références mathématiques indépendantes. Le programme propose des outils pour la recherche reproductible et une validation scientifique indépendante ultérieure.

- [Protocole de validation scientifique](VALIDATION.md)
- [Résultats des vérifications automatisées](validation-results/DecoStretch-2.0.0-suite.html)

La validation scientifique indépendante se poursuit. Les vérifications techniques internes ne remplacent pas l’évaluation des résultats par des spécialistes.

## Reproductibilité des recherches

DecoStretch enregistre les paramètres de traitement en JSON et exporte les indicateurs statistiques et les résultats d’analyse en JSON, CSV et HTML. Les empreintes SHA-256 permettent de vérifier l’identité des pixels RGB décodés de l’original et du résultat lors de nouveaux calculs.

## Traitement scientifique par lot

Le traitement par lot de recherche produit des PNG en pleine résolution avec 24 profils globaux et des rapports JSON et HTML. Une paire de masques permet le calcul du CNR et du SNR. Les rapports individuels peuvent aussi être exportés en CSV.

## Vérification du programme d’installation

`DecoStretch-Setup-2.5.2.exe` · L’analyse du 12 décembre 2026 ne signale aucune détection pour ce fichier.

[VirusTotal · 0/69](https://www.virustotal.com/gui/file/df48edf7209ae9e8b6f3694c7f387833f03b624e47d89d3dcdf46483805df62f/detection) · [SHA-256](../SHA256SUMS.txt) · [SECURITY_REPORT.md](../SECURITY_REPORT.md)

- [Politique de sécurité](../SECURITY.md)
- [Politique de confidentialité](../PRIVACY.md)
- [Rapport de vérification de la sécurité](../SECURITY_REPORT.md)

## Citation, Licences, Retours et contact

Lorsque vous utilisez DecoStretch dans des travaux scientifiques, indiquez l’auteur, le nom du logiciel, sa version et les paramètres de traitement. Les informations bibliographiques figurent dans [CITATION.cff](../CITATION.cff).

Exemple :
> Starkov, I. (2026). DecoStretch (Version 2.5.2) [Computer software].

Les informations sur les bibliothèques tierces, les sources des transformations mathématiques et les licences applicables figurent dans [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

[Licence](../LICENSE.md)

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
