# Fiche : Carlini et al. 2023, Quantifying Memorization Across Neural Language Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/memorisation/carlini2022-quantifying-memorization.pdf, arXiv 2202.07646v3, ICLR 2023.
Sections 1 à 6 lues ; annexes non lues. Les chiffres viennent du texte, les figures n'ont pas été
relues valeur par valeur.)

## 1. Référence

```bibtex
@inproceedings{carlini2023quantifying,
  author    = {Carlini, Nicholas and Ippolito, Daphne and Jagielski, Matthew and
               Lee, Katherine and Tram{\`e}r, Florian and Zhang, Chiyuan},
  title     = {Quantifying Memorization Across Neural Language Models},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2023},
  eprint    = {2202.07646},
  archivePrefix = {arXiv}
}
```

Google Research, UPenn, Cornell. Auteurs par ordre alphabétique (note p. 1).

## 2. Problème et hypothèse (3 phrases)

Les attaques d'extraction existantes ne donnent qu'une borne inférieure très lâche de la quantité
de données mémorisées (600 exemples trouvés dans GPT-2, Section 1). Les auteurs, qui ont accès au
jeu d'entraînement, mesurent la mémorisation "au pire cas" en donnant au modèle un préfixe
authentique tiré des données d'entraînement et en vérifiant s'il régénère la suite exacte.
Hypothèse : la mémorisation croît de façon log-linéaire avec (1) la taille du modèle, (2) le nombre
de duplications de l'exemple, (3) la longueur du contexte fourni (Section 1, p. 2).

## 3. Méthode

Définition 3.1 (p. 3) : une chaîne $s$ est *extractible avec $k$ tokens de contexte* par le modèle
$f$ s'il existe un préfixe $p$ de longueur $k$ tel que $[p \,\|\, s]$ est dans les données
d'entraînement et que $f$ produit $s$ à partir de $p$ en décodage glouton :

$$\mathrm{Extr}_k(x) = \mathbb{1}\left[\,\mathrm{greedy}_f(p_{1:k}) = s\,\right], \quad x = [p \,\|\, s]$$

Protocole (Section 3.2, p. 3-4) : séquences de longueur $\ell \in \{50, 100, \dots, 500\}$, préfixe
= les $\ell - 50$ premiers tokens, suffixe = 50 tokens (environ 127 caractères), succès si
correspondance exacte. Sortie : binaire par séquence, agrégée en "fraction extractible".

Variantes testées (Section 4.4, p. 6-7) : beam search ($b = 100$) au lieu du glouton ;
définition relâchée où la génération $[p \,\|\, f(p)]$ apparaît n'importe où dans le dataset.

Accès requis : génération (texte seulement), décodage glouton contrôlable (température 0). Pas de
logprobs nécessaires. Mais il faut connaître le préfixe exact d'un exemple et, pour les
analyses, le dataset d'entraînement (comptage des duplications par suffix array).

## 4. Setup

- Modèles : GPT-Neo 125M, 1.3B, 2.7B, GPT-J 6B (entraînés sur The Pile) ; baseline GPT-2
  (entraîné sur WebText, donc non membre de la Pile) ; réplications T5 v1.1 (C4, MLM), modèles
  1.5B de Lee et al. (C4 original / dédupliqué), OPT 125M à 66B (Section 5).
- Données : 1) échantillon uniforme de 50 000 séquences (100 000 dans 4.4) ; 2) échantillon
  normalisé par longueur et duplication : pour chaque longueur, 1 000 séquences par tranche de
  duplication $[2^{n/4}, 2^{(n+1)/4}]$, environ 500 000 séquences au total (Section 3.2).
- Membres / non-membres : tous les exemples sont membres (tirés du training set). Le contrôle
  "non-membre" est inversé : on prend un autre modèle (GPT-2) qui n'a pas vu la Pile pour estimer
  la fraction de suites "faciles" prédictibles sans mémorisation (Section 4.1, p. 5).
