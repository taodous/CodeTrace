# Tableau comparatif des méthodes de détection des données d'entraînement

Rédigé le 2026-11-23 à partir des 12 mini-rapports de ce dossier, eux-mêmes tirés des fiches de
`notes/`. Chaque chiffre renvoie à la fiche du papier (colonne Source). Plusieurs tableaux
de papiers étaient mal alignés à l'extraction pdftotext : les chiffres signalés « à revérifier »
dans les fiches doivent être contrôlés sur le PDF avant d'entrer dans le rapport.

Légende accès : **LP-prompt** = logprobs des tokens du texte fourni ; **LP-dist** = distribution
complète sur le vocabulaire ; **Texte** = texte généré seulement ; **Poids** = accès aux poids
(fine-tuning) ; **Marquage** = marquage des données avant collecte ; **Réf. NM** = échantillon
non-membre de même distribution.

## 1. Vue d'ensemble par famille

| # | Famille (rapport) | Accès requis | Niveau | Testé sur code | API fermées (GPT-5, Gemini) | Coût / extrait | Priorité CodeTrace |
|---|---|---|---|---|---|---|---|
| 1 | Scores directs sur logprobs ([logprob-scores](logprob-scores.md)) | LP-prompt (LP-dist pour Min-K%++) | extrait | partiel (MIMIR GitHub) | partiel : seulement en scorant une complétion générée | 1 passe | haute (baselines) |
| 2 | Calibration par référence non-membre ([calibration-reference](calibration-reference.md)) | LP-prompt ; + Poids pour FSD | extrait | partiel (Pile GitHub) | partiel (DC-PDD si LP-prompt) | 1 à 2 passes ; + LoRA (FSD) | moyenne (ReCaLL haute) |
| 3 | Voisins / perturbations ([neighbours-perturbations](neighbours-perturbations.md)) | LP-prompt, ou Texte + labels (AdvPrompt) | extrait | oui (Java, Python) | partiel (variante stabilité des complétions) | 1 + n passes (n = 11 à 100) | **haute (cœur du projet)** |
| 4 | Boîte noire par génération ([blackbox-generation](blackbox-generation.md)) | Texte (+ substitut open-weights pour PETAL) | extrait | partiel (PETAL sur MIMIR GitHub) | **oui** (N-gram, SaMIA) | 10 à 100 générations | haute |
| 5 | Boîte noire par interrogation ([blackbox-prompting](blackbox-prompting.md)) | Texte (+ paraphraseur / juge) | document, partition, extrait (CDD) | CDD seulement (HumanEval) | **oui** (ChatGPT, GPT-4, Claude testés) | 24 requêtes (DE-COP), 51 générations (CDD) | haute |
| 6 | Dataset inference ([dataset-inference](dataset-inference.md)) | LP-prompt + Réf. NM ; ou Texte + références fine-tunées (Zhou) | dataset / dépôt | partiel (Pile GitHub) | partiel (Zhou, conçu pour le fine-tuning) | 100 à 1000 extraits par ensemble | haute (décision par dépôt) |
| 7 | Watermarking, canaris, traps ([watermarking-canaries](watermarking-canaries.md)) | Marquage + LP-prompt ou Texte | séquence, dépôt, dataset | oui (CodeMark, RepoMark) | partiel (CodeMark) | faible à la détection, marquage en amont | moyenne (haute comme banc de validation) |
| 8 | Tests à FPR garanti ([statistical-tests](statistical-tests.md)) | LP-prompt (échangeabilité, canaris) ; Texte (extraction) | dataset, canari, extrait | non | partiel (extraction seulement) | (m+1) passes du dataset, m = 25 à 250 | haute pour le cadrage des conclusions |
| 9 | Mémorisation / extraction ([memorisation-extraction](memorisation-extraction.md)) | Texte (préfixe puis suite générée) | extrait (span, fonction) | oui (Python : CodeGen, CodeParrot, StarCoder) | partiel (texte seul suffit, jamais testé sur API) | 1 génération par extrait et longueur de préfixe | haute (voie API) |
| 10 | MIA spécifiques au code ([code-specific-mia](code-specific-mia.md)) | LP-prompt ; rangs + shadow models (CodeMI) | fonction | oui (Python, Java, C++) | non (scores logprob), partiel (CodeMI) | 1 à 2 passes ; shadow models | haute (benchmark CodeSnitch) |
| 11 | Baselines aveugles ([blind-baselines-evaluation](blind-baselines-evaluation.md)) | **aucun accès au modèle** | audit du jeu | partiel (Pile/MIMIR GitHub) | oui (ne touche pas au modèle) | zéro requête | **haute (obligatoire)** |
| 12 | Audit d'API ([api-audit](api-audit.md)) | Texte (MMD) ; top-k logprobs de complétion | endpoint | partiel (prompts HumanEval) | partiel | ~250 générations / audit | moyenne (haute pour la reproductibilité) |

