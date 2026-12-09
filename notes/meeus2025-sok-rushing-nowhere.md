# Fiche : Meeus, Shilov, Jain, Faysse, Rei, de Montjoye 2025, SoK: Membership Inference Attacks on LLMs are Rushing Nowhere (and How to Fix It)

Statut : lue le 2026-11-23. Source : PDF local via pdftotext
(papers/mia-evaluation/meeus2025-sok-rushing-nowhere.pdf, arXiv 2406.17975v3, 7 mars 2025,
IEEE SaTML 2025). **Lecture ciblée** (constats et recommandations) : sections I, II, IV, V-C, VI,
VII, VIII et Tableaux II à VI. Annexes (détail des MIA, document-level, Tableau VIII) non lues.
Les tableaux II et III sont mal alignés dans l'extraction texte : seules les valeurs confirmées par
le texte sont citées sans réserve.

## 1. Référence

```bibtex
@inproceedings{meeus2025sok,
  author    = {Meeus, Matthieu and Shilov, Igor and Jain, Shubham and Faysse, Manuel and
               Rei, Marek and de Montjoye, Yves-Alexandre},
  title     = {SoK: Membership Inference Attacks on LLMs are Rushing Nowhere (and How to Fix It)},
  booktitle = {IEEE Conference on Secure and Trustworthy Machine Learning (SaTML)},
  year      = {2025},
  eprint    = {2406.17975},
  archivePrefix = {arXiv}
}
```

## 2. Problème et hypothèse (3 phrases)

Plus de 10 MIA récentes sur LLM sont évaluées sur des jeux construits a posteriori (membres = sources
connues d'entraînement, non-membres = même source après le cutoff), sans randomisation (Section I,
Tableau I). Hypothèse : ces jeux ont un décalage de distribution tel qu'un classifieur sans modèle
(sac de mots) sépare membres et non-membres, ce qui invalide les conclusions sur la mémorisation et
les comparaisons entre méthodes (Section IV). Les auteurs passent ensuite en revue les setups
corrects (split randomisé, séquences injectées, fine-tuning, contrôles a posteriori) et recommandent
des benchmarks (Section VI, Tableau VI).

## 3. Méthode

Baseline sans modèle (Section IV-B) : random forest (500 arbres, profondeur max 2, au moins 10
exemples par feuille) sur les comptes de mots (1-grams) présents dans au moins 5 % des documents
d'entraînement ; 80 % entraînement / 20 % test, moyenne sur 5 runs, classes équilibrées. On lit aussi
les mots les plus prédictifs pour comprendre le biais.

Formalisation (Section II) : MIA niveau séquence $f_{seq}(M, s_t)$, prédiction
$\hat{y} = \mathbb{1}\{f_{seq}(M,s_t) \ge \gamma_{seq}\}$, label $y = 1$ si $s_t \subset d_i \in D$ ;
niveau document $f_{doc}(M, d_t)$ ; l'inférence de dataset (Maini et al.) vue comme une
généralisation du niveau document.

**RDD (Regression Discontinuity Design)** proposé comme contrôle a posteriori (Section VI-D) :
membres et non-membres pris juste avant et juste après le cutoff des données d'entraînement (ici
février vs mars 2023 pour OpenLLaMA).

Accès requis : aucun pour la baseline ; logprobs pour les MIA évaluées (Tableaux IV, V).

## 4. Setup

- Jeux a posteriori audités (Tableau II) : WikiMIA (32 et 128 tokens), BookMIA, Gutenberg (complet et
  "mid" sans les 10 % de début et de fin), ArXiv (Meeus 2023), ArXivMIA, StackMIA (Stack Exchange
  avant / après début 2023).
- Jeux randomisés (Tableau III) : 1000 membres / non-membres des splits train/test de la Pile (non
  copyrightée), MIMIR (13-gram 0,8) et MIMIR (7-gram 0,2) (Duan et al. 2024).
- MIA évaluées sur MIMIR avec Pythia-dedup-6.9B, 500 membres + 500 non-membres (Tableau IV), et sur
  les "copyright traps" de CroissantLLM, 10 / 100 / 1000 répétitions (Tableau V).

## 5. Résultats clés