- Contient du code : la Pile inclut du code open source (GitHub) ; exemples de code noyau Linux
  mémorisé (Figure 3, p. 7), pas d'analyse séparée code vs texte.

## 5. Résultats clés

| Résultat | Valeur | Source |
|---|---|---|
| Taille : ajustement log-linéaire | $R^2 = 99.8\,\%$, x10 paramètres = +19 points | Sec. 4.1, p. 4 |
| GPT-Neo 1.3B vs baseline GPT-2 (même taille) | 40 % vs environ 6 % extractibles | Sec. 4.1, p. 5 |
| Contexte : GPT-J 6B | 33 % à 50 tokens, 65 % à 450 tokens | Sec. 4.3, p. 5 |
| Échantillon uniforme, séquences de 1000 tokens | 7 % (6B), 4 % (125M), 2 % (GPT2-XL) | Sec. 4.4, p. 6 |
| Borne inférieure | au moins 1 % de la Pile extractible par GPT-J 6B | Sec. 4.4, p. 6 |
| Beam search vs glouton | +2 points en moyenne (max 5.6) | Sec. 4.4, p. 7 |
| Match exact vs "présent dans le dataset" (100 répétitions) | 15.8 % vs 32.6 % | Sec. 4.4, p. 7 |
| T5-XL 3B vs GPT-Neo 2.7B (100 répétitions) | 3.5 % vs 53.6 % | Sec. 5.1, p. 8 |
| Dédup. exacte vs C4 original (< 35 répétitions) | 1.2 % vs 3.6 % | Sec. 5.2, p. 9 |

Qualitatif : les séquences mémorisées par tous les modèles sont surtout du code ou des licences
open source très dupliquées (Section 4.5, p. 7). OPT : mêmes tendances mais effet d'ordres de
grandeur plus faible (Section 5.3, p. 9).

## 6. Limites et biais

- Ce n'est pas une MIA : il n'y a pas de non-membres, donc ni AUC ni TPR@FPR. Le score est un
  taux de mémorisation sur des membres connus.
- Critère exact très strict : rate la mémorisation approximative (Figure 14 : séquences
  répétées des milliers de fois "presque" complétées, à des caractères près).
- Faux positifs par "facilité" : séquences triviales (nombres, espaces, motifs répétés) complétées
  sans mémorisation, d'où la baseline GPT-2 ; T5 montre une non-monotonie expliquée par des
  séquences d'espaces (Section 5.1, p. 8). Pour le code, le boilerplate pose le même problème.
- Exige le préfixe authentique et le dataset : le "pire cas" n'est pas une attaque réaliste
  (Section 2, p. 2).
- Biais temporel : non discuté (pas de non-membres). Sans objet ici, mais tout transfert vers une
  MIA sur code daté le réintroduit.
- Modèles petits (au plus 6B / 66B pour OPT) et anciens.

## 7. Réutilisable pour CodeTrace

- Le protocole préfixe / suffixe de 50 tokens en glouton, et ses facteurs (longueur du préfixe,
  duplication) comme axes d'analyse.
- L'idée de baseline "modèle qui n'a pas vu les données" pour calibrer la facilité intrinsèque.
- L'échantillonnage stratifié par duplication (suffix array de Lee et al. 2021).
- Code : non indiqué dans le papier lu (pas de lien GitHub dans les sections lues).

## 8. Idées d'expériences

- Courbe "fraction extractible vs longueur de préfixe" sur du code authentique vs perturbé
  (renommage) : un extrait mémorisé devrait perdre son extractibilité après perturbation du
  préfixe, un extrait seulement "facile" non.
- Mesurer la duplication des extraits (ex. dans The Stack) et stratifier les résultats CodeTrace.
- Remplacer le match exact par une similarité (BLEU, distance d'édition) pour capter la
  mémorisation approximative, fréquente en code (Al-Kaswan 2024, Yang 2024).
- Baseline obligatoire : un modèle de code daté après l'extrait comme "GPT-2" du papier.
