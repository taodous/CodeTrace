# Fiche : Zhang et al. 2025, Fine-tuning can Help Detect Pretraining Data from Large Language Models (FSD)

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
PDF : papers/mia-scores-logprobs/zhang2025-fsd.pdf (arXiv 2410.10880v2, 17 mars 2025,
"Published as a conference paper at ICLR 2025", en-tête p. 1).
Lecture : Sections 1 à 6, Tableaux 1 à 8, 15, 16, 17 (annexes B, C, D.3). Tableaux 3 à 6 et 15
relus avec `pdftotext -raw` (désalignement en mode -layout). Annexes D.1, D.2 non lues.

## 1. Référence

```bibtex
@inproceedings{zhang2025fsd,
  author    = {Zhang, Hengxiang and Zhang, Songxin and Jing, Bingyi and Wei, Hongxin},
  title     = {Fine-tuning can Help Detect Pretraining Data from Large Language Models},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2025},
  eprint    = {2410.10880},
  archivePrefix = {arXiv}
}
```

Affiliation : Southern University of Science and Technology (SUSTech).
Code : https://github.com/ml-stat-Sustech/Fine-tuned-Score-Deviation (abstract, p. 1).

## 2. Problème et hypothèse (3 phrases)

Les scores de vraisemblance (perplexité, Min-k%) se recouvrent fortement entre membres et
non-membres, car un non-membre peut avoir une faible perplexité (texte fréquent) et un membre une
perplexité élevée (tokens rares) (Sections 1 et 2). Les auteurs exploitent un petit lot de
non-membres du même domaine (faciles à collecter après la sortie du modèle) pour fine-tuner le
modèle. Hypothèse : ce fine-tuning fait baisser fortement la perplexité des autres non-membres du
domaine, mais quasiment pas celle des membres, déjà appris (Section 3.1, Figure 2).

## 3. Méthode

Fine-tuning auto-supervisé (LoRA) de $f_\theta$ sur un petit ensemble de non-membres $D'$ du
domaine, perte de LM standard (Eq. 4) :
$$\mathcal{L}_{\text{ft}}(x) = -\frac{1}{n}\sum_{i=1}^n \log f_\theta(x_i \mid x_{<i})$$

Score FSD, appliqué à n'importe quel score existant $S$ (perplexité, Zlib, Lowercase, Min-k%) (Eq. 5) :
$$\mathrm{FSD}(x; f_\theta, f_{\theta'}) = S(x; f_\theta) - S(x; f_{\theta'})$$
Convention : $S$ petit pour les membres ; un grand écart (forte baisse après fine-tuning) indique
un non-membre. Décision par seuil $\lambda$ choisi sur un jeu de validation (Eq. 1).

Hyperparamètres (Section 4.1) : LoRA, 3 époques, batch 8, lr initial 1e-3 avec cosine.
Accès requis : **poids du modèle** (ou API de fine-tuning) + logprobs des tokens du texte cible
pour le modèle original et le modèle fine-tuné. Les auteurs affirment que c'est "réaliste" pour
de nombreuses API commerciales comme GPT-4o (Section 2), ce qui suppose que l'API de
fine-tuning renvoie ensuite les logprobs du prompt.

## 4. Setup

- Modèles : LLaMA-7B (principal), Pythia-6.9B, GPT-J-6B, OPT-6.7B, LLaMA-13B, LLaMA-30B,
  NeoX-20B (Section 4.1).
- Datasets : WikiMIA, ArXivTection, BookTection, BookMIA (tous construits par date), Pile (Maini
  et al. 2024, 20 sous-ensembles dont GitHub, train vs test Pile).
- Split (annexe C.1, Tableau 8) : 30 % du dataset tirés au hasard, dont seuls les non-membres
  servent au fine-tuning (WikiMIA : 231 non-membres) ; test sur les 70 % restants (WikiMIA :
  599 membres, 558 non-membres). **Les non-membres de fine-tuning et de test viennent du même
  dataset.**
- Métriques : AUC, TPR@5%FPR ; accuracy pour les livres.

## 5. Résultats clés