## 2. Détail par technique

| Technique | Famille | Papier (fiche) | Principe | Accès | Avantage | Limite | Chiffre clé (source) |
|---|---|---|---|---|---|---|---|
| Loss / perplexité | 1 | carlini2021, shi2024 | membres = perte plus faible | LP-prompt | 1 passe, baseline universelle | confond mémorisation et texte facile | MIMIR GitHub, Pythia-12B : AUROC 74,0 (zhang2025-min-k-plus-plus, Tab. 2) |
| zlib | 1 | carlini2021 | perte / entropie zlib | LP-prompt | corrige la compressibilité | gain faible hors GPT-2 | MIMIR GitHub : AUROC 74,8 (zhang2025-min-k-plus-plus, Tab. 2) |
| Min-K% | 1 | shi2024 | moyenne des k % tokens les moins probables | LP-prompt | robuste aux tokens triviaux | gains surtout sur WikiMIA (biais temporel) | WikiMIA moy. AUC 0,72 vs 0,67 Loss (shi2024, Tab. 1) |
| Min-K%++ | 1 | zhang2025-min-k-plus-plus | Min-K% normalisé par la distribution du token | LP-dist | meilleur sur WikiMIA | demande la distribution complète ; nul sur code | MIMIR GitHub : 74,2, aucun gain (Tab. 2) |
| ReCaLL | 2 | xie2024-recall | ratio LL(x \| préfixe NM) / LL(x) | LP-prompt, Réf. NM | simple, meilleur sur CodeSnitch | battu par un classifieur aveugle sur WikiMIA | CodeSnitch AUC 0,796 (li2025-ai-coders-snitches, Tab. I) ; WikiMIA 95,2 vs aveugle 98,7 (xie2024, Tab. 8) |
| DC-PDD | 2 | zhang2024-dcpdd | probas pondérées par la rareté dans un corpus | LP-prompt + corpus | 1 passe, pas de modèle de référence | jamais testé sur code ; sensible au renommage | BookMIA GPT-3 : 0,725 vs 0,639 Min-K% (Tab. 2) |
| FSD | 2 | zhang2025-fsd | baisse du score après LoRA sur NM | Poids | fort gain sur WikiMIA | poids requis ; faible sur code | Pile GitHub : 0,548 vs 0,509 (Tab. 15) |
| Neighbourhood | 3 | mattern2023 | perte de x vs perte de voisins (substitution MLM) | LP-prompt | calibration sans modèle de référence | voisins textuels, pas code | AG News AUC 0,79 vs 0,64 Loss (Tab. 2) |
| PAC / AST-PAC | 3 | koohestani2026-ast-pac | voisins par échange de nœuds AST de même type | LP-prompt | perturbations syntaxiquement valides | AUC basses en pré-entraînement ; petits fichiers trop peu modifiés | ROC-AUC 0,57 à 0,70 (Tab. 1, à revérifier) |
| AdvPrompt-MIA | 3 | jiang2025-advprompt-mia-code | stabilité des complétions sur 11 prompts perturbés + classifieur | Texte + labels membres | compatible API | validé en fine-tuning seulement ; exige des membres connus | Code Llama 7B FT, HumanEval AUC 0,97 (Tab. I) |
| Transformations équivalentes | 3 | yang2025-equivalent-transformations-mia | effet de 23 transformations sur la détection | LP-prompt | catalogue de perturbations de code | étude d'évasion, pas une MIA | renommage : AUC LOSS 95,36 → 85,17 (Tab. 2) |
| N-gram Coverage | 4 | hallinan2025-ngram-coverage | recouvrement n-gram entre suite et générations | Texte | aucun logprob | ~0,54 sur splits IID | BookMIA GPT-3.5 : 0,91 (Tab. 2) ; Pile 0,54 (Tab. 4) |
| SaMIA | 4 | kaneko2024-samia | ROUGE entre suite et échantillons | Texte | aucun logprob | évalué sur WikiMIA seulement | OPT-6.7B WikiMIA 0,71 (Tab. 1) |
| PETAL | 4 | he2025-petal | logprob approximée par similarité sémantique (label-only) | Texte + substitut | réutilise Min-K% sans logprobs | complétion brute requise, n requêtes | MIMIR GitHub 0,87 vs 0,88 PPL ; Gemini-1.5-Flash 0,61 (Tab. 4, 14) |
| DE-COP | 5 | duarte2024-de-cop | QCM : retrouver l'original parmi des paraphrases | Texte | transposable en QCM « original vs perturbés » | niveau document, biais temporel | moy. AUC 0,921 vs 0,840 Min-K% (Tab. 2) |
| Time Travel | 5 | golchin2024-time-travel | complétion guidée par le nom du dataset | Texte | simple, API | 28 décisions humaines seulement | accord 14/14 GPT-4 (Tab. 3) |
| CDD | 5 | dong2024-cdd | concentration des sorties échantillonnées | Texte | testé sur code | contamination simulée par LoRA | DETCON code AUC 0,761 vs 0,565 Min-K% (Tab. 3) |
| Dataset inference | 6 | maini2024-dataset-inference | agrégation de MIA + t-test vs Réf. NM | LP-prompt + Réf. NM | p-value ; marche avec signaux faibles | sans Réf. NM IID, détecte le décalage de distribution | ~100 à 1000 extraits suffisent (Sect. 5.4) |
| Agrégation par collection | 6 | puerto2025-scaling-up-mia | MIA agrégée du paragraphe à la collection | LP-prompt | montre l'effet d'échelle | inutile si AUC par paragraphe ≤ ~0,51 | ArXiv 500 docs : 0,943 (Tab. 2) |
| Blackbox DI | 6 | zhou2025-blackbox-dataset-inference | comparaison des sorties à des références fine-tunées | Texte + références | sans logprobs | 5 à 14 modèles de référence ; fine-tuning | F1 100 % non-IID (Tab. IV) |
| Copyright traps | 7 | meeus2024-copyright-traps | séquences pièges répétées dans le document | Marquage + LP-prompt | vérité terrain causale | exige beaucoup de répétitions | 100 tokens x 1000 : AUC 0,748 (Tab. 2) |
| CodeMark | 7 | sun2023-codemark | transformations sémantiquement neutres comme watermark | Marquage + Texte | compatible API | dilution, purification | p-value ≤ 2,1e-3 (Tab. 2) |
| RepoMark | 7 | qu2025-repomark | marquage contrastif + test de rang par dépôt | Marquage + LP-prompt | FDR garanti | non rétroactif | DSR 92,44 % à FDR 5 % vs 18,68 % MIA (Tab. 1) |
| Échangeabilité | 8 | oren2023-proving-contamination | log-vraisemblance de l'ordre canonique vs ordres mélangés | LP-prompt | p-value exacte, sans biais temporel | dataset entier, ordre vu verbatim | détection à partir d'environ 4 duplications (Fig. 2) |
| Critique « MIA ≠ preuve » | 8 | zhang2025-mia-cannot-prove | le FPR d'une MIA n'est pas bornable sur modèle de production | n/a | cadre la formulation des conclusions | papier de position | 3 voies fondées : canaris, watermark, extraction (Lemme 1) |
| Mémorisation extractible | 9 | carlini2022-quantifying-memorization | suite régénérée mot pour mot à partir du préfixe | Texte | preuve forte, très peu de faux positifs | faible rappel ; croît avec taille, duplication, préfixe | GPT-J 6B : 33 % (50 tokens) → 65 % (450 tokens) extractibles (Sec. 4.3) |
| Mémorisation de code | 9 | alkaswan2024-memorisation-code, yang2024-unveiling-memorization-code | match exact / BLEU / clone de 6 lignes sur code Python | Texte | directement applicable au code | pas de non-membres (pas d'AUC) ; faux positifs sur boilerplate | CodeGen-Mono EM 0,10 (350M) → 0,47 (16B) (alkaswan2024, Table 3) |
| SynPrune | 10 | li2026-synprune | Min-K% en retirant les tokens imposés par la syntaxe | LP-prompt | idée adaptée au code | baselines sous 50 %, biais de longueur | AUROC 61,3 % vs LOSS 38,4 % (Tab. 4) |
| CodeMI | 10 | wan2024-code-completion-mia | classifieur sur rangs, entraîné sur modèles shadow | rangs + shadow | marche sur petits modèles | ≈ hasard sur LLM de code | CodeSnitch AUC 0,511, TPR@5%FPR 0 (li2025, Sect. V-A) |
| CodeSnitch (benchmark) | 10 | li2025-ai-coders-snitches | 9600 fonctions datées, mutations T1/T2/T3 | n/a | multi-langage, mutations par type de clone | split temporel | PPL 0,578 → 0,738 en rendant les NM plus récents (Tab. V) |
| Min-K% sur code (encadrants) | 10 | maity2026-code-provenance | Min-K% sur ProCQA vs code synthétique | LP-prompt | testé sur GPT-5 et Gemini | obtention des logprobs du prompt non décrite | GPT-5 0,566, Gemini 0,654 (Tab. 2) |
| Baselines aveugles | 11 | das2024-blind-baselines, meeus2025-sok-rushing-nowhere | classifieur sans modèle (dates, sac de mots, n-grams) | aucun | révèle le biais du jeu | borne inférieure seulement | WikiMIA TPR@5%FPR 94,7 % vs 43,2 % MIA (das2024, Tab. 1) ; MIMIR GitHub AUC 0,68 (meeus2025, §VI-A) |
| Évaluation IID | 11 | duan2024-do-mias-work | MIA sur splits train/test de la Pile | LP-prompt | mesure honnête | quasi hasard | AUC 0,51 à 0,58 (Tab. 1) ; GitHub zlib 0,690 |
| Logprob tracking | 12 | chauvin2026-logprob-tracking | permutation sur logprobs du 1er token dans le temps | top-k LP complétion | 0,14 $ / an | ne mesure pas l'appartenance | TinyChange AUC 0,915 (Tab. 1) |
| Model equality testing | 12 | gao2025-model-equality-testing | MMD entre complétions API et modèle de référence | Texte | FPR contrôlé | idem | 11 / 31 endpoints Llama rejetés (Sect. 5) |

## 3. Ce qui ressort

1. **Accès aux modèles fermés.** Les familles 1, 2, 3 (sauf AdvPrompt), 6 (sauf Zhou), 8 et 10
   demandent les logprobs des tokens du code fourni. D'après les fiches chauvin2026 et
   gao2025, ces API ne renvoient les logprobs que sur la complétion, top-k limité (5 à 20). Rien
   n'est dit sur GPT-5 ni Gemini. Pour ces modèles, il reste : génération puis recouvrement
   (famille 4), interrogation (famille 5), stabilité des complétions perturbées (AdvPrompt) et
   extraction (famille 9). La façon dont maity2026 obtient les logprobs d'entrée de GPT-5 et
   Gemini est à demander aux encadrants.
2. **Le biais temporel touche presque tous les gains.** Les écarts spectaculaires (Min-K%++,
   ReCaLL, FSD, DE-COP, N-gram) sont mesurés sur WikiMIA, BookMIA ou des splits datés. Sur des
   splits IID (MIMIR, Pile), toutes les méthodes tombent entre 0,5 et 0,6 d'AUC, et sur MIMIR
   GitHub elles sont à égalité autour de 74. La baseline aveugle (famille 11) est donc obligatoire,
   et le sous-domaine GitHub de la Pile est lui-même biaisé (AUC aveugle 0,68).
3. **Le code est surtout traité en fine-tuning.** Les AUC élevées sur code (AdvPrompt 0,97,
   transformations équivalentes 95) viennent de modèles fine-tunés sur les membres. En
   pré-entraînement, AST-PAC reste entre 0,57 et 0,70.
4. **Perturbations de code recensées** (rapport 3, CodeSnitch) : renommage d'identifiants (effet
   le plus fort), reformatage (T1), réécriture de statements (T3), échange de nœuds AST,
   code mort (branche, boucle, variable), prints de debug. Le protocole authentique vs perturbé de
   CodeTrace a deux déclinaisons directes : écart de score logprob (familles 1 et 3) et QCM
   « original parmi ses variantes » (famille 5, compatible API).
