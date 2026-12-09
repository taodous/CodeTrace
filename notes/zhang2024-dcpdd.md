# Fiche : Zhang et al. 2024, Pretraining Data Detection for Large Language Models: A Divergence-based Calibration Method (DC-PDD)

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
PDF : papers/mia-scores-logprobs/zhang2024-dcpdd.pdf (arXiv 2409.14781v6, 21 mai 2025).
Lecture : corps complet (Sections 1 à 7, Limitations). Tableaux 2 et 3 relus avec
`pdftotext -raw` (l'extraction -layout désalignait les colonnes). Annexes A.1 et A.2 non lues.

## 1. Référence

```bibtex
@article{zhang2024dcpdd,
  author  = {Zhang, Weichao and Zhang, Ruqing and Guo, Jiafeng and de Rijke, Maarten and
             Fan, Yixing and Cheng, Xueqi},
  title   = {Pretraining Data Detection for Large Language Models: A Divergence-based
             Calibration Method},
  journal = {arXiv preprint arXiv:2409.14781},
  year    = {2024},
  note    = {v6, mai 2025. Venue non indiquée dans le PDF (a priori EMNLP 2024, à vérifier)}
}
```

Affiliations : ICT CAS, UCAS, Zhongguancun Lab, University of Amsterdam.
Code et benchmark : https://github.com/zhang-wei-chao/DC-PDD (abstract, p. 1).

## 2. Problème et hypothèse (3 phrases)

Min-K% Prob suppose que les non-membres contiennent des tokens de faible probabilité, mais un
texte non-membre fait de mots courants reçoit des probabilités élevées et est classé à tort
membre (Section 1, Figure 1). Inspirés de la théorie "divergence from randomness" de la recherche
d'information, les auteurs calibrent la probabilité de chaque token par sa fréquence dans un
corpus de référence public. Hypothèse : un token informatif de l'appartenance est un token que le
modèle prédit avec forte probabilité alors qu'il est rare dans le corpus général.

## 3. Méthode

Notations : $x = x_0 x_1 \dots x_n$ (avec $x_0$ token de début ajouté, Eq. 2),
$p(x_i; M) = p(x_i \mid x_{<i}; M)$ (Eq. 3), $D'$ corpus de référence public.

Fréquence de référence avec lissage de Laplace (Eq. 4 et 5) :
$$p(x_i; D') = \frac{\mathrm{count}(x_i) + 1}{N' + |V|}$$

Score par token, "cross-entropy" entre probabilité modèle et fréquence (Eq. 6) :
$$\alpha_i = -\,p(x_i; M) \cdot \log p(x_i; D')$$

Plafonnement (LUP, Eq. 7) : $\alpha_i \leftarrow \min(\alpha_i, a)$.

Score final sur les tokens en première occurrence seulement (SFO, Eq. 8) :
$$\beta = \frac{1}{|\mathrm{FOS}(x)|} \sum_{x_j \in \mathrm{FOS}(x)} \alpha_j$$
Décision : membre si $\beta \ge \tau$ (Eq. 9). Note : c'est la probabilité $p$ (et non
$\log p$) du modèle qui intervient.

Accès requis : probabilités des tokens du texte cible (prompt), une seule passe forward, pas
besoin de la distribution complète sur le vocabulaire (contrairement à Min-K%++), pas de modèle
de référence. Il faut un corpus de référence tokenisé avec le tokenizer du modèle cible (comptes
de tokens). Hyperparamètre : $a$ (recommandé 0.01, Section 5.3).

## 4. Setup

- Benchmarks (Tableau 1) : WikiMIA (longueurs 32 à 256), BookMIA (512 mots, 9 870 exemples,
  modèles OpenAI pré-2023), PatentMIA (nouveau, chinois, Google Patents, 10 000 extraits de 512
  mots). Membres / non-membres par date : PatentMIA membres = publication avant le 1er janvier
  2023, non-membres = priorité après le 1er mars 2024 (Section 2.2).
- Modèles : WikiMIA OPT-6.7B, Pythia-6.9B, Llama-13B, GPT-NeoX-20B ; BookMIA GPT-3
  (davinci-002, API) ; PatentMIA Baichuan-13B, Qwen1.5-14B (Section 4).
- Corpus de référence : sous-ensemble de C4 (environ 15 Go) pour l'anglais, ChineseWebText
  (environ 15 Go) pour le chinois (Section 4).
- Baselines : PPL, Lowercase, Zlib, Small Ref, Min-K% (k = 20), Min-K%++ (k = 20).
- Métriques : AUC et TPR@5%FPR ; t-test bilatéral vs Min-K% (Tableaux 2 et 3).

## 5. Résultats clés

| Benchmark | Modèle | Min-K% AUC | Min-K%++ AUC | DC-PDD AUC | DC-PDD TPR@5% | Source |
|---|---|---|---|---|---|---|
| BookMIA | GPT-3 | 0.639 | n/a | 0.725 | 0.336 | Tab. 2, 3 (p. 5) |
| PatentMIA | Baichuan-13B | 0.643 | 0.625 | 0.699 | 0.264 | Tab. 2, 3 |
| PatentMIA | Qwen1.5-14B | 0.637 | 0.630 | 0.689 | 0.271 | Tab. 2, 3 |
| WikiMIA | Pythia-6.9B | 0.695 | 0.697 | 0.698 | 0.245 | Tab. 2, 3 |
| WikiMIA | Llama-13B | 0.715 | 0.838 | 0.697 | 0.230 | Tab. 2, 3 |
| WikiMIA | GPT-NeoX-20B | 0.756 | 0.754 | 0.766 | 0.317 | Tab. 2, 3 |

- Sur WikiMIA, le gain est faible et Min-K%++ domine sur Llama-13B (Section 5.1).
- Ablation : les deux heuristiques (LUP, SFO) aident sur PatentMIA ; LUP n'aide pas sur GPT-3
  (Figure 2, Section 5.2).
- Corpus de référence (Pythia-6.9B, WikiMIA-128) : C4 1 Go 0.688, C4 10 Go 0.698, Case-law 1 Go
  0.687, Case-law 10 Go 0.688 : peu sensible au corpus (Tableau 4).
- Hyperparamètre $a$ très influent : Baichuan 0.645 à 0.699, GPT-3 0.665 à 0.725 selon $a$ ;
  l'optimum dépend du modèle (0.01 vs 10) (Tableau 5). Le tableau principal utilise $a = 10$ pour
  BookMIA et 0.01 ailleurs : choix fait a posteriori.
- AUC augmente avec la taille du modèle (Qwen1.5 1.8B à 14B) et la longueur du texte (Figure 3).

## 6. Limites et biais

- **Biais temporel** : les trois benchmarks sont construits par date de cutoff (WikiMIA,
  BookMIA, PatentMIA avec un écart de plus d'un an entre membres et non-membres). Aucun
  contrôle par classifieur aveugle ni benchmark à shift minimal (MIMIR non évalué).
- Hyperparamètre $a$ choisi sur le test, avec des valeurs différentes selon le benchmark.
- Corpus de référence supposé proche du corpus d'entraînement, non vérifiable ; doit être dans
  la même langue que la cible (Limitations i).
- Modèles limités à 20B paramètres hormis GPT-3 (Limitations v).
- Pas de test sur du code.
- Gains modestes (quelques points d'AUC), significativité testée seulement contre Min-K%.

## 7. Réutilisable pour CodeTrace

- Score très simple, une seule passe, compatible avec un accès "logprobs du prompt" sans
  top-k vocabulaire : faisable sur tout modèle open-weights et sur les rares API qui renvoient
  les logprobs du prompt (ici davinci-002, cas d'une API fermée).
- Pour le code, le corpus de référence naturel est un sous-ensemble de The Stack (ou d'un corpus
  de code dédupliqué) tokenisé avec le tokenizer de chaque modèle cible. Il faut un comptage par
  tokenizer, donc un coût de préparation par famille de modèles.
- Code officiel : https://github.com/zhang-wei-chao/DC-PDD.

## 8. Idées d'expériences

- Le problème visé (tokens fréquents sur-probables) est aigu pour le code : mots-clés, ponctuation,
  indentation sont ultra-fréquents. DC-PDD pourrait aider davantage sur code que sur texte ; à
  tester contre Min-K% et Min-K%++.
- Variante "fréquence de référence par langage" (Python vs Java) et sensibilité au corpus (The
  Stack vs code GitHub récent).
- Combinaison avec les perturbations : comparer $\beta(x)$ et $\beta(\tilde{x})$ ; attention, un
  renommage d'identifiants change directement les fréquences de référence des tokens, donc le
  score peut bouger pour des raisons purement lexicales.
- Fixer $a$ sur un split de validation par modèle.