| Dataset | Modèle | Score | Base AUC | +FSD AUC | Source |
|---|---|---|---|---|---|
| WikiMIA | OPT-6.7B | Min-k% | 0.62 | 0.91 | Tab. 1 (p. 7) |
| WikiMIA | LLaMA-7B | Perplexité | 0.64 | 0.92 | Tab. 1 |
| ArXivTection | LLaMA-7B | Min-k% | 0.76 | 0.86 | Tab. 1 |
| BookMIA | LLaMA-7B | Zlib | 0.474 | 0.999 | Tab. 4 (p. 9) |
| Pile (moy. 20 sous-ens.) | Pythia-6.9B | Perplexité | 0.503 | 0.625 | Tab. 2 (p. 7) |
| Pile GitHub | Pythia-6.9B | Perplexité | 0.509 | 0.548 | Tab. 15 (ann. D.3, p. 19) |
| Pile GitHub | Pythia-6.9B | Min-k% | 0.513 | 0.551 | Tab. 15 |
| WikiMIA Replacement | LLaMA-7B | Perplexité | 0.54 | 0.71 | Tab. 6 (p. 9) |

Analyses :
- 100 non-membres suffisent : perplexité 0.63 vers 0.91 sur WikiMIA (Section 4.2, Figure 4).
- Fine-tuning sur membres : gain moindre (perplexité 0.78 vs 0.92 avec non-membres) ; sur un
  mélange aléatoire : 0.68 (Tableau 5).
- Fine-tuning hors domaine (ArXivTection évalué après fine-tuning sur WikiMIA) : dégradation,
  perplexité 0.68 vers 0.52 (Tableau 16).
- Biais temporel contrôlé partiellement : suppression des dates (Deletion) perplexité 0.62 vers
  0.76 ; remplacement de l'année par 2023 (Replacement) 0.54 vers 0.71 (Tableau 6).
- Insensible au rang LoRA et au nombre d'époques ; sensible au learning rate (1e-5 : 0.81,
  1e-3 : 0.92 en perplexité) (Tableau 17).

## 6. Limites et biais

- **Biais de distribution / temporel fort** : fine-tuner sur des non-membres du même benchmark
  temporel revient à apprendre la distribution "récente" ; le modèle fine-tuné baisse la
  perplexité de tout ce qui ressemble aux non-membres. Le gain mesure en partie ce décalage.
  Les contrôles du Tableau 6 ne retirent que les dates explicites, pas le décalage thématique.
- Sur Pile (shift minimal), les gains sont bien plus faibles (0.50 vers 0.62 en moyenne) et
  quasi nuls sur GitHub (0.509 vers 0.548), le seul sous-ensemble de code (Tableau 15).
- Valeurs étranges sur certains sous-ensembles (Ubuntu perplexité 0.282 vers 0.767, Tab. 15)
  non commentées.
- Domaine du fine-tuning crucial (Tab. 16) ; qualité des non-membres influente (Limitations).
- Seuil choisi sur validation ; pas d'intervalles de confiance ni de test statistique.
- Coût : un fine-tuning par domaine et par modèle cible ; impossible sans poids ou API de FT.

## 7. Réutilisable pour CodeTrace

- Méthode générique qui enveloppe n'importe quel score (loss, Min-K%, DC-PDD) : implémentable
  avec transformers + peft sur les modèles open-weights (Mistral, LLaMA, DeepSeek).
- Non-membres code : dépôts créés après le cutoff, même langage.
- Code officiel : https://github.com/ml-stat-Sustech/Fine-tuned-Score-Deviation.

## 8. Idées d'expériences

- FSD sur code avec contrôle strict : fine-tuning sur non-membres d'un ensemble de dépôts
  disjoint de ceux du test, et classifieur aveugle en baseline.
- FSD comme "témoin" du biais temporel : si FSD donne un gain fort sur notre benchmark alors
  que les scores bruts sont au hasard, suspecter un shift de distribution.
- Combiner avec les perturbations : comparer la baisse de perte après FT sur l'original vs ses
  variantes perturbées (les variantes sont non-membres par construction).
- Faisabilité API : vérifier si les API de fine-tuning (OpenAI, Mistral) renvoient les logprobs
  du prompt sur le modèle fine-tuné (à consigner dans docs/model_access.md).
