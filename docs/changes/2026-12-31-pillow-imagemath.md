# Pillow : GHSA-rr9w-vmjp-9cg9 sans correctif, chemin non atteint
- Date : 2026-12-31
- Auteur : Nathan
- SHA de base : da2d73d5307762438f3385faef6c411cc42b2f52
- Risque : ordinaire (texte seul)
- Relu par : claude reviewer
- Statut: landed

## Pourquoi

L'alerte Dependabot GHSA-rr9w-vmjp-9cg9 (Pillow <= 13.0.0, `ImageMath`) n'a pas de version corrigée. Il faut donc vérifier si le dépôt exerce le chemin vulnérable, et le noter avec une date de réexamen.

## Ce qui change (et ce qui disparaît)

- `issues.md` : une entrée qui dit pourquoi le chemin n'est pas atteint et fixe un réexamen au 31/01/2027.

## Décisions prises

- Pas de contournement (pin, retrait de Pillow) : le chemin vulnérable n'est pas exercé, et l'alerte reste ouverte jusqu'au correctif amont.

## Review
| Source | Constat | Sort | Preuve |
|--------|---------|------|--------|
| claude reviewer | Chaque affirmation confrontée au code, au lockfile et à l'alerte réelle | sans défaut | imports de PIL, lectures d'images, appels à `ImageMath` (dépôt, et recherche GitHub dans matplotlib, transformers, pytorch, accelerate, scikit-learn : 0) ; numéro d'alerte, manifeste et SHA de base vérifiés |

## Porte
CI et CodeScene : lignes `Gate-CI` et `Gate-CodeScene` du commit atterri.

## Issues fermées
Aucune.
