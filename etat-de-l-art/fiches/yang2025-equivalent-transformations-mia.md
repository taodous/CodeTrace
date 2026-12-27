# Fiche : Yang, Velasco, Le-Cong, Haque, Xu, Poshyvanyk 2026, How Do Semantically Equivalent Code Transformations Impact Membership Inference on LLMs for Code?

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
Remarques d'extraction : les Tableaux 2 à 4 (p. 6) sont désalignés (les étiquettes de ligne
Accuracy / LOSS / MIN_K / ZLIB sont décalées d'une ligne) ; l'alignement retenu ci-dessous est
confirmé par le rendu image de la p. 8 (revérifié le 2026-12-27). Incohérences internes du papier : la Règle 13
s'appelle ModifyConstant dans le Tableau 1 mais "ReorderStatements" en Section 5.3 ; la Règle 22
s'appelle SwitchStringEqual dans le Tableau 1 mais "AddBrackets" en Section 5.3.

## 1. Référence

```bibtex
@inproceedings{yang2026sect,
  author    = {Yang, Hua and Velasco, Alejandro and Le-Cong, Thanh and Haque, Md Nazmul and
               Xu, Bowen and Poshyvanyk, Denys},
  title     = {How Do Semantically Equivalent Code Transformations Impact Membership
               Inference on {LLMs} for Code?},
  booktitle = {Proceedings of the IEEE/ACM 48th International Conference on Software
               Engineering (ICSE '26)},
  year      = {2026},
  address   = {Rio de Janeiro, Brazil},
  doi       = {10.1145/3744916.3787843},
  eprint    = {2512.15468},
  archivePrefix = {arXiv}
}
```
Nom de fichier "yang2025" : version arXiv v1 de décembre 2025 ; publication ICSE 2026.

## 2. Problème et hypothèse (3 phrases)

Un développeur malveillant pourrait appliquer des transformations de code sémantiquement
équivalentes (SECT) à du code sous licence restrictive avant de l'utiliser pour du fine-tuning,
afin d'échapper aux audits par MIA (Sections 1 et 2.1). Hypothèse : ces transformations
préservent l'utilité du modèle mais réduisent la mémorisation de la forme originale, donc le
succès des MIA évaluées sur le code original. Les auteurs mesurent l'effet de 23 règles, seules
et combinées, et l'interprètent par analyse causale (SCM, ATE).

## 3. Méthode

Il ne s'agit pas d'un nouveau score : la perturbation est appliquée aux données
d'**entraînement**, et les MIA standard (Mimir, Duan et al. 2024) sont évaluées sur le code
**original** (Section 4.3).

Scores (Section 3.2, Équations 1 à 3) :
$$s_{\text{loss}}(x) = \mathcal{L}(x;M),\quad
s_{\text{min-k}}(x) = \frac{1}{|\text{min-}k(x)|}\sum_{x_i \in \text{min-}k(x)} -\log p(x_i \mid x_{<i}),\quad
s_{\text{zlib}}(x) = \frac{\mathcal{L}(x;M)}{\text{zlib}(x)}$$

Analyse causale (Sections 3.3, 4.5) : traitement binaire T (code original vs transformé pour le
fine-tuning), issues Y = AUC de LOSS, MIN_K, ZLIB, confondeurs Z extraits du code (nloc, nombre
de tokens, profondeur AST, nombre de nœuds AST, identifiants, erreurs de parsing, complexité).
ATE $= E[Y \mid do(T=1)] - E[Y \mid do(T=0)]$ estimé avec DoWhy sur des scores normalisés
min-max (Équation 4), avec 4 tests de réfutation (cause commune aléatoire, placebo, confondeur non
observé, sous-échantillons).

Les 23 règles SECT (Tableau 1, Java), par niveau :
- Nommage : 1 RenameVariable (noms remplacés par des chaînes aléatoires, ex. `nggqvDi7ku`, Fig. 1).
- Instruction : 2 For2While, 3 While2For, 4 Do2While, 5 IfElseIf2IfElse, 6 IfElse2IfElseIf,
  7 Switch2If, 12 SwapStatement (deux instructions sans dépendance de flot de données),
  14 ReverseIf, 15 If2CondExp, 16 CondExp2If, 19 DividingComposedIf, 20 LoopIfContinue2Else.
- Expression : 8 Unary2Add, 9 Add2Equal, 10 DivideVarDecl, 11 MergeVarDecl, 13 ModifyConstant
  (constante remplacée par une expression équivalente), 17 InfixDividing, 18 DividePrePostFix,
  21 SwitchEqualExp, 22 SwitchStringEqual, 23 SwitchRelation.
Équivalence sémantique validée manuellement : 1120/1150 transformations (97.4 %) (Section 6.2).

