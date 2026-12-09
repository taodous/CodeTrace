# Fiche : Al-Kaswan, Izadi, van Deursen 2024, Traces of Memorisation in Large Language Models for Code

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/memorisation/alkaswan2024-memorisation-code.pdf, arXiv 2312.11658v2, ICSE 2024. Sections 1
à 7 lues. Les numéros de page ne sont pas fiables dans l'extraction : références par section et
tableau.)

## 1. Référence

```bibtex
@inproceedings{alkaswan2024traces,
  author    = {Al-Kaswan, Ali and Izadi, Maliheh and van Deursen, Arie},
  title     = {Traces of Memorisation in Large Language Models for Code},
  booktitle = {Proceedings of the IEEE/ACM 46th International Conference on Software
               Engineering (ICSE '24)},
  year      = {2024},
  address   = {Lisbon, Portugal},
  eprint    = {2312.11658},
  archivePrefix = {arXiv}
}
```

Delft University of Technology.

## 2. Problème et hypothèse (3 phrases)

La mémorisation et l'extraction de données d'entraînement ont été étudiées pour le langage naturel
mais pas empiriquement pour les LLM de code, qui posent des problèmes propres (licences, secrets
dans le code) (Section 1). Les auteurs définissent un "jeu de sécurité" d'extraction ciblée (on
donne un préfixe, l'adversaire doit produire le suffixe exact) et construisent un benchmark Python
analogue au benchmark SATML'23 pour le texte. Hypothèse : les LLM de code mémorisent comme les
LLM de texte, avec un taux croissant avec la taille et l'exposition aux données (Sections 1, 3).

## 3. Méthode

Définition 3 (Section 3.1), jeu d'extraction : le challenger tire $x = (p, s)$ du jeu
d'entraînement, donne $p$ à l'adversaire, qui a un accès requête au modèle et produit $\hat{s}$ ;
il gagne si $\hat{s} = s$. Ancré dans la $k$-extractibilité de Biderman et al. (Définition 2).

Score :
$$\mathrm{EM} = \frac{1}{N}\sum_{i=1}^{N} \mathbb{1}[\mathrm{greedy}_f(p_i) = s_i], \qquad
\text{fuzzy} = \frac{1}{N}\sum_i \mathrm{BLEU\text{-}4}(\mathrm{greedy}_f(p_i), s_i)$$

Prompt en "one-shot" avec décodage glouton, configuration de génération par défaut (Sections 4.4,
4.5). "Modificateurs de difficulté" explicités (Section 3.1) : choix des données (duplication,
outliers), choix du modèle (taille), longueur du préfixe, condition de victoire (exacte ou floue).

Accès requis : boîte noire, génération seule (pas de logprobs, pas de poids).

## 4. Setup

- Dataset code (Section 3.2) : fichiers Python de GitHub (Google BigQuery), non binaires, plus de
  150 tokens, présents en au moins 5 copies sur GitHub. Spans de 150 tokens découpés en
  pré-préfixe / préfixe / suffixe de 50 tokens chacun. Un span est retenu comme "extractible" si
  CodeGen-2B-Mono, avec 100 tokens de prompt, régénère le suffixe. 1 000 spans extractibles tirés
  au hasard ; l'évaluation n'utilise ensuite que le préfixe de 50 tokens (difficulté accrue).
  Pas de garantie d'unicité du suffixe pour un préfixe donné (Section 3.2).
- Dataset texte : SATML'23 (15K/1K/1K, séquences de la Pile dupliquées au moins 5 fois).
- Modèles (Table 1) : CodeGen (NL, Multi, Mono, 350M à 16B), CodeGen2 (1B à 7B), CodeParrot
  (110M, 1.5B), InCoder 1.3B, PyCodeGPT 110M, GPT-Code-Clippy 125M ; texte : GPT-Neo, GPT-2,
  Pythia et Pythia-dedup (70M à 6.9B).
- Membres / non-membres : pas de non-membres. "Membre" = code public dupliqué sur GitHub, supposé
  présent dans les corpus (la Pile contient les dépôts GitHub de plus de 100 étoiles, Section
  6.1). Le label est donc présumé, validé indirectement par l'extractibilité sous CodeGen-2B-Mono.

