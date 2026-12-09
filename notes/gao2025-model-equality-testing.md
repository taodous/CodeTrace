# Fiche : Gao, Liang, Guestrin 2025, Model Equality Testing: Which Model Is This API Serving?

Statut : lue le 2026-11-23. Source : PDF local via pdftotext
(papers/audit-api/gao2025-model-equality-testing.pdf, arXiv 2410.20247v2 du 8 avril 2025).
Lu : Sections 1 à 7, Annexes A.2, B.1, B.2 (début), C.3, C.5, C.6, C.7, C.9 (début), D (intro).
Le Tableau 1 (résultats par endpoint) est composé de symboles que pdftotext ne restitue pas :
seuls les résultats écrits dans le texte sont rapportés ; le détail par endpoint est à relire
sur le PDF.

Ce papier n'est pas une MIA. Il est fiché pour son test à deux échantillons (MMD), pour ce qu'il
dit de l'accès aux API (texte seulement, dates, modèles) et pour la reproductibilité.

## 1. Référence (BibTeX)

```bibtex
@inproceedings{gao2025model,
  author    = {Gao, Irena and Liang, Percy and Guestrin, Carlos},
  title     = {Model Equality Testing: Which Model Is This {API} Serving?},
  booktitle = {The Thirteenth International Conference on Learning Representations, {ICLR} 2025},
  year      = {2025},
  address   = {Singapore},
  eprint    = {2410.20247},
  archivePrefix = {arXiv},
  url       = {https://openreview.net/forum?id=QCDdI7X3f9}
}
```
Stanford University. Code, package Python et dataset de 1.1M complétions :
https://github.com/i-gao/model-equality-testing. Conflit d'intérêts déclaré : P. Liang
cofondateur de Together AI, fournisseur audité (p. 11).

## 2. Problème et hypothèse (3 phrases)

Les API d'inférence (fermées ou open-weights comme Llama sur Bedrock, Azure) peuvent quantifier,
marquer (watermark), fine-tuner le modèle ou mal implémenter le décodage sans le dire, et dériver
dans le temps (Section 1). Les auteurs formalisent l'audit comme un test à deux échantillons
"Model Equality Testing" : à partir de complétions échantillonnées de l'API (Q) et d'une référence
(P, poids publiés ou même API à une date antérieure), tester $P = Q$ (Section 2). Hypothèse : un
test MMD avec un noyau de chaînes simple (Hamming) a assez de puissance avec environ 10
échantillons par prompt, **sans accès aux logprobs** (Sections 3 et 4).

## 3. Méthode

Problème (Section 2, éq. 1 et 2) : distribution $\pi$ sur m prompts, longueur max L ;
$D_P, D_Q$ = N paires (prompt, complétion) ;
$H_0 : \pi(x)P(y|x) = \pi(x)Q(y|x)$, erreur de type 1 contrôlée à $\alpha$.

