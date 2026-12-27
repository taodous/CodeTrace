# Positionnement, objectif et solution proposée

Statut : **proposition du 2026-12-27, à valider avec les encadrants**. Rien n'est implémenté.
Une fois validée : consigner les choix dans `notes/decisions.md`, puis les reprendre dans le rapport V3.

## 1. En bref

**Problème.** Un modèle préfère presque toujours un code naturel à sa version renommée ou réordonnée,
même s'il n'a jamais vu ce code. L'écart authentique / perturbé mélange donc deux effets :
l'*appartenance* (le modèle a vu l'extrait) et la *naturalité* (la perturbation rend le code étrange).

**Question précise.** Une fois la naturalité corrigée, l'écart authentique / perturbé contient-il encore
un signal d'appartenance, pour quelles perturbations, et à partir de quel degré d'exposition
(nombre de répétitions, nombre de fonctions d'un même dépôt) ?

**Objectif.** Construire et évaluer, sur des fonctions Python et des modèles ouverts aux données
d'entraînement connues, un score qui isole la part d'appartenance ; puis dire dans quelles conditions
il permet de décider, à 1 % et 5 % de faux positifs, et dans quelles conditions il faut s'abstenir.

**Livrables.** (1) un protocole et un jeu de données à labels sûrs ; (2) le score corrigé ;
(3) une carte de détectabilité ; (4) un outil qui répond « indices d'exposition », « indécis » ou
« pas d'indice », avec le taux d'erreur associé.

## 2. Où se place CodeTrace

Les perturbations de code ont déjà servi à quatre choses différentes :

| Travail | Rôle de la perturbation | Ce qui manque pour notre question |
|---|---|---|
| Maity et al. 2026 (encadrants) | fabriquer les **non-membres** | on ne sait pas si l'AUC mesure l'appartenance ou « naturel contre transformé » |
| CodeSnitch, Li et al. 2025 | **voisins** (CodeT5+) et test de robustesse par mutation | Neighbor ne bat pas la perte (AUC 0.574 contre 0.612, Tab. I) ; biais temporel ; pas de baseline aveugle |
| AST-PAC, Koohestani et al. 2026 | **voisins** syntaxiquement valides | exploratoire, Java, sans IC ; amplitude et type de perturbation confondus |
| AdvPrompt-MIA, Jiang et al. 2025 | perturber le **préfixe**, observer la complétion | modèles affinés, classifieur entraîné sur des membres connus |
| Yang et al. 2026 | transformer les **données d'entraînement** (évasion) | ce n'est pas un détecteur |
| **CodeTrace** | **instrument de mesure contrôlé** : type et amplitude fixés, effet de naturalité estimé puis retiré | |

Trois points à ne pas survendre :

- **Comparer authentique et perturbé sur du code n'est pas nouveau.** Neighbor (CodeSnitch, jusqu'à 33B)
  et AST-PAC le font déjà. La phrase du rapport V2 (section 2, positionnement), « aucun travail n'évalue
  la comparaison [...] sur de grands LLM généralistes », reste défendable à la lettre mais c'est un
  argument faible : à remplacer en V3.
- **Corriger cet écart par un modèle de référence n'est pas nouveau non plus.** SPV-MIA (Fu et al.,
  arXiv 2311.06062, NeurIPS 2024) soustrait déjà la variation mesurée sur un modèle de référence, pour
  du texte et des modèles affinés. Lecture partielle seulement : **fiche à faire en priorité**.
- **Ce que nous n'avons pas trouvé** (37 fiches et deux recherches web, donc pas une preuve d'absence) :
  cette correction appliquée au code, avec des perturbations équivalentes comparées à amplitude
  contrôlée, sous des labels sans biais temporel.

L'apport visé est donc une **mesure propre et décomposée**, plus qu'une nouvelle formule.

## 3. Solution proposée

### 3.1 Score

Pour un modèle $M$, un extrait $x$, une famille de perturbations $k$ et ses $m$ variantes
$T_{k,j}(x)$, avec $\mathcal{L}$ la perte moyenne par token :

$$ g_{M,k}(x) = \frac{1}{m}\sum_{j=1}^{m} \mathcal{L}(M, T_{k,j}(x)) - \mathcal{L}(M, x) $$

$g$ est l'écart brut (score de Mattern, signe inversé). On lui retire l'écart attendu pour un code non vu :

$$ S_k(x) = g_{M,k}(x) - \hat{g}_k(x) $$

Deux façons d'estimer $\hat{g}_k(x)$, à comparer :

- **S-ref** : $\hat{g}_k(x) = g_{R,k}(x)$, l'écart sur un modèle de référence $R$ qui n'a pas vu $x$
  (principe de SPV-MIA). Propre en laboratoire, où l'on fabrique $R$.
- **S-res** : une régression apprise sur des non-membres seulement, qui prédit l'écart à partir de la
  longueur, de la perte de $x$, de la part de tokens modifiés et de la densité d'identifiants.
  Aucun second modèle à trouver, donc utilisable en situation réelle.

Exemple fictif : un extrait a un écart brut de 0.40. Si un code comparable jamais vu a un écart de 0.35,
il ne reste que 0.05 imputable à l'appartenance. L'écart brut seul aurait paru convaincant.

### 3.2 Perturbations

| Famille | Contenu | Rôle |
|---|---|---|
| P1 | reformatage, commentaires | contrôle : effet attendu faible |
| P2a | renommage par des noms plausibles | candidat principal |
| P2b | renommage aléatoire | mesure l'effet de naturalité, par contraste avec P2a |
| P3 | réordonnancement d'instructions indépendantes, réécritures équivalentes | structure, sans toucher aux noms |

