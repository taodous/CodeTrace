# Fiche : He et al. 2025, Towards Label-Only Membership Inference Attack against Pre-trained Large Language Models (PETAL)

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/mia-boite-noire/he2025-petal.pdf, arXiv 2502.18943v1. Mise en page 2 colonnes : les
tableaux 3, 5, 12 et 13 sont extraits avec un décalage d'une ligne entre libellés et valeurs ;
l'alignement ci-dessous est reconstruit, à revérifier visuellement avant citation. Pages = pages
du PDF.)

## 1. Référence (BibTeX)

```bibtex
@article{he2025petal,
  author  = {He, Yu and Li, Boheng and Liu, Liu and Ba, Zhongjie and Dong, Wei and
             Li, Yiming and Qin, Zhan and Ren, Kui and Chen, Chun},
  title   = {Towards Label-Only Membership Inference Attack against Pre-trained
             Large Language Models},
  journal = {arXiv preprint arXiv:2502.18943},
  year    = {2025}
}
```

Affiliations : Zhejiang University, Nanyang Technological University. Venue de publication non
précisée dans le PDF arXiv. Code : https://zenodo.org/records/14725819 (note 1, p. 1).

## 2. Problème et hypothèse (3 phrases)

Les API commerciales ne renvoient que le texte généré ("label-only"), et les attaques label-only
existantes (robustesse aux perturbations, Tang et al.) sont quasi aléatoires sur des LLM
pré-entraînés, car chaque exemple n'est vu qu'une à trois fois et les perturbations au niveau des
tokens sont trop grossières (Section 3.3, Tableau 1, p. 4). PETAL approxime la probabilité de chaque
token vrai $t_i$ par la similarité sémantique entre $t_i$ et le premier token généré $\hat t_i$ par le
modèle cible à partir du préfixe $t_{<i}$, puis calcule une perplexité approchée (Section 4).
Hypothèse : seul le premier token généré porte un signal d'appartenance (les erreurs s'accumulent
ensuite), et un token généré sémantiquement proche du vrai token indique une forte probabilité de
ce dernier (Sections 4.1 et 4.2).

## 3. Méthode

Algorithme 1 (p. 6). Pour chaque position $i$ de $x=t_1\dots t_n$ : requête au modèle cible avec
le préfixe $t_{<i}$, génération d'**un seul token** $\hat t_i$ (greedy par défaut), similarité
$s_i=\mathrm{sim}(t_i,\hat t_i)$ = produit scalaire des embeddings normalisés d'un sentence
transformer (all-MiniLM-L6-v2) (Section 5.1, p. 8).

