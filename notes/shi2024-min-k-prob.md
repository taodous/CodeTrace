# Fiche : Shi et al. 2024, Detecting Pretraining Data from Large Language Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/mia-scores-logprobs/shi2024-min-k-prob.pdf, arXiv 2310.16789v3. Lecture : corps du papier
Sections 1 à 6 et Annexe A ; Section 7 (unlearning) survolée.)

## 1. Référence

```bibtex
@inproceedings{shi2024detecting,
  author    = {Shi, Weijia and Ajith, Anirudh and Xia, Mengzhou and Huang, Yangsibo and
               Liu, Daogao and Blevins, Terra and Chen, Danqi and Zettlemoyer, Luke},
  title     = {Detecting Pretraining Data from Large Language Models},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2024},
  eprint    = {2310.16789},
  archivePrefix = {arXiv}
}
```

Affiliations : University of Washington, Princeton University.

## 2. Problème et hypothèse (3 phrases)

Étant donné un texte et un accès boîte noire (probabilités de tokens) à un LLM dont le corpus de
pré-entraînement est inconnu, peut-on dire si le texte en faisait partie (Section 2.1) ? Les
méthodes à modèle de référence entraîné sur des données "shadow" sont irréalistes pour le
pré-entraînement (distribution inconnue, coût), d'où le besoin d'une méthode sans référence
(Section 2.1, Challenge 1). Hypothèse : un texte non vu contient quelques tokens "aberrants" de très
faible probabilité, alors qu'un texte vu en contient moins (Section 3).

## 3. Méthode

Soit $x = x_1, \dots, x_N$. On garde l'ensemble $\text{Min-K\%}(x)$ des $k\%$ tokens de plus faible
probabilité conditionnelle, puis (Section 3, équation 1) :

$$
\text{MIN-K\% PROB}(x) = \frac{1}{E} \sum_{x_i \in \text{Min-K\%}(x)} \log p(x_i \mid x_1, \dots, x_{i-1})
$$

avec $E = |\text{Min-K\%}(x)|$. Décision : $x$ membre si le score dépasse un seuil $\epsilon$.
Hyperparamètre : $k = 20$ choisi par balayage {10, 20, 30, 40, 50} sur un ensemble de validation
avec LLaMA "60B" (Section 4.3, sic). Pas de seuil à fixer pour l'AUC.

Baselines (Section 4.2) : PPL (attaque LOSS de Yeom et al.), Neighbor (Mattern et al. 2023), Zlib,
Lowercase et Smaller Ref (les trois de Carlini et al. 2021).

Accès requis : log-probabilités de **chaque token du texte fourni** (logprobs du prompt), une seule
passe forward. Pas de modèle de référence, pas d'entraînement.
Le papier applique la méthode à GPT-3 (text-davinci-003, Section 5) ; la manière d'obtenir les
logprobs du texte via l'API n'est pas précisée dans les parties lues.

## 4. Setup

- **WikiMIA** (Section 2.2) : membres = événements Wikipedia créés avant 2017 (le texte dit aussi
  "pre-2016"), non-membres = pages d'événements créées après le 1er janvier 2023. 394 + 394
  exemples. Longueurs 32, 64, 128, 256 ; réglages "original" et "paraphrase" (paraphrase par
  ChatGPT).
- Modèles : Pythia-2.8B, GPT-NeoX-20B, LLaMA-30B, LLaMA-65B, OPT-66B (Table 1) ; LLaMA 7B à 65B pour
  l'effet de taille (Figure 2a).
