# Fiche : Duan, Suri et al. 2024, Do Membership Inference Attacks Work on Large Language Models?

Statut : lue le 2026-11-23. Source : PDF local via pdftotext
(papers/mia-evaluation/duan2024-do-mias-work.pdf, arXiv 2402.07841v2, COLM 2024).
Corps du papier lu en entier (sections 1 à 6) ; annexes lues en ciblé (A.1, B.3, Tables 5 et 11).
Le tableau 2 est mal aligné dans l'extraction texte : l'ordre des lignes (LOSS, Ref, min-k, zlib, Ne)
a été reconstruit en recoupant avec les valeurs citées dans le texte de la section 3.2.2.

## 1. Référence

```bibtex
@inproceedings{duan2024membership,
  author    = {Duan, Michael and Suri, Anshuman and Mireshghallah, Niloofar and Min, Sewon and
               Shi, Weijia and Zettlemoyer, Luke and Tsvetkov, Yulia and Choi, Yejin and
               Evans, David and Hajishirzi, Hannaneh},
  title     = {Do Membership Inference Attacks Work on Large Language Models?},
  booktitle = {Conference on Language Modeling (COLM)},
  year      = {2024},
  eprint    = {2402.07841},
  archivePrefix = {arXiv}
}
```

## 2. Problème et hypothèse (3 phrases)

Les MIA sur le pré-entraînement des LLM sont peu étudiées dans un cadre propre (membres et
non-membres tirés de la même distribution). Les auteurs évaluent 5 MIA sur Pythia avec les splits
train/test de la Pile (IID) et trouvent des performances proches du hasard (Section 3.1). Ils
avancent que (1) beaucoup de données et environ une époque laissent peu d'empreinte, (2) la frontière
membre / non-membre est floue (fort recouvrement de n-grams), et (3) les succès rapportés ailleurs
viennent d'un décalage de distribution, notamment temporel (Sections 3.2 et 4).

## 3. Méthode

Pas de nouvelle attaque : benchmark **MIMIR** (Section 1, Annexe A.1) qui implémente 5 scores
(Section 2) :
- LOSS : $f(x;M) = \mathcal{L}(x;M)$
- Référence : $f(x;M) = \mathcal{L}(x;M) - \mathcal{L}(x;M_{ref})$ (référence StableLM-Base-Alpha-3B-v2)
- zlib : $f(x;M) = \mathcal{L}(x;M) / \mathrm{zlib}(x)$
- Voisinage : $f(x;M) = \mathcal{L}(x;M) - \frac{1}{n}\sum_{i=1}^{n}\mathcal{L}(\tilde{x}_i;M)$
- Min-k% : moyenne des $-\log p$ des k% tokens les moins probables.

Outil d'analyse clé, recouvrement de n-grams d'un non-membre $x = x_1 \dots x_m$ avec le corpus
d'entraînement $D$ (Section 3.2.2) :
$$\mathrm{ov}_n(x) = \frac{1}{m-n+1}\sum_{i=1}^{m-n+1}\mathbb{1}\{\exists y \in D : x_i\dots x_{i+n-1} \subset y\}$$
Accès requis : logprobs de toute la séquence (boîte grise) pour les MIA ; le recouvrement de n-grams
ne demande **aucun accès au modèle**, seulement au corpus d'entraînement (ou à un échantillon).

## 4. Setup

- Modèles : Pythia et Pythia-dedup (70M à 12B), GPT-Neo (Annexe A.6), Datablations (C4, plusieurs
  époques), SILO (Section 3).
- Données : 7 sous-domaines de la Pile dont **GitHub** (code), plus la Pile entière.
- Membres = train de la Pile ; non-membres = test de la Pile (même distribution, IID), avec
  déduplication supplémentaire (13-gram, seuil 80 %, Annexe B.3) ; documents > 100 mots tronqués à
  200 mots (Section 3).
- Expérience de décalage : non-membres Wikipedia créés après août 2023 (RealTimeData) contre membres
  d'avant mars 2020 ; idem ArXiv à plusieurs dates (Section 4).
- Métriques : AUC-ROC avec IC 95 %, TPR@1%FPR (Section 3).

## 5. Résultats clés

