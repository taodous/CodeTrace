# Fiche : Chauvin, Le Merrer, Taïani, Tredan 2026, Log Probability Tracking of LLM APIs

Statut : lue le 2026-11-23. Source : PDF local via pdftotext
(papers/audit-api/chauvin2026-logprob-tracking.pdf, arXiv 2512.03816v2 du 27 février 2026).
Lu : corps du papier (Sections 1 à 6), Annexes A.1 à A.3, début de l'Annexe B (séries temporelles).
Les figures (courbes AUC) ne sont pas lisibles en texte : seuls les chiffres écrits dans le texte
et les Tableaux 1 et 2 sont rapportés.

Ce papier n'est pas une MIA. Il est fiché pour ce qu'il dit de l'accès aux logprobs via API, de
leur non-déterminisme et pour son test statistique (permutation) réutilisable.

## 1. Référence (BibTeX)

```bibtex
@inproceedings{chauvin2026logprob,
  author    = {Chauvin, Timoth{\'e}e and Le Merrer, Erwan and Ta{\"i}ani, Fran{\c{c}}ois and Tredan, Gilles},
  title     = {Log Probability Tracking of {LLM} {API}s},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2026},
  eprint    = {2512.03816},
  archivePrefix = {arXiv}
}
```
Affiliations : Univ. Rennes, Inria, CNRS/IRISA ; LAAS-CNRS Toulouse.
Code : https://github.com/timothee-chauvin/track-llm-apis (benchmark TinyChange, scripts, uv.lock).

## 2. Problème et hypothèse (3 phrases)

Les endpoints d'API "épinglés" sur une version sont supposés servir un modèle constant, mais
aucun utilisateur ne peut le vérifier à faible coût, et les méthodes existantes (benchmarks, MET de
Gao et al. 2025) coûtent trop cher pour un suivi continu (Section 1). Hypothèse : bien que les
logprobs renvoyés par les API soient non déterministes, leur moyenne sur N requêtes identiques est
stable, donc un test à deux échantillons sur les top-k logprobs du premier token de sortie suffit
à détecter des changements minimes (Sections 2.1 à 2.3). Les auteurs montrent qu'un prompt d'un
seul token ("x") et une sortie d'un seul token suffisent à détecter un seul pas de fine-tuning.

## 3. Méthode

Problème (Section 2.1) : test d'égalité de modèles au sens de Gao et al. (2025), $H_0 : P = Q$
entre deux API (ou la même API à deux dates).

Test LT (Section 2.3, équations 2 à 4). On envoie le même prompt N fois à chaque API, en demandant
1 token de sortie et les top-k logprobs. $V = \{t_1,\dots,t_{n_{tok}}\}$ est l'union des tokens vus.
Un token absent d'un échantillon (troncature top-k) reçoit le **minimum** des logprobs de cet
échantillon (imputation conservatrice). Matrices $T^{(1)}, T^{(2)} \in \mathbb{R}^{N \times n_{tok}}$.

$$\bar a_i^{(m)} = \frac{1}{N}\sum_{j=1}^{N} T^{(m)}_{j,i}, \qquad
S = \frac{1}{n_{tok}} \sum_{i=1}^{n_{tok}} \left| \bar a_i^{(1)} - \bar a_i^{(2)} \right|$$

p-valeur par permutation (B permutations des 2N échantillons poolés en deux groupes de N) :
$$\hat p = \frac{1}{B}\sum_{b=1}^{B} \mathbb{1}\left[S^{(b)} \ge S\right]$$
Rejet de $H_0$ si $\hat p < \alpha$.