MMD (Section 3, éq. 3 et 4), avec noyau $k(z,z') = \mathbb{1}\{x = x'\}\,\tilde k(y,y')$ :
$$\widehat{\mathrm{MMD}}(D_P,D_Q) = \frac{1}{N(N-1)}\sum_{z \ne z' \in D_P} k(z,z')
+ \frac{1}{N(N-1)}\sum_{z \ne z' \in D_Q} k(z,z') - \frac{2}{N^2}\sum_{z\in D_P}\sum_{z'\in D_Q} k(z,z')$$

Noyau retenu, Hamming (éq. 7), complétions complétées à droite jusqu'à L :
$$\tilde k_{hamming}(y,y') = \sum_{i=1}^{L} \mathbb{1}\{y_i = y'_i\}$$
(pseudo-métrique : MMD nul n'implique pas $P = Q$, Annexe A.1). Comparés : all-substrings (éq. 5),
one-hot (éq. 6), L1 et $\chi^2$ à deux échantillons (éq. 8 et 9).

p-valeurs (Annexe A.2) : (1) simulation de la nulle en tirant $D_P, D_Q$ tous deux de P (Alg. 1,
utilisée dans le texte principal, exige beaucoup d'accès à P) ; (2) permutation (Alg. 2), sans
échantillons supplémentaires, puissance similaire en pratique (Annexe C.7).

Audit d'API (Section 5, éq. 10 et 11) : nulle composite (fp32 OU fp16) ; rejet si
$p_1 < \alpha$ ET $p_2 < \alpha$, ce qui contrôle le FPR à $\alpha$. Bonferroni sur les 3
distributions de prompts pour la Figure 1 ($\alpha = 0.01/3$).

Variante avec probabilités (Annexe C.5) : tests d'adéquation (goodness-of-fit) utilisant
$P(y|x)$ du modèle de référence sur les complétions observées (L1, L2, Pearson $\chi^2$,
$\chi^2$ tronqué, rapport de vraisemblance, éq. 12 à 17).

Accès requis : uniquement des **complétions échantillonnées** (texte décodé) à température 1, et
un échantillon de référence (poids locaux ou historique de l'API). Aucun logprob.

## 4. Setup

- Simulations (Section 4) : 25 prompts Wikipedia de 100 caractères (5 langues), L = 50,
  température 1, 100 simulations Monte Carlo pour la puissance, 10 distributions de prompts,
  $\alpha = 0.05$. Modèles : Mistral 7B Instruct, Llama-3 8B/70B, Llama-3.1 8B/70B Instruct.
  Alternatives : nf4, int8, fp16, watermark Kirchenbauer (biais 2.5), fine-tuning (lr 1e-6,
  Wikipedia i.i.d. ou CodeAlpaca hors distribution), changement de modèle (13 modèles dont 5 OpenAI).
- Échantillonnage local (Annexe B.1) : 15 000 complétions par prompt en fp32, 5 000 pour les
  autres variantes ; température 1 sans top-k ni top-p ; Transformers et vLLM sur GPU mixtes.
  Gabarits de chat vérifiés via le **nombre de tokens de prompt renvoyé par l'API** ; le gabarit
  Llama-3.1 de Transformers inclut la date du jour et ne correspondait pas, remplacé par celui de
  Llama-3. Note 9 : en octobre 2024, Together est passé au gabarit Llama-3.1 avec date.
- Audit réel (Section 5, Annexe B.1) : 31 endpoints, 9 fournisseurs (Amazon Bedrock, Anyscale,
  Azure AI Studio, Deepinfra, Fireworks, Groq, Perplexity, Replicate, Together), Llama-3 et 3.1
  8B/70B (+405B entre API), juillet à août 2024 (dates par endpoint : Tableaux 2 à 5). Prompts :
  Wikipedia (m = 25, L = 50) ; HumanEval et UltraChat (m = 20, L = 250 tokens ou 3000 caractères)
  pour les 8B. Tests en **espace de caractères** car les API renvoient du texte décodé ;
  $\alpha = 0.01$, N = 10m, 10 répétitions, échec si taux de rejet moyen $\ge 0.5$.
- Pas de notion membres / non-membres (pas une MIA).

## 5. Résultats clés

| Résultat | Valeur | Source |
|---|---|---|
| Puissance médiane MMD Hamming (quantif. + watermark), 10 éch./prompt | 77.4 % | Résumé, Section 4.1, Fig. 2 |
| Alternative la plus difficile | fp16 (puissance initiale faible) | Section 4.1, Fig. 2 droite |
| Fine-tuning Llama-3 8B, 1 époque (42 pas) | puissance > 50 %, y compris fine-tuning sur code hors distribution | Section 4.2, Fig. 3 |
| Changement de modèle (espace caractères) | 100 % sauf intra-famille Llama : 3.1 8B vs 3.1 70B 75 %, 3 8B vs 3.1 8B 76 % | Section 4.3, Fig. 3 |
| Endpoints signalés | 11 sur 31 ; Perplexity échoue à tous ; Amazon Bedrock parmi les plus signalés | Résumé, Section 5, Tableau 1 |
| Coût d'un audit | < 1 $ ; max 0.14 $ (Wikipedia), 0.83 $ (HumanEval), 0.93 $ (UltraChat) sur Azure Llama-3 70B | Section 5 |
| Taille d'effet | Perplexity Llama-3 8B vs fp32 : MMD 0.03, comparable à Llama-3 8B vs GPT-3.5-Turbo (0.03) | Section 5, Fig. 3 |
| MMD vs exactitude HumanEval | corrélation modérée, $R^2 = 0.392$ (0.394 dans la figure) | Section 5, Fig. 4 |
| Tests avec probabilités (goodness-of-fit) | meilleurs si N < 1000, moins bons ensuite (biais d'approximation) | Annexe C.5, Fig. 9 |

Informations sur l'accès API (été 2024) : seuls deux fournisseurs déclaraient des optimisations
modifiant la distribution (Fireworks : cache sémantique ; Together : quantification) (note 7) ;
Anyscale a déprécié ses endpoints en août 2024 (note 6) ; Together : endpoints "turbo" seulement
pour Llama-3.1 au moment de la collecte (Annexe B.1) ; Perplexity semble produire des complétions
de plus faible entropie, suggérant un cache ou une température mal implémentée (Annexe D). Le
papier ne dit rien des logprobs renvoyés par ces API, ni de Gemini ni du déterminisme à T = 0.

## 6. Limites et biais

- Hamming MMD n'est pas universel (Annexe A.1), faible contre fp16 (Section 4.1).
- La règle composite (fp32 OU fp16) est conservatrice et réduit la puissance (Section 5).
- Suppose les mêmes paramètres de décodage et le même gabarit de chat des deux côtés ; un gabarit
  différent (date dans Llama-3.1) suffit à faire différer les distributions (Annexe B.1).
- Seulement des Llama et des API de l'été 2024 ; résultats datés, les fournisseurs changent.
- Ne localise pas la cause (quantification, cache, décodage), seulement l'écart.
- Biais temporel : sans objet pour une MIA, mais le papier documente que la même API peut dériver
  dans le temps, ce qui menace la reproductibilité de toute mesure par API.

## 7. Réutilisable pour CodeTrace

- Package et dataset : https://github.com/i-gao/model-equality-testing (MMD, permutation,
  simulation de la nulle, 1.1M complétions dont HumanEval sur Llama-3/3.1).
- Avant d'utiliser un fournisseur pour un modèle open-weights (Llama 3.3 70B, Mistral 24B,
  DeepSeek), vérifier qu'il sert bien les poids de référence (test MMD ou, si logprobs, test de
  Chauvin 2026) ; sinon les scores MIA mesurés via l'API ne valent pas pour "le modèle".
- Le MMD Hamming sur complétions est un test à deux échantillons utilisable en sortie seule
  (API fermées) : il compare des distributions de complétions, par exemple sur code authentique
  vs perturbé.
- Bonnes pratiques : vérifier le nombre de tokens de prompt renvoyé par l'API pour valider le
  gabarit ; consigner les dates de requête par endpoint (Tableaux 2 à 5 comme modèle).

## 8. Idées d'expériences

1. Audit d'équivalence : 20 prompts HumanEval, 10 complétions par prompt à T = 1 sur l'API et sur
   les poids locaux du même modèle (ou une version quantifiée), test MMD à $\alpha = 0.01$.
2. Score MIA en sortie seule : pour un extrait de code, comparer par MMD les complétions obtenues
   à partir d'un préfixe authentique et d'un préfixe perturbé (p-valeur par permutation).
3. Étudier la puissance des tests d'adéquation (Annexe C.5) quand on a $P(y|x)$ en local : utile
   pour juger si une API "colle" au modèle local sur des extraits de code membres.
