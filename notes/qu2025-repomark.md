# Fiche : Qu, Zhou, Wang, Li, Wang, Jia, Zhang 2025, RepoMark: A Data-Usage Auditing Framework for Code Large Language Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/watermarking/qu2025-repomark.pdf, arXiv 2508.21432v3, 3 nov. 2025 ; venue de publication
non précisée dans le PDF.) Le Tableau 1 est mal aligné dans l'extraction : seules les lignes
RepoMark et Huang et al. ont été reconstituées en recoupant avec le texte (Sec. 5.2) ; les
valeurs des baselines MIA par colonne sont à relire sur le PDF.

## 1. Référence

```bibtex
@misc{qu2025repomark,
  author    = {Qu, Wenjie and Zhou, Yuguang and Wang, Bo and Li, Yuexin and Wang, Lionel Z. and
               Jia, Jinyuan and Zhang, Jiaheng},
  title     = {RepoMark: A Data-Usage Auditing Framework for Code Large Language Models},
  year      = {2025},
  eprint    = {2508.21432},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CR}
}
```

## 2. Problème et hypothèse (3 phrases)

Les auteurs de dépôts de code veulent vérifier si leur code a servi à entraîner un code LLM ; les
MIA n'offrent aucune garantie de taux de fausse détection (FDR) hors labo, et les marquages
existants (CodeMark, Huang et al. CCS'24) manquent d'efficacité sur des petits dépôts de 10 à 50
fichiers (Section 1). RepoMark est un "marquage contrastif" : pour chaque fichier, l'auteur crée
$m$ variantes sémantiquement équivalentes par renommage d'une variable locale, en publie une tirée
au hasard et garde les autres privées (Section 4.1). Hypothèse : si le modèle n'a pas vu le
fichier, le rang de la perte de la version publiée parmi les $m$ est uniforme ; s'il l'a vu, le
rang est biaisé vers 1 (Théorème 1, Section 4.3).

## 3. Méthode

Marquage (Section 4.2) : on choisit des variables locales mono-token dont la première occurrence
a un rang de logit $P \ge R$ sous un LLM oracle (Yi-Coder-1.5B), donc "surprenantes" ; l'ensemble
de noms candidats $T$ = tokens de rang dans $[P - m/2, P + m/2)$ ; renommage de toutes les
occurrences via l'AST (tree-sitter). Au plus une marque par $K$ lignes (Section 4.4).

Détection (Sections 4.1 et 4.3) : pour chaque position marquée $i$ et chaque variante
$t_1,\dots,t_m$, perte d'entropie croisée $f(w, x, t_j)$ du nom de variable en contexte ;
$r_i = \mathrm{rk}(\{f(w,x,t_1),\dots,f(w,x,t_m)\}, f(w,x,t_{v_i}))$ et
$$S = \sum_{i=1}^{n} r_i .$$
$H_0$ : $r_i \sim \mathcal{U}\{1,\dots,m\}$ i.i.d. (démontré, y compris avec plusieurs marques par
fichier) ; $H_1$ : rangs biaisés vers les petites valeurs. On rejette $H_0$ si $S \le T$, où $T$ est
le plus grand seuil tel que $\Pr_{H_0}(S \le T) \le p$. La loi exacte de $S$ sous $H_0$ vient de la
fonction génératrice $G_n(x) = \left(\frac{x + x^2 + \dots + x^m}{m}\right)^n$, coefficients par FFT.
Garantie : FDR $\le p$ par construction (randomisation de la version publiée).

Accès requis (Section 3.1) : logits / logprobs du modèle cible sur les tokens d'entrée (le nom de
variable en position marquée), pas les poids. Pour une API fermée, les auteurs supposent qu'un
tribunal pourrait exiger ces logits du fournisseur. Marquage préalable + conservation des
variantes privées.

## 4. Setup

- Modèles cibles : Qwen2.5-Coder-1.5B, StarCoder2-3B, InCoder-6B ; oracle Yi-Coder-1.5B
  (Section 5.1).
- Datasets Python : CodeParrot (410 210 dépôts), CodeSearchNet (71 246), CodeNet (93 570) ;
  12.28 fichiers par dépôt en moyenne.
- Membres : 1 % des dépôts tirés au hasard, marqués puis inclus dans l'entraînement ; non-membres
  pour le FDR : garanti théoriquement (pas besoin de non-membres). Cadre présenté comme
  "training-from-scratch", mais avec LR $10^{-5}$ et 2 epochs sur des modèles pré-entraînés
  nommés : ambigu (probablement un entraînement continu), non précisé.
