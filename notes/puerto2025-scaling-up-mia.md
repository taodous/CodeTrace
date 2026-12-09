# Fiche : Puerto, Gubri, Yun, Oh 2025, Scaling Up Membership Inference: When and How Attacks Succeed on Large Language Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext (arXiv 2411.00154v2, 3 fév. 2025).
Remarque : l'extraction texte désaligne la colonne "Dataset" des Tableaux 6 et 7 (8 noms pour 7 blocs
de lignes) ; les attributions par sous-ensemble de la Pile dans ces tableaux sont donc à vérifier sur le
PDF. Les Tableaux 2, 3 et 4 sont lisibles.

## 1. Référence (BibTeX)

```bibtex
@article{puerto2025scalingmia,
  author  = {Puerto, Haritz and Gubri, Martin and Yun, Sangdoo and Oh, Seong Joon},
  title   = {Scaling Up Membership Inference: When and How Attacks Succeed on Large Language Models},
  journal = {arXiv preprint arXiv:2411.00154},
  year    = {2025},
  eprint  = {2411.00154},
  archivePrefix = {arXiv}
}
```

Code : https://github.com/parameterlab/mia-scaling (p. 1, note 1). Venue : non précisée dans le PDF
(mention "ACL Code of Ethics", format ACL).

## 2. Problème et hypothèse (3 phrases)

Depuis que les évaluations utilisent des splits IID (Pile train vs dev/test), aucune MIA sur LLM ne
dépasse ~60 % d'AUROC sur des séquences courtes (Section 1). Les auteurs soutiennent que la MIA
fonctionne si on l'applique à des unités beaucoup plus longues (documents, collections de documents),
qui correspondent aussi à l'échelle des litiges de droit d'auteur. Hypothèse : agréger des scores de
paragraphe faiblement informatifs (AUROC à peine > 0,5) via la méthode de Maini et al. 2024 produit un
effet "composé" qui rend la détection forte à l'échelle document / collection (Sections 4, 5.3).

## 3. Méthode

Adaptation de la dataset inference de Maini et al. 2024 à une tâche **binaire avec AUROC** (Section 4) :
- Une séquence $t$ (document ou collection) est découpée en $K$ paragraphes $t_{p,1..K}$ qui tiennent
  dans le contexte (512, 1024, 2048 tokens).
- Pour chaque paragraphe, $L = 10$ features MIA : perplexité, perplexité en minuscules, zlib, Min-K%
  (5 % à 60 %) (Section 4). Implémentations de Shi et al. 2024 (Annexe A).
