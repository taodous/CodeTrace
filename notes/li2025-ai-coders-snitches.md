# Fiche : Li, Wei et al. 2025, Are AI Coders Snitches? An Empirical Study of Pretraining Data Detection on Code Large Language Models (CodeSnitch)

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/mia-code/li2025-ai-coders-snitches.pdf, arXiv 2507.17389v2 daté du 1 oct. 2026.) Lu : sections I à IX.
Plusieurs tableaux à deux colonnes (Tab. II, III) sont mal alignés dans l'extraction : seuls les
chiffres repris aussi dans le texte, ou de lecture non ambiguë (Tab. I, IV, V), sont cités.

## 1. Référence (BibTeX)

```bibtex
@article{li2025codesnitch,
  author  = {Li, Tianlin and Wei, Yunxiang and Li, Zhiming and Liu, Aishan and Guo, Qing and
             Hu, Qiang and Liu, Xianglong and Sun, Dongning and Liu, Yang and Le Traon, Yves},
  title   = {Are {AI} Coders Snitches? An Empirical Study of Pretraining Data Detection on
             Code Large Language Models},
  journal = {arXiv preprint arXiv:2507.17389},
  year    = {2025},
  note    = {v2, 2026}
}
```
Affiliations : Beihang, Zhejiang, Peng Cheng Lab, Nankai, Tianjin, NTU, Luxembourg. Venue : non précisée.

## 2. Problème et hypothèse (3 phrases)

On ne sait pas si les méthodes de détection de données de pré-entraînement (PDD) validées sur le
texte fonctionnent sur le code, à cause de sa grammaire stricte et de la notion de clone (Section III).
Les auteurs construisent un benchmark fonctionnel multi-langage (CodeSnitch) et évaluent 9 méthodes
sur 8 CodeLLM, puis testent leur robustesse quand les membres sont mutés selon les types de clones
1 à 3 (Section IV). Hypothèse de travail : la définition "verbatim" de l'appartenance est trop
étroite pour le code ; un détecteur utile doit reconnaître aussi les clones (Section III-B).

## 3. Méthode

Étude empirique, pas de nouveau score principal. Méthodes évaluées (Section II-B) :
PPL $s=\overline{\log p}(x;M)$ ; zlib $s=\overline{\log p}(x;M)/|\mathrm{zlib}(x)|$ ; Min-K% ($K=20,30$) ;
Min-K%++ ($K=20,30$) ; Ref $s=\log p(x;M)-\log p(x;R)$ ; Neighbor
$s=\log p(x;M)-\frac1k\sum_{i=1}^k \log p(\mathrm{neighbor}_i;M)$ (voisins par CodeT5+ 220M) ;
ReCaLL $s=\log p(x;M)-\log p(x\mid P;M)$ avec $P$ = 12 extraits non-membres concaténés ;
CodeMI (shadow models, rangs, Wan et al.) ; AdvPrompt-MIA (11 variantes de prompt, classifieur).

Mutations (Section IV-A) : MT1 formatage (formatter à paramètres aléatoires) ; MT2a renommage par
synonymes, MT2b identifiants aléatoires de 8 caractères ; MT3 réécritures de statements
sémantiquement équivalentes à similarité 0.9 / 0.7 / 0.5 (lignes inchangées / total) ; Hybrid =
MT2a + MT3(0.8).
Trois protocoles : Setting 1 (seuls les membres mutés, toujours comptés membres) ; Setting 2
(clone-aware : membres mutés jusqu'au type $l$ restent membres, au-delà deviennent non-membres,
mêmes mutations appliquées aux non-membres) ; Setting 3 (même mutation sur membres et non-membres).

RCM (Reverse Code Mutation, Section VI) : prétraitement qui canonicalise le code avant le score.
Étape 1 : réécriture LLM (Qwen2.5-Coder-32B) vers un style standard et des noms conventionnels ;
Étape 2 : règles de réversion de statements (booléens redondants, `== True`, boucles, variables
temporaires). Coût : 0.782 s + 16.3 ms par fonction.

Accès requis : logprobs de tous les tokens de l'entrée (prompt) pour PPL, zlib, Min-K%, Ref,
Neighbor, ReCaLL ; un modèle de référence de la même famille pour Ref.

## 4. Setup

- CodeSnitch : 9600 fonctions, Python / Java / C++, 1600 membres + 1600 non-membres par langage
  (Section IV-B1).
- Membres : fonctions tirées de The Stack et du corpus DeepSeek-Coder (sources documentées pour
  StarCoder et DeepSeekCoder ; **non établies pour CodeLlama**, aveu des auteurs).
- Non-membres : dépôts GitHub > 10 000 étoiles créés après le 2024-01-01, fonctions appelant des
  API apparues après le cutoff, fonctions de commits post-2024. Filtrage AST (fonctions
  indépendantes du contexte), dédup par signature, audit near-duplicate : 0.0 % de contamination.