Calibration sur un modèle substitut open-weights (GPT-2 xl), où les vraies logprobs sont
disponibles : régression linéaire univariée de $\log p_{sur}(t_i\mid t_{<i})$ sur $s_i$ (axe
similarité en échelle log d'après la Figure 3, p. 6), d'où $(\alpha,\beta)$. Pente 3.47 à 3.83,
ordonnée -0.57 à -0.78 selon le substitut (Tableau 2, p. 6), corrélation de Pearson moyenne 0.765
(p < 0.001) sur WikiMIA (Section 4.2).

Score (Équation 4, Section 4.3) :
$$\log\tilde p(t_i\mid t_{<i})=\alpha\, s_i+\beta,\qquad
\tilde P(x)=\exp\Big(-\tfrac{1}{n}\sum_{i=1}^{n}\log\tilde p(t_i\mid t_{<i})\Big),$$
membre si $\tilde P(x)$ est sous un seuil.

Accès requis : **texte généré seulement**, mais avec contrôle fin du préfixe (complétion
d'un préfixe arbitraire, un token de sortie). Un modèle substitut open-weights et un sentence
transformer sont nécessaires. Aucun modèle de référence entraîné sur des données proches.

Coût (Section 8, p. 14) : $n$ requêtes pour un texte de $n$ tokens, $\approx n(n-1)/2$ tokens
d'entrée au total, réductible à $\approx (n-1)(n+2)/8$ en ne scorant que la fin du texte
(Tableaux 6 et 7, p. 10). Exemple donné : 0.003 dollar pour 128 tokens sur GPT-3.5-Turbo-Instruct.

## 4. Setup

- Modèles cibles : Pythia-6.9B, OPT-6.7B, LLaMA2-13B, Falcon-7B (WikiMIA) ; Pythia 160M à 6.9B
  (MIMIR) ; fine-tunés LLaMA-Doctor (LLaMA-3.2-3B) et OPT-History ; fermés Gemini-1.5-Flash et
  GPT-3.5-Turbo-Instruct (Sections 5.1, 5.4, 7).
- Datasets : WikiMIA (temporel), MIMIR (Pile train vs test, 7 sous-ensembles dont **GitHub**),
  WikiMIA mis à jour avec cutoff mars 2024 pour les modèles fermés (Section 7, Annexe A).
- Membres / non-membres : temporel pour WikiMIA ; IID train / test pour MIMIR ; pour les modèles
  fermés, Wikipedia avant / après mars 2024, membres **supposés** (Annexe A, pas de vérité terrain).
- Textes tronqués à 32 mots dans les expériences principales (Section 5.1, p. 8).
- Baselines : PPL, référence (GPT-2 xl), zlib, voisinage (10 voisins), Min-K% (k = 20) ;
  label-only : robustesse + WS / RS / BT (Tang et al.).
- Métriques : AUC, balanced accuracy, **TPR@1%FPR**. 3 runs pour les décodages stochastiques.

## 5. Résultats clés

| Setting | Modèle | PETAL | Meilleure baseline logits | Label-only (meilleure) | Source |
|---|---|---|---|---|---|
| WikiMIA, AUC | Pythia-6.9B | 0.64 | 0.66 (Min-K%, voisinage) | 0.51 | Tab. 3, p. 8 |
| WikiMIA, TPR@1% | Pythia-6.9B | 4.9 % | 8.8 % (Min-K%) | 1.0 % | Tab. 3, p. 8 |
| MIMIR GitHub, AUC | Pythia-6.9B | 0.87 | 0.88 (PPL, Min-K%) | 0.78 (RS) | Tab. 4, p. 8 |
| MIMIR GitHub, TPR@1% | Pythia-6.9B | 44.4 % | 48.8 % (PPL) | 35.6 % | Tab. 5, p. 9 |
| MIMIR moyenne, AUC | Pythia-6.9B | 0.67 | 0.70 (PPL) | 0.55 | Tab. 4, p. 8 |
| MIMIR arXiv, AUC | Pythia-6.9B | 0.58 | 0.69 (voisinage) | 0.55 | Tab. 4, p. 8 |
| WikiMIA-2024, AUC / TPR@1% | GPT-3.5-Turbo-Instruct | 0.67 / 4.2 % | n/a | n/a | Tab. 14, p. 14 |
| WikiMIA-2024, AUC / TPR@1% | Gemini-1.5-Flash | 0.61 / 2.5 % | n/a | n/a | Tab. 14, p. 14 |
| Fine-tuning, AUC | LLaMA-Doctor | 0.87 | 0.86 (PPL) | 0.65 | Tab. 11, p. 12 |

Analyses (Section 5.3) : utiliser plus d'un token généré par requête dégrade l'AUC (Figure 4,
p. 11) ; robuste au choix du substitut (variation d'AUC < 0.06, Figure 5), du décodage (Tableau 8)
et du sentence transformer (Tableau 10) ; l'AUC croît avec la longueur (64 à 256 mots, Figure 6).
Robustesse aux paraphrases (Tableau 12) et quasi pas d'effet de la déduplication (Tableau 13).
Les attaques par robustesse ne fonctionnent que sur GitHub, attribué à la difficulté du code non vu
(Section 5.2, p. 9).

## 6. Limites et biais

- **Biais temporel** : WikiMIA et l'étude sur modèles fermés reposent sur un cutoff de date ; les
  AUC 0.67 / 0.61 sur GPT-3.5 / Gemini peuvent refléter un décalage de distribution, sans baseline
  sans modèle. Les membres des modèles fermés sont présumés (Annexe A).
- MIMIR GitHub : AUC élevées pour toutes les méthodes, y compris PPL ; Duan et al. (2024) signalent
  un possible décalage de distribution sur ce sous-ensemble (non discuté ici).
- Coût quadratique en longueur ($n$ requêtes) ; textes de 32 mots en principal.
- Exige une API de **complétion** de préfixe brut (GPT-3.5-Turbo-Instruct) ; les API chat (GPT-5,
  Gemini 2.5) n'acceptent pas toujours de continuer un préfixe arbitraire d'un seul token sans
  reformulation, ce qui casse l'hypothèse du premier token.
- Similarité sémantique d'un token isolé par un sentence transformer anglais : sens douteux pour
  des tokens de code (ponctuation, indentation, identifiants) ; PETAL échoue déjà sur arXiv (LaTeX)
  (Section 5.2, p. 9).
- Dépend d'un substitut ; régression calibrée sur texte naturel.

## 7. Réutilisable pour CodeTrace

- Code : https://zenodo.org/records/14725819.
- Seule méthode des trois qui approxime une **perplexité par token** en boîte noire : permet de
  réutiliser Min-K% / Min-K%++ / comparaison de voisins avec $\log\tilde p$ à la place des logprobs.
- Résultat GitHub de MIMIR (Tableaux 4, 5) : premier indice que la méthode marche sur du code.
- Option "scorer seulement les $m$ derniers tokens" pour réduire le coût API.

## 8. Idées d'expériences

1. Remplacer le sentence transformer par un embedding de code (par ex. embeddings d'entrée d'un
   modèle de code open-weights) ou par une similarité exacte (token identique ou non), et comparer.
2. Calibrer la régression sur un substitut de code (StarCoder, Qwen-Coder) plutôt que GPT-2 xl.
3. Appliquer Min-K% sur $\log\tilde p$ (tokens les moins probables) plutôt que la moyenne.
4. Authentique vs perturbé : calculer $\tilde P$ sur le code original et sur ses voisins renommés,
   score = différence (Mattern et al. 2023) sans logprobs.
5. Vérifier d'abord quelles API (GPT-5, Gemini 2.5) acceptent une complétion brute d'un token.
