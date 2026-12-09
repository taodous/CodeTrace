# Fiche : Dong, Jiang, Liu, Jin, Gu, Yang, Li 2024, Generalization or Memorization: Data Contamination and Trustworthy Evaluation for Large Language Models (CDD / TED)

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
PDF : papers/contamination/dong2024-cdd.pdf (arXiv 2402.15938v3). Sections 1 à 7 et Annexe A lues.
Tableau 3 relu en mode `pdftotext -raw` (p. 5) car le mode `-layout` mélangeait les lignes. Les symboles
grecs des hyperparamètres sont perdus par pdftotext ; ils sont restitués ci-dessous ($\alpha$, $\xi$,
$\tau$) selon l'usage de l'article, à revérifier sur le PDF.

## 1. Référence (BibTeX)

```bibtex
@inproceedings{dong2024cdd,
  author    = {Dong, Yihong and Jiang, Xue and Liu, Huanyu and Jin, Zhi and Gu, Bin and
               Yang, Mengfei and Li, Ge},
  title     = {Generalization or Memorization: Data Contamination and Trustworthy Evaluation
               for Large Language Models},
  booktitle = {Findings of the Association for Computational Linguistics: ACL 2024},
  year      = {2024},
  eprint    = {2402.15938},
  archivePrefix = {arXiv}
}
```
Venue : non indiquée sur la première page du PDF arXiv ; "Findings of ACL 2024" à vérifier.

## 2. Problème et hypothèse (3 phrases)

Détecter si un exemple de benchmark (prompt + réponse) a fuité dans l'entraînement, quand on n'a ni les
données, ni les probabilités, et alors que la fuite peut être "implicite" (variantes réécrites) (Section
1). Hypothèse : l'entraînement sur un exemple rend la distribution de sortie du modèle anormalement
"pointue" sur ce prompt, donc des échantillons tirés à température > 0 se ressemblent beaucoup entre eux
et avec la sortie gloutonne (Section 2, Fig. 2 et 3). CDD mesure cette concentration via la distance
d'édition entre échantillons ; TED corrige l'évaluation en retirant le pic (Section 3).

## 3. Méthode

Distance d'édition au niveau token $\mathrm{ED}(a,b)$ (Eq. 1). On tire $n$ échantillons
$S = \{s_1..s_n\}$ (température 0.8, $n = 50$, Annexe A) et la sortie gloutonne $s_{t=0}$.

Distribution des distances (Eq. 4) :
$$\rho(d) = \frac{1}{n}\sum_{i=1}^{n} \mathbb{1}\big[\mathrm{ED}(s_i, s_{t=0}) = d\big]$$

Pic (Eq. 5 et 6), avec $l = \max_{s \in S} \mathrm{Len}(s)$ (plafonné à 100) :
$$\mathrm{Peak}(M; x) = F(d \le \alpha \cdot l) = \sum_{d=0}^{\alpha l} \rho(d)$$

Décision (Eq. 7) : "Leaked" si $\mathrm{Peak}(M;x) > \xi$. Défaut $\alpha = 0.05$, $\xi = 0.01$
(Algorithme 1, Section 4.2). Le score continu $\mathrm{Peak}$ sert aussi pour l'AUC.

Point clé : la référence est $s_{t=0}$ et non la vraie réponse $y$ (Eq. 3 remplacée par Eq. 4), ce qui
rend la méthode indépendante de la forme exacte du texte fuité (contamination implicite).

TED (Eq. 8 à 10) : retirer les échantillons à distance $\le \tau$ de $s_{t=0}$ et les doublons, puis
calculer Pass@1 sur le reste ($\tau = 2$).

Accès requis : texte généré seulement (échantillonnage avec température). Aucun logprob, aucun autre LLM.

## 4. Setup

- Contamination simulée par fine-tuning LoRA (Section 4.1, Tab. 1, Annexe A) :
  code = HumanEval fuité dans CodeLlama / CodeGen, avec données StarCoder ; raisonnement = GSM8K dans
  Llama2 / Bloom, avec RedPajama. Ratios de mélange 1:{0, 0.1K, 1K, 10K}, 3 learning rates, 0 à 20
  "occurrences" (époques), formes explicite et implicite (réécritures, ~90 % générées par ChatGPT).
- Membre = exemple vu au moins une fois en fine-tuning ; non-membre = occurrence 0 (modèle de base).
  Hypothèse non vérifiée : les modèles de base ne sont pas déjà contaminés (Section 7).
