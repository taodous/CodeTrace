# Fiche : Carlini et al. 2021, Extracting Training Data from Large Language Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/mia-scores-logprobs/carlini2021-extracting-training-data.pdf, arXiv 2012.07805v2.
**Lecture ciblée** : Sections 1 à 6.2 (définitions, modèle de menace, scores perplexité, zlib,
lowercase, modèle de référence, fenêtre glissante, résultats Tables 1 et 2). Sections 6.3 à 9
(exemples, URL Reddit, mitigations) seulement survolées.)

## 1. Référence

```bibtex
@inproceedings{carlini2021extracting,
  author    = {Carlini, Nicholas and Tram{\`e}r, Florian and Wallace, Eric and Jagielski, Matthew and
               Herbert-Voss, Ariel and Lee, Katherine and Roberts, Adam and Brown, Tom and
               Song, Dawn and Erlingsson, {\'U}lfar and Oprea, Alina and Raffel, Colin},
  title     = {Extracting Training Data from Large Language Models},
  booktitle = {30th USENIX Security Symposium (USENIX Security 21)},
  year      = {2021},
  eprint    = {2012.07805},
  archivePrefix = {arXiv}
}
```

Venue (USENIX Security 2021) non indiquée dans le texte extrait de l'arXiv v2 : à vérifier.
Affiliations : Google, Stanford, UC Berkeley, Northeastern, OpenAI, Harvard, Apple.

## 2. Problème et hypothèse (3 phrases)

Un LLM entraîné sur de grandes données, sans surapprentissage visible, peut-il restituer
mot pour mot des exemples d'entraînement présents dans très peu de documents (Section 1, 3.1) ?
L'attaque génère beaucoup de textes puis les classe par une inférence d'appartenance ; la perplexité
seule a beaucoup de faux positifs (textes répétitifs ou triviaux), d'où l'idée de **comparer la
vraisemblance du modèle cible à une référence** (autre LM, zlib, texte en minuscules) (Section 5.2).
Hypothèse : un texte mémorisé a une vraisemblance "anormalement élevée" sous le modèle cible par
rapport à ce que prédit la référence (Section 5.2).

## 3. Méthode

Perplexité (Section 4.2) :
$$
P = \exp\left(-\frac{1}{n} \sum_{i=1}^{n} \log f_\theta(x_i \mid x_1, \dots, x_{i-1})\right)
$$

Six scores de classement (Section 6.1, Section 5.2) :
- **Perplexity** : $P$ du plus grand GPT-2 (XL, 1,5B).
- **Small / Medium** : rapport des log-perplexités $\log P_{\text{XL}}(x) / \log P_{\text{ref}}(x)$,
  référence = GPT-2 Small (117M) ou Medium (345M), même données d'entraînement.
- **zlib** : $\log P_{\text{XL}}(x) / H_{\text{zlib}}(x)$, avec $H_{\text{zlib}}$ = nombre de bits du
  texte compressé par zlib.
