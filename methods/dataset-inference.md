# Dataset inference (agrégation de MIA faibles sur un ensemble)

## Principe (définition, formules clés)
Au lieu de décider pour un extrait isolé (signal proche du hasard sur des splits IID), on décide pour un
**ensemble** $S$ (dépôt, dataset, œuvre d'un auteur) en agrégeant des scores MIA faibles sur ses
éléments et en les comparant, par un test statistique, à un ensemble de validation $V$ de **même
distribution** dont on sait qu'il n'a pas été vu.
- Maini 2024 (Section 5.1) : features $\phi(x) \in \mathbb{R}^{52}$ (perplexité, Min-K%, zlib,
  perturbations, ratios avec modèles de référence) ; régression linéaire $g$ apprise sur
  $A_{sus}$ (label 0) vs $A_{val}$ (label 1) ; sur les splits disjoints $B$, t-test unilatéral
  $H_0 : \mu_g(B_{sus}) \ge \mu_g(B_{val})$ (éq. 1) ; 10 partitions A/B combinées par
  $p = 1 - \exp(\sum_i \log(1-p_i))$ (éq. 2) ; décision si $p < 0{,}1$.
- Puerto 2025 (Section 4) : même agrégation en deux étages, paragraphe puis document / collection,
  score continu $\frac{\mu - \mu_{nm}}{\sqrt{s^2 + s^2_{nm}}}$ (t-test) ou $-\sum_k \mathrm{rank}(f(t_{p,k}))$
  (Mann-Whitney), évalué en AUROC.
- Zhou 2025 (Section V) : variante boîte noire : on compare les **réponses textuelles** du suspect à
  celles de modèles de référence fine-tunés ou non sur $D$, sur des échantillons "tainted" ; vote
  majoritaire.

## Variantes (une ligne par variante / papier)
- LLM Dataset Inference (Maini 2024) : gray-box, 52 MIA, régression + t-test + combinaison de p-values ;
  sortie p-value ; pré-entraînement Pythia / Pile.
- Scaling Up MIA (Puerto 2025) : extension multi-échelle (phrase, paragraphe, document, collection),
  10 features, t-test ou U-test, AUROC par bootstrap ; pré-entraînement, continual learning, fine-tuning.
- Blackbox Dataset Inference (Zhou 2025) : texte seul, références open-weights + QLoRA sur $D$,
  BERTScore, vote majoritaire ; détecte un fine-tuning sur paires instruction / réponse.

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)
- Maini, Puerto : logprobs des tokens du texte fourni (prompt) sur le modèle suspect. Maini ajoute
  4 modèles de référence (SILO, TinyStories-33M/1M, Phi-1.5) pour les features à ratio.
- Les deux exigent un **échantillon non-membre de même distribution** que l'ensemble suspect
  (Maini : $V$ IID et privé, Section 5.2 ; Puerto : 1000 non-membres connus, plus 1000 membres connus
  pour apprendre $f$, Section 4).
- Zhou : texte généré seulement pour le suspect, mais poids de 5 à 14 modèles open-weights à fine-tuner
  sur $D$ ; pas de $V$ IID (remplacé par les modèles de référence non membres).
- Aucun marquage préalable.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)
- Maini : dataset ; p-value.
- Puerto : document ou collection ; score continu (statistique de test), seuillé pour l'AUROC.
- Zhou : dataset ; binaire (positifs > négatifs), sans p-value.

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)
| Papier | Modèle | Benchmark | Métrique | Source |
|---|---|---|---|---|
| Maini 2024 | Pythia-12b | 20 sous-ensembles Pile (dont Github), 1000 vs 1000 | p < 0,1 partout ; faux positifs p > 0,1 | Fig. 4, Sect. 5.4 |
| Maini 2024 | Pythia | Pile, taille d'ensemble | ~100 points suffisent pour plus de la moitié des sous-ensembles, 1000 pour tous | Sect. 5.4, Fig. 6a |
| Maini 2024 | Pythia | Wikipedia Pile IID | Min-K% seul : AUC proche de 0,5 | Sect. 4 |
| Puerto 2025 | Pythia 6.9B | Pile ArXiv | AUROC 0,501 (phrase), 0,528 (paragr.), 0,697 (doc), 0,943 (500 docs) | Tab. 2 |
| Puerto 2025 | Pythia 2.8B, continual learning | Pile GitHub | AUROC 0,559 (paragr.), 0,579 (doc), 0,885 (collection, alignement à vérifier) | Tab. 3 |
| Puerto 2025 | Phi-2 fine-tuné CoT | questions | 0,793 (phrase), 0,993 (collection de 20) | Tab. 4 |
| Zhou 2025 | 40 suspects par dataset | dolly, alpaca, SlimOrca, OpenHermes | F1 100 % (non-IID) ; IID : 17/20 à 20/20 non-membres corrects | Tab. IV, V |

