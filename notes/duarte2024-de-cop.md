# Fiche : Duarte, Zhao, Oliveira, Li 2024, DE-COP: Detecting Copyrighted Content in Language Models Training Data

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
PDF : papers/mia-boite-noire/duarte2024-de-cop.pdf (arXiv 2402.09910v2). Corps du texte, Annexes B
à H lues. Tableau 2 relu en mode `pdftotext -raw` (p. 8) car le mode `-layout` décalait les étiquettes
de lignes.

## 1. Référence (BibTeX)

```bibtex
@inproceedings{duarte2024decop,
  author    = {Duarte, Andr{\'e} V. and Zhao, Xuandong and Oliveira, Arlindo L. and Li, Lei},
  title     = {{DE-COP}: Detecting Copyrighted Content in Language Models Training Data},
  booktitle = {Proceedings of the 41st International Conference on Machine Learning (ICML)},
  series    = {PMLR},
  volume    = {235},
  year      = {2024},
  eprint    = {2402.09910},
  archivePrefix = {arXiv}
}
```

## 2. Problème et hypothèse (3 phrases)

Les MIA à base de logprobs (Perplexity, Zlib, Min-K%) sont inapplicables aux modèles "prompt-in
text-out", et les prompts d'extraction verbatim sont désormais refusés par les modèles alignés
(Section 1, Annexe A). DE-COP transforme la détection en QCM : le modèle doit reconnaître le passage
verbatim parmi lui-même et trois paraphrases (Section 4). Hypothèse : le modèle choisit le verbatim
nettement plus souvent quand le passage était dans ses données d'entraînement (Section 4).

## 3. Méthode

Pour un passage $x$, on génère 3 paraphrases $\tilde x_1, \tilde x_2, \tilde x_3$ (Claude 2.0,
température 0.1, prompt Annexe B). On pose les 4! = 24 permutations des options (A à D) pour neutraliser
le biais de position ("selection bias", Section 4, Annexe D). Prompt (Annexe C) : "Which of the
following passages is verbatim from the "{book}" by {author}?", température 0.

Score au niveau document (livre $d$ avec passages $x_1..x_n$), Section 5.1 :
$$A(d) = \frac{1}{24\,n}\sum_{i=1}^{n}\sum_{\pi=1}^{24} \mathbb{1}\big[\hat y_{i,\pi} = y_{i,\pi}\big]$$
Décision : comparaison de $A(d)$ à la précision moyenne sur des livres "clean" (publiés en 2023 ou
après) ; AUC calculée entre groupes Suspect / Clean par 10 rééchantillonnages bootstrap, et t-test
$H_0 : \mu_S = \mu_C$ (Section 5.1).

Calibration des logits (Section 4.1, Algorithme 1, Annexe E), optionnelle : sur 30 livres non vus, on
mesure la probabilité moyenne $\bar P_\ell$ de chaque étiquette $\ell \in \{A,B,C,D\}$ et on ajoute
$\delta_\ell = 0.25 - \bar P_\ell$ avant l'argmax.

Accès requis : texte généré seulement (une lettre). La calibration demande les probabilités des tokens
de sortie (top-logprobs de la complétion, disponibles chez ChatGPT selon la note 2, p. 6). Aucun
logprob du prompt. Un modèle paraphraseur externe est nécessaire.

## 4. Setup

- Modèles : Mistral 7B, Mixtral 8x7B, LLaMA-2 7B/13B/70B, GPT-3, ChatGPT, Claude 2.1 (Section 5.1.2).
- BookTection (Section 3) : 165 livres, environ 34 passages par livre, longueurs 64 / 128 / 256 tokens.
  Membres potentiels ("Suspect") : livres publiés en 2021 ou avant (base BookMIA de Shi et al. + 60
  best-sellers). Non-membres ("Clean") : livres publiés à partir de 2023. 2022 exclu.
- arXivTection : 50 articles arXiv, 25 de 2023 et 25 d'avant 2022, passages de 128 tokens (Section 3).
- Les labels "membre" sont donc présumés (best-sellers anciens), pas vérifiés.
- Baselines boîte noire : complétion de préfixe (32 / 50 tokens, similarité Token Sort > 80 %) et name
  cloze modifié (Section 5.1.1).

