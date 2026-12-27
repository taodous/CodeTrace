# CodeTrace : Detecting Training Data Provenance in LLMs (code)

Projet de recherche ECE 2026-2027, équipe Data & IA.
Encadrants : Subhankar Maity, Guilherme Medeiros Machado.

## État actuel du projet (à tenir à jour)
La phase de recherche bibliographique est terminée (2026-12-27). Rien n'est encore implémenté :
- src/codetrace/ : squelette vide (seulement des `__init__.py`), aucun test ;
- aucun dataset dans data/, aucune expérience dans experiments/, aucun résultat dans results/ ;
- etat-de-l-art/ : état de l'art final (etat-de-l-art.md) fondé sur 15 papiers, une fiche par papier
  dans etat-de-l-art/fiches/. Les PDF ne sont pas dans le repo (liens arXiv dans les fiches) ;
- docs/solution.md : ce qu'on implémente, en détail. Validé par l'étudiant le 2026-12-27,
  **pas encore présenté aux encadrants** (points listés en section 10) ;
- docs/decisions.md : décisions datées et justifiées ; docs/model_access.md : accès aux logprobs
  des modèles du sujet (vérification documentaire du 2026-11-15, aucun appel réel) ;
- report/template/ : template LaTeX ECE pour le rapport final (jamais modifiée).
Tout ce qui a été supprimé le 2026-12-27 (autres fiches, rapports V1 et V2, outils de lecture et de
génération de rapport) reste dans l'historique git.

Ne jamais affirmer qu'un fichier, un résultat ou un papier existe sans l'avoir vérifié dans le repo.
Mettre à jour cette section quand une brique devient réelle.

## Question et objectif
Sujet : peut-on déterminer si un extrait de code a fait partie des données d'entraînement d'un LLM,
en comparant le comportement du modèle sur la version authentique et sur des versions perturbées ?

Objectif retenu (docs/solution.md) : une fois retiré l'effet de naturalité, l'écart de perte entre
une fonction Python et ses versions perturbées contient-il un signal d'appartenance, pour quelles
perturbations et à partir de quel degré d'exposition ? Résultat principal sur Pythia (labels sûrs,
niveaux A et B) ; modèles du sujet (GPT-5, Gemini 2.5 Flash, Mistral 24B, LLaMA 3.3 70B, DeepSeek)
en test final.

## Décisions de positionnement
Toute décision de positionnement ou de protocole (objectif, score, données, labels, modèles,
périmètre, hypothèses) est discutée avec l'étudiant avant d'être prise, puis consignée dans
docs/decisions.md. Ne jamais la trancher seul, même si elle paraît évidente : proposer, expliquer,
demander.

## Règles méthodologiques
- Membres vs non-membres : toujours documenter comment le label est obtenu. Pas de label fondé sur
  la seule date.
- Baseline aveugle obligatoire (classifieur sans accès au modèle) à côté de tout résultat.
- Métriques : AUC-ROC, TPR à 1 % et 5 % de FPR, IC 95 % par bootstrap par dépôt.
- Comparaisons appariées (bootstrap de la différence d'AUC, permutation), correction de Holm.
- Hypothèses et critères fixés à l'avance (docs/solution.md, section 7) : ne pas les changer après
  avoir vu les résultats sans le signaler.
- Chaque résultat chiffré pointe vers un fichier de results/ et une config. Seeds fixées, configs
  versionnées, aucun chiffre recopié à la main.
- Ne citer un chiffre d'un papier que s'il figure dans sa fiche (etat-de-l-art/fiches/).

## Contraintes d'accès aux modèles
- Les scores à logprobs demandent les logprobs des tokens du code fourni. D'après la documentation,
  GPT-5 et Gemini ne les donnent pas : pour eux, variante par complétions (docs/solution.md, section 8).
- Ne jamais commiter de clés API (elles vivent dans .env, ignoré par git).
- Toujours estimer le coût d'un run API avant de le lancer et le signaler.
- Matériel local : RTX 2050 (4 Go), 16 Go de RAM.

## Structure du repo
- src/codetrace/{data,perturb,models,attacks,eval} : voir docs/solution.md, section 9
- tests/ : pytest ; experiments/ : configs YAML ; results/<date>_<nom>/ : sorties + config copiée
- data/raw, data/processed : hors git (voir data/README.md)
- app/ : outil interactif (Streamlit ou Gradio, à choisir)
- etat-de-l-art/, docs/, report/template/ : voir ci-dessus

## Conventions de code
- Python 3.11+, uv (pyproject.toml), ruff + pytest.
- Scores MIA en fonctions pures, testées sur des cas jouets.
- Cache disque de toutes les réponses de modèles et d'API dans .cache/ (clé = modèle + hash de
  l'entrée) : on ne paie jamais deux fois.
- Pour toute nouvelle expérience : passer d'abord en plan mode et valider le protocole.
- Style d'écriture : pas de tirets cadratins dans les textes rédigés.
