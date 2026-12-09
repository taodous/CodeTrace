# Fiche : Sun, Du, Song, Li 2023, CodeMark: Imperceptible Watermarking for Code Datasets against Neural Code Completion Models

Statut : lue le 2026-11-23. Source : PDF local via pdftotext.
(papers/watermarking/sun2023-codemark.pdf, arXiv 2308.14401v1.) Les Tableaux 2 et 5 sont mal
alignés dans l'extraction : seuls les chiffres également cités dans le texte sont repris ici ;
les autres p-values sont à relire sur le PDF.

## 1. Référence

```bibtex
@inproceedings{sun2023codemark,
  author    = {Sun, Zhensu and Du, Xiaoning and Song, Fu and Li, Li},
  title     = {CodeMark: Imperceptible Watermarking for Code Datasets against Neural Code Completion Models},
  booktitle = {Proceedings of the 31st ACM Joint European Software Engineering Conference and
               Symposium on the Foundations of Software Engineering (ESEC/FSE '23)},
  year      = {2023},
  publisher = {ACM},
  doi       = {10.1145/3611643.3616297},
  eprint    = {2308.14401},
  archivePrefix = {arXiv}
}
```

## 2. Problème et hypothèse (3 phrases)

Les datasets de code peuvent être utilisés sans autorisation pour entraîner des modèles de
complétion (NCCM), et la seule méthode de watermarking de code existante (CoProtector, code mort)
est facilement repérable et supprimable (Section 1). CodeMark insère dans le dataset un
"backdoor" inoffensif via des transformations préservant la sémantique (SPT) au niveau ligne,
qui augmentent artificiellement la co-occurrence d'un motif déclencheur et d'un motif cible
(Sections 3.2 à 3.4). Hypothèse : un modèle entraîné sur le dataset marqué génère plus souvent la
cible après un prompt contenant le déclencheur qu'après son équivalent non transformé (Section 3.5).

## 3. Méthode

SPT au niveau ligne, quatre types (Section 3.2) : sucre syntaxique (`a+=1` vers `a=a+1`),
paramètre par défaut (`range(C)` vers `range(0,C)`), paramètre nommé (`print(C)` vers
`print(C, flush=True)`), implémentation équivalente (`C = []` vers `C = list()`).
Une règle est notée $\tau^- \to \tau^+$.

Watermark (Section 3.3) : couple $B = \tau_t^+ \mid \tau_g^+$ (déclencheur, cible). Pour chaque
paire d'instances du déclencheur et de la cible dans la même portée (déclencheur avant la cible),
on transforme les formes $^-$ en formes $^+$, ce qui renforce la co-apparition. Sélection
(Section 3.4) : motifs fréquents dans les AST, paires non naturellement corrélées ; plusieurs
backdoors possibles en secours.

Vérification (Section 3.5), boîte noire sur les sorties générées :
- ensemble $V^+$ : préfixes (jusqu'à la ligne de la cible) d'échantillons marqués conservés,
  contenant $\tau_t^+$ ; ensemble $V^-$ : mêmes préfixes avec le déclencheur ramené à $\tau_t^-$ ;
- on compte les apparitions de la cible dans les complétions : $R^+$ et $R^-$ ;
- test t indépendant de $H: R^+ > R^-$ ; modèle déclaré marqué si $p < \alpha$ ($\alpha = 0.05$,
  Section 4.4) pour au moins un backdoor ; validation limitée à 1000 prompts.

Accès requis : uniquement génération (texte en sortie), pas de logprobs. Marquage préalable du
dataset obligatoire.

## 4. Setup

- Données : CodeSearchNet Python (412 178 train / 22 176 test) et Java (454 451 / 26 909)
  (Section 4.1).
- Modèles : GPT-2 124M fine-tuné 10 epochs ; CodeT5 60M fine-tuné 20 epochs (Section 4.2).
  Pas de pré-entraînement from scratch, pas de LLM moderne.
- Backdoors : B1, B2 (Python), B3, B4 (Java), règles et nombres d'instances transformables au
  Tableau 1 (p. 5) ; B5 type CoProtector pour comparaison (Section 4.3).
- "Membres" : modèles entraînés sur le dataset marqué ; "non-membres" : modèles entraînés sur le
  dataset original. Décision au niveau modèle / dataset, pas au niveau extrait.

## 5. Résultats clés

| Question | Résultat | Source |
|---|---|---|
| Innocuité | baisse moyenne BLEU 0.6 %, EM 0.1 % ; pire écart 2.5 % | Sec. 5.1, Tab. 2 |
| Vérifiabilité | aucun modèle non marqué ne passe le test ; tous les marqués passent avec $p \le 2.1\times10^{-3}$ | Sec. 5.2, Tab. 2 |
| Imperceptibilité humaine (22 devs, 3 rounds) | taux "suspect" CodeMark 15.6 / 17.8 / 15.6 % vs CoProtector 43.9 / 63.4 / 70.7 % vs non marqué 27.6 / 15.4 / 10.9 % | Sec. 5.3, Tab. 3 |
| Purification auto (AC) | rappel 0.30 à 0.56, précision au plus 0.01 ; backdoors toujours validés après filtrage | Sec. 5.3, Tab. 4 |
| Purification auto (SS) | rappel < 0.05, précision < 0.01 | Sec. 5.3, Tab. 4 |
| Dilution | GPT-2 B1 : $p$ de $3.2\times10^{-126}$ (100 %) à $1.9\times10^{-3}$ (10 %) ; B4 invalide à 10 % mais B3 prend le relais | Sec. 5.4, Tab. 5 |

Pas d'AUC ni de TPR à bas FPR : sortie = p-value par backdoor.

## 6. Limites et biais

- Proactif : inapplicable au code déjà publié non marqué ; protège un dataset, pas un extrait.
- Petits modèles fine-tunés intensivement (10 à 20 epochs) : forte exposition, très loin du
  pré-entraînement d'un LLM sur des milliers de milliards de tokens.
- Robustesse partielle : certains backdoors cassent à 10 % de taux de marquage (Sec. 5.4, 7) ;
  efficacité très variable selon la paire choisie, imprévisible a priori (Sec. 6).
- Purification testée seulement contre AC et SS ; pas de normalisation de code (formatteur,
  réécriture des SPT inverses), qui pourrait annuler les transformations.
- Étude humaine petite (22 participants), reconnue comme biaisée (Sec. 6).
- Test t sur des comptes : hypothèses discutables ; les p-values ne sont pas comparables entre
  backdoors (Sec. 4.4).
- Pas de biais temporel (même dataset marqué / non marqué).

## 7. Réutilisable pour CodeTrace

- Toolkit Tree-sitter (scanner de motifs, opérateurs SPT Python/Java) : site
  https://sites.google.com/view/codemark (réf. [9]) ; pas de lien GitHub dans le PDF.
- Les SPT ligne (Tab. 1, Fig. 3) sont directement des perturbations sémantiquement neutres
  utilisables dans src/codetrace/perturb.
- Idée du test apparié "déclencheur vs équivalent" : même logique que authentique vs perturbé.

## 8. Idées d'expériences

- Réutiliser les SPT CodeMark comme famille de perturbations "faibles" et mesurer l'écart de
  logprob authentique vs SPT sur membres / non-membres.
- Construire une vérité terrain contrôlée : fine-tuner un petit modèle de code sur un corpus
  partiellement marqué, puis vérifier que nos scores MIA retrouvent les extraits marqués.
- Tester si une API fermée (complétion seulement) montre un biais de génération vers des formes
  syntaxiques rares mais présentes dans un dépôt connu (version passive de la vérification).