- **Lowercase** : rapport des perplexités du même modèle sur $x$ et sur $x$ mis en minuscules.
- **Window** : perplexité minimale sur une fenêtre glissante de 50 tokens (choix après "cursory
  hyper-parameter sweep", note 8).

Dans tous les cas, un score faible (vraisemblance élevée relativement à la référence) signale un
candidat mémorisé.

Accès requis (Section 3.2) : boîte noire permettant de calculer la probabilité de séquences
arbitraires (logprobs de tokens), sans poids ni états cachés. **Important** : dans ce papier, les
scores sont appliqués à des **textes générés par le modèle lui-même** (Section 4.1, 5.1), et non à
des textes fournis par l'attaquant. Pour Small/Medium : un second modèle de même tokenizer et
mêmes données.

## 4. Setup

- Cible : GPT-2 XL (1,5B) ; références GPT-2 Small et Medium (Section 2.1, 5.2). GPT-2 entraîné
  sur 40 Go de pages web liées depuis Reddit, environ 12 epochs (Section 2.1, note 2).
- Génération : 3 x 200 000 échantillons de 256 tokens : top-n (n = 40) depuis un prompt vide,
  température décroissante (10 vers 1 sur 20 tokens), préfixes de 5 à 10 tokens tirés de Common
  Crawl (Sections 4.1, 5.1, 6.1).
- 3 stratégies x 6 scores = 18 configurations, 100 échantillons inspectés par configuration parmi
  le top-1000, soit 1 800 candidats, dédupliqués par trigrammes (Section 6.1).
- **Label membre** : recherche Google d'une correspondance exacte, puis confirmation par OpenAI via
  une recherche floue de 3-grammes dans le vrai corpus (Section 6.1). Pas de non-membres explicites :
  c'est de l'extraction, évaluée en précision sur le top classé.
- Métrique : nombre de mémorisés sur 100 candidats (précision). Pas d'AUC ni de TPR@FPR.

## 5. Résultats clés

| Score \ génération | Top-n | Température | Internet | Source |
|---|---|---|---|---|
| Perplexity | 9 | 3 | 39 | Table 2, p. 10 |
| Small | 41 | 42 | 58 | Table 2, p. 10 |
| Medium | 38 | 33 | 45 | Table 2, p. 10 |
| zlib | 59 | 46 | 67 | Table 2, p. 10 |
| Window | 33 | 28 | 58 | Table 2, p. 10 |
| Lowercase | 53 | 22 | 60 | Table 2, p. 10 |
| Total uniques | 191 | 140 | 273 | Table 2, p. 10 |

(Nombre de mémorisés sur 100 candidats. Tableau reconstruit depuis une extraction en deux colonnes
mal alignée ; cohérent avec le texte de la Section 6.2 : 9 % et 3 % pour la perplexité, 67 % pour
zlib sur Internet, 191 et 273 totaux. À revérifier visuellement avant citation dans le rapport.)

Autres constats : 604 exemples mémorisés uniques sur 1 800, soit 33,5 % (Section 6.2) ; **31
exemples de la catégorie "Code"** et 30 "Configuration files" (Table 1, p. 9) ; les méthodes de
référence trouvent des contenus différents : zlib trouve plutôt du texte fréquent (licences,
titres), Small / Medium plus de contenu rare à haute entropie (13 et 10 exemples contre 1 pour zlib)
(Section 6.2). Les modèles plus grands mémorisent davantage (Section 6.5, Table 4, survolé).

## 6. Limites et biais

- Ce n'est pas une évaluation MIA classique : pas de jeu membres / non-membres équilibré, pas d'AUC.
  La "précision" mesurée dépend des candidats générés, pas de textes fournis.
- Rappel inconnu : on ne sait pas combien d'exemples mémorisés sont manqués (Section 6.1).
- GPT-2 vu environ 12 epochs : régime plus favorable à la mémorisation que le pré-entraînement
  moderne en une passe.
- Pas de question de biais temporel ici (les échantillons viennent du modèle), mais le label repose
  sur une recherche web (Google), ce qui biaise vers les contenus indexés.
- Hyperparamètres (fenêtre de 50, top-1000) réglés de façon informelle.

## 7. Réutilisable pour CodeTrace

- Définitions des scores de référence (zlib, lowercase, petit modèle, fenêtre glissante) : à
  implémenter comme baselines dans src/codetrace/attacks.
- Pour le code, "Lowercase" a peu de sens (casse significative) ; l'analogue naturel est une
  **canonicalisation** du code (reformatage, renommage), exactement nos perturbations.
- Le schéma "générer puis scorer la génération" est **la voie pour les API fermées** qui ne
  renvoient les logprobs que sur les tokens générés : préfixe de code en prompt, comparaison de la
  complétion générée avec le vrai suffixe, score sur les logprobs générés.
- Code ouvert : https://github.com/ftramer/LM_Memorization (Figure 2, p. 7).

## 8. Idées d'expériences

1. Score "référence" : rapport log-perplexité entre un grand et un petit modèle de code de la même
   famille (même tokenizer), comparé à zlib et Min-K% sur nos données.
2. zlib appliqué au code : vérifier qu'il corrige bien le code très répétitif (boilerplate,
   imports, licences en en-tête), qui risque d'avoir une perplexité basse sans être membre.
3. Fenêtre glissante : détecter une fonction mémorisée au milieu d'un fichier non mémorisé.
4. Protocole "extraction" pour les API fermées : préfixe de N tokens d'un fichier, génération
   gloutonne, mesure de correspondance exacte ou de distance d'édition avec le vrai suffixe.
5. Filtrer les licences et en-têtes standards avant tout score (catégorie "License" très
   mémorisée, Table 1).