Chaque variante doit être analysable par le parseur ; l'équivalence est contrôlée par exécution de tests
sur un sous-échantillon. On enregistre la part de tokens modifiés et on compare les familles à part égale.

### 3.3 Trois niveaux de preuve

**A. Laboratoire (résultat principal).** On prend un petit modèle Pythia et des dépôts Python postérieurs
à ses données. On tire au sort les dépôts membres et non-membres, puis on poursuit l'entraînement avec
1, 4 ou 16 répétitions des membres. $R$ suit le même entraînement sans les dépôts candidats. Le label
vient du tirage au sort : ni date ni style ne peuvent l'expliquer. Limite : ce n'est pas un vrai
pré-entraînement, et l'effet y sera sans doute surestimé.

**B. Pré-entraînement réel.** Pythia sur la partie GitHub de la Pile, train contre validation / test,
donc même distribution. Attention à la version MIMIR : sa déduplication laisse des non-membres atypiques
(Duan et al., annexe B.3). Test de biais temporel ensuite, avec les trois fenêtres de CodeSnitch.

**C. Transfert (exploratoire).** On remplace d'abord les log-probabilités par la stabilité des
complétions *sur les modèles ouverts de A et B*, pour mesurer ce que l'on perd. On ne passe aux modèles du
sujet que si un signal subsiste. Leurs données étant inconnues, on y rapporte des scores, pas une AUC
d'appartenance.

### 3.4 Hypothèses et critères fixés à l'avance

| | Hypothèse | Confirmée si |
|---|---|---|
| H1 | le score corrigé contient un signal | borne basse de l'IC 95 % de l'AUC > 0.5 |
| H2 | il apporte plus que l'existant | IC 95 % du gain d'AUC, apparié, au-dessus de 0 face à **chacune** des références : perte, zlib, Min-K%, Min-K%++, écart brut |
| H3 | le renommage plausible (P2a) porte plus de signal que P1 et P3 | comparaison appariée, à part de tokens modifiés égale, corrigée pour tests multiples |
| H4 | la correction réduit le biais temporel | l'AUC varie moins que celle de la perte entre les trois fenêtres |
| H5 | un signal survit sans log-probabilités | borne basse de l'IC de la version complétion > 0.5 |

Baseline aveugle (sans modèle) dans tous les cas. Bootstrap **par dépôt**, car les fonctions d'un même
dépôt ne sont pas indépendantes. Seuils et régression calés sur des dépôts absents du test.

Taille : avec 2000 fonctions par classe et une AUC proche de 0.60, l'IC est d'environ ± 0.017 et le plus
petit gain détectable d'environ 0.025 (Hanley-McNeil, corrélation supposée de 0.5, puissance 80 %).
C'est optimiste, car le calcul suppose des fonctions indépendantes : à refaire après le pilote.

## 4. Risque principal

**Le signal peut être nul pour une fonction isolée.** Sur la Pile GitHub, à labels propres, la perplexité
de Pythia-6.9B donne une AUC de 0.509, et 0.548 avec FSD (Zhang et al. 2025, Tab. 15). Nos modèles seront
plus petits, donc sans doute encore moins favorables.

La carte de détectabilité répond à ce risque : même si une fonction vue une fois est indétectable, on
mesure à partir de combien de répétitions, ou de combien de fonctions d'un même dépôt, elle le devient.
Si H2 échoue, la conclusion reste utile : sur le code, la comparaison authentique / perturbé n'apporte
rien de plus que la perte une fois la naturalité corrigée.

## 5. Périmètre

**Dedans** : Python, niveau fonction puis dépôt, modèles ouverts jusqu'à environ 3B (GPU local de 4 Go).
**Dehors** : preuve juridique (Zhang et al. 2025 montrent que ces attaques ne peuvent pas en fournir sur
un modèle en production), watermarking, détection de code écrit par IA, autres langages.

**Écart avec le sujet à faire valider** : GPT-5, Gemini, Mistral, LLaMA et DeepSeek passent d'objet principal
à test de transfert. Raison : sans données d'entraînement connues, on ne peut pas y calculer d'AUC fiable.

## 6. Ordre de travail

1. Fiche SPV-MIA ; validation de ce document par les encadrants.
2. Pilote : 200 fonctions, P1 et P2a, un Pythia, niveau A à 16 répétitions. C'est le cas le plus favorable :
   **si aucun signal n'y apparaît, on revoit le score avant d'aller plus loin**.
3. Niveau A complet (H1, H2, H3, carte de détectabilité).
4. Niveau B (labels réels, H4), puis agrégation par dépôt.
5. Niveau C (H5), outil, rapport.

## 7. Questions aux encadrants

1. Acceptez-vous que les modèles ouverts à données connues portent le résultat principal, et que les modèles
   du sujet servent de test de transfert ?
2. Un résultat négatif bien établi sur H2 est-il un aboutissement acceptable ?
3. Dans votre papier, comment les log-probabilités du prompt ont-elles été obtenues pour GPT-5 et Gemini ?
   D'après la documentation consultée, ces API ne les renvoient pas (`docs/model_access.md`).
4. Un accès à un GPU plus grand (16 à 24 Go) est-il possible ?

## Sources

Fiches : maity2026, li2025-ai-coders-snitches, koohestani2026, jiang2025, yang2025, mattern2023, duan2024,
zhang2025-fsd, zhang2025-mia-cannot-prove, das2024. Accès : `docs/model_access.md`. Matériel :
`notes/decisions.md`. SPV-MIA : https://arxiv.org/abs/2311.06062 (pas encore de fiche ni de PDF dans le repo).
