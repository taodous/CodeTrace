# Fiche : Jiang, Li, Huang, Treude, Su, Wang 2025, Effective Code Membership Inference for Code Completion Models via Adversarial Prompts

Statut : lue le 2026-11-23. Source : PDF local via pdftotext (mode brut, la version -layout
contient des lignes trop longues). Les figures (Fig. 8 à 12) sont illisibles dans l'extraction :
seuls les chiffres cités dans le texte et les Tableaux I à III sont rapportés.

## 1. Référence

```bibtex
@inproceedings{jiang2025advprompt,
  author    = {Jiang, Yuan and Li, Zehao and Huang, Shan and Treude, Christoph and
               Su, Xiaohong and Wang, Tiantian},
  title     = {Effective Code Membership Inference for Code Completion Models via
               Adversarial Prompts},
  booktitle = {Proceedings of the 40th IEEE/ACM International Conference on Automated
               Software Engineering (ASE 2025)},
  year      = {2025},
  eprint    = {2511.15107},
  archivePrefix = {arXiv}
}
```
"Author's version accepted at ASE 2025" (p. 1) ; numéro d'édition ASE non vérifié.

## 2. Problème et hypothèse (3 phrases)

Les MIA black/gray-box sur modèles de complétion de code reposent sur des shadow models coûteux
(GOTCHA) ou des heuristiques (GT-Match, perplexité) peu efficaces sur de gros modèles
(Sections I et II-A). Hypothèse (Section II-B) : pour un échantillon membre, la complétion du
modèle reste stable et proche de la vérité terrain quand on applique au préfixe des
perturbations préservant la sémantique ; pour un non-membre, elle varie davantage. On mesure
cette stabilité sur 11 variantes perturbées et on apprend un classifieur sur ces signaux.

## 3. Méthode

