# Calibration du score par une référence non-membre

## Principe (définition, formules clés)

Idée commune : le score brut de vraisemblance confond "texte mémorisé" et "texte facile". On le
calibre en le comparant à une référence externe qui encode ce qu'est un non-membre ou un texte
"banal", sans modèle de référence entraîné sur la même distribution. Trois façons de le faire :

- **Conditionnement par un préfixe non-membre (ReCaLL)** : on préfixe la cible $x$ par un
  contexte fixe $P = p_1 \oplus \dots \oplus p_n$ de non-membres connus et on mesure la variation
  relative de log-vraisemblance :
  $\mathrm{ReCaLL}(x) = LL(x \mid P) / LL(x)$. Les membres voient leur LL chuter davantage
  (notes/xie2024-recall.md, Eq. 2).
- **Divergence avec une fréquence de référence (DC-PDD)** : chaque token est pondéré par sa
  rareté dans un corpus public $D'$ :
  $\alpha_i = \min\big(-p(x_i \mid x_{<i}; M)\cdot \log p(x_i; D'),\ a\big)$, puis moyenne sur
  les tokens en première occurrence (notes/zhang2024-dcpdd.md, Eq. 6 à 8).
- **Fine-tuning sur non-membres (FSD)** : on fine-tune le modèle (LoRA) sur quelques non-membres
  du domaine et on mesure la baisse de score :
  $\mathrm{FSD}(x) = S(x; f_\theta) - S(x; f_{\theta'})$ ; grande baisse = non-membre
  (notes/zhang2025-fsd.md, Eq. 5).

## Variantes (une ligne par variante / papier)

- ReCaLL (Xie et al. 2024) : préfixe fixe de 1 à 12 non-membres ; variante ensemble (moyenne sur plusieurs préfixes) ; préfixes synthétiques générés par GPT-4o.
- DC-PDD (Zhang et al. 2024) : fréquences de tokens sur C4 / ChineseWebText, plafonnement $a$, filtre première occurrence.
- FSD (Zhang et al. 2025, ICLR) : méta-méthode qui enveloppe Perplexité, Zlib, Lowercase, Min-k% ; LoRA, AdaLoRA ou IA3.

## Accès requis (logprobs du prompt ? texte généré seulement ? poids ? marquage préalable ? modèle de référence ?)

| Méthode | Logprobs du prompt | Poids | Données auxiliaires | Modèle de référence |
|---|---|---|---|---|
| ReCaLL | oui, 2 passes (avec et sans préfixe) | non | quelques non-membres du domaine (ou synthétiques) | non |
| DC-PDD | oui, 1 passe, sans top-k vocabulaire | non | corpus public tokenisé avec le tokenizer cible | non |
| FSD | oui, sur modèle original et fine-tuné | oui (ou API de fine-tuning) | 100 à 300 non-membres du domaine | non (mais crée un modèle fine-tuné) |

Aucun marquage préalable. Aucune n'utilise du texte généré.

## Niveau de décision (extrait / document / dataset) et sortie (score continu, p-value, binaire)

Les trois décident au niveau de l'extrait, avec un score continu seuillé (seuil choisi sur
validation pour FSD, AUC seulement pour ReCaLL et DC-PDD). Pas de p-value.

## Résultats rapportés (petit tableau : papier, modèle, benchmark, métrique, source section/tableau)

| Papier | Modèle | Benchmark | Métrique | Baseline | Méthode | Source |
|---|---|---|---|---|---|---|
| ReCaLL | moyenne 6 modèles | WikiMIA-32 | AUC | Min-K%++ 75.3 | 90.1 | xie2024, Tab. 1 |
| ReCaLL | Pythia-12B | MIMIR 13-gram moy. | AUC | Min-K%++ 58.5 | 56.5 | xie2024, Tab. 2 |
| ReCaLL | Pythia-12B | MIMIR 13-gram GitHub | AUC | Loss 73.8 | 74.8 | xie2024, Tab. 2 |
| ReCaLL | n.p. | WikiMIA | AUC | classifieur aveugle 98.7 | 95.2 | xie2024, Tab. 8 |
| DC-PDD | GPT-3 (davinci-002) | BookMIA | AUC | Min-K% 0.639 | 0.725 | zhang2024, Tab. 2 |
| DC-PDD | Qwen1.5-14B | PatentMIA | AUC | Min-K% 0.637 | 0.689 | zhang2024, Tab. 2 |
| DC-PDD | Llama-13B | WikiMIA | AUC | Min-K%++ 0.838 | 0.697 | zhang2024, Tab. 2 |
| FSD | OPT-6.7B | WikiMIA | AUC | Min-k% 0.62 | 0.91 | zhang2025, Tab. 1 |
| FSD | Pythia-6.9B | Pile moy. 20 sous-ens. | AUC | PPL 0.503 | 0.625 | zhang2025, Tab. 2 |
| FSD | Pythia-6.9B | Pile GitHub | AUC | PPL 0.509 | 0.548 | zhang2025, Tab. 15 |

Constat transversal : gains spectaculaires sur benchmarks temporels (WikiMIA, BookMIA), gains
faibles ou nuls quand le shift est minimisé (MIMIR 13-gram, Pile).

## Testé sur du code ? (oui/non, détails)

Partiellement, et seulement via le sous-domaine GitHub de la Pile :
- ReCaLL : MIMIR GitHub, Pythia 160M à 12B ; 13-gram AUC 64.9 à 74.8, au niveau de Loss/Zlib
  (Tab. 2) ; 7-gram 92.1 à 95.3 (Tab. 9, shift plus fort). Préfixe GitHub pour cible Wikipedia :
  dégradation (Tab. 5).
- DC-PDD : non testé sur code.
- FSD : Pile GitHub, Pythia-6.9B, gain de 0.03 à 0.07 AUC seulement (Tab. 15).
Aucun benchmark de code dédié, aucun modèle de code.

## Applicable aux API fermées (GPT-5, Gemini) ? (oui/non/partiel, pourquoi)

- ReCaLL : non en l'état (logprobs des tokens de la cible requis). Une variante "LL de la
  complétion conditionnée par un préfixe" serait à étudier si l'API ne donne que les logprobs
  générés.
- DC-PDD : partiel. Testé sur GPT-3 davinci-002 via une API qui exposait les logprobs du prompt ;
  pour GPT-5 / Gemini, dépend de cet accès (à vérifier dans docs/model_access.md). Il suffit de la
  probabilité du token observé, pas de la distribution complète.
- FSD : non pour Gemini, partiel au mieux pour OpenAI : il faudrait une API de fine-tuning et les
  logprobs du prompt sur le modèle fine-tuné ; les auteurs le jugent "réaliste" (Section 2) sans
  le démontrer.

## Coût (requêtes / passes forward / générations par échantillon)

- ReCaLL : 2 passes forward par échantillon (dont une sur préfixe + cible, plus longue) ; $k$
  fois plus en mode ensemble. Aucun entraînement.
- DC-PDD : 1 passe forward ; coût fixe de comptage des tokens d'un corpus de référence (environ
  15 Go dans le papier) par tokenizer.
- FSD : 2 passes forward par échantillon + un fine-tuning LoRA par (modèle, domaine), 3 époques
  sur 100 à 300 exemples ; GPU requis.

## Avantages

- Aucun modèle de référence de même distribution (contrairement à LiRA / Ref).
- ReCaLL et DC-PDD : implémentation triviale à partir des logprobs par token.
- DC-PDD : vise exactement le problème des tokens fréquents (très présent dans le code :
  mots-clés, ponctuation, indentation).
- FSD : compatible avec tout score existant, peut se combiner aux deux autres.

## Limites et biais

- **Biais temporel** central : ReCaLL et FSD utilisent des non-membres du même benchmark
  (même distribution que les non-membres testés). Sur WikiMIA, un classifieur aveugle fait
  mieux que ReCaLL (98.7 vs 95.2, xie2024 Tab. 8). FSD apprend la distribution "récente".
- Hyperparamètres choisis sur le test : nombre de shots (ReCaLL, 1 à 12), $a$ (DC-PDD, 0.01 ou
  10 selon benchmark).
- Sensibilité au domaine de la référence : préfixe hors domaine (ReCaLL Tab. 5), fine-tuning
  hors domaine (FSD Tab. 16) dégradent fortement.
- Aucun intervalle de confiance ; tests statistiques seulement dans DC-PDD (t-test vs Min-K%).
- Modèles anciens (Pythia, LLaMA-1, OPT), aucun modèle de code.

## Pertinence pour CodeTrace (que réutiliser, comment l'intégrer au protocole authentique vs perturbé)

- **ReCaLL** (priorité) : à ajouter aux scores de base. Préfixe = fichiers de code postérieurs
  au cutoff, même langage. Intégration perturbée : comparer
  $\mathrm{ReCaLL}(x)$ à la moyenne sur les variantes $\tilde{x}$ ; la variante perturbée est
  non-membre par construction, ce qui fournit une calibration par échantillon. Les variantes
  perturbées d'autres extraits peuvent aussi servir de préfixe non-membre "garanti", sans
  recours à la date (évite en partie le biais temporel).
- **DC-PDD** : peu coûteux, à tester comme score de base sur code avec un corpus de référence
  The Stack par langage. Attention : un renommage d'identifiants modifie les fréquences de
  référence, ce qui crée un artefact lexical entre authentique et perturbé.
- **FSD** : seulement sur modèles open-weights, en seconde phase. Utile surtout comme test de
  robustesse : un gain fort de FSD alors que les scores bruts sont au hasard signale un shift.
- Dans tous les cas : fixer les hyperparamètres sur un split de validation, classifieur aveugle
  en baseline obligatoire, AUC + TPR@1%/5%FPR avec bootstrap.

## Papiers lus (liste des fiches notes/)

- notes/xie2024-recall.md
- notes/zhang2024-dcpdd.md
- notes/zhang2025-fsd.md

## Fiche résumé

Famille : calibration du score par une référence non-membre (préfixe, fréquence de corpus, fine-tuning)
Accès : logprobs des tokens du prompt (ReCaLL, DC-PDD) ; + poids ou API de fine-tuning (FSD)
Niveau : extrait, score continu seuillé
Code testé : partiellement (Pile / MIMIR GitHub pour ReCaLL et FSD, gains faibles à 13-gram) ; DC-PDD non
API fermées : partiel (DC-PDD si logprobs du prompt) ; non pour ReCaLL et FSD en l'état
Coût : 1 passe (DC-PDD), 2 passes (ReCaLL), 2 passes + fine-tuning LoRA par domaine (FSD)
Force principale : calibration sans modèle de référence, simple à greffer sur les scores existants
Faiblesse principale : gains surtout sur benchmarks temporels, non-membres de calibration tirés de la même distribution que le test
Priorité CodeTrace : moyenne (haute pour ReCaLL comme score additionnel, basse pour FSD)
