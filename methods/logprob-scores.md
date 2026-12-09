# Scores directs sur les log-probabilités des tokens (loss/perplexité, zlib, Min-K%, Min-K%++)

## Principe (définition, formules clés)

On passe le texte (ou le code) candidat $x = x_1 \dots x_N$ dans le modèle cible, on récupère
$\log p(x_i \mid x_{<i})$ pour chaque token, et on agrège en un score seuillé. Idée commune : un
exemple vu à l'entraînement reçoit une vraisemblance plus élevée qu'un exemple non vu comparable.

- **Loss / perplexité** (Yeom et al., repris par Carlini et al. 2021, Section 4.2) :
  $\mathcal{L}(x) = -\frac{1}{N}\sum_i \log p(x_i \mid x_{<i})$, $P = \exp(\mathcal{L})$.
- **zlib** (Carlini et al. 2021, Section 5.2) : $\log P(x) / H_{\text{zlib}}(x)$, avec
  $H_{\text{zlib}}$ la taille en bits du texte compressé. Corrige la "facilité" intrinsèque du texte.
- **Référence** (Carlini et al. 2021, Section 5.2) : $\log P_{\text{cible}}(x) / \log P_{\text{ref}}(x)$,
  avec un modèle plus petit entraîné sur les mêmes données.
- **Lowercase** et **Window** (Carlini et al. 2021) : rapport avec la perplexité du texte en minuscules ;
  perplexité minimale sur une fenêtre de 50 tokens.
- **Min-K% Prob** (Shi et al. 2024, équation 1) : moyenne des $\log p(x_i \mid x_{<i})$ sur les $k\%$
  tokens les moins probables ($k = 20$ par défaut).
- **Min-K%++** (Zhang et al. 2025, équations 3 et 4) : score par token
  $(\log p(x_t \mid x_{<t}) - \mu_{x_{<t}})/\sigma_{x_{<t}}$, où $\mu, \sigma$ sont la moyenne et
  l'écart-type de $\log p(z \mid x_{<t})$ sous $z \sim p(\cdot \mid x_{<t})$, puis moyenne sur les $k\%$
  plus faibles.

## Variantes (une ligne par variante / papier)

- Loss / PPL : baseline universelle, sans calibration (Carlini et al. 2021 ; Shi et al. 2024, Section 4.2).
- zlib, Lowercase, Small/Medium Ref, Window : calibrations par une référence (Carlini et al. 2021, Section 5.2).
- Min-K% : agrégation sur les tokens les plus "surprenants" (Shi et al. 2024).
- Min-K%++ : calibration par token avec la distribution complète du vocabulaire (Zhang et al. 2025).
- Mode "en ligne" de Min-K%++ : score sur des fenêtres de 32 tokens (Zhang et al. 2025, Annexe C).

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)

| Score | Logprobs des tokens du texte fourni | Distribution complète (logits) | Modèle de référence | Poids |
|---|---|---|---|---|
| Loss, zlib, Min-K%, Window | oui | non | non | non |
| Lowercase | oui (2 passes) | non | non | non |
| Small/Medium Ref | oui | non | oui (même tokenizer, mêmes données) | non |
| Min-K%++ | oui | **oui** (ou au moins $\mu, \sigma$ par position) | non | non |

Aucun marquage préalable des données. Dans Carlini et al. 2021, les scores sont appliqués à des
textes **générés par le modèle**, ce qui ne demande que les logprobs de la complétion.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)

Niveau extrait (phrase, passage de 32 à 512 mots, ou séquence de 256 tokens). Sortie : score
continu, rendu binaire par un seuil (choisi sur un ensemble de validation, Shi et al. 2024,
Section 5.1). Pas de p-value. Agrégation à l'échelle d'un livre par taux d'extraits positifs
(Shi et al. 2024, Section 5).

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)

| Papier | Modèle | Benchmark | Métrique | Loss | zlib | Min-K% | Min-K%++ | Source |
|---|---|---|---|---|---|---|---|---|
| Shi 2024 | 5 modèles (moy.) | WikiMIA | AUC | 0,67 | 0,65 | 0,72 | | Table 1, p. 6 |
| Shi 2024 | 5 modèles (moy.) | WikiMIA | TPR@5%FPR | 19,3 | 20,6 | 22,2 | | Table 6, p. 19 |
| Shi 2024 | GPT-3 davinci-003 | Livres (validation) | AUC | 0,84 | 0,81 | 0,88 | | Figure 3, p. 7 |
| Shi 2024 | LLaMA 7B finetuné | Contamination contrôlée | AUC | 0,84 | 0,68 | 0,86 | | Table 3, p. 8 |
| Zhang 2025 | 5 modèles (moy.) | WikiMIA-32 orig. | AUROC % | 66,5 | 67,0 | 67,8 | 78,3 | Table 1, p. 8 |
| Zhang 2025 | Pythia-12B | MIMIR (moy. 7) | AUROC % | 54,9 | 54,8 | 55,9 | 58,7 | Table 2, p. 9 |
| Zhang 2025 | Pythia-12B | **MIMIR Github** | AUROC % | 74,0 | 74,8 | 74,3 | 74,2 | Table 2, p. 9 |
| Zhang 2025 | Pythia-12B | **MIMIR Github** | TPR@5%FPR | 40,7 | 40,8 | 40,8 | 40,1 | Table 9, p. 18 |
| Carlini 2021 | GPT-2 XL | Générations conditionnées Internet | mémorisés / 100 | 39 | 67 | | | Table 2, p. 10 |

