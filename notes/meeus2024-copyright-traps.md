# Fiche : Meeus, Shilov, Faysse, de Montjoye 2024, Copyright Traps for Large Language Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/watermarking/meeus2024-copyright-traps.pdf, arXiv 2402.09363v2.) Les Tableaux 2 et 3 sont
mal alignés dans l'extraction texte : les valeurs ci-dessous ont été réassignées aux cellules en
recoupant avec les chiffres cités dans le texte de la Section 5.2 (0.557, 0.627, 0.639, 0.748), à
revérifier visuellement sur le PDF avant citation dans le rapport.

## 1. Référence

```bibtex
@inproceedings{meeus2024copyrighttraps,
  author    = {Meeus, Matthieu and Shilov, Igor and Faysse, Manuel and de Montjoye, Yves-Alexandre},
  title     = {Copyright Traps for Large Language Models},
  booktitle = {Proceedings of the 41st International Conference on Machine Learning (ICML)},
  series    = {PMLR},
  volume    = {235},
  year      = {2024},
  eprint    = {2402.09363},
  archivePrefix = {arXiv}
}
```

## 2. Problème et hypothèse (3 phrases)

Les MIA au niveau document (Meeus et al. 2023b, Min-K% Prob) reposent sur la mémorisation
naturelle et échouent sur des modèles qui mémorisent peu, comme un modèle de 1.3B entraîné sur
3T tokens (Section 1, Tableau 1). Les auteurs proposent des "copyright traps" : l'auteur injecte
dans son document, avant publication, une séquence piège unique répétée $n_{rep}$ fois, puis teste
le modèle par une MIA au niveau séquence sur ce piège (Section 3.2). Hypothèse : la détectabilité
augmente avec la longueur, le nombre de répétitions et la perplexité du piège (Section 4.1).

## 3. Méthode

Modèle de menace (Section 3.2) : l'attaquant est le créateur du contenu ; accès boîte noire au
modèle cible $LM_\theta$ (au sens : pertes sur une séquence fournie) et à un modèle de référence
$LM_{ref}$ (LLaMA-2 7B). Il injecte la séquence $M_D$ (unique au document $D$) $n_{rep}$ fois à
des positions aléatoires (découpage sur les espaces) pour obtenir $\tilde D$.

Génération du piège (Section 4.1) : synthétique ($M_{D,synth}$, échantillonnage top-k, k=50,
température de 0.5 à 8.0 avec $LM_{ref}$) ou réel ($M_{D,real}$, extrait de $D$). Contrôle de
la longueur $L_{ref} \in \{25, 50, 100\}$ tokens et de 10 tranches de perplexité
$1 + (i-1)\cdot 10 \le P_{LM_{ref}}(M_D) < 1 + i\cdot 10$.

Scores MIA (Section 4.5), avec perte moyenne
$\mathcal{L}_{LM}(X) = -\frac{1}{L}\sum_{i=1}^{L}\log LM_\theta(t_i \mid t_1,\dots,t_{i-1})$ :
- Loss : $\alpha = \mathcal{L}_{LM}(X)$ ;
- Min-K% Prob (k=20) : $\alpha = \frac{1}{E}\sum_{t_i \in \text{Min-K\%}} \log LM_\theta(t_i)$ ;
- Ratio : $\alpha = \mathcal{L}_{LM}(X) / \mathcal{L}_{LM_{ref}}(X)$.
Variante avec contexte (Section 5.5) : $\mathcal{L}_{LM}(X, C)$ avec les $L_{ref}(C)=100$ tokens
qui précèdent une occurrence du piège.

Décision : sequence-level MIA sur le piège, utilisée comme borne inférieure de l'inférence au
niveau document. Accès requis : logprobs des tokens d'entrée (le piège) + un modèle de référence
pour Ratio ; marquage préalable du contenu.

## 4. Setup

- Modèle cible : CroissantLLM 1.3B (LLaMA, 24 couches), entraîné from scratch sur 3T tokens
  anglais / français / code par l'équipe partenaire ; pièges vus deux fois (2 epochs sur cette
  partie), moins de 0.04 % des tokens (Section 4.4).
- Données : 9 542 livres Project Gutenberg hors PG-19, au moins 5000 tokens (Section 4.2).
- Membres : pièges injectés (synth avec $n_{rep} \in \{1,10,100,1000\}$, real avec $n_{rep}=100$),
  50 séquences par combinaison $(L_{ref}, b_i, n_{rep})$, 7 500 livres piégés (Section 4.3).
