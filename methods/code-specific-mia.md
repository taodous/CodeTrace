# MIA spécifiques au code (scores syntax-aware, shadow models, benchmarks)

## Principe (définition, formules clés)
Adapter les MIA textuelles aux propriétés du code : grammaire stricte, identifiants libres, clones.
Trois familles rencontrées :
- Score syntax-aware (SynPrune, Li 2026, Eq. 5) : retirer du score les tokens imposés par la
  grammaire (47 conventions Python, validées par l'AST), puis moyenner la log-vraisemblance sur les
  tokens restants $X_1$ : $\mathrm{SPP}(x) = -\frac{1}{|X_1|}\sum_{i\in X_1}\log p(x_i)$ (signe
  reconstruit, voir fiche).
- Shadow models + classifieur (CodeMI, Wan 2024, Sect. 4) : rang du token vrai à chaque position
  $R(c)=\{r(c_{t+1}\mid c_{\le t})\}_t$, histogramme, MLP entraîné sur des modèles shadow dont on
  connaît les membres.
- Benchmark / protocole (CodeSnitch, Li 2025) : évaluation de 9 méthodes sur 8 CodeLLM, avec
  mutations par type de clone (T1 formatage, T2 renommage, T3 statements, Hybrid) et trois
  définitions de l'appartenance (Settings 1 à 3) ; préprocesseur RCM qui canonicalise le code
  (LLM puis règles) avant le score.

## Variantes (une ligne par variante / papier)
- SynPrune (Li 2026, AAAI) : loss moyenne sur tokens non syntaxiques ; Python ; 1 passe forward.
- CodeMI (Wan 2024) : shadow LSTM / CodeGPT entraînés sur Py150, features de rangs, MLP.
- CodeSnitch (Li 2025) : benchmark Python / Java / C++ (9600 fonctions) + RCM ; meilleure méthode
  évaluée : ReCaLL $s=\log p(x)-\log p(x\mid P)$, préfixe $P$ = 12 non-membres.
- AdvPrompt-MIA (Jiang 2025, fiche existante, voir methods/neighbours-perturbations.md) : évaluée
  dans CodeSnitch comme méthode code-spécifique.
- Maity 2026 (encadrants, fiche existante, rubriques 3 et 5 seulement) : Min-K% sur tokens d'entrée
  ($k=10$), seuil $\tau$ à mi-chemin entre $Q_{75}$ membres et $Q_{25}$ non-membres, non-membres
  *synthétiques* obtenus en transformant les membres (renommage, formatage, logique injectée,
  conversion de langage) ; testé sur réponses Stack Overflow (ProCQA), GPT-5, Gemini 2.5 Flash, etc.

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)
- SynPrune : logprobs de tous les tokens du code fourni + tokenizer du modèle (alignement AST).
- CodeMI : rang du token vrai à chaque position (top-$m$ suffit, Sect. 3.3), données auxiliaires de
  même distribution et capacité d'entraîner plusieurs shadow models. Pas de logprob numérique.
- CodeSnitch : logprobs du prompt pour toutes les méthodes sauf AdvPrompt ; Ref exige un petit
  modèle de la même famille ; RCM exige un LLM local (Qwen2.5-Coder-32B).
- Maity 2026 : logprobs des tokens d'entrée ; l'obtention via OpenRouter pour les API fermées
  n'est pas décrite (fiche, rubrique 3).
- Aucune ne demande de marquage préalable.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)
Extrait (fonction). SynPrune, méthodes CodeSnitch, Maity : score continu seuillé. CodeMI : label
binaire / probabilité d'un MLP. Aucune p-value, aucune agrégation au niveau dataset.

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)
| Papier | Modèle | Benchmark | Métrique | Source |
|---|---|---|---|---|
| Li 2026 | Pythia 2.8B / GPT-J 6B | Pile vs GitHub post-2024 (Python), 1:1 | AUROC SynPrune 61.3 / 59.7 % ; LOSS 38.4 / 43.3 % | Tab. 4 |
| Wan 2024 | LSTM (entraîné maison) | Py150 | CodeMI Acc 0.842, AUC 0.902 | Tab. 1 |
| Wan 2024 | CodeGPT fine-tuné | Py150 vs GitHub post-2023 | AUC 0.804 (shadow Transformer) | Tab. 1 |
| Wan 2024 | StarCoder 15.5B | The Stack vs GitHub post-2023 | AUC 0.590 / 0.584 | Tab. 1 |
| Li 2025 | 8 CodeLLM, moyenne | CodeSnitch Python | AUC PPL 0.612, Min-30%++ 0.595, CodeMI 0.511, ReCaLL 0.796 | Tab. I |
| Li 2025 | idem | idem | TPR@5%FPR PPL 0.106, ReCaLL 0.281, CodeMI 0.000 | Sect. V-A |
| Li 2025 | moyenne | non-membres 2024 / fin 2025 / 2026 | AUC PPL 0.578 / 0.629 / 0.738 | Tab. V |
| Maity 2026 | GPT-5 / Gemini 2.5 Flash | ProCQA vs synthétiques | AUC 0.566 / 0.654 | fiche, Tab. 2 |
| Maity 2026 | DistilGPT-2 | idem | AUC 0.713, TPR@5%FPR 17.24 % | fiche, Tab. 2 |

## Testé sur du code ? (oui/non, détails)
Oui, c'est l'objet même de la famille. Python surtout (SynPrune, CodeMI, Maity) ; Java et C++ dans
CodeSnitch (Tab. IV). Modèles : petits modèles Pile (SynPrune), CodeGen, StarCoder, StarCoder2,
CodeLlama, DeepSeekCoder jusqu'à 33B (CodeSnitch). Seul Maity 2026 touche des API fermées.

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)
- SynPrune, PPL, Min-K%, Ref, ReCaLL : non tant que l'API ne renvoie pas les logprobs du prompt.
- CodeMI : partiel. Le rang peut s'obtenir en demandant 1 token avec top_logprobs (rang <= 20
  seulement) à chaque préfixe, soit $|c|$ requêtes ; le template chat des modèles instruits
  fausse la distribution. Les shadow models ne ressemblent pas à GPT-5. Peu réaliste.