| Constat | Valeur | Source |
|---|---|---|
| MIA sur splits IID, Pythia-dedup 12B, Wikipedia | AUC 0,516 à 0,579 | Table 1, p. 3 |
| Idem, domaine GitHub (meilleur : zlib) | AUC 0,690 (LOSS 0,678) | Table 1, p. 3 |
| Idem, Pile entière | AUC 0,511 à 0,558 | Table 1, p. 3 |
| TPR@1%FPR hors GitHub | en général < 3 % | Table 11, annexe E |
| Recouvrement 7-gram moyen des non-membres : Wikipedia / ArXiv / PubMed | 32,5 % / 39,3 % / 41,0 % | Section 3.2.2, p. 6 |
| Idem GitHub / DM Math / FreeLaw | **76,9 %** / 72,8 % / 62,3 % | Section 3.2.2, p. 6 |
| Non-membres filtrés à <= 20 % de 7-gram, GitHub, zlib | 0,690 -> **0,908** | Table 2, p. 7 |
| Idem Wikipedia LOSS / PubMed min-k | 0,516 -> 0,666 / 0,512 -> 0,792 | Table 2, p. 7 |
| Non-membres temporellement décalés (Wikipedia), 12B, Ref | AUC **0,796** (contre 0,579 en IID) | Table 3, p. 8 |
| 7-gram moyen non-membres Wikipedia naturels vs décalés | 39,3 % vs 13,9 % | Section 4, p. 8 |
| FPR réelle quand le seuil est calé à 1 % FPR sur Wikipedia décalé | 7,5 à 10,3 % | Table 5, annexe |
| Membres modifiés (1 token aléatoire) classés non-membres (Ref, seuil 1 % FPR) | FPR <= 0,1 % | Table 4, p. 9 |

Autres constats : la performance augmente avec la taille et le nombre d'époques (Figure 2), baisse
avec la déduplication (Figure 1) ; les membres vus récemment dans l'entraînement sont plus détectables
(Annexe C.1).

## 6. Limites et biais

- C'est le papier de référence sur le **biais temporel** : un seuil calé sur des non-membres
  récents "teste le décalage temporel plutôt que l'appartenance" (Section 4, Table 5).
- Les auteurs n'ont pas pu reproduire exactement les setups de Shi et al. et Meeus et al. : il est
  donc "non concluant" que leurs résultats s'expliquent uniquement par le décalage (Section 4).
- GitHub est un cas à part : AUC plus haute, que les auteurs attribuent non pas à une facilité du
  code mais à la décontamination (13-gram, 80 %) qui, sur un domaine à très fort recouvrement
  naturel (licences, signatures de fonctions, balises), ne garde que des non-membres atypiques
  (Annexe B.3, Figure 7). Pour du code, la construction des non-membres est donc encore plus
  piégeuse.
- Modèles <= 12B, une seule famille de données (Pile) ; pas de modèle fermé.
- La notion d'appartenance exacte est discutable : un membre modifié d'un seul token est classé
  non-membre (Section 5).

## 7. Réutilisable pour CodeTrace

- Package **MIMIR** : https://github.com/iamgroot42/mimir ; données :
  https://huggingface.co/datasets/iamgroot42/mimir (Annexe A.1). Contient un split GitHub IID
  membres / non-membres pour Pythia : benchmark code "propre" directement utilisable comme contrôle.
- Le calcul de recouvrement de n-grams (7-gram, 13-gram) comme **diagnostic obligatoire** de notre
  jeu non-membres : comparer la distribution de recouvrement des non-membres à celle d'un
  échantillon de membres mis de côté (recommandation explicite, Section 4).
- La procédure de déduplication 13-gram à 80 % (suivant Groeneveld et al. 2023, Annexe B.3).
- Le protocole "membres modifiés" (Section 5) recoupe directement l'idée authentique vs perturbé.

## 8. Idées d'expériences

1. Rejouer nos scores sur MIMIR-GitHub avec Pythia-dedup : si on dépasse nettement 0,69 AUC, se
   méfier ; c'est notre point de calibration "sans biais".
2. Pour tout jeu de code daté (avant / après cutoff), tracer l'histogramme de recouvrement 7-gram
   des non-membres contre The Stack et contre un échantillon de membres ; rejeter le jeu si les
   distributions diffèrent nettement.
3. Reproduire la Table 5 en code : seuil calé sur non-membres récents, FPR mesurée sur non-membres
   IID (test de Pythia), pour quantifier la part "temporelle" d'un score.
4. Étudier les perturbations de code (renommage d'une variable) comme "membres modifiés" : quelle
   FPR induisent-elles avec un seuil fixé ? Lien direct avec la décision authentique vs perturbé.