- Non-membres : séquences générées par exactement le même procédé (autre seed) et non injectées ;
  pour real, extraits de livres non-membres $D_{NM}$ (Section 4.5). Membres et non-membres sont
  donc i.i.d. par construction : pas de biais temporel ni de distribution.
- Baseline sans piège : 500 livres membres $D_M$ vs 500 non-membres $D_{NM}$ (Section 4.2).

## 5. Résultats clés

| Configuration | Méthode | AUC | Source |
|---|---|---|---|
| Livres sans piège (document) | Meeus 2023b | 0.513 ± 0.021 | Tab. 1, p. 6 |
| Livres sans piège (document) | Min-K% | 0.524 ± 0.003 | Tab. 1, p. 6 |
| Piège synth $L_{ref}=25$, $n_{rep}=1000$ | Ratio | 0.557 | Tab. 2, p. 7 |
| Piège synth $L_{ref}=50$, $n_{rep}=1000$ | Ratio | 0.627 | Tab. 2 + Sec. 5.2 |
| Piège synth $L_{ref}=100$, $n_{rep}=100$ | Ratio | 0.639 | Tab. 2 + Sec. 5.2 |
| Piège synth $L_{ref}=100$, $n_{rep}=1000$ | Loss / Min-K% / Ratio | 0.611 / 0.599 / 0.748 | Tab. 2, p. 7 |
| Piège real $L_{ref}=50$, $n_{rep}=100$ | Ratio | 0.492 | Sec. 5.2, p. 6 |
| $L_{ref}=50$, $n_{rep}=1000$, contexte 100 tokens | Ratio | 0.685 (vs 0.627) | Tab. 3, p. 8 |
| $L_{ref}=100$, $n_{rep}=1000$, int4 | Ratio | 0.697 (float32 0.748) | Tab. 4, p. 9 |

Autres : AUC croît de façon monotone au fil des checkpoints sans plateau (Fig. 1, Sec. 5.3) ;
corrélation de Pearson 0.715 (p = 0.02) entre perplexité du piège et AUC (Fig. 3, Sec. 5.4).
Aucune métrique TPR à bas FPR rapportée.

## 6. Limites et biais

- Proactif : inapplicable au contenu déjà publié sans piège.
- Coût de marquage élevé : il faut ~100 tokens répétés ~1000 fois pour AUC 0.75 ; nuisible à la
  lisibilité (Sec. 6), d'où la proposition d'éléments HTML invisibles (preuve de concept avec
  Apache Nutch).
- Sensible à la déduplication au niveau séquence (Sec. 6, reconnu par les auteurs) ; filtres
  par règles ou perplexité sans effet selon eux (affirmation, pas de tableau).
- Un seul modèle cible (1.3B), un seul domaine (livres) ; pas de test sur du code ni sur API fermée.
- Pas de biais temporel (randomisation contrôlée), c'est le principal intérêt méthodologique.
- Observation utile : la perplexité est un facteur de confusion dans les études post-hoc de
  mémorisation (Fig. 4, The Pile).

## 7. Réutilisable pour CodeTrace

- Code : https://github.com/computationalprivacy/copyright-traps ; modèle
  https://huggingface.co/croissantllm (données d'entraînement annoncées publiques avec les pièges).
- CroissantLLM contient du code dans son corpus : modèle candidat à vérité terrain contrôlée.
- Protocole membres / non-membres générés par le même procédé (seed différente) : idéal pour
  valider nos scores MIA sans biais temporel.
- Score Ratio avec modèle de référence et variante "avec contexte".

## 8. Idées d'expériences

- Utiliser les pièges publiés de CroissantLLM comme jeu de validation contrôlé de notre pipeline
  (Loss, Min-K%, Min-K%++, comparaison authentique vs perturbé).
- Tester si notre score perturbé (voisins) détecte mieux les pièges que Ratio.
- Pour du code : fine-tuner un petit modèle de code sur un corpus avec canaris (fonctions
  synthétiques injectées à $n_{rep}$ variable) pour obtenir une vérité terrain causale.
- Mesurer l'effet de la quantification (int8/int4) sur nos scores, comme Tab. 4.
