# Fiche : Li, Chen et al. 2026, Uncovering Pretraining Code in LLMs: A Syntax-Aware Attribution Approach (SynPrune)

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/mia-code/li2026-synprune.pdf, arXiv 2511.07033v1, AAAI 2026 d'après la mention de copyright p. 1.)
Papier court (7 pages + références) : lu en entier.

## 1. Référence (BibTeX)

```bibtex
@inproceedings{li2026synprune,
  author    = {Li, Yuanheng and Chen, Zhuoyang and Liu, Xiaoyun and Wang, Yuhao and
               Liu, Mingwei and Shi, Yang and Huang, Kaifeng and Zhao, Shengjie},
  title     = {Uncovering Pretraining Code in {LLMs}: A Syntax-Aware Attribution Approach},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2026},
  eprint    = {2511.07033},
  archivePrefix = {arXiv}
}
```
Affiliations : Tongji University, Sun Yat-sen University. Pages / volume AAAI : non précisés dans le PDF.

## 2. Problème et hypothèse (3 phrases)

Les MIA textuelles (LOSS, zlib, Min-K%, DC-PDD) traitent tous les tokens de code de la même façon,
alors qu'une partie des tokens est imposée par la grammaire du langage et ne reflète pas l'auteur
(Introduction, Preliminary). Hypothèse : ces tokens "conséquents" (fermeture de parenthèse, `:`,
indentation, `self`...) sont prévisibles pour tout modèle, membre ou non, et diluent le signal de
mémorisation. En les retirant du calcul du score, on concentre la mesure sur les tokens porteurs
d'intention (identifiants, flux, appels d'API).

## 3. Méthode

47 conventions syntaxiques Python (tuples condition, conséquence) extraites à la main de la
Python Language Reference 3.11, en 4 catégories : data model, expressions, simple statements,
compound statements (Tableau 1, section Syntax Conventions).

Trois phases (section Syntax-Pruned MIA) :
1. Prétraitement : passe forward du modèle cible sur la fonction, logprob de chaque token ;
   découpage des tokens BPE en sous-tokens alignés sur les conventions (Eq. 1 à 3).
2. Élagage : un sous-token qui matche une conséquence est localisé dans l'AST (module `ast`),
   la condition est validée via la hiérarchie AST ; un token dont tous les sous-tokens matchent
   est étiqueté $\phi(x_i)=0$ (élagué), sinon 1 (Eq. 4).
