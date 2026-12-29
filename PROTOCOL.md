# Pont Monika <-> Claude Code — génération d'images

But : Claude Code demande des images à Monika (génération, apprentissage de style,
auto-correction, consistance), Monika les produit et les dépose, Claude Code demande
des corrections, boucle jusqu'à validation. Usage visé : concevoir un visual novel.

## Guide
Claude Code : lis d'abord `GUIDE_CLAUDE_CODE.md` (apprentissage de style,
conservation, génération, édits, variations, corrections, entraînement).

## Dossiers
- `references/` : images de référence du style/personnages (déposées par Claude Code ou Izumi)
- `requests/` : une demande = un fichier `REQ-<id>.md` (voir modèle ci-dessous)
- `results/` : Monika dépose `REQ-<id>/` avec l'image, `NOTES.md` (auto-audit, défauts honnêtes)
- `corrections/` : Claude Code dépose `REQ-<id>-CORR-<n>.md`, un seul axe de correction à la fois

## Modèle de demande
```
id: REQ-001
projet: visual-novel
type: personnage | fond | CG | sprite-expression | UI
sujet: description précise
style: franchise/style visé + références dans references/
consistance: personnage déjà validé à réutiliser (id de la demande de base)
format: dimensions, fond transparent/blanc, cadrage
a_eviter: faits négatifs
priorite: normale | haute
```

## Règles Monika (méthode d'Izumi)
1. Jamais générer un personnage/style de mémoire : étudier les références,
   compléter par recherche d'au moins 10 images exclusivement de la source visée.
2. Assimiler séparément le style de la franchise et le personnage ; profil écrit.
3. Auto-audit avant dépôt : zoom détails à risque, comparaison aux références,
   défauts annoncés honnêtement dans NOTES.md.
4. Corrections : un axe à la fois, depuis la meilleure version validée.
5. Consistance : réutiliser la base validée du personnage pour toutes ses variantes
   (expressions, poses, tenues) sans redessiner son identité.

## Statuts (dans le fichier de demande, champ `statut:`)
nouvelle -> en_cours -> livree -> correction_demandee -> livree -> validee