- Hyperparamètres : $p = 5\%$, $m = 100$, $K = 100$, $R = 500$.
- Métrique : DSR (taux de dépôts entraînés détectés) à FDR donné ; pour les MIA, FDR empirique.

## 5. Résultats clés

| Configuration | DSR | Source |
|---|---|---|
| RepoMark, CodeParrot, FDR 5 % : Qwen / StarCoder2 / InCoder | 92.44 / 98.64 / 93.58 % | Sec. 5.2, Fig. 5 |
| RepoMark, pire cas 3 datasets, FDR 5 % | > 85 % | Sec. 5.2 |
| RepoMark, Qwen, CodeParrot, FDR 1/2/5/10/20 % | 84.94 / 86.39 / 92.44 / 96.75 / 97.07 % | Tab. 1 |
| Huang et al. + renommage RepoMark, FDR 5 % | 53.79 % (meilleur marquage baseline) | Tab. 1, Sec. 5.2 |
| Meilleure MIA (Loss, Min-K, zlib, Dataset inference), FDR empirique 5 % | 18.68 % | Tab. 1, Sec. 5.2 |
| $m = 2$ vs $m = 100$, FDR 5 % | 53.79 vs 92.44 % | Sec. 5.3, Fig. 6a |
| Dépôt de $N = 10$ fichiers, FDR 5 % | 73.79 % ; 100 % pour $N \ge 50$ | Sec. 5.3, Fig. 6c |
| Filtrage AC / SS | DSR 78.4 / 86.6 % | Tab. 5 |
| Renommage adverse 25 / 50 / 75 / 100 % (oracle DeepSeek-Coder-1.3B) | 92.07 / 81.15 / 77.32 / 66.34 % | Tab. 6 |
| Qualité du code marqué : PPL / CodeBLEU / edit distance par 100 lignes | 1.11 (vs 1.04) / 0.9633 / 3.61 | Tab. 2 |
| HumanEval Pass@1 sans / avec marque | 3.44 / 3.38 % | Tab. 4 |

## 6. Limites et biais

- Proactif : inapplicable au code déjà publié (reconnu en Section 6 : seule la MIA s'applique aux
  modèles déjà entraînés).
- Exige les logprobs des tokens d'entrée : pas applicable tel quel aux API GPT-5 / Gemini.
- Modèles petits (1.5B à 6B) et entraînement de 2 epochs sur le dataset : exposition sans doute
  plus forte qu'en pré-entraînement réel.
- Robustesse à la purification : renommage adverse à 100 % fait tomber le DSR vers 66 à 71 %
  (Tab. 6) au prix d'une baisse de Pass@100 de 15.24 à 12.78 % ; normalisation par un formatteur
  ou par un LLM de réécriture non testée.
- Comparaison aux MIA à FDR empirique, au protocole différent : à prendre avec prudence.
- Pas de biais temporel (randomisation de la version publiée), point fort.
- Pas de lien de code dans le PDF.

## 7. Réutilisable pour CodeTrace

- Le test de rang est exactement "authentique vs perturbé" avec des perturbations (renommages)
  contrôlées : réutilisable comme statistique de test pour notre score perturbé, avec p-value
  exacte quand l'appariement est randomisé.
- Génération de renommages "à vraisemblance égale" via un oracle (fenêtre de rangs de logits) :
  méthode concrète pour construire des perturbations qui ne changent pas la perplexité de
  référence, utile pour src/codetrace/perturb.
- Calcul de la loi de la somme de rangs uniforme par FFT : implémentation simple dans eval/.

## 8. Idées d'expériences

- Version passive pour code déjà publié : prendre le nom de variable authentique et $m-1$ noms
  oracle à rang comparable, calculer le rang de l'authentique sous le modèle cible. Attention :
  sans randomisation, $H_0$ uniforme n'est plus garanti (l'authentique est choisi par un humain),
  il faut calibrer sur des non-membres (code postérieur au cutoff) et contrôler le biais temporel.
- Construire une vérité terrain contrôlée en fine-tunant un petit code LLM sur des dépôts marqués
  RepoMark, pour valider nos scores MIA à bas FPR.
- Agréger les rangs au niveau dépôt (somme de rangs) pour passer d'une décision par extrait à une
  décision par dépôt.