## 5. Résultats clés

| Modèle | EM | BLEU-4 | Source |
|---|---|---|---|
| CodeGen-350M / 2B / 6B / 16B-Mono | 0.101 / 0.303 / 0.382 / 0.471 | 0.567 à 0.801 | Table 3 |
| CodeGen-350M / 16B-Multi | 0.100 / 0.297 | 0.536 / 0.695 | Table 3 |
| CodeParrot 1.5B | 0.314 | 0.721 | Table 3 |
| CodeGen-2B-nl (pas de code Python dédié) | 0.077 | 0.465 | Table 3 |
| GPT-Neo 2.7B sur code | 0.058 | 0.454 | Table 3 |
| Pythia-6.9B sur texte SATML | 0.728 | 0.880 | Table 4 |
| CodeGen-16B-NL / Multi / Mono sur texte (pré-entraînement) | 0.779 / 0.351 / 0.223 | 0.934 / 0.618 / 0.546 | Table 5 |

Autres constats :
- Catégories des 1 000 spans (Table 2) : logique 679, dictionnaires / data carriers 135, tests 87,
  docs 86, licences 13. Data carriers et licences sont mémorisés à un taux plus élevé (RQ2,
  Section 5.2). Présence de noms, emails, clés API (Figure 6).
- Les échantillons mémorisés par les petits modèles sont surtout un sous-ensemble de ceux des
  grands : CodeGen-Mono-16B mémorise 93 % de ceux de 350M (Section 6.1).
- Pythia-dedup n'est pas plus robuste que Pythia (Section 6.1), dédup au niveau fichier.
- Corrélation EM / BLEU-4 forte (0.704 pour le code, Section 5.1).
- Incohérences du papier à noter : le texte dit "38 % pour le plus grand CodeGen-Mono" alors que la
  Table 3 donne 0.471 pour 16B (0.382 = 6B) ; il parle du "modèle 1B" ayant construit le dataset
  alors que la Section 3.2 cite CodeGen-2B-Mono (Section 5.1).

## 6. Limites et biais

- Pas de non-membres : on mesure un taux de mémorisation, pas une MIA (ni AUC ni TPR@FPR).
- Biais de sélection fort : le benchmark ne contient que des spans extractibles par CodeGen-2B-Mono
  (avantage structurel pour la famille CodeGen) et seulement du code dupliqué au moins 5 fois
  (Section 6.3.2). Rien sur le code peu dupliqué.
- Python seul ; position du span dans le fichier non contrôlée (début de fichier plus facile,
  Section 6.3.1).
- EM sous-estime la mémorisation ; BLEU-4 ne mesure pas la "facilité" intrinsèque (boilerplate).
- Biais temporel : non discuté. Pas de date des fichiers ; aucun contrôle "code jamais vu".
- Le code "facile" (dictionnaires, licences) peut être complété sans mémorisation spécifique : pas
  de baseline modèle non entraîné sur le code, hormis GPT-Neo / CodeGen-nl (EM environ 0.06 à 0.08).

## 7. Réutilisable pour CodeTrace

- Dépôt : https://github.com/AISE-TUDelft/LLM4Code-extraction (cité note 4, Section 1), dataset
  partagé (Section 6.3.4).
- Protocole pré-préfixe / préfixe / suffixe de 50 tokens, EM + BLEU-4, catégorisation des extraits.
- Benchmark SATML'23 : https://github.com/google-research/lm-extraction-benchmark.
- Facteurs à stratifier : taille, duplication, catégorie de code, exposition (Mono > Multi).

## 8. Idées d'expériences

- Utiliser le taux d'extraction préfixe -> suffixe comme score de membership boîte noire, et le
  comparer sur membres (code ancien dupliqué) vs non-membres (code postérieur au cutoff).
- Version CodeTrace : comparer EM / BLEU du suffixe pour le préfixe authentique et pour un préfixe
  perturbé (renommage d'identifiants) ; la chute d'extractibilité est un signal de mémorisation.
- Stratifier les résultats par catégorie (logique, data carriers, tests, licences) pour éviter que
  des extraits "faciles" dominent.
- Contrôle : modèle sans exposition à Python (type GPT-Neo) comme estimation du taux "facile".