| Constat | Valeur | Source |
|---|---|---|
| Sac de mots sur WikiMIA / BookMIA / Gutenberg complet | AUC 0,99 / 0,94 / 0,97 | §IV-B, Tab. II |
| Sac de mots sur Gutenberg "mid" / ArXiv / ArXivMIA | AUC 0,89 / 0,69 / 0,60 | §IV-B, §VI-D, Tab. II |
| Sac de mots sur StackMIA | environ 0,61 (à revérifier, alignement) | Tab. II |
| Mots prédictifs WikiMIA | années (2014, 2022, 2023) | Tab. II |
| Mots prédictifs ArXivMIA | "training", "github" (dérive des sujets) | §IV-B |
| Sac de mots sur splits train/test bruts de la Pile (7 sous-domaines dont GitHub) | proche de 0,5 | §VI-A, Tab. III |
| Idem sur MIMIR 13-gram 0,8, **GitHub** | **AUC 0,68** (autres domaines proches de 0,5) | §VI-A, Tab. III |
| Idem sur MIMIR 7-gram 0,2, GitHub | AUC 0,860 ; autres domaines élevés aussi | §VI-A, Tab. III |
| 11 MIA sur MIMIR (13-gram 0,8, sans GitHub), Pythia-dedup-6.9B | AUC entre 0,468 et 0,539 | Tab. IV |
| Copyright traps, 1000 répétitions : Ratio-LLaMA-2 / Min-K% | AUC 0,70 / 0,63 (sac de mots 0,543) | §VI-B, Tab. V |
| RDD arXiv février vs mars 2023 | sac de mots 0,534 ± 0,027 ; MIA proches du hasard | §VI-D |

## 6. Limites et biais

- Le sac de mots ne donne qu'une **borne inférieure** du décalage : un score proche de 0,5 ne prouve
  pas l'absence de biais (Sections VI-A et VI-D).
- La déduplication a posteriori des non-membres peut **créer** un décalage : c'est le cas sur
  GitHub (MIMIR 13-gram 0,8) et sur presque tous les domaines avec 7-gram 0,2 (Section VI-A). Pour
  du code, le recouvrement naturel est tel que les non-membres restants sont des cas atypiques.
- Utiliser la baseline comme "prior" à battre est inopérant si elle est quasi parfaite (Section VI-D).
- RDD suppose de connaître le vrai cutoff (différent de la date de sortie) et d'avoir assez de données
  autour ; n'enlève pas le recouvrement (Section VI-D).
- Séquences injectées : pire cas, peu représentatives des données réelles ; fine-tuning : transfert
  au pré-entraînement incertain (Sections VI-B, VI-C).
- Lecture ciblée : résultats document-level (annexe B) non vérifiés.

## 7. Réutilisable pour CodeTrace

- Code et données : https://github.com/computationalprivacy/mia_llms_benchmark (Section I, note).
- Le classifieur sac de mots exact (hyperparamètres ci-dessus) comme baseline sans modèle standard.
- Tableau VI : benchmarks recommandés. Pour le niveau séquence, MIMIR 13-gram 0,8 **sans GitHub**
  avec Pythia / GPT-Neo, plus les copyright traps de CroissantLLM. Pour nous, cela signifie que le
  sous-domaine GitHub de MIMIR ne peut pas servir tel quel de référence propre.
- Le protocole RDD, transposable au code : commits datés juste avant / juste après le cutoff d'un
  modèle open-weights dont les données sont connues (par ex. The Stack v2 et StarCoder2, à vérifier).

## 8. Idées d'expériences

1. Rejouer le sac de mots sur les splits Pile-GitHub bruts et MIMIR-GitHub pour confirmer 0,5 vs
   0,68 avec notre tokenisation de code (identifiants, mots-clés).
2. Construire un jeu "RDD code" : fichiers dont le premier commit est à +/- 1 mois du cutoff, filtrés
   par la même procédure ; mesurer l'AUC aveugle avant toute MIA.
3. Calibrer le niveau de déduplication de nos non-membres en suivant l'AUC du sac de mots (suggestion
   de la Section VI-A) : choisir le seuil qui retire les quasi-doublons sans faire monter l'AUC.
4. Variante fine-tuning (Section VI-C) : fine-tuner un petit modèle de code sur un sous-ensemble
   aléatoire de fonctions, pour avoir un jeu membres / non-membres IID sur lequel tester
   authentique vs perturbé.
