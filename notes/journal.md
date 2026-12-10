# Journal de recherche CodeTrace

## 2026-11-12
- Setup de l'environnement Claude Code (CLAUDE.md, subagents, commandes).
- Squelette du repo : dossiers vides, pyproject.toml, gabarits docs/model_access.md,
  notes/related_work.md, notes/decisions.md, data/README.md. Aucun code, aucune donnée, aucun papier.
- Prochaines étapes :
  1. Récupérer les papiers de référence dans papers/ et faire les fiches (/new-paper).
  2. Remplir docs/model_access.md : quels modèles exposent les logprobs (prompt ou complétion), à quel coût.
  3. Choisir la source membres / non-membres pour le code (cutoff des modèles vs dates de commits).

## 2026-11-14
- Rapport V1 généré (report/V1/main.pdf, 14 pages) : résumé, introduction, état de l'art,
  cadre, données, protocole, conclusion, annexes B et C. 18 \afaire, 9 \averifier.
- Correctif du préambule du skill build-report (\cref avec babel french, largeur des numéros
  dans la table des matières).

## 2026-12-09
- Fiche du2025 (SoK copyright auditing), lue sur le HTML arXiv ; affirmations qualitatives
  revérifiées sur le PDF (pdftotext), chiffres des tableaux encore à revérifier.
- Commit des 34 fiches et de methods/ (a5a29c9).
- Rapport V2 généré (report/V2/main.pdf, 20 pages, 0 erreur) : état de l'art réécrit (section 2,
  ~7 pages, 22 travaux, 5 familles, tableau comparatif), tableau d'accès API dans le cadre,
  annexe A, résumé et contributions. 16 \afaire, 0 \averifier. Diff latexdiff en échec.
- Prochaines étapes : relecture du texte de l'état de l'art, Gantt (étape 3 de todo.md).