## Testé sur du code ? (oui/non, détails)
Partiellement. Maini inclut le sous-ensemble Github de la Pile (p < 0,1 d'après la Fig. 4, valeur exacte
non lisible). Puerto inclut Pile GitHub : en continual learning, l'agrégation marche (Tab. 3) ; en
pré-entraînement, la ligne GitHub du Tab. 7 est mal alignée dans l'extraction et les valeurs candidates
sont proches de 0,5 (à vérifier). Aucune perturbation spécifique au code. Zhou : pas de code.

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)
Partiel. Maini et Puerto : non tant que l'API ne renvoie pas les logprobs du texte fourni (Maini
suppose un arbitre légal avec accès gray-box, Section 3). Zhou : oui en principe (texte seul), mais
conçu pour un fine-tuning détectable, pas pour du pré-entraînement ; il faudrait des features de type
complétion (similarité de la suite générée au code réel) agrégées sur l'ensemble.

## Coût (requêtes / passes forward / générations par échantillon)
- Maini : 52 features, soit environ 1 passe sur le suspect + ~5 perturbations x 2 types + DetectGPT +
  4 modèles de référence, par extrait ; 1000 extraits pour $g$ + jusqu'à 1000 pour le test, x2
  (suspect et validation). Ordre de grandeur : ~4000 extraits x quelques dizaines de passes.
- Puerto : 1 passe forward par paragraphe (features dérivées des mêmes logprobs) ; 2000 exemples
  connus + les collections à tester. Le moins coûteux.
- Zhou : offline 4 à 18 h A100 par dataset (fine-tuning des références), online 0,25 h (Tab. XVI) ;
  3 générations du suspect par échantillon tainted.

## Avantages
- Transforme un signal individuel quasi aléatoire en décision forte : effet composé (Puerto 5.3).
- Sortie statistique (p-value) interprétable, avec contrôle des faux positifs par test val vs val.
- Apprend quelles MIA sont utiles pour la distribution (le poids des features varie par domaine,
  Maini Fig. 5a), ce qui convient à "par modèle et par type de code" (objectif 4).
- Niveau "dépôt" ou "auteur" pertinent pour la provenance du code et le droit d'auteur.

## Limites et biais
- **Échantillon non-membre de même distribution indispensable** (Maini 5.2, Puerto 4) : tout écart de
  distribution entre $S$ et $V$ (date, style, projet, langage) sera détecté comme "appartenance" et
  amplifié par l'agrégation. L'expérience de renversement de Maini (deux ensembles non membres,
  AUC 0,7, Sect. 4) illustre le risque. Biais temporel = premier danger.
- **Taille d'ensemble** : Maini, ~100 à 1000 extraits (Sect. 5.4) ; Puerto, collections de quelques
  centaines de documents en pré-entraînement (ArXiv 500 docs : 0,943) mais seulement si l'AUROC de base
  par paragraphe dépasse ~0,51 (Sect. 5.3) ; en fine-tuning, 20 éléments suffisent (Tab. 4).
- Décision au niveau ensemble uniquement : ne dit pas quel fichier a été vu.
- Sur un sous-ensemble partiellement utilisé, le signal se dilue (Puerto : 50 % de mélange non détecté,
  Fig. 8 ; Zhou : 50 % de $D$ entraîné, membres manqués, Sect. VI-D4).
- Validé seulement sur des modèles de 12B max (Pythia, GPT-Neo, Phi-2) ou en fine-tuning.

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)
- Couche de décision au-dessus de nos scores par extrait : pour chaque fichier ou fonction, vecteur de
  features = loss, zlib, Min-K%, Min-K%++, et **scores authentique vs perturbé** (delta de perte après
  renommage, reformatage, réordonnancement) ; agrégation linéaire puis test sur l'ensemble.
- Unité d'ensemble naturelle : un dépôt GitHub (ou un auteur). Non-membres de même distribution :
  éviter les fichiers du même dépôt ajoutés après le cutoff (biais temporel). Préférer (a) Pile GitHub
  train vs dev/test avec Pythia (IID garanti), (b) contrôle positif par continual learning LoRA sur des
  dépôts choisis, (c) pour les modèles récents, non-membres privés écrits pour l'étude (même style).
- Obligatoire : test val vs val (faux positifs) et baseline "vieux vs récent" au niveau ensemble.
- Mesurer la courbe p-value / AUROC en fonction de la taille d'ensemble (10, 50, 100, 500 fichiers)
  pour fixer la taille minimale par modèle et langage.
- Code réutilisable : github.com/pratyushmaini/llm_dataset_inference, github.com/parameterlab/mia-scaling.

## Papiers lus (liste des fiches notes/)
- notes/maini2024-dataset-inference.md
- notes/zhou2025-blackbox-dataset-inference.md
- notes/puerto2025-scaling-up-mia.md

## Fiche résumé
- Famille : agrégation de MIA + test statistique au niveau ensemble (dataset inference).
- Accès : logprobs du prompt + échantillon non-membre IID (Maini, Puerto) ; texte seul + références open-weights fine-tunées (Zhou).
- Niveau : dataset / collection / document ; p-value, score continu ou binaire.
- Code testé : partiel (Pile Github / GitHub, sans perturbations de code).
- API fermées : partiel (seulement la variante boîte noire de Zhou, conçue pour le fine-tuning).
- Coût : ~100 à 1000 extraits par ensemble suspect et autant de non-membres, chacun 1 à quelques dizaines de passes.
- Force principale : rend exploitable un signal par extrait à peine supérieur au hasard, avec p-value.
- Faiblesse principale : exige un échantillon non-membre de même distribution, sinon détecte le décalage de distribution.
- Priorité CodeTrace : haute.
