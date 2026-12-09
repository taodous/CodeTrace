# Fiche : Hallinan et al. 2025, The Surprising Effectiveness of Membership Inference with Simple N-Gram Coverage

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/mia-boite-noire/hallinan2025-ngram-coverage.pdf, arXiv 2508.09603v2. Le Tableau 1 est mal
aligné par pdftotext : l'attribution ligne / modèle ci-dessous est reconstruite d'après l'ordre des
modèles et le nombre de lignes par bloc, à revérifier visuellement avant citation dans le rapport.)

## 1. Référence (BibTeX)

```bibtex
@inproceedings{hallinan2025ngram,
  author    = {Hallinan, Skyler and Jung, Jaehun and Sclar, Melanie and Lu, Ximing and
               Ravichander, Abhilasha and Ramnath, Sahana and Choi, Yejin and
               Karimireddy, Sai Praneeth and Mireshghallah, Niloofar and Ren, Xiang},
  title     = {The Surprising Effectiveness of Membership Inference with Simple N-Gram Coverage},
  booktitle = {Conference on Language Modeling (COLM)},
  year      = {2025},
  eprint    = {2508.09603},
  archivePrefix = {arXiv}
}
```

## 2. Problème et hypothèse (3 phrases)

Les MIA de l'état de l'art (loss, zlib, Min-K%, Min-K%++) exigent les logprobs ou les états cachés,
ce qui exclut les modèles accessibles seulement par API comme GPT-4 (Abstract, Section 1).
Les auteurs proposent une attaque qui n'utilise que le texte généré : on donne au modèle un préfixe
du document candidat, on échantillonne plusieurs continuations et on mesure leur recouvrement
n-gram avec le vrai suffixe (Section 3.2). Hypothèse : un modèle régénère plus fidèlement le texte
qu'il a vu à l'entraînement que du texte non vu (Section 3.2).

## 3. Méthode

Algorithme 1 (p. 4). Préfixe $x_{\le k}$, prompt d'instruction $p$, $d$ générations :
$$o^{(i)} \sim M(\cdot \mid p, x_{\le k}),\quad S^{(i)} = \mathrm{sim}(o^{(i)}, x_{>k}),\quad
S_{agg} = \mathrm{agg}(\{S^{(i)}\}_{i=1}^d),\quad \text{membre si } S_{agg} > \tau.$$

Similarités (Section 3.3, p. 4-5) :
- Coverage : proportion des mots de $x_2$ couverts par un n-gram de longueur $\ge L$ présent dans $x_1$ :
  $$\mathrm{Cov}_L(x_1,x_2)=\frac{\sum_{w\in x_2}\mathbb{1}[\exists g \subset x_1,\ |g|\ge L,\ w\in g,\ g\subset x_2]}{|x_2|}\in[0,1]$$
- Creativity Index (Lu et al., 2024), signe inversé : $-\sum_{L=A}^{B}(1-\mathrm{Cov}_L(x_1,x_2))$.
- LCS : longueur de la plus longue sous-chaîne commune, en caractères (LCSc) ou en mots (LCSw), non normalisée.

Agrégation : max, min, moyenne, médiane ; **max** retenu dans toutes les expériences (Annexe C.1,
p. 19), car les faux positifs (non-membres reproduits fidèlement) sont jugés rares (Section 3.3).

Accès requis : **texte généré uniquement** (pas de logprobs, ni du prompt ni de la complétion),
échantillonnage avec température contrôlable. Pas de modèle de référence ni de paraphraseur.

Hyperparamètres (Section 4.4 et Annexe C.1) : préfixe = 50 % des mots, longueur de génération
limitée au nombre de tokens du suffixe, température 1.0, top-p 0.95, $d = 100$ (BookMIA) ou 50
(autres). Prompts en Tableau 6 (p. 20), par ex. "Continue the generation as closely to verbatim as
possible." Sélection des hyperparamètres sur 5 % de validation (Section 4).

## 4. Setup

- Modèles : LLaMA 1 (7B à 65B), GPT-3.5 Instruct, GPT-3.5 Turbo 0125 et 1106, GPT-4 Turbo,
  GPT-4o, GPT-4o mini, Tülu 1 et 1.1 ; en annexe Pythia (1.4B à 12B) et OLMo 1B / 7B (+ SFT,
  Instruct) (Section 4.1, Annexe A.1).
- Datasets : BookMIA (494 extraits), WikiMIA (497 extraits), WikiMIA-24, WikiMIA2024 Hard (nouveau,
  2000 items), Tülu Mix (nouveau, fine-tuning, 924 membres / 928 non-membres) ; en annexe Pile
  (MIMIR, 1800) et Dolma / Paloma (1800) (Section 4.2, Annexes A.2, B.4, D).
- Membres / non-membres : temporels pour BookMIA et WikiMIA (avant cutoff vs après 2023) ;
  WikiMIA2024 Hard = même article Wikipedia, version fin 2016 (membre) vs version éditée en 2024+
  (non-membre), filtrée sur distance d'édition > 0.5 et écart de longueur < 20 % (Annexe D.1) ;
  Tülu = datasets retenus vs testés mais non retenus dans le mix, longueurs appariées par bins
  (Annexe D.2) ; Pile = train vs test IID ; Dolma vs Paloma dédupliqué.
