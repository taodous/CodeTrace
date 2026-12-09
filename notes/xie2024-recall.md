# Fiche : Xie et al. 2024, ReCaLL: Membership Inference via Relative Conditional Log-Likelihoods

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
PDF : papers/mia-scores-logprobs/xie2024-recall.pdf (arXiv 2406.15968v2, 23 mai 2025).
Lecture : corps du papier (Sections 1 à 7), Tableaux 1 à 8, Tableaux 10 et 11 (annexes G.2, I),
prompt de l'annexe H. Annexes B, C, E, K, L, M non lues en détail.

## 1. Référence

```bibtex
@article{xie2024recall,
  author  = {Xie, Roy and Wang, Junlin and Huang, Ruomin and Zhang, Minxing and Ge, Rong and
             Pei, Jian and Gong, Neil Zhenqiang and Dhingra, Bhuwan},
  title   = {ReCaLL: Membership Inference via Relative Conditional Log-Likelihoods},
  journal = {arXiv preprint arXiv:2406.15968},
  year    = {2024},
  note    = {v2, mai 2025. Venue de publication non indiquée dans le PDF (a priori EMNLP 2024, à vérifier)}
}
```

Affiliation : Duke University. Page projet : royxie.com/recall-project-page (citée p. 1).

## 2. Problème et hypothèse (3 phrases)

Les LLM sont pré-entraînés sur une seule époque, donc chaque document laisse peu de trace et les
scores de vraisemblance bruts (Loss, Min-K%) séparent mal membres et non-membres (Section 1).
Les auteurs proposent de mesurer comment la log-vraisemblance d'un texte change quand on le
préfixe par un contexte de non-membres connus, à la manière d'un apprentissage en contexte (ICL).
Hypothèse empirique : ce préfixe fait baisser davantage la log-vraisemblance des membres (déjà
mémorisés, que le contexte "dérange") que celle des non-membres (Section 1, Figure 1, Eq. 3).

## 3. Méthode

Préfixe fixe pour tout le dataset, concaténation de $n$ non-membres ("shots") (Eq. 1) :
$$P = p_1 \oplus p_2 \oplus \dots \oplus p_n$$

Score (Eq. 2), rapport de log-vraisemblances (négatives) :
$$\mathrm{ReCaLL}(x) = \frac{LL(x \mid P)}{LL(x)}$$
avec $LL(x)=\sum_i \log p_M(x_i \mid x_{<i})$ (annexe B.1, non relue en détail).
Attendu : $\mathbb{E}[\mathrm{ReCaLL}(x_m)] > \mathbb{E}[\mathrm{ReCaLL}(x_{nm})]$ (Eq. 3) ; un
score proche de 1 signifie peu de changement ; les non-membres ont un ratio plus petit car leur
LL conditionnelle diminue en valeur absolue (Figure 2).

Variante ensemble (Section 5.2) : découper les shots en groupes, calculer un ReCaLL par groupe et
moyenner (pour contourner la fenêtre de contexte).

Hyperparamètre unique : nombre de shots $n$ (balayé de 1 à 12, Section 4.1).

Accès requis : log-probabilités des tokens du texte cible (prompt), deux fois (sans et avec
préfixe). "Gray-box" selon les auteurs (Section 7). Aucun modèle de référence, aucune génération.
Il faut quelques non-membres du même domaine (ou synthétiques, Section 5.1).

## 4. Setup

- Benchmarks : WikiMIA (longueurs 32, 64, 128 ; membres / non-membres définis par la date de
  cutoff du modèle) et MIMIR (Pile, filtrage 13-gram et 7-gram, membres = train Pile, non-membres
  = test Pile) (Section 4.1).
- Modèles WikiMIA : Mamba-1.4B, Pythia-6.9B, LLaMA-13B, GPT-NeoX-20B, LLaMA-30B, OPT-66B
  (Tableau 1). MIMIR : Pythia 160M, 1.4B, 2.8B, 6.9B, 12B.
- Baselines : Loss, Ref (modèle de référence), Zlib, Neighbor, Min-K%, Min-K%++.
- Préfixe : 12 points tirés du test set comme candidats, exclus de l'évaluation ; nombre de shots
  balayé de 1 à 12 et **meilleur résultat rapporté** (pas de validation set) (Section 4.1).
- Métriques : AUC, TPR@1%FPR.

## 5. Résultats clés

