# Fiche : Koohestani, Al-Kaswan, Katzy, Izadi 2026, AST-PAC: AST-guided Membership Inference for Code

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
Papier court (5 pages, étude exploratoire, TU Delft). Remarques d'extraction : les symboles
mathématiques sont illisibles dans le texte extrait (formule PAC, paramètres, Algorithme 1) ;
le Tableau 1 a été revérifié sur le rendu image de la p. 2 le 2026-12-27 : l'attribution des lignes
aux modèles ci-dessous est confirmée.

## 1. Référence

```bibtex
@misc{koohestani2026astpac,
  author        = {Koohestani, Roham and Al-Kaswan, Ali and Katzy, Jonathan and Izadi, Maliheh},
  title         = {{AST-PAC}: {AST}-guided Membership Inference for Code},
  year          = {2026},
  eprint        = {2602.13240},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI}
}
```
Venue non précisée dans le PDF (gabarit ACM sans nom de conférence).

## 2. Problème et hypothèse (3 phrases)

Les MIA plus élaborées que l'attaque Loss, comme Polarized Augment Calibration (PAC, Ye et al.
2024), sont peu évaluées sur le code (Section 1). PAC calibre son score avec des voisins obtenus
par échanges aléatoires de tokens, qui cassent la syntaxe du code et augmentent artificiellement
la perte (Section 2.1). Hypothèse : des voisins syntaxiquement valides, obtenus par permutations
guidées par l'AST, donnent une meilleure calibration, en particulier sur les gros fichiers
(Section 5).

## 3. Méthode

Cadre "grey-box" : l'auditeur calcule les log-probabilités par token du code soumis (Section 2).

Loss (Section 2.1) : $s_{\text{loss}}(x) = -\mathcal{L}(x)$, $\mathcal{L}$ = NLL moyenne.

PAC (Section 2.1, formule reconstruite, symboles illisibles dans l'extraction) :
$$s_{\text{pac}}(x) = d(x) - \frac{1}{m}\sum_{i=1}^{m} d(\tilde{x}_i)$$
où $d$ est la "polarized distance" (écart entre les tokens les plus et les moins confiants,
définie dans Ye et al. 2024) et $\tilde{x}_i$ sont $m$ voisins augmentés. Paramètres par défaut de
PAC : quatre valeurs 30, 5, 0.3, 5 (symboles illisibles ; 0.3 est le ratio de mutation nominal
$\rho$ d'après la Section 5.2).

AST-PAC (Section 5.1, Algorithme 1) : même score, seuls les voisins changent.
- Parsing Tree-Sitter, collecte des nœuds par catégorie (déclarateurs de variables, littéraux,
  instructions de premier niveau), on garde les catégories ayant au moins 2 nœuds.
- Budget d'échanges proportionnel au ratio de mutation, réparti entre catégories ; pour chaque
  échange, on re-parse, on tire 2 nœuds de la même catégorie et on échange leurs contenus.
- Résultat : un voisin syntaxiquement plausible (pas forcément sémantiquement équivalent).

Accès requis : logprobs de tous les tokens du code en entrée (pas d'API fermée), m+1 passes
forward par échantillon, pas de modèle de référence.

## 4. Setup

- Modèles (Section 2.2) : Mellum-4B (complétion), StarCoder2-3B et 7B (code), SmolLM3-3B
  (généraliste, contrôle).
- Données : sous-ensemble Java de The Heap (Katzy et al. 2025), stratifié en membres,
  quasi-membres (near-duplicates, Jaccard MinHash LSH >= 0.7 avec un membre) et non-membres.
  Le label "membre" vient de la présence dans les données d'entraînement connues (The Stack v2
  pour StarCoder2) ; détails renvoyés au papier de The Heap.
- Métriques : ROC-AUC et PR-AUC. Pas de TPR à faible FPR, pas d'intervalles de confiance.
- Stratification (Tableau 2) : taille de fichier (5 classes, seuils 1074, 1946, 3369, 6844),
  nombre de nœuds AST (seuils 58, 211), ratio alphanumérique (seuils 0.2 à 0.8).

## 5. Résultats clés

Tableau 1 (p. 2), ROC-AUC, scénario "All vs NM" (membres et quasi-membres contre non-membres).
Attribution des modèles confirmée sur le rendu image (2026-12-27).

| Modèle (déduit) | Loss | PAC |
|---|---|---|
| Mellum-4B | 0.628 | 0.696 |
| SmolLM3-3B | 0.573 | 0.578 |
| StarCoder2-3B | 0.625 | 0.662 |
| StarCoder2-7B | 0.635 | 0.675 |

- Quasi-membres détectés presque aussi bien que membres exacts (StarCoder2 PAC 0.663 vs 0.664
  dans la Section 6 ; Tableau 1 donne 0.662 / 0.661 pour la ligne déduite SC2-3B).
- Taille (Section 4, Figure 1) : courbe en U inversé, dégradation sur très gros fichiers ; sur
  gros fichiers StarCoder2 PAC 0.630 vs Loss 0.522.
- Ratio alphanumérique élevé (plus de langage naturel) = plus facile : StarCoder2 PAC 0.641
  (Mid-High) à 0.721 (High).
- AST-PAC (Section 5.2, Figure 2) : s'améliore quand la taille syntaxique augmente là où PAC se
  dégrade, mais sous-mute les petits fichiers (ratio de changement effectif bien plus faible,
  Figure 3) et fait moins bien sur le code riche en identifiants / commentaires. Aucun chiffre
  agrégé d'AST-PAC n'est donné dans le texte (seulement des figures).

## 6. Limites et biais

- Étude préliminaire : un seul langage (Java), modèles 3-7B, pas d'IC ni de test statistique.
- Les AUC restent faibles (0.57 à 0.70).
- Labels bruités : "non-membre" relatif au split, pas au mélange complet de pré-entraînement
  (surtout SmolLM3) ; quasi-membres pas forcément vus (Section 6.1).
- Biais temporel : The Heap est conçu "contamination-free" (code collecté après les cutoffs) ;
  la séparation membres / non-membres peut donc aussi être temporelle. Le papier ne propose pas
  de baseline sans modèle (non discuté).
- Confusion entre mécanisme d'augmentation et amplitude effective de perturbation (Section 6.1).
- Nombre de nœuds AST corrélé à la taille du fichier.

## 7. Réutilisable pour CodeTrace

- L'algorithme de génération de voisins par échange de nœuds AST de même catégorie
  (Tree-Sitter) : directement implémentable dans src/codetrace/perturb.
- Le protocole de stratification (taille, nœuds AST, ratio alphanumérique) pour l'objectif 7.
- The Heap (Java) comme source de non-membres.
- Package de réplication : lien Google Drive en note 1 du PDF (pas de GitHub).

## 8. Idées d'expériences

- Comparer pour un même score (PAC ou Neighbour de Mattern) trois générateurs de voisins :
  token swap, AST swap, transformations sémantiquement équivalentes (renommage, reformatage).
- Contrôler l'amplitude effective de perturbation (ratio de tokens modifiés) plutôt que le
  ratio nominal, et la rendre adaptative à la taille du fichier.
- Perturbation hybride lexicale (identifiants, commentaires) + syntaxique.
- Tester la robustesse aux quasi-doublons (near-members) sur nos propres données.