- Maity 2026 rapporte des chiffres sur GPT-5 et Gemini mais sans dire comment les logprobs
  d'entrée sont obtenus : point à clarifier avec les encadrants avant de s'en inspirer.

## Coût (requêtes / passes forward / générations par échantillon)
- SynPrune : 1 passe forward + parse AST (négligeable).
- CodeMI : $|c|$ requêtes (ou 1 passe forward avec poids), plus entraînement de 2 à 10 shadow
  models (une seule fois ; 2 suffisent, Fig. 7) ; sélection des tokens rares : ~20 requêtes.
- CodeSnitch : PPL / Min-K% 1 passe ; Ref 2 ; ReCaLL 2 (avec préfixe long) ; Neighbor $1+k$ ;
  RCM ajoute 0.782 s de génération LLM + 16.3 ms par fonction (Sect. VI).

## Avantages
- Prennent en compte la structure du code (tokens syntaxiques, clones, langages multiples).
- CodeSnitch fournit un benchmark multi-langage avec non-membres datés en trois fenêtres et une
  évaluation propre (10 seeds, IC bootstrap, TPR@5%FPR).
- La taxonomie des clones T1 à T3 donne une définition opérationnelle de "membre perturbé".
- CodeMI fonctionne avec des rangs seulement (sorties tronquées).

## Limites et biais
- Biais temporel partout : membres anciens (Pile, The Stack, CodeSearchNet) vs non-membres GitHub
  post-2023/2024. CodeSnitch le démontre (+0.16 d'AUC pour PPL en rendant les non-membres plus
  récents, Tab. V). Aucune des trois études ne teste un classifieur sans modèle.
- SynPrune : toutes ses baselines sont sous 50 % d'AUC, donc "LOSS inversé" ferait aussi bien ;
  membres 14 LOC vs non-membres 25 LOC (Tab. 2). Gain non démontré à nos yeux.
- CodeMI : quasi aléatoire sur LLM de code (AUC 0.511 en moyenne dans CodeSnitch, TPR 0) ; shadow
  entraînés sur la même source que les membres des cibles.
- ReCaLL : préfixes de la même distribution que les non-membres de test ; fort recouvrement n-gram
  (Fig. 6), donc signal possiblement temporel.
- Maity 2026 : non-membres synthétiques dérivés des membres (fiche, rubrique 3) : l'AUC mesure
  aussi "code transformé vs code naturel".
- Pas de TPR@1%FPR rapporté ; peu de modèles > 15B ; aucune API fermée sauf Maity.

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)
- Benchmarks réutilisables : CodeSnitch (Python/Java/C++, non-membres 2024, fin 2025, 2026 ;
  https://sites.google.com/view/codellms-tdd) ; GitHub-Python post-2023 de CodeMI
  (https://github.com/CGCL-codes/naturalcc/tree/main/examples/code-membership-inference) ;
  benchmark SynPrune (https://anonymous.4open.science/r/SYNPRUNE-FED7/, lien anonyme).
- Utiliser les trois fenêtres de CodeSnitch comme test de biais temporel obligatoire : notre score
  ne doit pas varier quand on change seulement la date des non-membres.
- Reprendre les mutations T1 / T2a / T2b / T3(sim) / Hybrid comme jeu de perturbations, avec le
  niveau de similarité comme paramètre continu ; nos voisins = mutations appliquées à l'extrait testé.
- Score principal : $\Delta(x) = \text{score}(x) - \frac1k\sum_i \text{score}(\mathrm{MT}(x)_i)$,
  calculé aussi avec un masque syntaxique façon SynPrune (tokens identifiants / littéraux seulement).
  Le delta sur le même extrait devrait annuler une partie de l'effet temporel, comme Ref et
  Neighbor dans Tab. V : à tester explicitement.
- Pour les API fermées : feature "rang / présence dans le top-$k$" façon CodeMI comme version
  dégradée, en mesurant la perte d'AUC sur un modèle ouvert.
- Reproduire SynPrune avec LOSS inversé et un classifieur de longueur avant de l'adopter.

## Papiers lus (liste des fiches notes/)
- notes/li2026-synprune.md (nouvelle)
- notes/wan2024-code-completion-mia.md (nouvelle)
- notes/li2025-ai-coders-snitches.md (nouvelle)
- notes/maity2026-code-provenance.md (existante, rubriques 3 et 5 seulement)

## Fiche résumé
Famille : MIA spécifiques au code (score syntax-aware, shadow models, benchmark de clones)
Accès : logprobs du prompt (SynPrune, CodeSnitch) ; rangs + shadow models (CodeMI)
Niveau : extrait (fonction), score continu ou label binaire
Code testé : oui (Python, Java, C++ ; jusqu'à DeepSeekCoder 33B ; API fermées chez Maity seulement)
API fermées : non pour les scores logprob ; partiel et coûteux pour CodeMI
Coût : 1 à 2 passes forward (SynPrune, PPL, ReCaLL) ; $|c|$ requêtes + shadow models (CodeMI)
Force principale : benchmark CodeSnitch multi-langage, daté, avec mutations par type de clone
Faiblesse principale : signaux confondus avec le biais temporel ; gains SynPrune / CodeMI non convaincants
Priorité CodeTrace : haute (benchmark et mutations CodeSnitch) ; basse (CodeMI) ; moyenne (masque SynPrune)
