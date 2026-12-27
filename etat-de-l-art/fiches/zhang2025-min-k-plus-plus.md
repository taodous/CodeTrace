# Fiche : Zhang et al. 2025, Min-K%++: Improved Baseline for Detecting Pre-Training Data from Large Language Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/mia-scores-logprobs/zhang2025-min-k-plus-plus.pdf, arXiv 2404.02936v4. Lecture : Sections 1
à 6, Annexes A à D ; tableaux complets de l'Annexe D (Tables 5 à 8) survolés.)

## 1. Référence

```bibtex
@inproceedings{zhang2025minkplusplus,
  author    = {Zhang, Jingyang and Sun, Jingwei and Yeats, Eric and Ouyang, Yang and
               Kuo, Martin and Zhang, Jianyi and Yang, Hao Frank and Li, Hai},
  title     = {Min-K\%++: Improved Baseline for Detecting Pre-Training Data from Large Language Models},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2025},
  eprint    = {2404.02936},
  archivePrefix = {arXiv}
}
```

Affiliations : Duke University, Johns Hopkins University. Site : https://zjysteven.github.io/mink-plus-plus/

## 2. Problème et hypothèse (3 phrases)

Les méthodes de détection de données de pré-entraînement (Loss, Zlib, Min-K%...) reposent sur des
heuristiques sans fondement théorique (Section 1). En reliant le maximum de vraisemblance au score
matching, les auteurs argumentent que les exemples d'entraînement tendent à être des maxima locaux
de la vraisemblance le long de chaque dimension d'entrée (Section 4.1, équation 2). Transposé aux
LLM : un token d'entraînement doit avoir une probabilité élevée **relativement aux autres tokens du
vocabulaire** au même contexte, voire être le mode de la distribution conditionnelle (Section 4.2).

## 3. Méthode

Score par token (Section 4.2, équation 3), puis agrégation sur les $k\%$ tokens de plus faible
score (équation 4) :

$$
\text{Min-K\%++}_{\text{token}}(x_{<t}, x_t) = \frac{\log p(x_t \mid x_{<t}) - \mu_{x_{<t}}}{\sigma_{x_{<t}}},
\qquad
\text{Min-K\%++}(x) = \frac{1}{|\text{min-}k\%|} \sum_{(x_{<t}, x_t) \in \text{min-}k\%} \text{Min-K\%++}_{\text{token}}(x_{<t}, x_t)
$$

