# Fiche : Maini, Jia, Papernot, Dziedzic 2024, LLM Dataset Inference: Did you train on my dataset?

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
Remarque : les figures (2 à 11) sont des graphiques dont les valeurs ne sont pas extractibles par
pdftotext ; les chiffres ci-dessous viennent uniquement du texte et des légendes.

## 1. Référence (BibTeX)

```bibtex
@article{maini2024llmdatasetinference,
  author  = {Maini, Pratyush and Jia, Hengrui and Papernot, Nicolas and Dziedzic, Adam},
  title   = {{LLM} Dataset Inference: Did you train on my dataset?},
  journal = {arXiv preprint arXiv:2406.06443},
  year    = {2024},
  eprint  = {2406.06443},
  archivePrefix = {arXiv}
}
```

Code : https://github.com/pratyushmaini/llm_dataset_inference/ (p. 1, note de bas de page).
Le PDF local est la v1 arXiv (10 juin 2024) ; la venue de publication n'est pas indiquée dans le PDF.

## 2. Problème et hypothèse (3 phrases)

Les MIA par extrait (Min-K%, perplexité, voisins...) semblent marcher sur WikiMIA, mais ce succès vient
d'un décalage de distribution (temporel) entre membres et non-membres ; sur des splits IID (train/val
de la Pile) elles sont proches du hasard (Section 4). Même lorsqu'une MIA donne un signal, il dépend
fortement du domaine et aucune ne fonctionne sur tous les sous-ensembles de la Pile (Section 4,
Figure 3). Hypothèse : un signal faible mais non nul par extrait, combiné sur plusieurs MIA et agrégé
sur un ensemble de documents d'un même auteur, suffit pour un test statistique fiable au niveau dataset
(Section 5).

## 3. Méthode