Baseline MMLU-ALG (Annexe A.3, éq. 5 à 7) : même statistique (moyenne des écarts absolus
d'exactitude par question) sur 100 questions d'algèbre abstraite à T = 0.1.

Détection en production (Section 3.2.3) : pour chaque heure, statistique S entre deux fenêtres
adjacentes de 24 échantillons ; alerte si S dépasse la moyenne glissante (fenêtre 100) d'au moins
12 écarts-types et si S > 1.0.

Accès requis : API renvoyant les **top-k logprobs des tokens générés** (complétion), pas ceux du
prompt. Aucun poids, aucun modèle de référence local (mais une référence "avant" ou une 2e API).

## 4. Setup

- Non-déterminisme (Section 2.2) : distingue le non-déterminisme voulu (température) du non
  voulu (logits qui fluctuent entre requêtes identiques, à cause de la taille de batch, cf.
  He & Thinking Machines 2025, et du routage vers des GPU/stacks différents, cf. Zhang et al. 2024).
  Figure 1 : logprobs de GPT-4.1 sur le prompt "x" en août 2025, fluctuant autour de leur moyenne.
- TinyChange (Section 3.1, Annexe A.2) : 58 variantes par modèle (fine-tuning complet et LoRA de 1
  à 512 pas d'un échantillon, lr 1e-6 ; pruning par magnitude ou aléatoire de $2^{-10}$ à 1 ;
  bruit gaussien de $\sigma = 2^{-15}$ à 1), BF16. 5 modèles : Qwen2.5 0.5B, Gemma 3 1B, Phi-3 Mini,
  Llama 3.1 8B, OLMo 2 7B, soit 290 variantes.
- Échantillonnage (Section 3.1) : 10 000 échantillons par prompt avec vLLM ; pour LT, bruit réaliste
  introduit en mélangeant les 16 prompts testés à 48 prompts LMSYS-Chat-1M dans le batch.
  1 000 tests original/original (distribution nulle) et 1 000 original/variante par variante,
  N = 10 sorties par prompt et par test. Métrique : ROC AUC sur ces statistiques.
- Pas de notion membres / non-membres (pas une MIA).

## 5. Résultats clés

| Résultat | Valeur | Source |
|---|---|---|
| AUC globale TinyChange, LT | 0.915 (IC95 0.864 à 0.958) | Tableau 1, p. 8 |
| AUC globale MMLU-ALG / MET | 0.878 (0.802 à 0.944) / 0.670 (0.612 à 0.731) | Tableau 1, p. 8 |
| Tokens par test (entrée, sortie) LT / MET / MMLU-ALG | (28, 20) / (2.9e4, 2.0e4) / (2.1e5, 9.9e3) | Tableau 1 |
| Coût annuel en suivi horaire (prix GPT-4.1) | LT 0.14 $ ; MET 146 $ ; MMLU-ALG 332 $ | Tableau 1 |
| Effet longueur du prompt | environ 1 point d'AUC entre 1.5 et 33 tokens | Section 3.2.1, Fig. 3 |
| Seuil de sensibilité (AUC 0.9), pruning | MET $2^{-1}$, MMLU-ALG $2^{-4}$, LT $\le 2^{-10}$ | Section 3.2.2 |
| Endpoints OpenRouter renvoyant des logprobs | 164 sur 710 joignables (23 %), 813 listés | Annexe A.1 |
| Suivi réel | 189 endpoints, 10 fournisseurs, > 4 mois, > 1.7M réponses | Section 3.2.3 |
| Changements détectés | 37 sur 29 endpoints, 7 fournisseurs ; 34/37 sur modèles open-weights | Section 3.2.3, Tableau 2 |
| OpenAI (19 endpoints, 6.9 ans cumulés) | 0 changement détecté | Tableau 2 |

Informations d'accès aux logprobs (dates = dates de mesure du papier, 2025) :
- top-k renvoyé : Fireworks et Azure k = 5, xAI k = 8, les autres fournisseurs k = 20 (Annexe A.1).
- Fournisseurs avec logprobs : tous les modèles xAI, plusieurs modèles OpenAI dont la série
  GPT-4.1, des modèles open-weights Qwen, Gemma, Llama, DeepSeek, Mistral (Section 2.1).
- Le 24 septembre 2025 entre 16h et 17h UTC, OpenAI a commencé à exiger au moins 16 tokens de
  sortie sur la série GPT-4.1 via OpenRouter (pas sur l'API OpenAI directe) (Section 4, note).
- Endpoints où des changements ont été vus (Fig. 5) : entre autres mistral-small-24b-instruct-2501,
  mistral-small-3.1/3.2-24b-instruct, qwen-2.5-coder-32b-instruct, deepseek-chat-v3-0324,
  deepseek-r1(-0528), llama-4-maverick, gpt-4o (Azure).
- Le papier ne parle ni de Gemini, ni de logprobs sur le prompt (echo), ni de seed.

## 6. Limites et biais

- Exige une API qui renvoie les logprobs (Section 4) ; ne distingue pas changement d'infrastructure
  et changement de modèle (Section 4).
- Évasion possible : réponses cohérentes seulement aux requêtes de monitoring, cache des logprobs ;
  obstruction : refus de sorties de 1 token (cas OpenAI via OpenRouter) (Section 4).
- Les modifications qui n'affectent pas le premier token (biais vers EOS) échappent au test.
- Évaluation in vitro sur petits modèles (0.5B à 8B) ; en production, pas de vérité terrain, seuil
  ad hoc (12 écarts-types et S > 1.0), confirmations des fournisseurs non obtenues.
- Imputation par le minimum : biaisée vers le haut pour les tokens hors top-k, choix non étudié.
- Biais temporel : sans objet (pas de MIA), mais le papier montre que le modèle servi lui-même
  dérive dans le temps, ce qui est un biais de reproductibilité pour toute mesure par API.

## 7. Réutilisable pour CodeTrace

- Code : https://github.com/timothee-chauvin/track-llm-apis (statistique S, permutation, script
  logprob_prevalence_stats.py pour recenser les endpoints OpenRouter qui renvoient des logprobs).
- Le test de permutation sur moyennes de logprobs est directement réutilisable pour comparer deux
  distributions de scores (par exemple authentique vs perturbé, ou deux dates d'un même endpoint).
- Protocole "sonde canari" : envoyer le prompt "x" avec 1 token de sortie avant et après chaque
  campagne de mesure pour attester que l'endpoint n'a pas changé (coût quasi nul).
- Le constat de non-déterminisme impose de répéter les requêtes et de moyenner, et de mettre en
  cache avec l'horodatage.

## 8. Idées d'expériences

1. Mesurer le non-déterminisme des logprobs (variance sur N = 10 à 20 requêtes identiques) par
   endpoint avant toute MIA par API, et le comparer à l'écart membres / non-membres attendu.
2. Ajouter dans chaque run API une sonde LT au début et à la fin ; invalider le run si $\hat p < 0.05$.
3. Recenser, pour les modèles du sujet (Mistral 24B, Llama 3.3 70B, DeepSeek), les fournisseurs
   OpenRouter qui renvoient des logprobs, avec k et la date, à reporter dans docs/model_access.md.
4. Réutiliser la statistique S comme test de différence entre logprobs authentique et perturbé sur
   un même extrait (niveau extrait, p-valeur par permutation sur les répétitions).
