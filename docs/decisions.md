# Décisions

Une entrée par décision : date, décision, justification, alternatives écartées. Les décisions de
positionnement sont toujours discutées avec l'étudiant avant d'être consignées ; celles qui
s'écartent du sujet doivent aussi être présentées aux encadrants.

## 2026-12-27 : fin de la phase de recherche bibliographique, nettoyage du repo

**Décision.** Le repo ne garde que ce qui sert l'implémentation : 15 papiers fondamentaux (fiches
dans `etat-de-l-art/fiches/`), la dernière version de l'état de l'art
(`etat-de-l-art/etat-de-l-art.md`), la solution détaillée (`docs/solution.md`), l'accès aux modèles
(`docs/model_access.md`), ce fichier, la template LaTeX ECE et le squelette de code. Supprimés : les
22 autres fiches, `methods/`, les rapports V1 et V2, le skill de génération du rapport, les outils de
lecture d'articles (sous-agent, commande, plugin), les scripts de téléchargement des papiers et de
test des API, `todo.md`, le journal. Tout reste dans l'historique git.

**Justification.** Repo et périmètre de recherche jugés trop vastes ; la phase de recherche est finie.

## 2026-12-27 : quinze papiers retenus

Carlini 2021, Shi 2024, Zhang 2025 (Min-K%++), Mattern 2023, Fu 2024 (SPV-MIA), Koohestani 2026,
Jiang 2025, Yang 2026, Maity 2026, Li 2025 (CodeSnitch), Duan 2024, Das 2024, Zhang 2025 (les MIA ne
prouvent pas), Maini 2024, Hallinan 2025. Ils couvrent les scores de base, la comparaison
authentique / perturbé et sa calibration, le code, l'évaluation sans biais, et deux extensions
(niveau dépôt, boîte noire).

**Écartés** : marquage préalable (ne s'applique pas au code déjà publié), contamination des bancs
d'essai, audit d'API, surveys.
**Alternative écartée** : un noyau de 10 papiers, qui ne couvrait plus le niveau dépôt ni la boîte
noire.

## 2026-12-27 : ce qu'on implémente

**Décision.** Un score corrigé : écart de perte entre une fonction et ses versions perturbées, moins
l'écart attendu pour un code jamais vu (détail dans `docs/solution.md`).

**Justification.** Un modèle préfère le code naturel à sa version perturbée même sans l'avoir vu ;
l'écart brut mélange appartenance et naturalité. En texte, le gain des méthodes par voisinage vient
de la calibration (SPV-MIA, ablation Tab. 7), jamais évaluée proprement sur du code pré-entraîné.

**Alternatives écartées.** Banc d'essai des scores existants sans nouveau score (apport plus faible).
Méthode boîte noire pour les API d'abord (coûteuse, labels invérifiables).

## 2026-12-27 : rôle des modèles du sujet

**Décision.** Résultat principal sur des modèles ouverts aux données connues (Pythia). GPT-5,
Gemini 2.5 Flash, Mistral 24B, LLaMA 3.3 70B et DeepSeek deviennent un test final, si un signal
existe et selon le budget, sans AUC d'appartenance.

**Justification.** Leurs données d'entraînement sont inconnues : on ne peut pas y vérifier qu'une
détection est juste. **Écart avec le sujet : à présenter aux encadrants.**

**Alternatives écartées.** Les exclure (trop loin du sujet) ; les mettre au centre (labels supposés,
budget, scores à logprobs impossibles sur GPT-5 et Gemini).

## 2026-12-27 : labels

**Décision.** Deux niveaux : (A) poursuite de l'entraînement de Pythia sur des dépôts tirés au sort,
avec 1, 4 ou 16 répétitions ; (B) Pythia sur la partie GitHub de la Pile, train contre validation et
test.

**Justification.** A donne des labels exacts et règle le degré d'exposition ; B est un vrai
pré-entraînement sans biais de date.
**Alternatives écartées.** B seul (signal probablement très faible, pas de réglage de l'exposition) ;
A seul (difficile à généraliser).

## 2026-12-27 : correction de l'écart

**Décision.** Régression apprise sur des non-membres connus, qui prédit l'écart à partir de la
longueur, de la perte et de l'amplitude de la perturbation. Le modèle de référence sert seulement de
borne haute au niveau A.

**Justification.** Utilisable partout, y compris au test final ; hors laboratoire, on ne sait pas
trouver un modèle sûr de ne pas avoir vu le code.
**Alternatives écartées.** Modèle de référence seul ; les deux à égalité (deux fois plus
d'évaluation).

## 2026-12-27 : périmètre

**Décision.** Python seulement ; décision par fonction puis par dépôt avec un test statistique.

**Justification.** Le signal par fonction risque d'être nul ; l'agrégation par dépôt donne un repli.
**Alternatives écartées.** Fonction seule (aucun repli) ; Python et Java (double les perturbations).

## 2026-11-15 : phase 1 restreinte aux modèles gratuits

**Décision.** La phase 1 (todo P1 à P4) n'utilise que des accès gratuits : modèles open-weights
exécutés en local avec transformers. Les tests réels des API payantes (script
`scripts/check_logprobs.py`, supprimé le 2026-12-27, retrouvable dans l'historique git) sont reportés à P11, sous réserve d'un budget.

**Justification.**
- Toutes les API visées demandent un paiement ou un abonnement pour la moindre requête (constat de
  l'utilisateur à la création des comptes : OpenRouter, Mistral...).
- La voie gratuite d'OpenRouter ne sert pas : sur 467 modèles du catalogue public, 14 sont `:free`
  (relevé du 2026-11-15, `GET /api/v1/models`). Aucun n'est un modèle du sujet, seuls 3 annoncent
  `logprobs`, et OpenRouter ne donne de toute façon jamais les logprobs du prompt
  (`docs/model_access.md`, [D11]).
- En local, on a les logprobs de chaque token d'entrée, ce qu'exigent loss, zlib, Min-K% et Min-K%++.
- Avec un modèle dont le corpus d'entraînement est public, le label membre est documentable, ce que
  les API fermées ne permettent pas.

**Contrainte matérielle relevée** (nvidia-smi, 2026-11-15) : NVIDIA GeForce RTX 2050, 4 Go de VRAM ;
16 Go de RAM. Cela limite le local à environ 1 à 3B paramètres. Mistral Small 24B, LLaMA 3.3 70B et
DeepSeek-V3 (open-weights, donc gratuits) ne tournent pas sur cette machine.

**Alternatives écartées pour l'instant.**
- Payer les API : pas de budget à ce jour (question posée aux encadrants, todo R1).
- Modèles `:free` d'OpenRouter : pas de logprobs du prompt, pas de corpus d'entraînement connu.
- GPU gratuits en ligne (Colab, Kaggle) pour les modèles 7B à 24B : à évaluer en P1c, pas écartés.
