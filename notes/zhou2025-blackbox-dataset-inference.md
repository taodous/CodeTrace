# Fiche : Zhou, Yang, Chen, Wang, Tao, Xu 2025, Blackbox Dataset Inference for LLM

Statut : lue le 2026-11-23. Source : PDF local via pdftotext (arXiv 2507.03619v3, 5 déc. 2025).
Remarque : plusieurs figures (3 à 16) sont illisibles dans l'extraction ; seuls les tableaux et le
texte sont cités.

## 1. Référence (BibTeX)

```bibtex
@article{zhou2025blackboxdi,
  author  = {Zhou, Ruikai and Yang, Kang and Chen, Xun and Wang, Wendy Hui and Tao, Guanhong and Xu, Jun},
  title   = {Blackbox Dataset Inference for {LLM}},
  journal = {arXiv preprint arXiv:2507.03619},
  year    = {2025},
  eprint  = {2507.03619},
  archivePrefix = {arXiv}
}
```

Affiliations : University of Utah, chercheur indépendant, Stevens Institute of Technology. Aucun lien
vers du code dans le texte extrait (non précisé).

## 2. Problème et hypothèse (3 phrases)

La dataset inference de Maini et al. (appelée DIA) exige un accès gray-box (pertes, probabilités) et un
jeu de validation IID avec le dataset victime, deux conditions rarement réunies pour les modèles
commerciaux (Section IV-A, restrictions R1 et R2). Les auteurs cherchent une dataset inference avec
seulement les réponses textuelles du modèle suspect et sans jeu IID. Hypothèse : certains échantillons
("tainted samples") poussent un modèle fine-tuné dessus à reproduire presque mot pour mot la sortie
oracle ; on ne peut pas les identifier un par un de façon fiable, mais leur statistique sur le dataset
permet de dire si le modèle se comporte plutôt comme des modèles entraînés sur $D$ ou non (Observations
I et II, Section IV-B).

## 3. Méthode

Cadre : données sous forme de paires (entrée $x$, sortie oracle $y$), détection d'un **fine-tuning**
sur $D$ (pas du pré-entraînement). Arbitre de confiance ; $D$ public ; accès texte seul au suspect $M$.

Algorithme 1 (Section V) :
1. Modèles de référence non membres $R_1..R_n$ (open-weights publiés avant $D$), et membres $R^t_i$ =
   $R_i$ fine-tuné sur $D$ via QLoRA ($n = 5$ par défaut : Mistral-7B, gemma-7b, Llama-3-8B, Qwen2-7B,
   glm-4-9b, versions instruct ; Section VI-A).
2. Pré-filtre : on ignore les $y$ de moins de $\delta = 20$ tokens. Échantillon "tainted" si
$$\forall i \in [1,n],\; S^t_i - S_i > \tau_t,\quad S_i = \mathrm{BERTScore}(R_i(x), y),\; S^t_i = \mathrm{BERTScore}(R^t_i(x), y)$$
   avec $\tau_t = 0{,}3$ (Équation 1).
3. Pour chaque tainted, on compare la réponse $M(x)$ aux réponses des références :
   positif si $\forall i,\; \mathrm{BERTScore}(R^t_i(x), M(x)) - \mathrm{BERTScore}(R_i(x), M(x)) > \tau_s$
   ($\tau_s = \tau_t$, Équation 2), en prenant le max sur $k = 3$ réponses échantillonnées.
4. Décision : "M a utilisé D" si #positifs > #négatifs (Algorithme 1, lignes 25 à 29).

Sortie : **binaire** (vote majoritaire), pas de p-value ni de test statistique.
Accès requis : texte généré seulement pour $M$ ; poids de modèles open-weights pour construire et
fine-tuner les références ; pas de jeu de validation IID.

## 4. Setup

- Datasets victimes (instruction tuning) : databricks-dolly-15k (15 011), alpaca (52 002), SlimOrca
  (517 982), OpenHermes-2.5 (1 001 551), sous-échantillonnés à 50 000 max (Table III, Section VI-A).