5. **Formulation des conclusions.** D'après zhang2025-mia-cannot-prove, une comparaison
   authentique vs perturbé sur du code déjà publié donne un indice, pas une preuve. Pour valider
   les MIA, il faut une vérité terrain contrôlée : modèles à données connues (Pythia / Pile,
   StarCoder / The Stack) ou fine-tuning avec canaris fait par l'équipe (familles 7 et 8).
6. **Niveau dépôt.** La dataset inference (famille 6) transforme un signal par extrait faible en
   p-value par dépôt, avec environ 100 à 1000 extraits, à condition d'avoir des non-membres de même
   distribution.

## 4. Pistes prioritaires pour CodeTrace

| Priorité | Brique | Familles |
|---|---|---|
| 1 | Baseline aveugle + jeu membres / non-membres sans biais (règles du rapport 11) | 11 |
| 2 | Scores Loss, zlib, Min-K%, Min-K%++, ReCaLL sur modèles open-weights | 1, 2 |
| 3 | Score authentique vs perturbé (renommage, reformatage, AST, code mort) | 3, 10 |
| 4 | Variantes API : QCM original vs perturbés, N-gram coverage sur complétions | 4, 5 |
| 5 | Agrégation par dépôt avec test statistique | 6 |
| 6 | Validation sur vérité terrain : canaris injectés par fine-tuning d'un petit LLM de code | 7, 8 |
