# Fiche : Fu et al. 2024, Membership Inference Attacks against Fine-tuned Large Language Models via Self-prompt Calibration (SPV-MIA)

Statut : lue le 2026-12-27, en entier (Sections 1 à 6, Annexes A.4 à A.6), sur le PDF arXiv
2311.06062v4 (26 nov. 2024) via pdftotext. Les tableaux cités ont été lus dans le texte extrait, où
leurs colonnes sont lisibles. Les figures 1, 3, 4 et 5 sont des graphiques : leurs valeurs ne sont
pas reprises. Les formules de la Section 4.3 sont lisibles, sauf quelques indices.

## 1. Référence

```bibtex
@inproceedings{fu2024spvmia,
  author    = {Fu, Wenjie and Wang, Huandong and Gao, Chen and Liu, Guanghua and Li, Yong and
               Jiang, Tao},
  title     = {Membership Inference Attacks against Fine-tuned Large Language Models via
               Self-prompt Calibration},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2024},
  eprint    = {2311.06062},
  archivePrefix = {arXiv}
}
```
Affiliations : Huazhong University of Science and Technology, Tsinghua University.
Code : https://github.com/tsinghua-fib-lab/NeurIPS2024_SPV-MIA (abstract).

## 2. Problème et hypothèse (3 phrases)

Les attaques à modèle de référence (LiRA) donnent de bons résultats, mais seulement si l'attaquant
dispose de données de même distribution que l'entraînement, ce qui est irréaliste (Section 1,
Fig. 1a). Les attaques sans référence supposent que les membres ont une probabilité plus élevée, ce
qui n'est vrai que pour un modèle en surapprentissage (Section 1, Fig. 1b). Hypothèse : la
mémorisation, qui précède le surapprentissage, se voit comme un maximum local de la probabilité
autour du texte membre, et une référence construite à partir des générations du modèle cible
suffit à calibrer ce signal.

## 3. Méthode

Score général (Section 4.1, Éq. 5) :
$$A(x, \theta, \hat\theta) = \mathbb{1}\big[\tilde p_\theta(x) - \tilde p_{\hat\theta}(x) \ge \tau\big]$$
$\tilde p$ est la « variation probabiliste » mesurée sur le modèle cible $\theta$ et sur un modèle de
référence $\hat\theta$. C'est la calibration par la difficulté de Watson et al. (Éq. 6), appliquée à
une mesure de voisinage au lieu de la perte.

**Référence auto-générée** (PDC, Section 4.2, Éq. 7) : on prend des débuts de textes publics du même
domaine (longueur $l$), on les donne au modèle cible, on collecte ses générations, et on affine le
modèle pré-entraîné sur ces générations pour obtenir $\hat\theta$. Un seul modèle de référence.
Défaut : 10 000 requêtes au modèle cible ; 1 000 requêtes donnent des résultats comparables
(Section 5.4, Fig. 5a).

**Variation probabiliste** (PVA, Section 4.3, Éq. 8 à 10) : espérance de la dérivée seconde
directionnelle de $p_\theta$ en $x$, approchée par différence finie symétrique :
$$\tilde p_\theta(x) \approx \frac{1}{2N}\sum_{n=1}^{N}\big[p_\theta(\tilde x_n^{+}) + p_\theta(\tilde x_n^{-})\big] - p_\theta(x)$$
où $\tilde x_n^{\pm}$ est une paire de paraphrases symétriques autour de $x$. Deux générateurs :
bruit gaussien ajouté puis retranché dans l'espace des embeddings, ou masquage de 20 % des tokens
complétés par T5-base puis choix des tokens symétriques (défaut).

