# Solution retenue : ce que CodeTrace implémente

Version du 2026-12-27. Choix discutés et validés avec l'étudiant le 2026-12-27 (détail et
justifications dans `docs/decisions.md`). **Pas encore présentés aux encadrants** : les points à
leur faire valider sont listés en section 10. Rien n'est encore implémenté.

## 1. Objectif

> Une fois retiré l'effet de naturalité, l'écart de comportement d'un modèle entre une fonction Python
> authentique et ses versions perturbées contient-il un signal d'appartenance ? Pour quelles
> perturbations, et à partir de quel degré d'exposition ?

Pourquoi cette formulation (état de l'art, section 8) : un modèle préfère presque toujours un code
naturel à sa version renommée, **même s'il ne l'a jamais vu**. L'écart authentique / perturbé brut
mélange donc deux effets, l'appartenance et la naturalité. En texte, le gain des méthodes par
voisinage vient de la calibration qui retire le second (SPV-MIA, Tab. 7). Personne ne l'a évalué
proprement sur du code pré-entraîné.

Livrables :
1. Un jeu de fonctions Python à labels sûrs, à deux niveaux (laboratoire et pré-entraînement réel).
2. Le score corrigé, ses perturbations et les références, en fonctions pures testées.
3. Une carte de détectabilité : AUC et TPR à 1 % / 5 % de FPR selon la perturbation, le nombre de
   répétitions à l'entraînement, la taille du modèle et la taille de la fonction.
4. Une décision au niveau d'un dépôt, avec une $p$-valeur dont le taux de faux positifs est vérifié.
5. Un outil interactif qui répond « indices d'exposition », « indécis » ou « pas d'indice », avec le
   taux de faux positifs associé.

Un résultat négatif bien établi (« sur le code, la comparaison authentique / perturbé n'apporte rien
de plus que la perte corrigée ») est une issue acceptable du projet, sous réserve de validation par
les encadrants.

## 2. Le score

Notations : $M$ le modèle, $x$ une fonction, $\mathcal{L}(M, x)$ la perte moyenne par token (moyenne
et non somme, car le reformatage change le nombre de tokens), $T_{k,1}(x), \dots, T_{k,m}(x)$ les
$m = 10$ variantes de $x$ par la famille de perturbations $k$.

**Écart brut** (score de voisinage de Mattern et al., signe inversé pour qu'un score élevé signale un
membre) :
$$g_k(x) = \frac{1}{m}\sum_{j=1}^{m} \mathcal{L}(M, T_{k,j}(x)) - \mathcal{L}(M, x)$$

**Écart attendu pour un code non vu** : $\hat g_k(x) = f_k(z(x))$, où $f_k$ est une régression apprise
**uniquement sur des non-membres de calibration** (dépôts disjoints du test), et $z(x)$ un petit
vecteur de caractéristiques :
- perte $\mathcal{L}(M, x)$ et nombre de tokens ;
- part moyenne de tokens modifiés par la perturbation (distance d'édition en tokens) ;
- densité d'identifiants, nombre de nœuds de l'arbre syntaxique, ratio zlib.

Le type de régression (linéaire avec interactions ou boosting) est choisi par validation croisée sur
la calibration, sans jamais toucher au test.

**Score corrigé** :
$$S_k(x) = g_k(x) - \hat g_k(x)$$

Score principal fixé à l'avance : $S_{P2a}$ (renommage plausible), la perturbation la plus
prometteuse d'après Yang et al. et CodeSnitch. Les autres familles sont secondaires (hypothèse H3).

En laboratoire seulement, une borne haute : $S^{ref}_k(x) = g_k(x) - g_{k}^{R}(x)$, où $g^R$ est
l'écart mesuré sur un modèle de référence $R$ qui a suivi le même entraînement sans les dépôts
candidats (principe de SPV-MIA). Elle dit ce que la régression perd par rapport à une correction
idéale.

## 3. Perturbations

| Famille | Contenu | Rôle | Vérification automatique |
|---|---|---|---|
| P1 | reformatage (espaces, retours à la ligne, guillemets), suppression ou réécriture des commentaires et docstrings | contrôle : effet attendu faible | arbre syntaxique identique hors commentaires |
| P2a | renommage des variables locales et paramètres par des noms plausibles, tirés d'un dictionnaire de noms extrait du corpus de calibration | candidat principal | arbre identique après normalisation des noms |
| P2b | même renommage, mais noms aléatoires de même longueur | mesure l'effet de naturalité, par contraste avec P2a | idem |
| P3 | échange d'instructions adjacentes sans dépendance de données ; réécritures équivalentes (`a += 1` et `a = a + 1`, inversion de `if` / `else`, `for` et `while` dans les cas simples) | structure, sans toucher aux noms | analyse de dépendances ; tests d'exécution (ci-dessous) |

Règles communes :
- Toute variante doit être analysable par `ast.parse`, sinon elle est rejetée.
- Les noms de fonctions, attributs, imports et appels externes ne sont jamais renommés.
- Les transformations P3 sont validées une fois pour toutes sur un jeu de fonctions qui ont des
  tests (par exemple HumanEval) : chaque règle doit passer 100 % des tests après transformation.
- Pour chaque variante on enregistre la part de tokens modifiés. Les familles sont comparées à
  amplitude égale, par stratification ou en gardant l'amplitude en covariable.

## 4. Données et labels

### Niveau A : laboratoire (résultat principal)

- **Candidats** : fonctions Python de dépôts publics à licence permissive créés après 2023, donc
  absents des données de Pythia (la Pile date de 2020).
- **Labels** : les **dépôts** sont tirés au sort entre membres et non-membres. Les deux groupes ont
  la même période et la même source : aucune date ni aucun style ne peut expliquer le label.
- **Entraînement** : on poursuit l'entraînement de Pythia (160M ; 410M si la mémoire le permet, voir
  section 9) sur un mélange où les dépôts membres sont dilués dans d'autres fonctions Python de même
  période, avec 1, 4 ou 16 répétitions des membres. La dilution rapproche le régime d'un
  pré-entraînement plutôt que d'un affinage.
- **Référence $R$** : même entraînement, même mélange, sans aucun dépôt candidat.
- **Limite assumée** : ce n'est pas un vrai pré-entraînement, l'effet y sera sans doute surestimé.
  D'où le niveau B.

### Niveau B : pré-entraînement réel

- **Modèle** : Pythia standard (non dédupliqué) 160M, 410M et 1,4B, entraînés une fois sur le train
  de la Pile. On prend la version non dédupliquée pour que tout document du train soit sûrement vu.
- **Labels** : membres = fichiers Python de la partie GitHub du train de la Pile ; non-membres =
  fichiers Python des parties validation et test, que Pythia n'a pas vues. Même distribution, sans
  biais de date.
- **Nettoyage** : extraction des fonctions par `ast` (5 à 60 lignes), déduplication exacte et
  approchée, retrait des non-membres qui partagent plus de 80 % de leurs 13-grammes avec un
  échantillon du train (comme MIMIR). Duan et al. montrent que ce filtre laisse des non-membres
  atypiques sur GitHub : on compare donc les distributions de recouvrement en 7-grammes des deux
  classes, et on rapporte la baseline aveugle.
- **Point à vérifier en premier** : il faut les fichiers entiers (les extraits de MIMIR sont tronqués
  à 200 mots, donc rarement analysables) et, si possible, l'identifiant du dépôt de chaque fichier.
  La disponibilité d'un miroir de la Pile avec train, validation et test reste à confirmer.

### Taille

Cible : 2 000 fonctions par classe et par niveau, réparties sur le plus de dépôts possible. Avec une
AUC proche de 0,60, l'intervalle de confiance est d'environ ± 0,017 et le plus petit gain détectable
d'environ 0,025 (Hanley-McNeil, corrélation supposée de 0,5, puissance 80 %). C'est optimiste, car le
calcul suppose des fonctions indépendantes : il sera refait après le pilote avec la corrélation
intra-dépôt mesurée.

## 5. Références de comparaison

Toutes calculées sur les mêmes fonctions :

| Référence | Pourquoi |
|---|---|
| Perte, ratio zlib, Min-K% ($k$ = 20 %), Min-K%++ | scores standard (Carlini, Shi, Zhang) |
| Écart brut $g_k$ | voisinage de Mattern et al. : mesure ce qu'apporte la correction |
| **Perte corrigée sans perturbation** : $f_L(z'(x)) - \mathcal{L}(M, x)$, avec $f_L$ appris sur les non-membres | mesure ce qu'apportent les perturbations ; imposé par l'ablation de SPV-MIA, où presque tout le gain venait de la calibration |
| Baseline aveugle : TF-IDF sur les tokens du code et régression logistique, validation croisée par dépôt, sans accès au modèle | vérifie que les labels ne se devinent pas sans le modèle (Das et al.) |
| $S^{ref}_k$ (niveau A seulement) | borne haute de la correction |

## 6. Décision

**Par fonction.** Seuils $\tau_{1\%}$ et $\tau_{5\%}$ fixés comme les quantiles 99 % et 95 % du score
sur les non-membres de calibration. Sortie : « indices d'exposition » si $S > \tau_{1\%}$,
« indécis » entre les deux seuils, « pas d'indice » sous $\tau_{5\%}$. Le taux de faux positifs
réellement observé sur les non-membres de test est rapporté à côté.

**Par dépôt.** Pour un dépôt de $n$ fonctions, statistique = moyenne de $S$. La $p$-valeur compare
cette moyenne à celles d'ensembles de $n$ fonctions tirés au hasard parmi les non-membres de
calibration (inspiré de Maini et al.). Validité vérifiée sur des dépôts non-membres : la proportion
de $p < 0,05$ doit rester sous 5 %. Courbe de puissance pour $n$ = 5, 10, 20 et 50.

## 7. Hypothèses et critères fixés à l'avance

| | Hypothèse | Confirmée si |
|---|---|---|
| H1 | le score corrigé contient un signal | borne basse de l'IC 95 % de l'AUC de $S_{P2a}$ au-dessus de 0,5 |
| H2 | il apporte plus que l'existant | IC 95 % du gain d'AUC apparié au-dessus de 0 face à **chacune** des références de la section 5 (baseline aveugle et borne haute exclues), avec correction de Holm |
| H3 | le renommage plausible (P2a) porte plus de signal que P1 et P3 | comparaison appariée à amplitude égale, correction de Holm ; P2b sert de contrôle de naturalité |
| H4 | la correction réduit la sensibilité au biais de date | au niveau B, en remplaçant les non-membres par du code post-2023, l'AUC de $S_{P2a}$ varie moins que celle de la perte (CodeSnitch l'observe pour le voisinage brut, Tab. V) |
| H5 | un signal survit sans logprobs du prompt | sur Pythia, la variante par complétions (section 8) a une borne basse d'IC au-dessus de 0,5 |

Statistiques : AUC, TPR à 1 % et 5 % de FPR, IC 95 % par bootstrap **par dépôt** (les fonctions
d'un même dépôt ne sont pas indépendantes), 2 000 rééchantillonnages. Comparaisons appariées par
bootstrap de la différence d'AUC et test de permutation. Seeds fixées, configurations versionnées,
chiffres exportés automatiquement depuis `results/`.

## 8. Modèles du sujet : test final

Ordre imposé : on ne passe à ces modèles que si H1 est confirmée en niveau A ou B, et après une
estimation du coût signalée avant tout appel payant.

- **Avec logprobs du prompt** (d'après la documentation, à confirmer par un appel réel) : Mistral
  Small 24B (paramètre `prompt_logprobs` de l'API Mistral), LLaMA 3.3 70B (Together, `echo` +
  `logprobs`). Le score corrigé s'applique tel quel.
- **Sans logprobs du prompt** : GPT-5, Gemini 2.5 Flash, DeepSeek-V3 par l'API officielle. Variante
  par complétions : on donne le début de la fonction, authentique puis perturbé, et on mesure la
  baisse de similarité entre la complétion et la vraie suite. Non supervisée, contrairement à
  AdvPrompt-MIA. Sa perte de performance est d'abord mesurée sur Pythia (H5).
- **Ce qu'on rapporte** : des distributions de scores et des décisions, **pas d'AUC
  d'appartenance**, puisque les données d'entraînement de ces modèles sont inconnues. Toute
  comparaison entre groupes de code est accompagnée de la baseline aveugle.
- **Alertes** : GPT-5 est marqué déprécié ; les requêtes vers Gemini 2.5 Flash sont redirigées vers
  un autre modèle depuis le 2026-12-01 (`docs/model_access.md`).

## 9. Mise en œuvre

### Modules (`src/codetrace/`)

| Module | Contenu |
|---|---|
| `data` | collecte des dépôts, extraction des fonctions par `ast`, déduplication, recouvrement en n-grammes, tirage au sort et découpage par dépôt |
| `perturb` | P1, P2a, P2b, P3 et leurs vérifications ; mesure de l'amplitude |
| `models` | wrapper Hugging Face qui renvoie les log-probabilités par token ; cache disque ; entraînement du niveau A |
| `attacks` | fonctions pures : perte, zlib, Min-K%, Min-K%++, $g_k$, régression $f_k$, $S_k$, perte corrigée |
| `eval` | AUC, TPR à FPR fixé, bootstrap par dépôt, tests appariés, Holm, baseline aveugle, test par dépôt |

`app/` : l'outil interactif (Streamlit ou Gradio, choix à faire au moment de le construire).
`experiments/` : une configuration YAML par expérience. `results/<date>_<nom>/` : sorties et
configuration copiée.

### Étapes

1. **Socle** : environnement (torch, transformers), wrapper de modèle avec cache, scores en fonctions
   pures avec tests unitaires sur des cas jouets, perturbations avec leurs vérifications.
2. **Pilote** : niveau A, Pythia-160M, 16 répétitions, 200 fonctions par classe, P1 et P2a.
   **Décision d'arrêt** : si ni la perte ni $S_{P2a}$ ne détectent les membres dans ce cas le plus
   favorable (IC de l'AUC contenant 0,5), on revoit l'entraînement ou le score avant d'aller plus
   loin. Le pilote vérifie aussi que la baseline aveugle reste proche de 0,5, mesure la corrélation
   intra-dépôt pour refaire le calcul de taille, et vérifie que l'entraînement tient dans 4 Go de
   mémoire graphique (sinon : GPU en ligne gratuit, à évaluer).
3. **Niveau A complet** : H1, H2, H3, carte de détectabilité, borne haute $S^{ref}$.
4. **Niveau B** : vérification des données de la Pile, puis H1 à H4 sur Pythia 160M à 1,4B.
5. **Décision par dépôt** : validité et puissance.
6. **Test final** sur les modèles du sujet (H5 puis section 8).
7. **Outil interactif et rapport final** (template ECE dans `report/template/`).

### Contrainte matérielle

GPU local de 4 Go (RTX 2050) et 16 Go de RAM (`docs/decisions.md`, 2026-11-15). L'inférence de
Pythia jusqu'à 1,4B en demi-précision y tient ; l'entraînement du niveau A est à confirmer au pilote.

## 10. À faire valider par les encadrants

1. Le résultat principal porte sur des modèles ouverts aux données connues (Pythia) ; les modèles du
   sujet deviennent un test final, sans AUC d'appartenance.
2. Un résultat négatif bien établi sur H2 est-il un aboutissement acceptable ?
3. Dans leur papier, comment les log-probabilités du code ont-elles été obtenues pour GPT-5 et Gemini
   via OpenRouter ? D'après la documentation consultée, ces API ne les renvoient pas.
4. Un accès à un GPU plus grand (16 à 24 Go) est-il possible pour le niveau A ?

## Hors périmètre

Preuve juridique d'entraînement (impossible par une MIA sur un modèle de production, Zhang et al.
2025), marquage préalable du code, détection de code écrit par une IA, autres langages que Python.