Accès requis pour les MIA : logits / loss du modèle sur le code (Section 2.1, "black-box" au sens
des auteurs mais avec scores de confiance).

## 4. Setup

- Modèles fine-tunés (Section 4.2) : CodeGPT-small-java, CodeGen-350M-multi, deepseek-coder-1.3b,
  stable-code-3b, Mellum-4b, StarCoder2-3b, StarCoder2-7b, CodeLlama-7b ; 25 jeux (original,
  23 règles, toutes règles).
- Données (Section 4.3) : GitHub Java Corpus (CodeXGLUE), sous-ensemble 1 % : 12 934 / 7 189 /
  8 268 fichiers train / val / test.
- Membres : jusqu'à 1 000 fichiers du train applicables à la règle ; non-membres : même nombre
  tiré du test. Code > 100 mots, tronqué à 200 mots (protocole Duan et al.).
- Métriques : accuracy de complétion token ; AUC-ROC moyenne sur 1 000 bootstraps (Section 6.2).

## 5. Résultats clés

| Modèle | Règle | AUC LOSS (transformé vs original) | Source |
|---|---|---|---|
| deepseek-coder-1.3b | 1 RenameVariable | 85.17 vs 95.36 (-10.19) ; acc. -0.63 | Sect. 5.1, Tab. 2 |
| CodeGPT-small-java | 1 RenameVariable | 88.88 vs 96.87 (-7.99) ; acc. -1.50 | Tab. 2 |
| Mellum-4b | 1 RenameVariable | 93.58 vs 98.45 (-4.87) | Tab. 2 |
| StarCoder2-7b | 1 RenameVariable | 74.69 vs 75.88 (-1.19) | Tab. 2 |
| deepseek-coder-1.3b | 13 ModifyConstant | 83.61 vs 90.85 (-7.24) | Sect. 5.1, Tab. 3 |
| deepseek-coder-1.3b | toutes règles | 92.63 vs 95.42 (-2.79) | Sect. 5.2, Tab. 4 |

- Utilité préservée : 135 modèles sur 138 perdent au plus 1 % d'accuracy, max 1.5 % (Section 1).
- Règle 1 = plus forte baisse de MIA pour 6 modèles sur 8 (Section 5.1) ; ATE causal MIN_K de
  Règle 1 entre -0.05 (CodeGPT) et -0.92 (Mellum-4b) (Section 5.3, Tab. 6-7).
- Combiner toutes les règles ne fait pas mieux que la Règle 1 seule pour 5 modèles sur 8
  (Section 5.2).
- Les modèles 7B sont moins sensibles (impact < 1.54 %, Section 5.1).
- CodeGen : certaines règles (6, 13, 18, 22) augmentent le succès des MIA (Règle 13 : LOSS +4.26).

## 6. Limites et biais

- Cadre fine-tuning, pas pré-entraînement (Section 2) ; petits jeux de données.
- Java seulement ; MIA de base (LOSS, MIN_K, ZLIB) uniquement, pas de méthode par voisinage.
- AUC de départ très élevées (fine-tuning de plusieurs époques), donc pas représentatives du
  pré-entraînement.
- Biais temporel : absent par construction (membres / non-membres = split aléatoire train / test
  du même corpus), ce qui est un bon point mais rend le cadre éloigné de l'audit d'un LLM
  pré-entraîné.
- Pas de TPR à faible FPR ; tableaux de différences sans test de significativité sur les AUC.
- Incohérences de nommage des règles entre Tableau 1 et Section 5.3.

## 7. Réutilisable pour CodeTrace

- Catalogue de 23 transformations Java sémantiquement équivalentes, avec code (réutilisé de
  [18]) : https://github.com/ncsu-softmax/mia_codetrans_causal
- Liste de confondeurs à contrôler (taille, profondeur AST, identifiants, complexité).
- Résultat utile pour notre direction : renommer les identifiants est la perturbation qui
  déplace le plus la vraisemblance d'un code mémorisé ; c'est donc un bon candidat de
  perturbation pour notre score authentique vs perturbé.

## 8. Idées d'expériences

- Utiliser les règles SECT comme générateur de voisins (au lieu de les appliquer au training) :
  si le modèle a vu l'original, sa log-vraisemblance doit chuter plus fortement sous Règle 1
  (RenameVariable) que sous des règles de contrôle de flot.
- Mesurer l'écart authentique moins perturbé par famille de règle (nommage / instruction /
  expression) et par modèle.
- Piste suggérée par les auteurs (Section 6.1 #2) : pondérer différemment les tokens
  d'identifiants dans le score MIA.
- Tester la robustesse de nos scores à du code membre "obfusqué" (renommé) pour évaluer le
  scénario adversarial.
