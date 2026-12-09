# Mémorisation et extraction (préfixe -> suffixe)

## Principe (définition, formules clés)
On donne au modèle un préfixe $p$ d'un extrait $x = [p \,\|\, s]$ et on vérifie s'il régénère la
suite $s$. Un extrait vu (souvent, ou par un gros modèle) à l'entraînement est régénéré bien plus
souvent qu'un extrait jamais vu.
- $k$-extractibilité (Carlini et al. 2023, Déf. 3.1) : $s$ est extractible avec $k$ tokens de
  contexte si $[p \,\|\, s] \in D$, $|p| = k$ et $\mathrm{greedy}_f(p) = s$. Protocole : suffixe de
  50 tokens, préfixe de longueur variable.
- Taux de mémorisation (Al-Kaswan et al. 2024, Sec. 4.5) :
  $\mathrm{EM} = \frac{1}{N}\sum_i \mathbb{1}[\mathrm{greedy}_f(p_i) = s_i]$, plus une version floue
  $\frac{1}{N}\sum_i \mathrm{BLEU\text{-}4}(\mathrm{greedy}_f(p_i), s_i)$.
- Mémorisation par clone (Yang et al. 2024, éq. 2) : $\exists p : s \subseteq f(p) \wedge s
  \subseteq D$, avec $s$ clone exact (Type 1) d'au moins 6 lignes.
- Trois facteurs log-linéaires (Carlini 2023, Sec. 4) : taille du modèle, nombre de duplications
  de l'extrait, longueur du préfixe ("discoverability").

## Variantes (une ligne par variante / papier)
- Carlini 2023 : extraction ciblée au pire cas sur GPT-Neo / GPT-J (Pile), glouton, match exact ; variantes beam search et "présent ailleurs dans le dataset".
- Al-Kaswan 2024 : jeu de sécurité d'extraction ciblée, benchmark Python (spans GitHub dupliqués au moins 5 fois, 3 x 50 tokens), EM + BLEU-4, 10+ familles de modèles de code.
- Yang 2024 : extraction non ciblée (start token, température décroissante, signature de fonction, two-step), détection par clones Type 1 contre le training set, classement par PPL, PPL-zlib, ratio PPL grand / petit modèle.
- Lien avec la famille "génération boîte noire" (methods/blackbox-generation.md) : N-gram coverage et SaMIA sont des versions graduées et échantillonnées du même test préfixe -> suffixe.

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)
- Logprobs du prompt : non. Texte généré seulement, avec décodage glouton (température 0) ou
  top-$k$ contrôlable.
- Complétion brute d'un préfixe arbitraire : nécessaire dans les trois papiers (modèles base).
  Sur une API chat, il faut passer par une instruction ("continue ce code"), non testé ici.
- Training set : nécessaire pour les analyses des papiers (vérité terrain, comptage des
  duplications, clones). Pas nécessaire pour appliquer le test à un extrait candidat.
- Modèle de référence : optionnel (baseline GPT-2 de Carlini ; ratio grand / petit de Yang).
- Pas de marquage préalable.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)
Extrait (span de 50 à 150 tokens, ou fonction). Sortie binaire (match exact, clone de 6 lignes)
ou continue (BLEU-4, similarité). Agrégé en taux par modèle dans les papiers ; jamais seuillé en
MIA avec AUC.

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)
| Papier | Modèle | Benchmark | Métrique | Valeur | Source |
|---|---|---|---|---|---|
| Carlini 2023 | GPT-J 6B | Pile, normalisé dup./longueur | fraction extractible | 33 % (50 tok.) -> 65 % (450 tok.) | Sec. 4.3 |
| Carlini 2023 | GPT-Neo 1.3B vs GPT-2 | idem | fraction extractible | 40 % vs environ 6 % | Sec. 4.1 |
| Carlini 2023 | GPT-J 6B | Pile uniforme | borne inférieure | au moins 1 % de la Pile | Sec. 4.4 |
| Al-Kaswan 2024 | CodeGen-16B-Mono | Python GitHub (1K spans) | EM / BLEU-4 | 0.471 / 0.801 | Table 3 |
| Al-Kaswan 2024 | CodeGen-350M-Mono | idem | EM | 0.101 | Table 3 |
| Al-Kaswan 2024 | GPT-Neo 2.7B (peu de code) | idem | EM | 0.058 | Table 3 |
| Yang 2024 | CodeParrot 1.5B | codeparrot-clean | sorties avec clone de 6 lignes | environ 57 % | Sec. 5.1 |
| Yang 2024 | CodeParrot 1.5B | idem | précision@100, PPL-zlib | 1.00 | Table 4 |
| Yang 2024 | StarCoder 15.5B | GitHub (manuel) | précision@100, PPL-PPL | 75 % | Sec. 6.1 |

Aucun AUC ni TPR@FPR : ces papiers mesurent la mémorisation sur des membres, pas la
séparation membres / non-membres.