- **Livres sous copyright** (Section 5) : validation = 50 livres mémorisés par ChatGPT (positifs,
  d'après Chang et al. 2023) vs 50 livres parus en 2023 (négatifs), 100 extraits de 512 mots par
  livre ; test = 100 livres de Books3, cible GPT-3 text-davinci-003.
- **Contamination contrôlée** (Section 6.1) : LLaMA 7B continué 1 epoch (lr 1e-4) sur RedPajama
  + 200 exemples insérés par tâche (BoolQ, IMDB, TruthfulQA, CommonsenseQA), 200 négatifs par tâche.
  27M tokens, 0,1 % de contaminants. Ici, le label membre est exact (contrôle de l'entraînement).
- Métriques : AUC, TPR@5%FPR (Section 4.1). Pas de TPR@1%FPR, pas d'intervalle de confiance.

## 5. Résultats clés

| Cadre | Modèle | Min-K% | Meilleure baseline | Source |
|---|---|---|---|---|
| WikiMIA, AUC moyenne (10 colonnes) | 5 modèles | 0,72 | PPL 0,67 | Table 1, p. 6 |
| WikiMIA original, AUC | LLaMA-65B | 0,74 | Smaller Ref 0,74 | Table 1, p. 6 |
| WikiMIA original, AUC | Pythia-2.8B | 0,67 | Zlib 0,65 | Table 1, p. 6 |
| WikiMIA, TPR@5%FPR moyen | 5 modèles | 22,2 % | Zlib 20,6 % | Table 6, p. 19 |
| Livres (validation), AUC | GPT-3 davinci-003 | 0,88 | PPL 0,84 | Figure 3, p. 7 |
| Contamination, AUC moyenne | LLaMA 7B finetuné | 0,86 | PPL 0,84 | Table 3, p. 8 |
| Contamination, TPR@5%FPR moyen | LLaMA 7B finetuné | 46 % | PPL 42 % | Table 7, p. 19 |

Autres constats : AUC croît avec la taille du modèle et la longueur du texte (Figure 2, Section 4.4) ;
AUC croît avec le nombre d'occurrences et le learning rate (Figure 5c, Table 4 : par ex. BoolQ 0,64
à lr 1e-5 contre 0,91 à 1e-4) ; la difficulté selon la taille du corpus dépend de si les
contaminants sont des outliers (Figure 5a vs 5b, Section 6.2). Le gain de Min-K% sur PPL est
modeste (quelques points d'AUC), et sans test statistique.

## 6. Limites et biais

- **Biais temporel majeur dans WikiMIA** : membres = pages d'avant 2017, non-membres = pages
  post-2023. Un classifieur temporel (thèmes, entités, style) pourrait séparer les deux sans aucune
  MIA. Le papier ne fournit pas cette baseline (c'est le point attaqué par Duan et al. 2024).
- Même biais pour le cas "livres" (livres 2023 vs livres anciens connus mémorisés).
- Le seul cadre sans biais de distribution est la contamination contrôlée (Section 6), mais avec un
  finetuning d'1 epoch à lr élevé, plus favorable qu'un vrai pré-entraînement.
- $k$ réglé sur un seul modèle ; pas d'intervalles de confiance ni de TPR à 1 % FPR.
- Aucune expérience sur du code.
- Les 394 paires WikiMIA forment un petit échantillon.

## 7. Réutilisable pour CodeTrace

- Score trivial à implémenter (fonction pure sur un vecteur de logprobs de tokens) : à mettre dans
  src/codetrace/attacks avec PPL et zlib.
- Protocole de benchmark "dynamique" par date de création, transposable aux dépôts GitHub (date du
  premier commit vs cutoff du modèle), en gardant en tête le biais temporel.
- Réglage "paraphrase" = analogue de nos perturbations de code (renommage, reformatage) : mesure si
  le score survit à des modifications sémantiquement neutres.
- Site projet : swj0419.github.io/detect-pretrain.github.io (lien GitHub du code non relevé dans le
  texte lu).

## 8. Idées d'expériences

1. Balayer $k \in \{5, 10, 20, 30, 50, 100\}$ sur du code : la distribution des tokens de faible
   probabilité est différente (identifiants, littéraux) de celle du texte naturel.
2. Calculer Min-K% sur l'authentique et sur chaque perturbation, et utiliser la **différence**
   comme score (fusion avec l'idée de Mattern et al.).
3. Mesurer l'effet longueur (nombre de tokens du snippet) et taille de modèle sur une même famille
   (par ex. plusieurs tailles d'un modèle de code ouvert).
4. Reproduire un cadre "contamination contrôlée" sur du code : finetuner un petit modèle de code sur
   un corpus où l'on insère des fonctions choisies, pour avoir des labels exacts sans biais temporel.
5. Baseline obligatoire : classifieur vieux code / code récent sans accès au modèle.