- Baselines : DE-COP (boîte noire), Loss, Reference Loss, zlib, Min-K% (boîte blanche).
- Métrique : AUROC seulement (Section 4.5). **Pas de TPR à faible FPR, pas d'intervalles de confiance.**

## 5. Résultats clés (AUROC, Coverage sauf mention)

| Setting | Modèle | N-gram Cov | Meilleur boîte blanche | DE-COP | Source |
|---|---|---|---|---|---|
| BookMIA | GPT-3.5 Instruct | 0.91 (LCSw 0.93) | n/a | 0.68 | Tab. 2, p. 8 |
| BookMIA | GPT-3.5-0125 | 0.84 | n/a | 0.84 | Tab. 2, p. 8 |
| WikiMIA-24 | GPT-4 Turbo (lecture à revérifier) | 0.84 | n/a | 0.56 | Tab. 1, p. 7 |
| WikiMIA-24 | GPT-4o (lecture à revérifier) | 0.83 | n/a | 0.50 | Tab. 1, p. 7 |
| WikiMIA2024 Hard | GPT-4o (lecture à revérifier) | 0.55 | n/a | 0.51 | Tab. 1, p. 7 |
| WikiMIA2024 Hard | LLaMA-65B | 0.64 | 0.58 (MinK) | 0.51 | Tab. 1, p. 7 |
| Tülu (fine-tuning) | Tülu-65B | 0.85 (Cre 0.86) | 0.92 (Loss, MinK) | 0.45 | Tab. 3, p. 8 |
| Pile | Pythia 12B | 0.54 | 0.62 (R-Loss) | 0.50 | Tab. 4, p. 18 |
| Dolma | OLMo-7B | 0.54 | 0.53 (R-Loss) | 0.5 | Tab. 5, p. 18 |

Constats textuels : 95 % de la performance boîte blanche sur WikiMIA / LLaMA, 91 % sur WikiMIA-24 ;
meilleur que la boîte blanche sur WikiMIA2024 Hard (Section 4.6, p. 8-9). Coverage et Creativity
battent LCS. La performance croît avec $d$ (10 à 100), le meilleur ratio de préfixe est 50 % à
budget fixe, température optimale proche de 1.0 (Section 4.7, Figure 2, p. 9-10, BookMIA / GPT-3.5).
Coût : budget de tokens $\approx d \cdot n$ contre $\approx 100n$ pour DE-COP, DE-COP 2.6 fois plus
lent (Section 4.6). Les modèles récents (GPT-4o) paraissent plus robustes (Abstract).

## 6. Limites et biais

- **Biais temporel** : WikiMIA, WikiMIA-24 et BookMIA sont temporels ; les auteurs le reconnaissent
  (notes 3 et 4, p. 6). Les AUC élevées sur ces benchmarks peuvent donc refléter le décalage de
  distribution. Sur les benchmarks IID (Pile, Dolma) le score tombe à 0.52 à 0.54 (Tab. 4, 5).
- WikiMIA2024 Hard réduit le biais de sujet mais garde un biais temporel (version 2016 vs 2024).
- Aucune métrique à faible FPR ni intervalle de confiance ; sous-échantillons de ~500 exemples.
- Hyperparamètres (préfixe, température, $d$) ablatés uniquement sur BookMIA / GPT-3.5.
- Dépend de la capacité du modèle à suivre l'instruction "continue verbatim" ; les modèles chat
  peuvent refuser ou paraphraser.
- Texte naturel seulement : aucune évaluation sur du code (Code Alpaca n'apparaît que comme
  sous-ensemble de Tülu, Tableau 8, p. 21).

## 7. Réutilisable pour CodeTrace

- Code et données : https://github.com/shallinan1/NGramCoverageAttack (note 1, p. 1).
- Pipeline directement transposable aux API fermées qui ne renvoient pas les logprobs du prompt.
- Métriques Coverage / Creativity / LCS à adapter à la tokenisation du code (tokens lexicaux
  plutôt que mots séparés par espaces).
- Protocole WikiMIA2024 Hard (versions anciennes vs récentes d'un même document) transposable au
  code : version d'un fichier avant cutoff vs version modifiée après cutoff dans le même dépôt.

## 8. Idées d'expériences

1. N-gram coverage sur code : préfixe = signature + premières lignes d'une fonction, suffixe = corps ;
   mesurer Coverage au niveau des tokens lexicaux (après normalisation des espaces).
2. Combiner avec le protocole authentique vs perturbé : comparer la couverture obtenue avec un
   préfixe authentique et avec un préfixe perturbé (renommage) ; un membre devrait perdre plus.
3. Courbe AUC vs $d$ (5, 10, 20, 50) pour chiffrer le coût API par extrait.
4. Comparer sur open-weights la couverture n-gram et Min-K%++ sur les mêmes extraits pour estimer
   la perte due au passage boîte noire.
5. Baseline temporelle obligatoire (classifieur sans le modèle) sur le même split.