Cadre (Section 3, 5.1) : une victime fournit un ensemble suspect $S$ (qu'elle pense utilisé) et un
ensemble de validation $V$ **privé, IID avec $S$, jamais publié** (ex. brouillons non publiés). Un
arbitre de confiance dispose d'un accès "gray-box" (perte / logprobs du texte fourni).

Procédure en 4 étapes (Section 5.1, Figure 1) :
- Étape 0 : $S$ et $V$ sont partitionnés en $A$ et $B$ disjoints.
- Étape 1 : pour chaque extrait de $A_{sus}, A_{val}$ on calcule un vecteur de 52 scores MIA
  (perplexité, Min-K%, Max-K%, zlib, perturbations NL-Augmenter, DetectGPT, ratios avec modèles de
  référence SILO, TinyStories-33M/1M, Phi-1.5 ; Section 2.1, 5.3, Annexe C).
- Étape 2 : normalisation, remplacement des 2,5 % extrêmes de chaque côté par la moyenne, puis
  régression linéaire $g$ (label 0 = suspect, 1 = validation), 1000 mises à jour (Section 5.1, 5.3).
- Étape 3 : on applique $g$ à $B_{sus}$ et $B_{val}$, on retire 2,5 % d'outliers, et t-test unilatéral :
$$H_0 : \mu_{g}(B_{sus}) \ge \mu_{g}(B_{val}) \quad\text{vs}\quad H_1 : \mu_{g}(B_{sus}) < \mu_{g}(B_{val})$$
  (Équation 1, p. 8).
- Agrégation sur 10 graines de partition A/B (tests dépendants) :
$$p_{combined} = 1 - \exp\Big(\sum_{i=1}^{n} \log(1 - p_i)\Big)$$
  (Équation 2, p. 8). Seuil de décision utilisé : $p < 0{,}1$.

Accès requis : logprobs par token du **texte fourni** (pas seulement de la génération) sur le modèle
suspect, plus plusieurs modèles de référence. Pas de poids ni gradients.

## 4. Setup

- Modèles : Pythia 410M, 1.4B, 6.9B, 12B (versions dédupliquées et non dédupliquées) (Section 5.3, 5.4).
- Données : les 20 sous-ensembles de la Pile, **dont Github** (axe des Figures 3 et 4).
- Membres = split train de la Pile ; non-membres = split validation de la Pile (IID, dédupliqué du train
  selon les auteurs, Section 4). Pas de biais temporel par construction.
- Tailles : 1000 exemples train vs 1000 val ; test des faux positifs : deux moitiés de 500 du split
  validation (Section 5.3). 1000 exemples réservés à l'entraînement du régresseur (Section 5.3).
- Expérience "renversement" : Wikipedia val de la Pile vs Wikipedia post-2023 (deux ensembles non
  membres) (Section 4, Figure 2b).

## 5. Résultats clés

| Résultat | Valeur | Source |
|---|---|---|
| Min-K% Prob sur Wikipedia Pile IID | AUC proche de 0,5 (vs ~0,7 sur WikiMIA) | Section 4, point 1 |
| Variance de Min-K% entre sous-échantillons | AUC entre 0,4 et 0,7 | Section 4, point 2 |
| Min-K% sur Arxiv, OpenWebText2 | AUC proche de 0,4 | Section 4, point 3 |
| Renversement (Wiki val vs Wiki post-2023, deux non-membres) | AUC 0,7 | Section 4, Figure 2b |
| Dataset inference, Pythia-12b, 1000 points, 20 sous-ensembles | p < 0,1 partout | Figure 4, p. 9 |
| Faux positifs (val vs val) | p > 0,1 partout (texte Section 1 : > 0,5) | Figure 4 ; Section 1 p. 3 |
| p-values typiques en vrais positifs | souvent de l'ordre de 1e-30 ou moins | Section 5.4, p. 10 |
| Nombre de points requis | ~100 pour plus de la moitié des datasets, 1000 suffisent pour tous | Section 5.4, Figure 6a |
| Taille du modèle | succès croissant avec la taille ; meilleur sur modèles non dédupliqués (500 points) | Section 5.4, Figure 6b |

Note : la valeur exacte de p pour le sous-ensemble Github n'est pas lisible dans l'extraction texte.
Incohérence interne : les faux positifs sont dits "p > 0,5 dans tous les cas" (Section 1) et "p > 0,1"
(légende de la Figure 4).

## 6. Limites et biais

- Hypothèse forte : $S$ et $V$ IID et $V$ strictement privé (Section 5.2, Section 6). En pratique,
  trouver un non-membre de même distribution est le point dur.
- Accès aux logprobs du texte fourni (gray-box) ; les auteurs supposent un arbitre légal pour les API
  fermées (Section 3), pas une solution technique.
- Évalué seulement sur Pythia / Pile, modèles de 12B maximum ; pas de modèle récent ni API.
- Le régresseur est appris sur $A$ puis testé sur $B$ : si $S$ et $V$ diffèrent par autre chose que
  l'appartenance (style, date, domaine), le test détectera cette différence (même mécanisme que le biais
  temporel dénoncé en Section 4). La validité du test repose entièrement sur l'IID.
- Les figures ne donnent pas d'intervalles de confiance ; 10 graines de partition seulement.
- Biais temporel : bien traité (c'est le cœur de la Section 4), mais l'expérience de renversement montre
  qu'un ensemble suspect plus ancien que $V$ produirait un faux positif.

## 7. Réutilisable pour CodeTrace

- Code GitHub (lien ci-dessus) : extraction des 52 features, régression, t-test, combinaison de p-values.
- Pile Github (train vs val) avec Pythia : banc de test IID gratuit et sans biais temporel pour le code.
- Le protocole "suspect vs validation IID" se traduit pour le code par : fichiers d'un même dépôt avant
  publication vs fichiers jamais publiés, ou split aléatoire d'un même dépôt dont une moitié a été
  publiée et l'autre non (rarement disponible).
- Les features de perturbation (ratio de perte original / perturbé) sont exactement les scores CodeTrace :
  on peut les ajouter comme features (renommage, reformatage...) au lieu des perturbations NL-Augmenter.

## 8. Idées d'expériences

1. Reproduire sur Pythia + Pile Github (train vs val), puis courbe p-value vs taille d'ensemble
   (10, 50, 100, 500, 1000 fichiers).
2. Remplacer les perturbations textuelles par des perturbations de code (renommage d'identifiants,
   reformatage) et mesurer leur poids appris par le régresseur.
3. Contrôle de faux positifs : val vs val, et ancien code non membre vs code récent non membre (test du
   biais temporel au niveau dataset).
4. Niveau "dépôt" : traiter chaque dépôt GitHub comme un dataset et estimer la taille minimale.