Aucun de ces papiers ne donne de TPR@1%FPR, d'intervalle de confiance ni de test statistique.

## Testé sur du code ? (oui/non, détails)

Partiellement. Seul résultat chiffré sur du code : le sous-ensemble **Github de MIMIR** (Pile
train vs test) avec Pythia, dans Zhang et al. 2025 (Tables 2 et 9) : toutes les méthodes sont
proches (AUROC 74 à 75 % à 12B), Min-K%++ n'apporte rien sur Loss ou zlib. Carlini et al. 2021
trouvent 31 exemples de code et 30 fichiers de configuration parmi les 604 mémorisés (Table 1), mais
sans évaluation MIA dédiée. Shi et al. 2024 : pas de code.

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)

Partiel. Ces scores exigent les logprobs des tokens **du texte fourni**. Si les API ne les donnent
que sur les tokens générés (à vérifier, voir docs/model_access.md), on ne peut pas scorer
directement un snippet. Contournements : (1) schéma de Carlini et al. 2021 : donner un préfixe,
faire générer, scorer la génération (et la comparer au vrai suffixe) ; (2) Min-K%++ demande en plus
la distribution complète, que les API donnent au mieux en top-k : approximation non étudiée.
Shi et al. 2024 appliquent Min-K% à text-davinci-003 sans préciser comment les logprobs du texte
ont été obtenus.

## Coût (requêtes / passes forward / générations par échantillon)

Loss, zlib, Min-K%, Min-K%++, Window : **1 passe forward** par échantillon, surcoût négligeable
(Zhang et al. 2025, Annexe A). Lowercase : 2 passes. Référence : 1 passe sur la cible + 1 sur la
référence. Pour comparaison, Neighbor coûte environ 25 fois plus sur MIMIR (Zhang et al. 2025,
Table 2). Version API par génération : 1 génération par préfixe (plus si échantillonnage).

## Avantages

- Très simples, sans entraînement ni données de référence, fonctions pures faciles à tester.
- Coût minimal : un seul forward partagé par tous les scores, on peut tous les calculer d'un coup.
- Baselines obligatoires de toute la littérature ; comparables entre papiers.
- Min-K%++ robuste au choix de $k$ (Zhang et al. 2025, Figure 4).

## Limites et biais

- **Biais temporel** : les gains spectaculaires sont mesurés sur WikiMIA (membres pré-2017,
  non-membres post-2023). Sur MIMIR (même distribution), tous les scores sont proches du hasard
  sauf Github, et les écarts entre méthodes deviennent faibles (Zhang et al. 2025, Table 2).
- Confusion entre "mémorisé" et "facile / fréquent / répétitif" : le boilerplate, les licences et
  les motifs répétés ont une perplexité basse sans être forcément membres (Carlini et al. 2021,
  Section 5.2). Le code y est particulièrement exposé.
- Sensibles à la longueur et à la taille du modèle (Shi et al. 2024, Figure 2).
- Seuil dépendant du modèle et du domaine.
- Pas d'intervalles de confiance ni de TPR@1%FPR dans les papiers lus.

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)

- Implémenter dans src/codetrace/attacks une fonction qui, à partir d'un seul vecteur de logprobs
  (et des logits si disponibles), renvoie Loss, zlib, Min-K% (plusieurs $k$), Min-K%++, Window.
  Pseudo-code de Min-K%++ en Annexe A de Zhang et al. 2025.
- Protocole authentique vs perturbé : calculer chaque score $s$ sur le code authentique $x$ et sur
  ses perturbations $\tilde{x}_j$, et utiliser $s(x) - \frac{1}{m}\sum_j s(\tilde{x}_j)$ comme score
  calibré. Les perturbations jouent le rôle de référence, comme Lowercase chez Carlini et al. 2021
  ou les voisins chez Mattern et al. 2023.
- Les scores bruts restent des baselines obligatoires, à côté du classifieur temporel sans modèle.
- Modèles ouverts : tous les scores. API fermées : voie "générer puis scorer" à prototyper.
- Prétraitement : retirer licences et en-têtes standards ; contrôler la longueur en tokens.

## Papiers lus (liste des fiches notes/)

- notes/shi2024-min-k-prob.md
- notes/zhang2025-min-k-plus-plus.md
- notes/carlini2021-extracting-training-data.md (lecture ciblée)

## Fiche résumé

Famille : scores directs sur les log-probabilités (sans référence, ou référence zlib / petit modèle)
Accès : logprobs des tokens du texte fourni ; distribution complète pour Min-K%++ ; boîte grise
Niveau : extrait, score continu seuillé
Code testé : partiellement (MIMIR Github, Pythia ; aucun gain de Min-K%++ sur Loss/zlib)
API fermées : partiel (seulement via génération puis score de la complétion, à vérifier)
Coût : 1 passe forward par échantillon (2 pour Lowercase / Ref)
Force principale : simplicité et coût minimal, baselines de référence
Faiblesse principale : gains surtout mesurés sur benchmarks à biais temporel ; confond mémorisation et facilité du texte
Priorité CodeTrace : haute