Donnée = paire $(x, y)$ : préfixe de code $x$, complétion attendue $y$. Le modèle cible produit
$\hat{y} = M(x)$ et $\hat{y}_i = M(x'_i)$ pour 11 variantes $x'_i$ (Algorithme 1).

Cinq perturbations préservant la sémantique (Section IV-A) :
1. IDC (Inserting Dead Control branches) : branche à prédicat statiquement faux
   (`if False:` ou `if "key" != "key":`) contenant une affectation fictive ou une instruction
   existante ; 4 formes, 2 tirées par entrée (Fig. 3).
2. IRV (Inserting Redundant Variable declarations) : `new_var = exist_var` ou `new_var = 739`,
   jamais utilisée (Fig. 4).
3. VR (Variable and method Renaming) : renommage de toutes les occurrences d'un identifiant
   avec un suffixe numérique aléatoire.
4. IDP (Inserting Debug Print statements) : `print("Debug: ...")` en début de méthode ou après
   une déclaration (Fig. 5).
5. IDL (Inserting Dead Loops) : `for _ in range(5, 3):`, `while False:`, `while "key" != "key":`
   avec corps no-op (Fig. 6).
Variantes : 2 IDC, 2 IRV, 2 VR, 2 IDP, 3 IDL = 11 ; une seule transformation par variante.

Features (Section IV-B), vecteur de dimension 27 :
$$\text{sim}(a,b) = \frac{v(a)\cdot v(b)}{\lVert v(a)\rVert\,\lVert v(b)\rVert},\quad
v = \text{CodeBERT moyenné (768 d)}$$
$$\Delta\text{PPL}(\hat{y}_i) = \frac{\text{PPL}(\hat{y}_i) - \text{PPL}(\hat{y})}{\text{PPL}(\hat{y})},\quad
\text{PPL}(w_{1:N}) = \exp\Big(-\frac{1}{N}\sum_{i} \ln P(w_i \mid w_{<i})\Big)$$
$$\phi(x,y) = [\text{sim}(y,\hat{y}), \text{sim}(y,\hat{y}_1..\hat{y}_{11}), \mu_{\text{sim}}, \sigma_{\text{sim}},
\Delta\text{PPL}_{1..11}, \mu_{\Delta\text{PPL}}, \sigma_{\Delta\text{PPL}}]$$
Classifieur : MLP 3 couches cachées de 512, ReLU, dropout, entropie croisée (Section IV-B.2).

Accès requis : sorties générées du modèle et probabilités des tokens **générés** (perplexité des
complétions), pas les logprobs du prompt. Mais il faut des exemples membres connus pour entraîner
le classifieur (20 % de $D_{in}$ par défaut, Section III-A).

## 4. Setup

- Modèles (Section V-D) : Code Llama 7B (principal), Deepseek-Coder 7B, StarCoder2 7B, Phi-2
  2.7B, WizardCoder 7B. Tous **fine-tunés** sur $D_{in}$ (5 époques, LoRA pour les 7B).
- Données (Section V-A) : APPS (5 000 solutions d'entraînement = membres, 3 765 de test =
  non-membres) et HumanEval (82 / 82, découpage aléatoire). Python.
- Vérification de fuite : pas de correspondance exacte de HumanEval / APPS dans The Stack v2
  (seul corpus traçable, StarCoder2).
- Attaquant : connaît 20 % des membres (positifs d'entraînement du classifieur) ; évaluation sur
  les 80 % restants et des non-membres disjoints.
- Baselines : GOTCHA, GT-Match, PPL-Rank, BUZZER-b. Métriques : TPR, FPR (à un seuil), AUC.

## 5. Résultats clés

| Modèle | Dataset | AdvPrompt-MIA AUC | Meilleure baseline AUC | Source |
|---|---|---|---|---|
| Code Llama 7B | HumanEval | 0.97 (TPR 0.85, FPR 0.05) | 0.58 (GOTCHA) | Tab. I |
| Code Llama 7B | APPS | 0.95 (TPR 0.90, FPR 0.14) | 0.58 (PPL-Rank) | Tab. I |
| Deepseek-Coder 7B | HumanEval / APPS | 0.91 / 0.89 | non évaluée | Tab. II |
| StarCoder2 7B | HumanEval / APPS | 0.92 / 0.91 | non évaluée | Tab. II |
| WizardCoder 7B | HumanEval / APPS | 0.95 / 0.81 | non évaluée | Tab. II |

- Ablation (Section VI-B, Fig. 9) : retirer une perturbation fait perdre 3.1 à 16.5 % d'AUC sur
  HumanEval, 3.2 à 4.2 % sur APPS ; IDL (boucles mortes) est la plus importante.
- Feature la plus utile : l'écart-type des similarités $\sigma_{\text{sim}}$ (Fig. 8).
- Transfert inter-modèles jusqu'à 0.97 (Code Llama vers Deepseek, HumanEval) (Fig. 10).
- Transfert inter-datasets : APPS vers HumanEval 0.94 pour Code Llama, HumanEval vers APPS
  0.68 à 0.78 (Tab. III).
- 5 % de membres connus suffisent pour 0.79 d'AUC sur APPS (Section VI-E, Fig. 12).
- Aucun TPR à faible FPR (1 % ou 5 %) n'est rapporté.

## 6. Limites et biais

- Cadre fine-tuning 5 époques sur de petits jeux : mémorisation forte, loin du pré-entraînement
  (les auteurs le reconnaissent, Section VIII).
- Exige des membres labellisés pour entraîner le classifieur : inapplicable tel quel à un audit
  de pré-entraînement sans labels (sauf transfert, Tab. III).
- HumanEval : 82 exemples par classe, AUC très incertaines, pas d'IC.
- Biais temporel : absent (split aléatoire du même benchmark) ; en revanche distribution
  différente APPS train / test possible (non discuté).
- Baselines PPL-Rank et BUZZER-b à 0.50 : comparaison peu exigeante (pas de Min-K%, zlib,
  Neighbour).
- Similarité via CodeBERT : dépend du choix de l'encodeur (Section VIII).

## 7. Réutilisable pour CodeTrace

- Les 5 perturbations (IDC, IRV, VR, IDP, IDL) et l'Algorithme 1 : simples à implémenter pour
  Python. Code : https://github.com/YuanJiangGit/MIA_Adv (lien affiché "MIA Adv" dans le PDF,
  underscore probable).
- Signal de stabilité de la complétion sous perturbation : ne demande que le texte généré (et
  éventuellement les logprobs des tokens générés), donc compatible avec GPT-5 / Gemini.
- Idée des features d'agrégat ($\mu$, $\sigma$ des similarités) comme score non supervisé.

## 8. Idées d'expériences

- Version non supervisée : score $= \sigma_{\text{sim}}$ ou $\mu_{\text{sim}}$ seul (pas de
  classifieur), à comparer aux scores loss / Min-K% sur nos modèles open-weights.
- Appliquer le protocole aux API fermées : complétions de préfixes authentiques vs perturbés.
- Mesurer quelles perturbations conservent le signal en pré-entraînement (et non fine-tuning).
- Tester le transfert d'un classifieur entraîné sur un modèle open-weights vers une API fermée.