- Modèles : SantaCoder 1.1B, StarCoder2 3B/7B, CodeLlama 7B/13B, DeepSeekCoder 1.3B/6.7B/33B.
- Métriques : AUC (moyenne sur 10 seeds), TPR@5%FPR, IC bootstrap 95 % apparié stratifié.
- RQ5 : nouveaux non-membres "Late-2025" (mai à déc. 2025) et "2026" (janv. à juil. 2026), 600 + 600.

## 5. Résultats clés

| Résultat | Valeur | Source |
|---|---|---|
| AUC moyenne Python (8 modèles) : PPL / zlib / Min-30% / Min-30%++ | 0.612 / 0.589 / 0.608 / 0.595 | Tab. I, p. 7 |
| Ref / Neighbor / CodeMI / AdvPrompt-MIA | 0.583 / 0.574 / 0.511 / 0.565 | Tab. I |
| ReCaLL | 0.796 (de 0.741 à 0.830) | Tab. I |
| ReCaLL moins PPL | +0.184, IC95 [0.178, 0.189] | Section V-A |
| TPR@5%FPR : PPL / Min-20%++ / ReCaLL / CodeMI | 0.106 / 0.116 / 0.281 / 0.000 | Section V-A |
| StarCoder2-7B, Setting 1, Min-30% : Org puis MT2a | 0.604 puis 0.539 | Section V-B |
| StarCoder2-7B, Setting 1, PPL : Org puis Hybrid | 0.608 puis 0.466 | Tab. II, texte |
| Setting 1 C++ / Java, ReCaLL Org | 0.857 / 0.842 | Tab. IV, p. 11 |
| RQ5 PPL : Original / Late-2025 / 2026 | 0.578 / 0.629 / 0.738 | Tab. V, p. 12 |
| RQ5 ReCaLL : Original / Late-2025 / 2026 | 0.786 / 0.679 / 0.730 | Tab. V |
| RCM, moyenne 3 modèles, PPL sous Hybrid | 0.449 puis 0.573 | Section VI |

Observations : Min-K% ne bat pas PPL sur le code, car les premières déclarations d'identifiants ont
une probabilité basse chez membres comme non-membres (Section V-A). Performance croît avec la taille
du modèle. MT1 (formatage) change peu ; MT2b (identifiants aléatoires) ramène plusieurs méthodes
proche du hasard (Fig. 3). Ref et Neighbor sont plus stables face à MT3 (Section V-B).

## 6. Limites et biais

- **Biais temporel explicitement démontré** (RQ5, Tab. V) : les scores directs gagnent jusqu'à
  +0.16 d'AUC quand les non-membres sont plus récents, sans changement des membres. Les AUC de
  Tab. I mesurent donc en partie la nouveauté temporelle.
- ReCaLL : les 12 préfixes viennent de la même distribution que les non-membres de test ; fort
  recouvrement n-gram préfixes / non-membres, nul avec les membres pour $n\ge3$ (Fig. 6). Le gain de
  ReCaLL peut donc venir d'un "indice de distribution" ; le test avec préfixes OOD (0.829) ne
  sépare pas l'effet temporel, ce que les auteurs reconnaissent (Section V-F).
- Labels supposés (CodeLlama sans preuve d'entraînement sur The Stack) ; dédup par signature seulement.
- Aucune baseline sans modèle (classifieur de date / style). Non-membres de dépôts très populaires.
- RCM réduit l'AUC de ReCaLL sur données non mutées (-0.047, IC95 [-0.051, -0.043], Section VI).
- Modèles open-weights uniquement ; pas d'API fermée.

## 7. Réutilisable pour CodeTrace

- CodeSnitch + pipeline : site https://sites.google.com/view/codellms-tdd (réf. [16]) ; lien
  GitHub non donné dans le PDF. Benchmark multi-langage avec non-membres en trois fenêtres
  temporelles : directement utile pour notre baseline de biais temporel.
- Opérateurs de mutation MT1 / MT2a / MT2b / MT3(sim) / Hybrid : quasi identiques à nos
  perturbations prévues (src/codetrace/perturb) ; la mesure de similarité "lignes inchangées" donne
  un niveau de perturbation contrôlé.
- Les Settings 1 à 3 sont un cadre propre pour définir "appartenance" sous perturbation.
- Implémentations de référence de 9 méthodes sur CodeLLM.

## 8. Idées d'expériences

1. Utiliser les trois fenêtres de non-membres (2024, fin 2025, 2026) pour mesurer la sensibilité
   temporelle de notre score authentique vs perturbé : un score robuste doit rester stable.
2. Notre score de comparaison (authentique vs perturbé) se calcule sur le même extrait, donc devrait,
   comme Ref et Neighbor, annuler une part de l'effet temporel : à vérifier explicitement.
3. ReCaLL avec préfixes de dates contrôlées (pré-cutoff vs post-cutoff) pour séparer signal
   d'appartenance et signal de distribution.
4. Courbe d'AUC en fonction du niveau de perturbation (similarité 0.9 à 0.5) : choisir l'intensité
   de perturbation qui maximise l'écart membre / non-membre.
