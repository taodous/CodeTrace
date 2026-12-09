# Fiche : Kaneko et al. 2024, Sampling-based Pseudo-Likelihood for Membership Inference Attacks

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/mia-boite-noire/kaneko2024-samia.pdf, arXiv 2404.11262v1, preprint de 8 pages, 2 colonnes ;
le texte extrait entremêle les colonnes, les formules ont été reconstruites et sont à revérifier.)

## 1. Référence (BibTeX)

```bibtex
@article{kaneko2024samia,
  author  = {Kaneko, Masahiro and Ma, Youmi and Wata, Yuki and Okazaki, Naoaki},
  title   = {Sampling-based Pseudo-Likelihood for Membership Inference Attacks},
  journal = {arXiv preprint arXiv:2404.11262},
  year    = {2024}
}
```

Affiliations : MBZUAI, Tokyo Institute of Technology, University of Tokyo. Venue de publication
éventuelle non précisée dans le PDF (version arXiv v1).

## 2. Problème et hypothèse (3 phrases)

Les MIA à base de vraisemblance (LOSS, zlib, Min-K%) ne s'appliquent pas aux modèles propriétaires
(ChatGPT, Claude 3) qui ne renvoient pas la vraisemblance (Abstract, Section 1). Les auteurs
proposent SaMIA, qui remplace la vraisemblance par une pseudo-vraisemblance estimée par
échantillonnage : la proportion de n-grams du vrai suffixe retrouvés dans des continuations
générées à partir du préfixe (Section 2.2). Hypothèse : un texte vu à l'entraînement fait générer
au modèle davantage de n-grams de sa suite qu'un texte non vu (Section 2.3).

## 3. Méthode

Découpage (Section 2.2, p. 2) : $x=(w_1,\dots,w_T)$, préfixe $x_{prefix}=(w_1,\dots,w_{T/2})$,
référence $x_{ref}=(w_{T/2+1},\dots,w_T)$ (découpage en mots). On génère $m$ candidats
$x^{j}_{cand} \sim f(x_{prefix})$.

Similarité (Équation 1) : ROUGE-N, rappel des n-grams de la référence :
$$\mathrm{ROUGE\text{-}N}(x_{cand},x_{ref})=\frac{\sum_{g_n\in x_{ref}}\mathrm{Count}_{match}(g_n)}{\sum_{g_n\in x_{ref}}\mathrm{Count}(g_n)}$$

Décision SaMIA (Équation 5, p. 3) : moyenne sur les $m$ échantillons, seuil $\tau$ fixé sur des
données de développement :
$$A_f(x)=\mathbb{1}\Big[\tfrac{1}{m}\textstyle\sum_{j=1}^{m}\mathrm{ROUGE\text{-}N}(x^{j}_{cand},x_{ref})>\tau\Big]$$

Variante SaMIA*zlib (Équation 7, p. 3) : chaque terme est multiplié par $\mathrm{zlib}(x^{j}_{cand})$
(entropie zlib en bits du candidat), pour pénaliser les générations répétitives :
$$A_f(x)=\mathbb{1}\Big[\tfrac{1}{m}\textstyle\sum_{j}\mathrm{ROUGE\text{-}N}(x^{j}_{cand},x_{ref})\cdot \mathrm{zlib}(x^{j}_{cand})>\tau\Big]$$

Justification (Équations 2 à 4) : par la loi des grands nombres, la fréquence d'apparition d'un
texte parmi les échantillons converge vers sa probabilité sous le modèle ; la similarité aux
échantillons sert donc de proxy de vraisemblance (argument heuristique, non prouvé pour ROUGE).

Accès requis : **texte généré uniquement**, avec échantillonnage. Pas de logprobs, pas de modèle de
référence.

Hyperparamètres (Section 3.2, p. 4) : ROUGE-1, $m=10$ candidats, température 1.0, top-k 50,
top-p 1.0, max_length 1024.

## 4. Setup

- Modèles : GPT-J-6B, OPT-6.7B, Pythia-6.9B, LLaMA-2-7B (Section 3.2). Tous open-weights :
  **aucun modèle fermé testé** malgré la motivation (Limitations).
