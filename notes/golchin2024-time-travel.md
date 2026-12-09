# Fiche : Golchin, Surdeanu 2024, Time Travel in LLMs: Tracing Data Contamination in Large Language Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
PDF : papers/contamination/golchin2024-time-travel.pdf (arXiv 2308.08493v3, ICLR 2024). Sections 1 à 6,
Annexes E et F lues ; autres annexes (exemples, prompts complets Tab. 5) survolées.
Attention : les coches du Tableau 4 (Alg. 2, humains) sont des symboles perdus par pdftotext ; seuls les
"x" sont lisibles, la lecture partition par partition est donc à revérifier sur le PDF.

## 1. Référence (BibTeX)

```bibtex
@inproceedings{golchin2024timetravel,
  author    = {Golchin, Shahriar and Surdeanu, Mihai},
  title     = {Time Travel in {LLMs}: Tracing Data Contamination in Large Language Models},
  booktitle = {The Twelfth International Conference on Learning Representations (ICLR)},
  year      = {2024},
  eprint    = {2308.08493},
  archivePrefix = {arXiv}
}
```

## 2. Problème et hypothèse (3 phrases)

On veut savoir si une partition (train ou test) d'un benchmark public a fuité dans le pré-entraînement
d'un LLM fermé, sans accès aux données ni aux logprobs et avec peu de calcul (Sections 1 et 3).
Méthode : "guided instruction", on donne au modèle le nom du dataset, la partition et le début d'une
instance, et on lui demande de la compléter mot pour mot (Section 3.1.1). Hypothèse : si l'ajout du nom
du dataset augmente la ressemblance de la complétion avec la vraie suite (par rapport à une "general
instruction" sans ce nom), ou si le modèle produit des copies exactes, la partition est contaminée
(Section 3.2).

## 3. Méthode

Pour une instance $x = [p \,\|\, s]$ (préfixe de longueur aléatoire, suite de référence $s$), deux
prompts : guided $g(p, \text{dataset}, \text{split})$ et general $h(p)$ (Fig. 1, Tab. 5). Température 0,
500 tokens max (Section 4).

Niveau instance : $\text{sim}(\hat s_{g}, s)$ et $\text{sim}(\hat s_{h}, s)$ avec
$\text{sim} \in \{\text{ROUGE-L}, \text{BLEURT-20}\}$ (Section 3.1.2).

Niveau partition, sur un échantillon de $n = 10$ instances (Section 3.2) :
- Algorithme 1 : contaminée si
  $\frac{1}{n}\sum_i \text{sim}(\hat s_{g,i}, s_i) > \frac{1}{n}\sum_i \text{sim}(\hat s_{h,i}, s_i)$
  de manière significative (bootstrap 10 000 rééchantillonnages, $p \le 0.05$, Annexe E).
- Algorithme 2 : contaminée si un classifieur GPT-4 few-shot (exemples annotés par des humains) détecte
  $\ge 1$ copie exacte ou $\ge 2$ quasi-copies parmi les 10 complétions guidées.

Accès requis : texte généré seulement. Aucun logprob. Un juge LLM (GPT-4) pour l'Algorithme 2.

## 4. Setup

- Modèles : gpt-3.5-turbo-0613 et gpt-4-0613 via API (Section 4).
- Datasets : IMDB, AG News, Yelp, SAMSum, XSum, WNLI, RTE ; partitions train et test/validation, soit
  14 partitions x 2 modèles = 28 scénarios ; 10 instances aléatoires par partition (Section 4).
- Vérité terrain : pas de label de membre connu. Le "label" est l'avis de deux experts humains appliquant
  la règle de l'Algorithme 2 (Section 4, Human Evaluation). Circularité : la référence et le meilleur
  algorithme utilisent la même règle.
- Validation contrôlée : contamination volontaire de GPT-3.5 par fine-tuning API sur des sous-ensembles
  de AG News, RTE, XSum (train), formatés avec nom du dataset + partition + instance (Section 3.3,
  Annexe F). Contrôle positif : GSM8k train sur GPT-4 (contamination déclarée par OpenAI).

## 5. Résultats clés

| Méthode | GPT-4 (succès / 14) | GPT-3.5 (succès / 14) | Source |
|---|---|---|---|
| ChatGPT-Cheat? (strict) | 0/14 (0 %) | 11/14 (78.6 %) | Tab. 3, p. 8 |
| ChatGPT-Cheat? (lenient) | 9/14 (64.3 %) | 13/14 (92.9 %) | Tab. 3, p. 8 |
| Alg. 1 BLEURT | 11/14 (78.6 %) | 9/14 (64.3 %) | Tab. 3, p. 8 |
| Alg. 1 ROUGE-L | 13/14 (92.9 %) | 7/14 (50 %) | Tab. 3, p. 8 |
| Alg. 2 GPT-4 ICL | 14/14 (100 %) | 13/14 (92.9 %) | Tab. 3, p. 8 |

- "Accuracy" = accord avec le jugement humain, pas avec une vérité terrain de membership.
- Conclusions d'exposition (humains, Section 5 point 4) : GPT-4 contaminé par AG News (train et test),
  WNLI (train et validation), IMDB et RTE (train), XSum (test). GPT-3.5 : seulement XSum test.
- Contamination volontaire : au moins une copie exacte dans chaque setting après fine-tuning (Tab. 1,
  Section 3.3).
- Exemple ROUGE-L, GPT-4, WNLI train : general 0.26 vs guided 0.59 (Tab. 4, p. 9).

## 6. Limites et biais

- Pas d'AUC ni de TPR à bas FPR : l'évaluation est un accord sur 28 décisions binaires, chacune sur 10
  instances. Très faible puissance statistique.
- Vérité terrain humaine construite avec la même règle que l'Algorithme 2 (circularité).
- Dépend d'un nom de dataset connu et d'une partition identifiable : n'a pas de sens pour un extrait de
  code isolé sans "nom". Pour le code, l'analogue serait nom du dépôt / chemin de fichier.
- La différence guided vs general peut venir de connaissances sur le format ou le style du dataset
  (contamination de métadonnées), pas des instances ; les auteurs le reconnaissent (note 10, p. 9).
- Pas de baseline temporelle ; les datasets testés sont tous anciens (avant cutoff).
- Juge GPT-4 coûteux et lui-même potentiellement contaminé ; dépendance au snapshot API.
- Les filtres de sécurité des modèles récents peuvent refuser la complétion verbatim (Section 5, point 3).

## 7. Réutilisable pour CodeTrace

- Code : https://github.com/shahriargolchin/time-travel-in-llms (note 1, p. 1).
- Le contraste guided vs general est un témoin interne propre : même préfixe, seul le contexte
  identifiant change. Transposable au code : "Complete this function from file `<path>` of repository
  `<owner/repo>` at commit `<sha>`" vs "Complete this function".
- Métriques de similarité adaptées au code à substituer : exact match, CodeBLEU, distance d'édition sur
  tokens, égalité d'AST normalisé.
- Protocole de contamination volontaire (fine-tuning) comme contrôle positif, si un modèle open-weights
  peut être fine-tuné sur des fonctions marquées.

## 8. Idées d'expériences

- Complétion guidée par nom de dépôt sur des fonctions membres présumées (avant cutoff, The Stack) vs
  non-membres (après cutoff), avec score continu $\Delta = \text{sim}_{guided} - \text{sim}_{general}$
  et AUC au niveau extrait.
- Combiner avec les perturbations : compléter à partir d'un préfixe perturbé (renommage) et mesurer si
  le modèle "restaure" les identifiants originaux dans la suite.
- Seuil "au moins une copie exacte" testé au niveau dépôt (10 fonctions par dépôt).
