# État de l'art : détecter si un code a servi à entraîner un LLM

Version du 2026-12-27. Remplace l'état de l'art du rapport V2 (supprimé du repo, retrouvable dans
l'historique git). Fondé sur 15 papiers, chacun lu en entier et résumé dans `fiches/`. Les chiffres
viennent des tableaux des articles : ils ne sont pas comparables d'un article à l'autre (modèles,
données et définition des non-membres diffèrent). Les tableaux signalés douteux dans les fiches
(extraction pdftotext) ont été revérifiés sur le rendu des pages avant d'être cités ici.

Rappel des mesures : l'AUC vaut 0,5 pour un tirage au hasard et 1 pour un détecteur parfait. Le
TPR à 1 % de FPR est la part des membres détectés quand on accepte 1 % de fausses accusations :
c'est la mesure qui compte pour un audit.

## 1. La question et ses trois dimensions

Une attaque d'inférence d'appartenance (MIA) associe à un extrait $x$ et un modèle $M$ un score
$s(x, M)$, et déclare $x$ membre des données d'entraînement si le score dépasse un seuil. Trois
dimensions organisent la littérature :

- **L'accès au modèle.** Log-probabilités des tokens du texte fourni (« logprobs du prompt »),
  distribution complète sur le vocabulaire, texte généré seul, ou possibilité d'affiner le modèle.
  D'après la documentation consultée (`docs/model_access.md`), GPT-5 et Gemini 2.5 Flash ne
  renvoient pas les logprobs du prompt.
- **Le régime d'entraînement.** Un modèle affiné plusieurs époques sur un petit jeu mémorise
  beaucoup ; un modèle pré-entraîné voit chaque texte une fois ou peu, parmi des milliers de
  milliards de tokens. Les résultats ne se transposent pas d'un régime à l'autre.
- **La validité de l'évaluation.** Si membres et non-membres diffèrent par autre chose que
  l'appartenance (date, source, style), un bon score ne prouve rien.

## 2. Scores de base sur les log-probabilités

**Carlini et al. 2021** (USENIX Security, fiche `carlini2021`). Extraction de textes mémorisés par
GPT-2 XL (1,5 milliard de paramètres) : on génère 600 000 textes, on les classe par un score, on
vérifie les mieux classés. La perplexité seule a beaucoup de faux positifs (textes répétitifs ou
banals) : 9 mémorisés sur 100 candidats en génération top-n, contre 59 en la divisant par l'entropie
zlib du texte (Tab. 2). 604 textes mémorisés au total, dont 31 contiennent du code source. Ce n'est
pas une MIA au sens strict (pas de non-membres, textes générés par le modèle), mais l'article fixe
deux scores de base, la **perte** et le **ratio zlib**, et l'idée de **calibrer** la vraisemblance
par une référence.

**Shi et al. 2024, Min-K%** (ICLR, fiche `shi2024`). Un texte non vu contient quelques tokens très
improbables. Le score est la moyenne des log-probabilités des 20 % de tokens les moins probables.
Sur WikiMIA, l'AUC moyenne passe de 0,67 (perplexité) à 0,72 (Tab. 1). WikiMIA oppose des pages
Wikipédia d'avant 2017 à des pages d'après 2023 : une partie du signal peut venir de la date
(section 5). Sur un affinage contrôlé de LLaMA 7B, où les labels sont exacts, le gain sur la
perplexité est de 2 points (0,86 contre 0,84, Tab. 3).

**Zhang et al. 2025, Min-K%++** (ICLR, fiche `zhang2025-min-k-plus-plus`). Normalise la
log-probabilité de chaque token par la moyenne et l'écart-type de la distribution prédite à cette
position. Gros gain sur WikiMIA (78,3 contre 67,8 pour Min-K%, Tab. 1), **aucun sur le code** : sur
la partie GitHub de la Pile avec Pythia 12B, 74,2 contre 74,0 pour la perte et 74,8 pour zlib
(Tab. 2). Exige la distribution complète sur le vocabulaire.

À retenir : ces scores coûtent une passe et servent de références obligatoires. Sur du code sans
biais de date, aucun ne se détache de la perte.

## 3. Comparer l'extrait authentique à des versions perturbées

**Mattern et al. 2023, attaque par voisinage** (ACL Findings, fiche `mattern2023`). Remplace le
modèle de référence par des voisins : 100 variantes de $x$ obtenues en changeant un mot avec BERT.
Score : perte de $x$ moins perte moyenne des voisins. Sur GPT-2 affiné, AUC 0,79 contre 0,64 pour
la perte sur AG News, TPR@1%FPR 8,3 % (Tab. 2 et 3). Une seule substitution vaut mieux que deux ou
trois (Tab. 5). Cadre d'affinage, texte, 101 passes par extrait.

**Fu et al. 2024, SPV-MIA** (NeurIPS, fiche `fu2024-spv-mia`). Combine les deux idées : une mesure de
voisinage (paraphrases symétriques) **moins la même mesure sur un modèle de référence**, affiné sur
des textes générés par le modèle cible lui-même. AUC moyenne 0,91 à 0,94 contre 0,58 à 0,63 pour le
voisinage seul (Tab. 1). L'ablation est décisive : sans la référence, l'AUC retombe à 0,63-0,66 ;
sans le voisinage, elle reste à 0,86-0,92 (Tab. 7). **Le gain vient de la calibration, pas des
voisins.** Cadre d'affinage 10 époques, texte, référence impossible à construire pour un
pré-entraînement.

**Koohestani et al. 2026, AST-PAC** (fiche `koohestani2026`). Premier essai de calibration par
voisins sur du code pré-entraîné (Java, The Heap, 4 modèles de 3 à 7 milliards). Les voisins par
échange aléatoire de tokens cassent la syntaxe ; AST-PAC échange des nœuds de même catégorie de
l'arbre syntaxique. AUC de 0,57 à 0,70 : PAC 0,675 contre perte 0,635 pour StarCoder2 7B (Tab. 1).
AST-PAC aide sur les gros fichiers, perturbe trop peu les petits. Étude exploratoire sans
intervalle de confiance ni baseline aveugle, et le type de perturbation y est confondu avec son
amplitude.

**Jiang et al. 2025, AdvPrompt-MIA** (ASE, fiche `jiang2025`). Version sans logprobs du prompt :
on perturbe le début d'une fonction (code mort, renommage, variables inutiles, `print`) et on
mesure la stabilité de la complétion. AUC 0,97 sur HumanEval avec Code Llama 7B, contre 0,58 pour
la meilleure méthode antérieure (Tab. I). Mais modèles affinés 5 époques, et classifieur entraîné
sur 20 % de membres connus. Dans le banc d'essai CodeSnitch, sur des modèles pré-entraînés, la même
méthode tombe à 0,565 (section 4).

**Yang et al. 2026, transformations équivalentes** (ICSE, fiche `yang2025`). Question inverse :
transformer le code *avant* l'entraînement fait-il échouer les MIA ? Le renommage des variables est
la transformation la plus efficace : AUC de la perte de 95,36 à 85,17 pour deepseek-coder 1,3B
affiné, pour une perte de précision de complétion de 0,63 point ; presque sans effet sur
StarCoder2 7B (75,88 contre 74,69) (Tab. 2). Le renommage est donc la perturbation qui déplace le
plus la vraisemblance d'un code mémorisé.

À retenir : comparer à des perturbations est une idée établie, mais seule, elle donne un signal
faible. Ce qui fonctionne en texte, c'est la **calibration** par une référence qui n'a pas vu
l'extrait. Sur le code pré-entraîné, personne ne l'a encore évaluée proprement.

## 4. Travaux sur le code

**Maity et al. 2026** (équipe encadrante, fiche `maity2026`). Min-K% sur des réponses Python de Stack
Overflow (ProCQA), quatre petits modèles locaux et cinq modèles commerciaux via OpenRouter. Les
non-membres sont des **transformations des membres** (renommage, reformatage, logique injectée,
conversion vers d'autres langages). AUC de 0,577 à 0,713 pour les petits modèles, de 0,535 à 0,654
pour les modèles commerciaux (Tab. 2). Deux questions ouvertes : comment les logprobs du code ont
été obtenus pour GPT-5 et Gemini, et ce que mesure l'AUC quand une partie des non-membres n'est plus
du Python (appartenance, ou simplement « code naturel contre code transformé » ?).

**Li et al. 2025, CodeSnitch** (fiche `li2025`). Banc d'essai de 9 600 fonctions (Python, Java,
C++), 9 méthodes, 8 LLM de code de 1,1 à 33 milliards. En Python, AUC moyenne 0,612 pour la
perplexité, 0,608 pour Min-K%, 0,574 pour le voisinage, 0,796 pour ReCaLL (Tab. I). Trois résultats
nous concernent directement :
- **Biais de date démontré** : en remplaçant les non-membres par du code plus récent, l'AUC de la
  perplexité passe de 0,578 à 0,738. Celle du voisinage reste stable (0,574, 0,567, 0,564) (Tab. V).
  Un score différentiel calculé sur le même extrait résiste donc mieux au biais de date.
- **Renommer les membres fait chuter la détection** : perplexité de CodeLlama 7B de 0,639 à 0,532
  avec renommage par synonymes (Tab. VI) ; les noms aléatoires ramènent plusieurs méthodes au hasard.
- Le gain de ReCaLL est fragile : ses préfixes viennent de la même distribution que les non-membres
  de test, et partagent avec eux beaucoup de n-grammes (Section V-F).
Pas de baseline aveugle, labels supposés pour CodeLlama.

## 5. Évaluer sans biais

**Duan et al. 2024** (COLM, fiche `duan2024`). Sur Pythia avec les données d'entraînement et de test
de la Pile (même distribution), les MIA sont proches du hasard : 0,511 à 0,558 sur la Pile entière
pour Pythia-dedup 12B (Tab. 1). Remplacer les non-membres Wikipédia par des pages récentes fait
passer l'AUC de 0,579 à 0,796 sans rien changer au modèle (Tab. 3). **Le code fait exception** :
sur GitHub, perte 0,678, zlib 0,690 (Tab. 1). Les auteurs l'attribuent à la décontamination : les
non-membres GitHub partagent en moyenne 76,9 % de leurs 7-grammes avec l'entraînement, et le filtre
ne garde que des non-membres atypiques (Annexe B.3).

**Das et al. 2024** (fiche `das2024`). Des classifieurs qui **n'interrogent jamais le modèle**
(dates, sac de mots, n-grammes rares) battent les meilleures MIA publiées sur les huit bancs
d'essai examinés. Sur WikiMIA, 94,7 % de TPR à 5 % de FPR contre 43,2 % pour Min-K%++ (Tab. 1). Un
écart d'un mois entre membres et non-membres suffit. Remède : des membres et non-membres tirés de
la même distribution, idéalement par tirage au sort.

**Zhang et al. 2025, les MIA ne prouvent pas** (fiche `zhang2025-mia-cannot-prove`). Pour prouver à
un tiers qu'un modèle de production a été entraîné sur $x$, il faudrait borner le taux de faux
positifs sous l'hypothèse « pas entraîné sur $x$ », ce qui est impossible sans réentraîner. Seuls
les canaris injectés, les données marquées et l'extraction verbatim donnent une garantie. Une MIA
reste valable **en laboratoire**, là où l'on contrôle l'entraînement.

À retenir : trois règles. Une baseline aveugle accompagne tout résultat. Les labels viennent d'un
tirage au sort ou d'un corpus connu de même distribution, jamais de la seule date. Une conclusion
forte sur un modèle de production est hors de portée d'une MIA.

## 6. Extensions

**Maini et al. 2024, inférence au niveau d'un ensemble** (fiche `maini2024`). Quand le signal par
extrait est faible, on l'agrège : 52 scores par extrait, combinés par régression, puis un test de
Student entre un ensemble suspect et un ensemble de référence de même distribution. Avec Pythia 12B
et 1 000 extraits, les 20 sous-ensembles de la Pile sont détectés ($p < 0,1$) sans faux positif ;
une centaine d'extraits suffit pour plus de la moitié (Fig. 4 et 6). Valide seulement si les deux
ensembles ont réellement la même distribution.

**Hallinan et al. 2025, couverture en n-grammes** (COLM, fiche `hallinan2025`). Boîte noire pure :
on donne la moitié d'un texte, on échantillonne 50 à 100 continuations, on mesure la part de la
vraie suite couverte. AUC 0,91 sur des livres avec GPT-3.5 Instruct (Tab. 2), mais 0,52 à 0,54 sur
Dolma avec OLMo, au niveau des méthodes à log-probabilités (Tab. 4 et 5, dont les légendes semblent
interverties dans l'article). Jamais testé sur du code.

## 7. Synthèse

| Papier | Accès requis | Cadre d'évaluation | Code | Résultat clé | Limite principale |
|---|---|---|---|---|---|
| Carlini 2021 | logprobs | extraction, GPT-2 | 31 cas | zlib 59 contre perplexité 9 sur 100 | pas de non-membres |
| Shi 2024 | logprobs | WikiMIA (daté) | non | AUC 0,72 contre 0,67 | biais de date |
| Zhang 2025 (Min-K%++) | distribution complète | WikiMIA, Pile | Pile GitHub | aucun gain sur le code | inutilisable par API |
| Mattern 2023 | logprobs, 101 passes | affinage | non | AUC 0,79 contre 0,64 | affinage, texte |
| Fu 2024 (SPV-MIA) | logprobs + affinage | affinage | non | AUC 0,91 à 0,94 ; gain dû à la référence | référence impossible en pré-entraînement |
| Koohestani 2026 | logprobs | pré-entraînement, Java | oui | AUC 0,57 à 0,70 | exploratoire, sans IC |
| Jiang 2025 | texte + membres connus | affinage | oui | AUC 0,97, mais 0,565 sur CodeSnitch | supervisé, affinage |
| Yang 2026 | logprobs | affinage, Java | oui | renommage : le plus perturbant | pas un détecteur |
| Maity 2026 | logprobs | non-membres synthétiques | oui | AUC 0,535 à 0,713 | labels non garantis |
| Li 2025 (CodeSnitch) | logprobs | pré-entraînement, daté | oui | perplexité 0,61 ; voisinage stable face à la date | pas de baseline aveugle |
| Duan 2024 | logprobs | Pile train / test | Pile GitHub | presque hasard, sauf GitHub (0,69) | non-membres GitHub atypiques |
| Das 2024 | aucun | audit de 8 bancs d'essai | non | l'aveugle bat les MIA | diagnostic seulement |
| Zhang 2025 (preuve) | sans objet | position | non | pas de preuve sur un modèle de production | aucun |
| Maini 2024 | logprobs | Pile train / val | Pile GitHub | p < 0,1 avec 1 000 extraits | référence de même distribution requise |
| Hallinan 2025 | texte seul | daté et IID | non | 0,91 sur livres, 0,54 en IID | coût, pas de code |

## 8. Ce qui est établi et ce qui manque

Établi :
1. Sans biais de distribution, le signal par extrait est faible sur un modèle pré-entraîné ; le
   code s'en sort un peu mieux que le texte (AUC de la perte entre 0,6 et 0,7).
2. Comparer à des voisins ne suffit pas ; le gain observé en texte vient de la calibration par une
   référence qui n'a pas vu l'extrait (SPV-MIA, ablation).
3. Sur le code, le renommage est la perturbation qui déplace le plus la vraisemblance, et un score
   différentiel résiste mieux au biais de date que la perplexité (CodeSnitch, Tab. V).
4. Toute évaluation demande une baseline aveugle et des labels sans biais de date.

Manque (à notre connaissance, sur ces 15 papiers et deux recherches web, ce qui n'est pas une
preuve d'absence) :
1. Une calibration de l'écart authentique / perturbé appliquée au code, avec des perturbations dont
   l'équivalence est vérifiée et l'amplitude contrôlée.
2. Une évaluation de ce type sous des labels sans biais de date, avec baseline aveugle et
   intervalles de confiance.
3. Une mesure du degré d'exposition (nombre de répétitions, nombre de fonctions d'un même dépôt) à
   partir duquel un code devient détectable.

La solution retenue pour combler ces manques est décrite dans `docs/solution.md`.