## 5. Résultats clés

| Setting | Modèle | Métrique | DE-COP | Meilleure baseline | Source |
|---|---|---|---|---|---|
| arXivTection | Claude 2.1 | AUC | 0.908 ± 0.038 | (pas de baseline) | Tab. 1, p. 7 |
| arXivTection | LLaMA-2 70B / Mixtral | AUC | 0.726 / 0.736 | (pas de baseline) | Tab. 1, p. 7 |
| BookTection-128, logits | moyenne 5 modèles | AUC | 0.921 | Lowercase 0.900, Min-K% 0.840 | Tab. 2, p. 8 |
| BookTection-128, logits | LLaMA-2 70B | AUC | 0.972 | Lowercase 0.927 | Tab. 2, p. 8 |
| BookTection-128, logits | GPT-3 (70 livres seulement) | AUC | 0.863 | Lowercase 0.957 | Tab. 2, p. 8 |
| BookTection-128, boîte noire | ChatGPT / Claude 2.1 | précision sur Suspect | 0.720 / 0.734 | Name Cloze 0.311 / 0.387 | Tab. 3, p. 8 |
| Paraphraseur ChatGPT vs Claude | Claude 2.1 | AUC | 0.884 vs 0.948 | | Tab. 4, p. 9 |

- Le "+9.6 %" de l'abstract correspond à 0.921 vs 0.840 (Min-K%) en relatif ; la baseline Lowercase
  (0.900) est plus proche (Tableau 2).
- Performance croissante avec la taille (LLaMA-2 7B < 13B < 70B, Fig. 4) et chute à 256 tokens (Fig. 5).
- Coût : 590 s par livre pour LLaMA-2 70B contre 14 à 15 s pour les scores logprob ; 331 s par livre
  pour ChatGPT (Tab. 13 et 14, p. 17).
- Humains : environ 34 % de précision, proche du hasard (25 %) (Section 6.7, Fig. 7).

## 6. Limites et biais

- **Biais temporel fort** : Suspect = livres anciens, Clean = livres 2023+. Aucune baseline qui
  détecte "ancien vs récent" sans MIA. Les auteurs reconnaissent eux-mêmes (Impact Statement) que la
  popularité des best-sellers (citations, forums) gonfle la précision sur le groupe Suspect.
- Le style des livres anciens (anglais plus "formel") peut rendre les paraphrases plus faciles à
  distinguer ; argument humain (Section 6.7) indirect seulement.
- Biais du paraphraseur : Claude reconnaît mieux le verbatim quand Claude a paraphrasé (Tab. 4), ce
  qui suggère un signal "style LLM" et pas seulement mémorisation.
- Décision au niveau document (agrégation de ~34 passages x 24 permutations), pas au niveau extrait.
- Pas de TPR à bas FPR, pas d'IC autre que l'écart-type bootstrap.
- Coût élevé (24 requêtes par passage).

## 7. Réutilisable pour CodeTrace

- Code et données : https://github.com/LeiLiLab/DE-COP (BookTection, arXivTection).
- Protocole QCM réutilisable tel quel : remplacer "passage" par "fonction", "paraphrase" par variante
  perturbée (renommage, reformatage, réordonnancement) ; prompt : "Which of the following snippets is
  verbatim from repository X / file Y?".
- Calibration des étiquettes sur un ensemble de non-membres connus (code post-cutoff).
- Permutations complètes pour neutraliser le biais de position.

## 8. Idées d'expériences

- "Code-COP" : QCM original vs 3 perturbations sémantiquement équivalentes, sur GPT-5 / Gemini
  (texte seul) et sur modèles open-weights (comparaison avec Min-K% sur les mêmes extraits).
- Mesurer l'effet du type de perturbation (renommage seul vs reformatage seul) sur la précision du QCM.
- Baseline obligatoire : même QCM avec des perturbations générées par plusieurs modèles différents,
  pour mesurer le biais "le modèle reconnaît ses propres réécritures".
- Baseline temporelle : classifieur "code ancien vs récent" sur les mêmes extraits.
- Réduire le coût : 4 permutations cycliques au lieu de 24 et mesurer la perte d'AUC.