- Modèles suspects : par dataset, 10 membres Hugging Face (listés dans la carte du dataset), 20
  non-membres HF, 10 membres locaux fine-tunés (Table VI, Table X).
- Non-IID : non-membres entraînés sur d'autres données. IID : $D$ coupé en $D_x$ / $D_y$ (Jaccard > 0,8
  retiré), non-membres fine-tunés sur $D_y$ (Section VI-A).
- Baselines : DPDLLM et MIAVLM adaptés à la décision par majorité (Section VI-A) ; DIA de Maini avec un
  jeu IID fourni (Table VII).

## 5. Résultats clés

| Setting | Méthode | Résultat | Source |
|---|---|---|---|
| Non-IID, 4 datasets | Ours | 100 % rappel, précision, F1 partout | Table IV |
| Non-IID | DPDLLM | F1 71,8 / 42,1 / 55,3 / 43,9 % | Table IV |
| IID, non-membres archi. différentes | Ours | 20/20, 20/20, 18/20, 17/20 | Table V |
| IID | DPDLLM | 15/20, 10/20, 13/20, 16/20 | Table V |
| Non-IID, Databricks | DIA (Maini) avec jeu IID | 100 % (identique) | Table VII |
| Sans sélection des tainted | Ours | rappel 0 % (tout classé non-membre) | Table XI |
| Seuil $\tau$ = 0,1 / 0,2 / 0,3 | Ours, Databricks | F1 48,3 / 74,3 / 100 % | Table IX |
| Entraînement sur 50 % de $D$ | Ours | jusqu'à 3/10 membres manqués | Section VI-D4 |
| Extension texte (C4) | Ours | 5/5 membres, 5/5 non-membres | Table XV |
| Coût | Ours | offline 4 à 18 h (A100), online 0,25 h | Table XVI |

Nombre de tainted : 151 à 869 par catégorie de dolly après fine-tuning de GPT-3.5-Turbo, contre 54 à 263
"faux" tainted avant (Tables I et II). Avec 7 architectures x 2 modèles, souvent moins de 50 tainted
(Section VI-C2).

## 6. Limites et biais

- Détecte le **fine-tuning** sur des paires instruction/réponse, 3 époques ; rien sur le pré-entraînement
  à une passe sur des milliers de milliards de tokens (cas de CodeTrace).
- Pas de test statistique ni de contrôle du taux de faux positifs ; décision par majorité, petits
  effectifs de modèles (20 à 40 par dataset), pas d'intervalles de confiance.
- Les références non membres doivent être sûres de ne pas avoir vu $D$ : "modèles publiés avant $D$"
  (Section V-B), donc dépendance temporelle implicite.
- Coût élevé : fine-tuning de 5 à 14 modèles par dataset.
- Oubli : datasets anciens d'un fine-tuning séquentiel non détectés (Table XIII).
- Hyperparamètres ($\tau$) très sensibles (Table IX), choisis sur les mêmes données que l'évaluation.
- Biais temporel : non étudié directement ; le setting IID réduit ce risque côté non-membres.

## 7. Réutilisable pour CodeTrace

- L'idée "comparer le comportement du suspect à des modèles de référence entraînés / non entraînés sur
  $D$" est applicable aux API fermées (texte seul), mais pour du pré-entraînement il faudrait
  pré-entraîner ou fine-tuner les références sur le code cible.
- Similarité sémantique de sorties : pour le code, remplacer BERTScore par CodeBLEU, similarité d'AST ou
  correspondance exacte de complétion.
- Leçon : sans filtrage des échantillons informatifs, le signal agrégé est noyé (Table XI).

## 8. Idées d'expériences

1. Version "complétion de code" en boîte noire : donner un préfixe de fonction, comparer la complétion
   de GPT-5 / Gemini au suffixe réel, et filtrer les fonctions où un modèle fine-tuné sur le dépôt
   change fortement la complétion.
2. Remplacer le vote majoritaire par un test binomial ou de permutation pour obtenir une p-value.
3. Vérifier si l'approche détecte un fine-tuning sur un dépôt GitHub (contrôle positif local avec un
   petit modèle de code).
