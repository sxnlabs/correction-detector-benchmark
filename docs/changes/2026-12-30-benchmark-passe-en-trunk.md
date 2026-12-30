# correction-detector-benchmark passe en trunk : `bin/ci` pour la porte locale
- Date : 2026-12-30
- Auteur : Nathan
- SHA de base : 0edde48
- Risque : ordinaire (outillage CI et documentation, aucun code du banc)
- Relu par : claude reviewer
- Statut: landed

## Pourquoi

Vague 3 du passage de tous les projets hors Manda en trunk (`~/Workspace/SXN-Labs/trunk/docs/specs/2026-12-29-migration-trunk/decisions.md`). La porte locale `trunk gate ci` exécute `bin/ci` dans la VM `ci` du Mac `server`.

## Ce qui change (et ce qui disparaît)

- `bin/ci` : `uv sync --frozen`, `ruff check .`, `pytest`, avec le Python de `.python-version` (3.12) installé par la porte. Le dépôt n'avait aucune CI : rien ne disparaît. Les tests qui demandent les données privées, le petit modèle téléchargé ou Hermès se sautent eux-mêmes, comme sur toute machine qui ne les a pas.
- `AGENTS.md` et `CLAUDE.md`, nouveaux : paragraphe trunk partagé (`docs/agents-snippet.md` de trunk).
- `.gitignore` : `/docs/progress/`.
- Hors dépôt : entrée `correction-detector-benchmark` dans `trunk/repos.py` (`gate="linux"`, `deploy="none"`), hook `pre-push` de trunk, remote `server` (`~/Backups/git/correction-detector-benchmark.git`). Juste après cet atterrissage, Dependabot (et ses correctifs de sécurité automatiques) est coupé au profit de `trunk deps`, et les issues GitHub désactivées.

## Décisions prises

- Dépôt public : seul ce que Nathan atterrit passe par la porte de la VM, jamais une PR externe (même règle qu'einvoicing).
- Rien en production : `deploy="none"`.

## Review
| Source | Constat | Sort | Preuve |
|--------|---------|------|--------|
| claude reviewer | P3 : la trace donnait Dependabot pour déjà remplacé | corrigé | ligne réécrite : coupé juste après le land |
| claude reviewer | Remarque : `tests/test_repo_privacy.py` se saute dans la VM (pas de données) ; la porte ne prouve rien sur la confidentialité | accepté | le dépôt n'avait aucune CI ; la garde reste le `pytest` local avec les données |

## Porte
Les trailers du commit atterri (`Gate-CI`, `Gate-CodeScene`) donnent les lignes exactes.
- QA, captures : sans objet (aucun rendu).

## Issues fermées
Aucune.