| Setting | Modèle | Métrique | Min-K%++ | ReCaLL | Source |
|---|---|---|---|---|---|
| WikiMIA-32 | moyenne 6 modèles | AUC | 75.3 | 90.1 | Tab. 1, p. 4 |
| WikiMIA-64 | moyenne 6 modèles | AUC | 75.9 | 91.3 | Tab. 1 |
| WikiMIA-128 | moyenne 6 modèles | AUC | 75.2 | 90.0 | Tab. 1 |
| WikiMIA-32 | moyenne | TPR@1%FPR | 6.6 | 17.5 | Tab. 11 (ann. I) |
| MIMIR 13-gram GitHub | Pythia-12B | AUC | 73.4 (Loss 73.8) | 74.8 | Tab. 2 |
| MIMIR 13-gram moyenne | Pythia-12B | AUC | 58.5 (Ref 58.5) | 56.5 | Tab. 2 |
| MIMIR 7-gram GitHub | Pythia-12B | AUC | 66.3 | 92.1 | Tab. 9 (ann. G) |

Analyses (Pythia-12B, WikiMIA, Section 5) :
- Préfixe fixe (88.2 / 88.8 / 87.8) bien meilleur que préfixe dynamique par similarité TF-IDF
  (au mieux 74.1 / 76.1 / 77.6) (Tab. 3).
- Domaine du préfixe : Wikipedia 83.3 à 87.1, arXiv 72.0 à 73.4, GitHub 68.8 à 72.4 (Tab. 5) :
  un préfixe hors domaine dégrade fortement.
- Préfixe synthétique GPT-4o (généré à partir de 6 membres et non-membres) : 85.4 / 90.3 / 86.4,
  proche de l'original (Tab. 6).
- Un seul shot suffit à dépasser les baselines ; ensemble > 28 shots (Fig. 3, Tab. 7).
- Préfixe de membres : quasi aucun changement de LL, donc inutile (Fig. 4).
- Changements de LL concentrés sur les premiers tokens de la cible (Fig. 5).
- Contre un classifieur de texte "aveugle" (Das et al. 2024) : WikiMIA 98.7 (classifieur) vs
  95.2 (ReCaLL) ; Temporal Wiki 79.9 vs 81.2 ; Temporal arXiv 75.6 vs 76.0 (Tab. 8).

## 6. Limites et biais

- **Biais temporel majeur** : WikiMIA est séparable sans le modèle (classifieur 98.7 AUC, Tab. 8).
  Les gains spectaculaires sur WikiMIA mesurent en partie le décalage de distribution. Sur MIMIR
  13-gram (shift minimisé), ReCaLL est proche du hasard comme les autres (Tab. 2).
- Écart frappant MIMIR 7-gram (92 à 95 AUC sur GitHub, Tab. 9) vs 13-gram (65 à 75, Tab. 2) :
  le filtrage 7-gram laisse davantage de différences de distribution, à interpréter avec prudence.
- Sélection du nombre de shots sur le test set (meilleur de 1 à 12) : résultats optimistes.
- Préfixes tirés du test set (même distribution exacte que les non-membres évalués).
- Le préfixe doit être réellement non-membre ; en pratique on l'obtient par la date, ce qui
  réintroduit potentiellement un biais temporel.
- Pas de justification théorique (Section 7) ; accès aux probabilités nécessaire.
- Aucune évaluation code dédiée hormis le sous-domaine GitHub de MIMIR.

## 7. Réutilisable pour CodeTrace

- Score trivial à implémenter à partir de nos wrappers de logprobs (deux passes forward).
- Préfixe = quelques fichiers de code postérieurs au cutoff (ou générés par un LLM), même langage.
- Variante ensemble utile pour des fichiers de code longs (fenêtre de contexte).
- Code : lien GitHub non trouvé dans le texte extrait ; page projet royxie.com/recall-project-page.

## 8. Idées d'expériences

- ReCaLL sur code authentique vs perturbé : le préfixe non-membre fait-il chuter davantage la LL
  de l'original que celle de sa version renommée / reformatée ? Score combiné
  $\mathrm{ReCaLL}(x) - \overline{\mathrm{ReCaLL}(\tilde{x})}$.
- Étudier la sensibilité au langage du préfixe (Python préfixe pour cible Java, etc.), en écho au
  Tableau 5.
- Préfixe synthétique : générer du code "frais" via un LLM pour éviter la dépendance à la date.
- Baseline obligatoire : classifieur aveugle sur nos données avant de croire un gain ReCaLL.
- Fixer $n$ sur un split de validation, pas sur le test.
