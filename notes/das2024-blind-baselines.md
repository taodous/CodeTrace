# Fiche : Das, Zhang, Tramèr 2024, Blind Baselines Beat Membership Inference Attacks for Foundation Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext
(papers/mia-evaluation/das2024-blind-baselines.pdf, arXiv 2406.16201v2, 30 mars 2025,
2nd DATA-FM workshop @ ICLR 2025). Papier court lu en entier (sections 1 à 7).
Attention : le Tableau 2 est mal aligné dans l'extraction texte. Les chiffres ci-dessous sont ceux
du Tableau 1 et du texte des sections 4.x, qui sont cohérents entre eux ; les lignes du Tableau 2 non
recoupées par le texte sont signalées "à revérifier".

## 1. Référence

```bibtex
@inproceedings{das2025blind,
  author    = {Das, Debeshee and Zhang, Jie and Tram{\`e}r, Florian},
  title     = {Blind Baselines Beat Membership Inference Attacks for Foundation Models},
  booktitle = {2nd Workshop on Navigating and Addressing Data Problems for Foundation Models
               (DATA-FM) @ ICLR 2025},
  year      = {2025},
  eprint    = {2406.16201},
  archivePrefix = {arXiv}
}
```

## 2. Problème et hypothèse (3 phrases)

Faute de split train/test officiel, les évaluations de MIA sur modèles de fondation construisent
membres et non-membres a posteriori (sources différentes, dates différentes), ce qui crée des
décalages de distribution (Section 1). Hypothèse : ces décalages sont si forts qu'un classifieur
"aveugle", qui ne regarde jamais le modèle, sépare membres et non-membres mieux que les MIA de
l'état de l'art (Section 3). Si c'est le cas, ces évaluations ne disent rien de la fuite d'appartenance
réelle, et les MIA les exploitent de façon sous-optimale (Sections 2 et 6).

## 3. Méthode

Principe : une évaluation MIA saine doit donner AUC = 50 % (TPR = FPR) à toute attaque qui n'accède
pas au modèle (Section 3.1). Trois sources de décalage : **décalage temporel**, **biais de
réplication** (procédures de collecte légèrement différentes), **queues distinguables** (distributions
alignées en moyenne mais pas sur les cas extrêmes) (Section 3.1).

Trois attaques aveugles (Section 3.2), aucun accès au modèle :
1. **Détection de dates** : extraire toutes les dates par regex ; prédire membre si
   $\max(\text{dates}(x)) < \tau$. Variante arXiv : années extraites des clés `\cite` (Section 4.1.4).
2. **Sac de mots** : classifieur entraîné sur 80 % des données, évalué sur 20 %, validation croisée
   10 plis (Section 3.2). Score = probabilité prédite de "membre".
3. **Sélection gloutonne de n-grams rares** ($n \in [1,5]$, mots ou caractères) : on choisit
   itérativement le n-gram qui maximise $\mathrm{TPR}/\mathrm{FPR}$ sur la partie d'entraînement,
   jusqu'à atteindre la FPR visée ; prédiction $\hat{y}(x) = \mathbb{1}\{\exists g \in G : g \subset x\}$.
   Visée : TPR à faible FPR.

Accès requis : **aucun accès au modèle**, seulement les textes et les labels d'une partie du jeu
d'évaluation.

## 4. Setup

8 jeux d'évaluation MIA publiés (texte et texte-image), réutilisés tels quels quand ils sont publics,
reconstruits sinon (arXiv 1 mois, Gutenberg) (Section 4) :
- Décalage temporel : WikiMIA (membres avant 2017, non-membres après 2023), BookMIA (non-membres
  publiés en 2023 ou après), Temporal Wiki et Temporal arXiv (Duan et al. 2024), arXiv "tout vs 1 mois"
  et "1 mois vs 1 mois" (Meeus et al.).