3. Score (Eq. 5, reconstruit, l'extraction pdftotext est partiellement illisible) :

$$\mathrm{SPP}(x) = -\frac{1}{|X_1|}\sum_{i \in X_1} \log p(x_i), \qquad X_1 = \{x_i \mid \phi(x_i)=1\}$$

Décision : membre si $\mathrm{SPP}(x) > \lambda$ (texte p. 4). Attention : avec le signe moins, un SPP
élevé correspond à une perte élevée, donc la règle "membre si SPP grand" est inverse de LOSS.
Signe exact de l'Eq. 5 à revérifier sur le PDF (voir rubrique 6, point crucial).

Accès requis : logprobs de tous les tokens du code fourni en entrée (boîte grise), tokenizer du
modèle. Pas de modèle de référence, pas de perturbation. Coût : 1 passe forward + un parse AST.
Spécifique à Python (extension à Java/C/JS annoncée, non testée, section Limitations).

## 4. Setup

- Modèles (4, tous entraînés sur la Pile) : Pythia 2.8B, GPT-Neo 2.7B, StableLM-Base-Alpha 3B,
  GPT-J 6B (section Setup, Targeted LLMs).
- Membres : 1000 fonctions Python tirées de la partie GitHub de la Pile (10 fonctions toutes les
  100 entrées consécutives) (section Benchmark Construction).
- Non-membres : 1000 fonctions de 100 dépôts GitHub créés après le 2024-01-01, triés par étoiles,
  10 fonctions par dépôt ; vérification d'originalité via l'API GitHub (nom de fonction, noms de
  variables, chaîne des appels) + revue par deux auteurs.
- Statistiques (Tableau 2) : LOC moyen 14.03 (membres) vs 25.34 (non-membres) ; 214 fichiers
  non-membres. 38.4 % des tokens sont élagués (Tableau 3).
- Ratios membres:non-membres 1:1, 1:5, 5:1. Métriques : AUROC, FNR, F1 (pas de TPR@bas FPR).
- Baselines : LOSS, zlib, Min-K%, DC-PDD.

## 5. Résultats clés

| Ratio | Méthode | Pythia 2.8B | GPT-Neo 2.7B | StableLM-A 3B | GPT-J 6B | Source |
|---|---|---|---|---|---|---|
| 1:1 | LOSS | 38.4 | 43.7 | 33.3 | 43.3 | Tab. 4, p. 5 |
| 1:1 | Min-K% | 38.8 | 41.8 | 34.2 | 41.1 | Tab. 4 |
| 1:1 | DC-PDD | 50.1 | 41.2 | 43.7 | 41.3 | Tab. 4 |
| 1:1 | SynPrune | 61.3 | 59.7 | 61.3 | 59.7 | Tab. 4 |
| 5:1 | SynPrune | 62.0 | 60.7 | 62.0 | 63.1 | Tab. 4 |

(AUROC en %.) Gain moyen annoncé : +15.4 points d'AUROC (section Results).
FNR membres courts (<= 55 tokens) vs longs : par ex. GPT-J 0.00 % vs 87.09 % (Tab. 5).
Ablation : retirer une catégorie fait perdre 1.9 à 5.9 points, le plus pour compound statements
(Tab. 6, texte p. 6). Meilleur F1 : GPT-J 0.8432 à $\lambda=0.0037$ (section Threshold Analysis).

## 6. Limites et biais

- **Point crucial : toutes les baselines ont une AUROC < 50 %.** LOSS à 38.4 % signifie qu'inverser
  son signe donnerait 61.6 %, soit la valeur de SynPrune (61.3 %) sur Pythia. Les non-membres ont donc
  une perte plus *faible* que les membres, ce qui contredit l'hypothèse MIA et signe un fort
  décalage de distribution. Il est possible que SynPrune soit essentiellement "LOSS inversé" ; le
  papier ne discute pas ce point. Notre interprétation, à vérifier en reproduisant.
- Biais temporel et de distribution massif : membres Pile (avant 2021) vs dépôts créés après 2024,
  tailles différentes (14 vs 25 LOC), dépôts populaires pour les non-membres, échantillonnage
  différent (Pile = extraits, non-membres = 10 fonctions par dépôt, donc corrélées). Aucune baseline
  "sans modèle" (classifieur de date ou de style) n'est rapportée.
- Pas de TPR à bas FPR, pas d'intervalle de confiance, pas de test statistique.
- Les "ratios" 1:5 et 5:1 ne changent pas l'AUROC en théorie (sous-échantillonnage) : peu informatif.
- Modèles petits et anciens uniquement ; aucun modèle de code spécialisé ni API fermée.
- Tableau 5 : FNR à 0 % sur courts et 87 % sur longs suggère un score très dépendant de la longueur.
- Conventions extraites à la main, Python uniquement.

## 7. Réutilisable pour CodeTrace

- Artefact annoncé : https://anonymous.4open.science/r/SYNPRUNE-FED7/ (anonyme, pérennité inconnue ;
  code et benchmark de 2000 fonctions Python en principe).
- Idée réutilisable : masque de tokens "syntaxiques" appliqué à n'importe quel score (loss, Min-K%,
  Min-K%++, ratio authentique/perturbé). Implémentable avec `ast` / tree-sitter.
- Le benchmark (Pile vs GitHub post-2024) est utilisable comme cas test de biais temporel, pas
  comme benchmark fiable.

## 8. Idées d'expériences

1. Reproduire Tab. 4 et ajouter "LOSS inversé" et un classifieur sans modèle (longueur, date) : si
   ceux-ci égalent SynPrune, le gain vient du décalage de distribution.
2. Appliquer le masque syntaxique à notre score perturbé : comparer authentique vs perturbé
   seulement sur les tokens porteurs d'intention (les perturbations de renommage touchent justement
   ces tokens).
3. Analyse par type de token (syntaxique, identifiant, littéral, commentaire) de la différence de
   logprob membre / non-membre, pour l'objectif 7 (caractéristiques du code).