- Benchmark : WikiMIA seul, groupes de longueur 32, 64, 128, 256 mots (Section 3.2).
- Membres / non-membres : pages Wikipedia d'événements créées avant 2017 (membres) vs après 2023
  (non-membres), **split purement temporel** (Section 3.2).
- Baselines : LOSS, Lowercase, PPL/zlib, Min-K% Prob (k = 20 %).
- Métriques : AUC et TPR@10%FPR (pas de TPR à 1 % FPR), un seul run par modèle, ~48 h GPU V100
  par modèle (Section 3.2).

## 5. Résultats clés

Moyennes sur les 4 groupes de longueur (Tableau 1, p. 5) :

| Modèle | Min-K% AUC / TPR@10% | SaMIA AUC / TPR@10% | SaMIA*zlib AUC / TPR@10% |
|---|---|---|---|
| GPT-J-6B | 0.69 / 26.8 | 0.64 / 19.9 | 0.66 / 26.0 |
| OPT-6.7B | 0.64 / 25.8 | 0.66 / 31.8 | 0.71 / 37.3 |
| Pythia-6.9B | 0.68 / 26.6 | 0.64 / 20.4 | 0.66 / 23.7 |
| LLaMA-2-7B | 0.54 / 10.7 | 0.60 / 16.4 | 0.62 / 20.0 |

Effet de la longueur (Tableau 2, p. 5) : SaMIA passe de 0.55 (32 mots) à 0.80 (256 mots) sur
OPT-6.7B, et de 0.53 à 0.71 sur LLaMA-2-7B ; à 256 mots SaMIA dépasse toutes les baselines
(par ex. GPT-J : 0.77 vs Min-K% 0.71).

Analyses (Section 4, p. 6 à 8, OPT-6.7B et LLaMA-2-7B) :
- ROUGE-1 meilleur que ROUGE-2 (Figure 2, p. 6).
- Rappel indispensable : la variante précision donne ~0.50 d'AUC (Tableau 3, p. 6).
- Nombre d'échantillons : OPT 0.61 (1) puis 0.66 (6 à 10), plateau au-delà de 5 (Tableau 4, p. 7).
- Ratio de préfixe : 25 % dégrade, 75 % n'améliore pas et dégrade à 256 mots ; 50 % retenu
  (Figure 4, Section 4.4, p. 7).

## 6. Limites et biais

- **Biais temporel majeur** : WikiMIA seul, split avant 2017 / après 2023 ; les AUC peuvent
  provenir du décalage de distribution (Duan et al. 2024). Aucune baseline sans modèle.
- Un seul dataset, quatre modèles ~7B, un seul run, pas d'intervalle de confiance (Limitations).
- Aucun test sur API fermée alors que c'est la motivation.
- ROUGE-1 sur des mots : très sensible au vocabulaire commun ; sur du code, les mots-clés du
  langage (def, return, if) gonfleraient le rappel pour tous les extraits.
- Faible sur textes courts (AUC ~0.55 à 32 mots), or beaucoup de fonctions sont courtes.
- La justification par la loi des grands nombres porte sur la probabilité exacte d'un texte, pas
  sur un rappel ROUGE : le lien est heuristique.

## 7. Réutilisable pour CodeTrace

- Code : https://github.com/nlp-titech/samia (note 1, p. 1).
- Score trivial à implémenter comme fonction pure (rappel n-gram moyen, avec ou sans zlib).
- Sert de baseline boîte noire simple à côté de N-gram coverage (Hallinan et al. 2025), qui en est
  une généralisation (agrégation max, n-grams plus longs).

## 8. Idées d'expériences

1. SaMIA sur code avec tokenisation lexicale (tokenize Python) et rappel de n-grams pour n = 1 à 4 ;
   vérifier si l'optimum n = 1 du texte se déplace vers des n plus grands sur du code.
2. Retirer les mots-clés et la ponctuation du calcul (ou pondérer par IDF sur un corpus de code)
   pour éviter un rappel élevé dû au seul langage.
3. Étude de longueur : AUC en fonction du nombre de lignes de la fonction.
4. Variante "perturbée" : comparer le rappel avec préfixe authentique vs préfixe aux identifiants
   renommés ; la différence est un score de type voisinage sans logprobs.
5. Mesurer le plateau en $m$ sur code pour fixer le budget API.