Lien avec le voisinage (Annexe A.4, Éq. 11) : si l'on renonce à la symétrie, $\tilde p_\theta$ se
réduit exactement au score de Mattern et al. (moyenne sur les voisins moins l'original).

Accès requis : probabilité (perte) de textes arbitraires sur le modèle cible, et une API
d'affinage du modèle pré-entraîné de même famille (Section 3.2).

## 4. Setup

- Modèles cibles : GPT-2 (1,5B), GPT-J (6B), Falcon-7B, LLaMA-7B, **affinés** 10 époques (LoRA par
  défaut, lr 1e-4, early stopping) sur Wikitext-103, AG News et XSum (Section 5.1).
- Membres / non-membres : partition du jeu d'affinage, 10 000 membres et 1 000 non-membres par jeu
  pour la cible (Annexe A.6.4, Tableau 12). Pas de biais temporel par construction.
- Données publiques du même domaine pour les débuts de textes : Wikicorpus, TLDR News, CNNDM
  (Annexe A.6.1).
- Baselines : Loss, Neighbour, DetectGPT, Min-K%, Min-K%++, LiRA-Base, LiRA-Candidate.
- Métriques : AUC, TPR@1%FPR, TPR@0.1%FPR. Pas d'intervalle de confiance.
- Aucun jeu de code. Aucune évaluation sur des données de pré-entraînement.

## 5. Résultats clés

| Résultat | Valeur | Source |
|---|---|---|
| AUC moyenne Wiki / AG News / XSum : SPV-MIA | 0.938 / 0.909 / 0.924 | Tab. 1 |
| idem, Neighbour | 0.627 / 0.603 / 0.578 | Tab. 1 |
| idem, Loss | 0.597 / 0.564 / 0.591 | Tab. 1 |
| idem, LiRA-Candidate (référence sur données du domaine) | 0.744 / 0.707 / 0.797 | Tab. 1 |
| TPR@1%FPR moyen, SPV-MIA | 46.9 % (Neighbour 2.7 à 3.5 %) | Section 5.2, Tab. 2 |
| Ablation, sans référence (PVA seule) | AUC 0.632 à 0.661 | Tab. 7 (Annexe A.5.1) |
| Ablation, sans variation (référence seule) | AUC 0.864 à 0.919 | Tab. 7 |
| Débuts de textes sans rapport avec le domaine | perte d'AUC au plus 3.6 % | Section 5.4 |
| DP-SGD, $\varepsilon = 15$ | AUC moyenne 0.774 | Tab. 3 |

Lecture de l'ablation : presque tout le gain vient de la **calibration par la référence**. La
mesure de voisinage seule reste au niveau de Neighbour (environ 0.65). Les auteurs le disent :
on peut retirer la PVA pour économiser des requêtes (Annexe A.5.1).

## 6. Limites et biais

- Cadre d'affinage 10 époques sur de petits jeux, pas de pré-entraînement : régime favorable à la
  mémorisation, comme Mattern et al.
- Le modèle de référence est affiné sur les générations du modèle cible : si celui-ci régurgite
  des membres, la référence les apprend aussi, ce qui devrait réduire le signal (non discuté).
- Exige une API d'affinage ou les poids du modèle pré-entraîné : impossible pour GPT-5 ou Gemini
  sans offre d'affinage, et sans garantie que le modèle de base est le même.
- Pas d'intervalle de confiance ni de test statistique ; 1 000 non-membres seulement pour estimer
  le TPR@0.1%FPR (environ un faux positif).
- Texte uniquement.

## 7. Ce que CodeTrace en retient

- Antériorité directe de l'idée « comparer à des voisins, puis retirer ce qu'un modèle qui n'a pas vu
  le texte ferait » : notre score n'est pas nouveau dans son principe. Notre apport doit porter sur
  le code (perturbations équivalentes vérifiables), le pré-entraînement et l'évaluation sans biais.
- L'ablation impose une baseline : la **perte corrigée de la même façon, sans perturbation**. Sinon
  un gain pourrait venir de la correction seule et non de la comparaison authentique / perturbé.
- La référence auto-générée n'est pas transposable telle quelle au pré-entraînement : on ne peut pas
  affiner « le modèle avant pré-entraînement ». D'où le choix d'une correction par régression sur
  des non-membres (voir `docs/solution.md`).