- Biais de réplication / queues : LAION-MI (non-membres traduits depuis LAION multilingue), Project
  Gutenberg (même période de publication, date d'ajout différente).
Métriques : celles des papiers d'origine (AUC, TPR@1%FPR ou TPR@5%FPR), moyennées sur plusieurs runs.
Aucun jeu de code n'est étudié.

## 5. Résultats clés (Tableau 1, p. 2, et sections 4.x)

| Jeu | Métrique | Meilleure MIA publiée | Aveugle (méthode) | Source |
|---|---|---|---|---|
| WikiMIA | TPR@5%FPR | 43,2 % (Min-K%++) | **94,7 %** (sac de mots) ; 52,3 % par simple date | Tab. 1, §4.1.1 |
| BookMIA | AUC | 88,0 % (Min-K%, GPT-3) | **91,4 %** (sac de mots) ; 80,3 % sans auteur commun | Tab. 1, §4.1.2 |
| Temporal Wiki | AUC | 79,6 % | 79,9 % | Tab. 1, §4.1.3 |
| Temporal arXiv (2020-08) | AUC | 74,5 % | 75,3 % | Tab. 1, §4.1.3 |
| arXiv tout vs 1 mois | TPR@1%FPR | 5,9 % | **10,6 %** (années des \cite, à 0 % FPR) | Tab. 1, §4.1.4 |
| arXiv 1 mois vs 1 mois | TPR@1%FPR | 2,5 % | 2,7 % (mots gloutons) | Tab. 1, §4.1.5 |
| LAION-MI | TPR@1%FPR | 2,5 % | **8,9 %** (n-grams de caractères) | Tab. 1, §4.2.1 |
| Gutenberg | TPR@1%FPR | 18,8 % | **55,1 %** (n-grams, 1000 premiers caractères) ; 16,6 % sur le texte seul | Tab. 1, §4.2.2 |

Valeurs du Tableau 2 non recoupées (WikiMIA AUC 83,9 vs 99,0 ; Gutenberg AUC 85,6 vs 96,1) :
à revérifier, l'alignement des colonnes est douteux dans l'extraction.
Exemple parlant : entre février et mars 2023, les termes "GPT-4" ou "iccvfinalcopy" sont environ
25 fois plus fréquents dans les articles de mars (Section 4.1.5).

## 6. Limites et biais

- Papier de diagnostic : les attaques aveugles ne sont pas optimisées ; un bon score aveugle prouve
  le biais, un mauvais score ne prouve pas son absence (Section 3.2).
- Les classifieurs aveugles supposent l'accès à une partie des labels (80 % pour entraîner) ; c'est
  légitime pour auditer un benchmark, pas comme attaque réelle.
- Aucun jeu de code, aucun modèle de code : transposition à faire par nous.
- Le remède proposé (Pile, DataComp, DCLM) limite l'évaluation à des modèles ouverts au split IID
  connu (Section 5) ; pas de solution pour GPT-5 ou Gemini.
- Même un écart d'un mois suffit à créer un biais exploitable (Section 4.1.5) : choisir les
  non-membres "juste après le cutoff" ne suffit pas.

## 7. Réutilisable pour CodeTrace

- Code et jeux : https://github.com/ethz-spylab/Blind-MIA (Section 7).
- Les trois attaques aveugles se transposent au code presque telles quelles :
  - dates : années dans les en-têtes de licence (`Copyright (c) 2023`), `__version__`, changelogs,
    versions de dépendances (`torch>=2.4`), dates dans les commentaires ;
  - sac de mots sur tokens de code (identifiants, imports, API) ;
  - n-grams gloutons : noms d'API récentes, syntaxe nouvelle (par ex. `match` Python 3.10,
    annotations `list[int]`), noms de modèles ("gpt-4o", "llama-3").
- Le principe de "test d'alignement" : une évaluation n'est valide que si la meilleure baseline
  aveugle reste proche de 50 % d'AUC.
- Modèles cibles à split IID connu : Pythia / GPT-NeoX (Pile, avec un sous-domaine GitHub), modèles
  DCLM (Section 5).

## 8. Idées d'expériences

1. Baseline aveugle obligatoire de CodeTrace : regex de dates + TF-IDF / régression logistique sur
   tokens de code + n-grams gloutons, en validation croisée 10 plis, AUC et TPR@1%FPR avec IC
   bootstrap ; rapporter à côté de chaque MIA.
2. Auditer les benchmarks code existants (ceux de Wan 2024, Maity 2026, Jiang 2025 s'ils sont
   publics) avec ces baselines avant de les utiliser.
3. Retirer les métadonnées datables (licences, commentaires, versions) et mesurer combien
   l'AUC aveugle baisse ; garder la version nettoyée si elle est proche de 50 %.
4. Contrôle "auteur / dépôt disjoint" (analogue au contrôle auteur de BookMIA, §4.1.2) : aucun dépôt
   présent à la fois dans le train et le test du classifieur aveugle.