- Étape 1 : application linéaire apprise $f : \mathbb{R}^L \to [0,1]$, entraînée sur 1000 membres et
  1000 non-membres **connus** (partition "known", disjointe de l'évaluation).
- Étape 2 : comparaison de $\{f(t_{p,k})\}_{k=1}^K$ avec $K$ scores de non-membres connus :
$$\text{t-score}(t) = \frac{\mu - \mu_{nm}}{\sqrt{s^2 + s^2_{nm}}} \quad \text{(collections, } K > 30\text{)}$$
$$\text{U-score}(t) = -\sum_{k=1}^{K} \mathrm{rank}\big(f(t_{p,k})\big) \quad \text{(documents, Mann-Whitney)}$$
  Le score sert de score continu pour l'AUROC sur 1000 collections membres vs 1000 non-membres,
  construites par bootstrap (collections chevauchantes) (Section 3).

Accès requis : logprobs des tokens du texte fourni (gray-box) ; un échantillon de non-membres connus de
même distribution pour entraîner $f$ et servir de référence au test.

## 4. Setup

- Modèles : Pythia 2.8B et 6.9B, GPT-Neo 2.7B (Annexe B) ; Phi-2 fine-tuné CoT (Section 5.4.2).
- Données : 13 sous-ensembles de la Pile (dont **GitHub**), 9 exclus faute de non-membres (Annexe A).
- Membres = Pile train ; non-membres = Pile dev + test (IID, pas de biais temporel) (Figure 2).
- Échelles : phrase (~43 tokens), paragraphe (512 à 2048), document (~14K tokens en moyenne),
  collection (10 à 500 documents) (Tableau 1, Section 3).
- Continual learning : Pythia 2.8B réentraîné (LoRA) sur Pile validation Wikipedia ou GitHub ; membres
  = validation, non-membres = test (Annexe A, Tableau 5).
- 5 graines ; moyenne et écart-type de l'AUROC (Annexe A).

## 5. Résultats clés (AUROC)

| Cadre | Données | Phrase | Paragraphe | Document | Collection | Source |
|---|---|---|---|---|---|---|
| Pré-entraînement, Pythia 6.9B | ArXiv | 0,501 | 0,528 | 0,697 | 0,943 (500 docs) | Tableau 2 |
| Pré-entraînement, Pythia 6.9B | HackerNews | 0,500 | 0,511 | 0,513 | 0,709 ± 0,340 | Tableau 2 |
| Pré-entraînement, Pythia 6.9B | Wiki | 0,507 | 0,523 | 0,560 | 0,844 | Tableau 2 |
| Continual learning, Pythia 2.8B | GitHub | 0,496 | 0,559 | 0,579 | 0,885 ± 0,064 (alignement probable) | Tableau 3 |
| Fine-tuning CoT, Phi-2 | questions | 0,793 | | | 0,993 (20 questions) | Tableau 4 |

Autres constats :
- Effet composé approximativement en racine carrée : paragraphe 0,51 donne collection 0,5 à 0,65 ;
  paragraphe 0,53 donne collection 0,6 à 0,9 ; agrégation viable si AUROC de base > 0,51 (Section 5.3,
  Figure 5).
- Échecs : base trop proche de 0,5 (Pythia 2.8B, 500 docs : ~0,55) ou documents trop courts
  (Section 5.2, Figure 4).
- Taille de la partition de non-membres connus : pas de corrélation avec l'AUROC (Annexe D, Figure 7).
- U-test meilleur que t-test au niveau collection (Annexe C, Tableau 6).
- Collections mixtes : 20 % de contamination encore détectée ; à 50 %, correct dans 50 % des cas
  (Section 5.4.2, Figure 8).
- GitHub en pré-entraînement (Tableau 7) : désalignement de la colonne ; les deux blocs candidats donnent
  une AUROC de collection entre 0,48 et 0,55 (proche du hasard). À vérifier sur le PDF.

## 6. Limites et biais

- Seulement Pythia / GPT-Neo (2,7 à 6,9B) et la Pile ; 3 familles de MIA simples (section Limitations).
- Les 1000 + 1000 exemples connus supposent qu'on a des membres ET des non-membres connus de même
  distribution ; dans un audit réel on n'a souvent que des non-membres présumés.
- Grande variance au niveau collection (ex. HackerNews ± 0,340, Tableau 2).
- Collections construites par bootstrap avec chevauchement : les 1000 collections ne sont pas
  indépendantes, ce qui rend les écarts-types optimistes.
- Biais temporel : évité par le design IID ; mais si l'échantillon de non-membres connus diffère du
  suspect (date, style), l'agrégation amplifiera aussi ce biais (même effet composé).

## 7. Réutilisable pour CodeTrace

- Code GitHub (parameterlab/mia-scaling) : pipeline d'agrégation paragraphe vers document / collection,
  t-test et U-test, bootstrap de collections.
- Pile GitHub train vs dev/test + Pythia : banc IID pour le code (membres / non-membres sans biais
  temporel).
- Mapping naturel pour le code : paragraphe = fonction ou fichier, document = fichier ou dépôt,
  collection = dépôt ou ensemble de dépôts d'un auteur.
- Protocole de continual learning (LoRA sur des fichiers GitHub) comme contrôle positif contrôlé.

## 8. Idées d'expériences

1. Courbe AUROC vs taille de collection (10 à 500 fichiers) sur Pile GitHub avec Pythia, en ajoutant
   nos features de perturbation (perte original vs perturbé) dans $f$.
2. Mesurer si les features de perturbation de code font passer l'AUROC de base au-dessus du seuil de
   0,51 identifié comme nécessaire.
3. Remplacer le t-test par U-test et permutation ; comparer.
4. Test de faux positifs : collections de non-membres de dates différentes (biais temporel).