avec $\mu_{x_{<t}} = \mathbb{E}_{z \sim p(\cdot \mid x_{<t})}[\log p(z \mid x_{<t})]$ (moins
l'entropie de la distribution du token suivant) et
$\sigma_{x_{<t}}^2 = \mathbb{E}_{z \sim p(\cdot \mid x_{<t})}[(\log p(z \mid x_{<t}) - \mu_{x_{<t}})^2]$.
Interprétation : calibration du log-prob par la moyenne et l'écart-type de la distribution
prédite, sans modèle externe (Section 4.2, "Interpretation 2").

Accès requis : **la distribution complète sur le vocabulaire** (logits) à chaque position du texte
fourni, pas seulement le log-prob du token observé (Section 3 "grey-box" ; pseudo-code Annexe A).
Une passe forward, surcoût négligeable (Annexe A, p. 14).

## 4. Setup

- **WikiMIA** (Shi et al. 2024) : membres = Wikipedia avant 2017, non-membres = événements
  post-2023 ; longueurs 32, 64, 128 ; original et paraphrase (Section 5.1, Annexe B).
- **MIMIR** (Duan et al. 2024) : membres / non-membres = splits train / test de la Pile, 7
  sous-ensembles dont **Github** (code) ; modèles Pythia 160M à 12B (Section 5.1, Annexe B).
- Modèles WikiMIA : Pythia (2.8B, 6.9B, 12B), GPT-NeoX-20B, LLaMA (13B, 30B, 65B), OPT-66B, Mamba
  (1.4B, 2.8B). Référence pour "Ref" : petite version de la même famille.
- Baselines : Loss, Ref, Zlib, Lowercase, Neighbor, Min-K%. Hyperparamètres repris de MIMIR ou réglés
  sur un ensemble de validation tenu à part (Section 5.1).
- Métriques : AUROC, TPR@5%FPR (Annexe D). Pas d'intervalles de confiance, pas de TPR@1%FPR.

## 5. Résultats clés

| Cadre | Modèle | Min-K%++ | Min-K% | Loss | Zlib | Source |
|---|---|---|---|---|---|---|
| WikiMIA-32 original, AUROC moyen (5 modèles) | divers | 78,3 | 67,8 | 66,5 | 67,0 | Table 1, p. 8 |
| WikiMIA-128 original, AUROC moyen | divers | 77,2 | 71,0 | 67,4 | 69,4 | Table 1, p. 8 |
| WikiMIA-32 original, AUROC | LLaMA-13B | 84,8 | 68,0 | 67,5 | 67,8 | Table 1, p. 8 |
| MIMIR moyenne 7 sous-ensembles, AUROC | Pythia-12B | 58,7 | 55,9 | 54,9 | 54,8 | Table 2, p. 9 |
| **MIMIR Github**, AUROC | Pythia-12B | 74,2 | 74,3 | 74,0 | 74,8 | Table 2, p. 9 |
| **MIMIR Github**, AUROC | Pythia-160M | 64,8 | 65,7 | 65,7 | 67,4 | Table 2, p. 9 |
| **MIMIR Github**, TPR@5%FPR | Pythia-12B | 40,1 | 40,8 | 40,7 | 40,8 | Table 9, p. 18 |
| Détection en ligne (fenêtres de 32), AUROC | LLaMA-65B | 68,4 | 64,1 | 64,0 | 64,0 | Table 4, p. 15 |

Ablations (LLaMA-13B, WikiMIA, Section 5.3) : robustesse à $k$ (AUROC 82,1 à 84,8, Figure 4) ;
log-prob brut 68,0, + $\mu$ seul 77,3, + $\sigma$ seul 75,0, les deux 84,8 (Table 3, p. 10).
Ref sur MIMIR = meilleur de 8 modèles de référence essayés (Section 5.2, d'après Duan et al.).

Lecture pour CodeTrace : **sur le sous-ensemble Github de MIMIR, Min-K%++ n'apporte rien** par
rapport à Loss / Zlib / Min-K% (écarts inférieurs à 1 point, Zlib légèrement meilleur), alors que
c'est le sous-ensemble où toutes les méthodes sont nettement au-dessus de 50 %.

## 6. Limites et biais

- Le gros gain (+6 à +12 points) est obtenu sur **WikiMIA, qui a un biais temporel** (membres
  pré-2017, non-membres post-2023). Sur MIMIR (même distribution), le gain moyen tombe à 0 à 3
  points d'AUROC (Table 2) : une partie du gain WikiMIA pourrait venir du décalage de distribution,
  ce que le papier n'examine pas.
- Le score haut sur Github dans MIMIR (Loss à 74 % sans calibration) est lui-même suspect d'un
  décalage train/test propre à ce sous-ensemble ; le papier ne le discute pas.
- Exige la distribution complète sur le vocabulaire : impossible avec une API qui ne renvoie que
  les top-k logprobs (à approximer, non étudié dans le papier).
- Pas de test statistique ni d'intervalle de confiance ; ablations sur un seul modèle.
- Argument théorique établi pour des distributions continues, transposé heuristiquement au discret.

## 7. Réutilisable pour CodeTrace

- Pseudo-code PyTorch complet en Annexe A (p. 14) : directement transposable dans
  src/codetrace/attacks (fonction pure prenant logits [T, V] et input_ids).
- Note d'implémentation : dans le pseudo-code, `len(mink_pp * k)` est probablement une coquille
  pour `len(mink_pp) * k` ; et le décalage d'un token entre logits et `input_ids` doit être géré.
- Résultats MIMIR-Github = seul point de comparaison sur du code (Pythia, The Pile).
- Lien du code GitHub non relevé dans le texte lu (site projet ci-dessus).

## 8. Idées d'expériences

1. Sur modèles ouverts : comparer Loss, Zlib, Min-K%, Min-K%++ sur un même jeu de code ; vérifier
   si l'absence de gain observée sur MIMIR-Github se reproduit.
2. Approximation top-k : calculer $\mu$ et $\sigma$ à partir des seuls top-20 logprobs (ce que
   donnent certaines API) et mesurer la perte d'AUC par rapport à la distribution complète, sur un
   modèle ouvert. Indique si Min-K%++ est utilisable via API.
3. Version "perturbée" : différence de score Min-K%++ entre code authentique et code perturbé.
4. Analyse par type de token (identifiants, mots-clés, ponctuation, littéraux) : où se situent les
   tokens min-k% dans du code ?
5. Mode "en ligne" (fenêtres glissantes) pour localiser la partie mémorisée d'un long fichier.
