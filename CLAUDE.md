# CodeTrace : Detecting Training Data Provenance in LLMs (code)

Projet de recherche ECE 2026-2027, équipe Data & IA.
Encadrants : Subhankar Maity, Guilherme Medeiros Machado.

## État actuel du projet (à tenir à jour)
Le repo n'est qu'un squelette. Rien n'est implémenté :
- aucun code dans src/ (seulement des `__init__.py` vides), aucun test ;
- aucun dataset dans data/, aucune expérience dans experiments/, aucun résultat dans results/ ;
- 70 PDF dans papers/ (8 listés ci-dessous + 62 ajoutés le 2026-11-14 depuis
  docs/etat-de-lart/sources.md, liste complète dans papers/papers.toml). 37 fiches dans notes/
  (maity2026, mattern2023, tong2026 + 34 ajoutées le 2026-11-23 par des sous-agents, une famille de
  méthodes chacun). 12 autres papiers lus en lecture ciblée le 2026-11-16 (sans fiche)
  pour notes/mini_etat_de_l_art_checkpoint.md ;
- methods/ (créé le 2026-11-23) : 12 mini-rapports, un par famille de méthodes (logprobs,
  calibration, voisins, boîte noire génération / prompting, dataset inference, watermarking,
  tests statistiques, mémorisation, MIA code, baselines aveugles, audit d'API) +
  methods/tableau_comparatif.md. Plusieurs chiffres de tableaux sont marqués « à revérifier »
  dans les fiches (extraction pdftotext désalignée) ;
- docs/model_access.md et les fichiers de notes sont des gabarits vides, sauf notes/etat_de_l_art.md
  (synthèse courte de la littérature, rédigée à partir des résumés).
- notes/positionnement.md (2026-12-27) : proposition d'objectif, de score et de protocole, **pas encore
  validée par les encadrants** ; ne pas la présenter comme une décision.
- Rapport : skill /build-report + scripts/build_report.py (testé dans tests/test_build_report.py).
  Template ECE dans report/template/. report/V1/ générée le 2026-11-14 (cadrage, état de l'art
  préliminaire, aucun résultat). report/V2/ générée le 2026-12-09 (état de l'art complet à partir
  des fiches, tableau d'accès API, toujours aucun résultat). TeX Live 2026 installé (latexmk, biber, latexdiff, chktex).

Ne jamais affirmer qu'un fichier, un résultat ou un papier existe sans l'avoir vérifié dans le repo.
Mettre à jour cette section quand une brique devient réelle.


## Question de recherche
Peut-on déterminer si un extrait de code donné a fait partie des données d'entraînement
d'un LLM, en comparant le comportement du modèle (token log-probabilities, sorties)
sur la version authentique et sur des versions perturbées du même code ?

## Objectifs (du sujet)
1. Curer des datasets de code réels + générer des variantes synthétiques (perturbations).
2. Tester l'appartenance au training set en comparant authentique vs perturbé.
3. Évaluer plusieurs LLMs (le sujet cite GPT-5, Gemini 2.5 Flash, Mistral 24B, LLaMA 3.3 70B, DeepSeek).
4. Définir des critères de décision robustes, par modèle et par type de code.
5. Visualiser et comparer avec des métriques standard.
6. Construire un outil interactif de test en temps réel.
7. Analyser l'influence de l'architecture et des caractéristiques du code.

## Littérature (PDF dans papers/<catégorie>/ ; papiers fichés : voir notes/ et methods/)
Catégories et liste complète (70 papiers) : papers/README.md. Ci-dessous, les 8 papiers de départ.
Fondations MIA sur LLM :
- mia-scores-logprobs/carlini2021-extracting-training-data.pdf : Carlini et al., arXiv 2012.07805 (scores loss, zlib).
- mia-scores-logprobs/mattern2023-neighbourhood-comparison.pdf : Mattern et al., arXiv 2305.18462
  (comparaison avec des voisins perturbés, le plus proche de l'idée CodeTrace).
- mia-scores-logprobs/shi2024-min-k-prob.pdf : Shi et al., arXiv 2310.16789 (Min-K% Prob, WikiMIA).
- mia-scores-logprobs/zhang2025-min-k-plus-plus.pdf : Zhang et al., arXiv 2404.02936 (Min-K%++).
- mia-evaluation/duan2024-do-mias-work.pdf : Duan et al., arXiv 2402.07841 (biais de distribution temporelle).
Spécifique au code :
- mia-code/wan2024-code-completion-mia.pdf : Wan et al., arXiv 2404.14296 (MIA sur modèles de complétion de code).
- memorisation/alkaswan2024-memorisation-code.pdf : Al-Kaswan et al., arXiv 2312.11658 (mémorisation dans les LLM de code).
- mia-code/jiang2025-advprompt-mia-code.pdf : Jiang et al., arXiv 2511.15107 (MIA code par prompts perturbés).
Non trouvé : un papier de l'équipe encadrante (Maity et al.) sur l'audit d'API LLM via les
token probabilities. Référence exacte à obtenir auprès des encadrants. Trouvé à la place :
mia-code/maity2026-code-provenance.pdf (arXiv 2611.09177, Min-K% sur code, GPT-5, Gemini 2.5...).
Ne pas citer de chiffre ou de conclusion d'un papier tant qu'il n'a pas de fiche dans notes/.

## Règles méthodologiques
- Membres vs non-membres : toujours documenter comment le label est obtenu
  (date de cutoff du modèle, date du commit, dataset public connu comme The Stack).
- Se méfier du biais temporel : un classifieur qui sépare "vieux code" et
  "code récent" sans MIA est une baseline obligatoire.
- Métriques : AUC-ROC, TPR @ 1% et 5% FPR, avec intervalles de confiance (bootstrap).
- Tests statistiques explicites (Wilcoxon / permutation) quand on compare deux méthodes.
- Chaque résultat chiffré du rapport doit pointer vers un fichier dans results/ et une config.
- Seeds fixées, configs versionnées, aucun chiffre recopié à la main.
- Les décisions méthodologiques sont consignées dans notes/decisions.md avec leur justification.

## Contraintes d'accès aux modèles
- Vérifier pour CHAQUE modèle si l'API renvoie les logprobs, et si c'est sur le prompt ou
  seulement sur la complétion. Consigner la réponse (avec source et date) dans docs/model_access.md.
- Point critique à vérifier en premier : les scores type loss / Min-K% / Min-K%++ demandent les
  logprobs des tokens du code fourni en entrée. Les API fermées (OpenAI, Gemini) semblent ne les
  donner que sur les tokens générés ; si c'est confirmé, il faudra une autre méthode pour elles
  (par exemple scorer une complétion du code).
- Modèles open-weights (Mistral, LLaMA, DeepSeek) : accès complet aux logits via
  vLLM / transformers, ou via un provider qui expose les logprobs du prompt.
- Ne jamais commiter de clés API. Elles vivent dans .env (ignoré par git).
- Toujours estimer le coût d'un run API avant de le lancer et le signaler.

## Structure du repo (dossiers créés, vides pour l'instant)
- data/raw, data/processed : datasets, hors git (voir data/README.md)
- src/codetrace/data : collecte, filtrage, déduplication
- src/codetrace/perturb : perturbations de code (renommage, reformatage, réordonnancement, commentaires...)
- src/codetrace/models : wrappers unifiés par modèle, renvoient des logprobs par token
- src/codetrace/attacks : scores MIA (loss/perplexity, zlib, Min-K%, Min-K%++, comparaison perturbée)
- src/codetrace/eval : métriques, bootstrap, tests stats
- tests/ : tests pytest
- experiments/ : configs YAML + scripts de lancement
- results/ : sorties brutes (jsonl) + tableaux agrégés ; les gros fichiers bruts restent hors git
- app/ : outil interactif (Streamlit ou Gradio, à choisir)
- docs/ : documentation technique (model_access.md)
- notes/ : journal, décisions, related work, fiches de lecture
- papers/ : PDF des papiers (hors git), rangés par catégorie (papers/<catégorie>/, voir
  papers/README.md). La liste fait foi dans papers/papers.toml ;
  `uv run python scripts/download_papers.py` les télécharge.
- scripts/ : utilitaires (téléchargement des papiers...)
- report/ : rapport LaTeX. report/template/ = template ECE d'origine (jamais modifiée),
  report/report.toml = métadonnées (auteurs, encadrants), report/V1/, V2/... = versions
  successives générées par /build-report (ne jamais modifier une version déjà livrée).

## Conventions de code
- Python 3.11+, uv pour l'environnement (pyproject.toml), ruff + pytest.
- Fonctions pures et testées pour les scores MIA (tests unitaires sur cas jouets).
- Cache disque de toutes les réponses API dans .cache/ (clé = modèle + hash du prompt) :
  on ne paie jamais deux fois.
- Logs d'expériences dans results/<date>_<nom>/ avec la config copiée.

## Comment travailler avec Claude ici
- Pour toute nouvelle expérience : passer d'abord en plan mode, valider le protocole, puis coder.
- Mettre à jour notes/journal.md à la fin de chaque session (/session-end).
- Plan de travail : todo.md (trois étapes séquentielles depuis le meeting du 2026-11-16 : 10 papiers lus, état de l'art + tableau comparatif, Gantt sur Notion). Cocher les
  tâches faites et l'ajuster quand le projet évolue.
- Nouveau papier : /new-paper <chemin PDF ou lien arXiv>.
- Nouvelle version du rapport : /build-report (option --dry-run pour voir le plan d'intégration).
  Commiter les notes et résultats avant : le delta se calcule depuis le commit de la version précédente.
- Style d'écriture : pas de tirets cadratins dans les textes rédigés.