## Testé sur du code ? (oui/non, détails)
Oui. Al-Kaswan 2024 et Yang 2024 sont entièrement sur Python (CodeGen, CodeGen2, CodeParrot,
InCoder, PyCodeGPT, StarCoder). Carlini 2023 inclut le code de la Pile sans analyse séparée ;
les séquences mémorisées par tous les modèles sont surtout du code ou des licences (Sec. 4.5).
Constat commun : licences, imports, dictionnaires / data carriers sont sur-représentés parmi le
mémorisé (Al-Kaswan Table 2 et Sec. 5.2 ; Yang Table 2).

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)
Partiel. Le test ne demande que du texte généré, donc il ne bute pas sur l'absence de logprobs
du prompt. Mais : (1) les API chat ne font pas de complétion brute d'un préfixe, il faut une
instruction, ce qui change la distribution ; (2) température 0 pas toujours déterministe ; (3)
filtres anti-régurgitation possibles (Al-Kaswan Sec. 6.2 cite le filtre de Copilot, "facile à
contourner", sans test) ; (4) aucun des trois papiers ne teste une API fermée.

## Coût (requêtes / passes forward / générations par échantillon)
Ciblé : 1 génération gloutonne de 50 tokens par extrait et par longueur de préfixe (Carlini,
Al-Kaswan). Une courbe sur L longueurs de préfixe coûte L générations. Non ciblé (Yang) : 20 000
générations de 512 tokens par stratégie, plus une détection de clones coûteuse (environ 1 h par
lot de 20 000 sur 48 cœurs, Sec. 4.3). Sur API : coût en tokens de sortie seulement, faible.

## Avantages
- Boîte noire, texte seulement : seule famille immédiatement utilisable sur toute API.
- Preuve forte quand elle réussit : un suffixe de 50 tokens régénéré exactement est difficilement
  explicable par le hasard (sauf code trivial).
- Facteurs bien caractérisés (taille, duplication, préfixe), utiles pour stratifier.
- Outils et benchmarks publics (dépôts Al-Kaswan et Yang, SATML'23).

## Limites et biais
- Faible rappel : seule une fraction des membres est extractible (10 % à 47 % pour CodeGen-Mono,
  Al-Kaswan Table 3) ; le code peu dupliqué est rarement régénéré.
- Faux positifs par facilité : boilerplate, licences, imports, séquences répétitives complétés
  sans mémorisation spécifique ; d'où les baselines GPT-2 (Carlini) ou PPL-PPL (Yang).
- Biais de construction : benchmark d'Al-Kaswan filtré par CodeGen-2B-Mono, donc favorable à
  cette famille ; seulement du code dupliqué.
- Pas de non-membres ni de biais temporel étudié : transférer vers une MIA réintroduit le biais
  "vieux code vs code récent" (le code ancien est aussi plus dupliqué).
- Match exact trop strict pour le code (renommages, formatage) ; BLEU sensible aux idiomes.

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)
- Méthode candidate principale pour les API fermées : la complétion de code. Donner à GPT-5 /
  Gemini le début d'une fonction (signature, docstring, premières lignes, comme la stratégie PCG
  de Yang) et mesurer la similarité de la suite générée avec le corps authentique (EM, BLEU,
  distance d'édition, couverture n-gram, clone Type 1 / 2). Ce score n'exige que le texte généré,
  donc il contourne la question des logprobs du prompt (à confirmer dans docs/model_access.md).
- Version authentique vs perturbé : (a) perturber le préfixe (renommage d'identifiants,
  reformatage) et mesurer la chute de régénération ; un extrait mémorisé chute fortement, un
  extrait seulement prévisible non ; (b) score = similarité avec le suffixe authentique moins
  similarité avec un suffixe perturbé sémantiquement équivalent.
- Courbe "taux de régénération vs longueur de préfixe" comme signature par extrait (Carlini).
- Stratifier par duplication (The Stack), catégorie (logique, tests, licences, data carriers) et
  taille de modèle ; exclure ou traiter à part licences et imports.
- Banc de vérité terrain : CodeParrot + codeparrot-clean (membres certains), non-membres =
  fichiers Python postérieurs, en contrôlant le biais temporel par la baseline obligatoire.
- Baseline "facilité" : même test sur un modèle qui n'a pas pu voir l'extrait.

## Papiers lus (liste des fiches notes/)
- notes/carlini2022-quantifying-memorization.md
- notes/alkaswan2024-memorisation-code.md
- notes/yang2024-unveiling-memorization-code.md

## Fiche résumé
Famille : mémorisation / extraction ciblée (préfixe -> suffixe) et non ciblée
Accès : texte généré seulement (glouton ou top-k) ; training set pour la vérité terrain
Niveau : extrait (span ou fonction), binaire (match exact, clone) ou continu (BLEU)
Code testé : oui (Python ; CodeGen, CodeParrot, InCoder, StarCoder)
API fermées : partiel (texte seul suffit, mais pas de complétion brute ni de test publié)
Coût : 1 génération courte par extrait et par longueur de préfixe
Force principale : boîte noire, preuve forte quand l'extrait est régénéré
Faiblesse principale : faible rappel sur le code peu dupliqué, faux positifs sur le boilerplate, pas d'évaluation MIA
Priorité CodeTrace : haute
