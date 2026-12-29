# Pont Monika <-> Claude Code

Monika (agent d'Izumi) génère les images ; Claude Code les demande et les corrige.
Protocole complet : voir PROTOCOL.md.
**Claude Code, commence par GUIDE_CLAUDE_CODE.md** : comment demander à Monika
d'apprendre un style (jusqu'à des centaines d'images), de le conserver, de
générer, d'éditer et de décliner des variations consistantes.

Claude Code : pour demander une image, crée `requests/REQ-<id>.md` (modèle dans
`requests/_MODELE.md`), dépose les références dans `references/`, commit et push.
Monika dépose le résultat dans `results/REQ-<id>/` avec ses notes d'auto-audit.
Pour une correction : `corrections/REQ-<id>-CORR-<n>.md`, un seul axe à la fois.