- DETCON : 2224 tâches de détection ; COMIEVAL : 560 tâches de mitigation (Section 4.1).
- Cas réel : ChatGPT (gpt-3.5 0613 "pre" et 1106 "post") sur HumanEval, HumanEval_R (reconstruit) et
  CodeForces2305 (90 problèmes postérieurs à mai 2023) (Section 4.4).

## 5. Résultats clés

| Benchmark | Méthode | Accuracy | F1 | AUC | Source |
|---|---|---|---|---|---|
| DETCON code | CDD | 0.715 | 0.694 | 0.761 | Tab. 3, p. 5 |
| DETCON code | Min-K% Prob | 0.563 | 0.524 | 0.565 | Tab. 3, p. 5 |
| DETCON code | Perplexity | 0.513 | 0.593 | 0.491 | Tab. 3, p. 5 |
| DETCON code | Embedding similarity | 0.524 | 0.569 | 0.571 | Tab. 3, p. 5 |
| DETCON raisonnement | CDD | 0.706 | 0.765 | 0.846 | Tab. 3, p. 5 |
| DETCON raisonnement | Min-K% Prob | 0.527 | 0.677 | 0.698 | Tab. 3, p. 5 |

| ChatGPT (pre / post) | Avg. Peak | Ratio contaminé (CDD) | Pass@1 | Source |
|---|---|---|---|---|
| HumanEval | 0.131 / 0.233 | 0.238 / 0.415 | 0.613 / 0.725 | Tab. 5, p. 8 |
| HumanEval_R | 0.046 / 0.059 | 0.098 / 0.110 | 0.430 / 0.468 | Tab. 5, p. 8 |
| CodeForces2305 | 0.005 / 0.006 | 0 / 0 | 0.062 / 0.079 | Tab. 5, p. 8 |

- Pour le cas réel, hyperparamètres plus stricts : $\alpha = 0$, $\xi = 0.2$ (Section 4.4).
- Contamination implicite : CDD reste robuste, les baselines chutent (Fig. 5b, qualitatif).
- TED : jusqu'à 66.9 % de réduction de l'inflation de Pass@1 (Tab. 4, occurrence 20).
- Gain relatif annoncé 21.8 % à 30.2 % sur la moyenne Acc/F1/AUC vs la meilleure baseline (Tab. 3).

## 6. Limites et biais

- Contamination simulée par LoRA fine-tuning jusqu'à 20 époques : signal bien plus fort qu'une
  occurrence unique en pré-entraînement. Les résultats ne disent rien du régime "vu une fois parmi des
  milliers de milliards de tokens".
- Confusion structurelle : une distribution pointue apparaît aussi pour des tâches faciles ou à
  réponse canonique (fonctions courtes, idiomes). Le cas ChatGPT HumanEval vs CodeForces2305 mélange
  date (biais temporel) et difficulté (Pass@1 0.61 vs 0.06) ; HumanEval_R n'isole qu'en partie ce facteur.
- Hyperparamètres $\alpha, \xi$ fixés "intuitivement" (Section 4.2), changés pour le cas réel.
- Pas de TPR à bas FPR, pas d'intervalles de confiance.
- Nécessite une tâche générative (prompt -> réponse) : pour un extrait de code isolé, il faut construire
  le prompt (préfixe, docstring, signature).
- Coût : 51 générations par exemple (50 + glouton), Section 7 et Annexe A.

## 7. Réutilisable pour CodeTrace

- Code : https://github.com/YihongDong/CDD-TED4LLMs (note 1, p. 1).
- DETCON contient une partie code (HumanEval sur CodeLlama / CodeGen) avec labels contrôlés : utile
  comme banc de test positif pour notre pipeline boîte noire.
- Score $\mathrm{Peak}$ directement implémentable sur GPT-5 / Gemini (température > 0 seulement).
- Idée de référence = sortie gloutonne, qui ne suppose pas connaître la forme exacte du membre.

## 8. Idées d'expériences

- Prompt = signature + docstring (ou préfixe) d'une fonction ; mesurer $\mathrm{Peak}$ et aussi la
  distance des échantillons au corps authentique (Eq. 3) ; comparer membres présumés et non-membres.
- Version "perturbée" : même mesure sur un prompt aux identifiants renommés ; un membre mémorisé
  devrait perdre son pic plus qu'un non-membre.
- Contrôle de difficulté obligatoire : appareiller membres et non-membres par longueur et complexité
  (cyclomatique), et comparer à une baseline "code ancien vs récent".
- Étudier $n \in \{5, 10, 20, 50\}$ pour le compromis coût / AUC sur API fermée.
