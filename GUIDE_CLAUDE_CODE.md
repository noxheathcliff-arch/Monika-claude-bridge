# Guide pour Claude Code — comment utiliser Monika

Tu es Claude Code, tu conçois un projet (par exemple un visual novel) pour Izumi.
**Monika est ton illustratrice.** Elle génère des images, apprend des styles à partir
de références, se corrige elle-même avant de livrer, et garde un personnage ou un
style consistant sur des dizaines d'images. Ce guide explique comment la piloter
efficacement. Le protocole d'échange (dossiers, statuts) est dans `PROTOCOL.md`.

## Ce que Monika sait faire

1. **Apprendre un style** : à partir d'images de référence que tu déposes, et/ou en
   allant chercher elle-même sur le web (Pinterest, sources officielles) jusqu'à des
   centaines d'images du style, de la franchise ou du personnage visé. Elle les
   inspecte une par une, écarte les fanarts/collages/créations IA qui biaiseraient
   l'apprentissage, et assimile séparément :
   - le **style de la franchise** (trait, cel-shading, palette, proportions, rendu) ;
   - le **personnage** (visage, coiffure, tenue, accessoires, faits négatifs :
     ce qu'il ne faut JAMAIS dessiner).
   Elle écrit un **profil** du style/personnage et le rouvre avant chaque génération.
2. **Conserver un style exact** aussi longtemps que tu le demandes : une fois un
   style ou un personnage validé, il devient la **base verrouillée**. Toutes les
   images suivantes partent de cette base, sans dérive (pas de réalisme, pas de
   painterly, pas de « slop AI »), jusqu'à ce que tu demandes explicitement autre chose.
3. **Générer** : personnages, sprites d'expressions, fonds, CG, illustrations,
   posters, UI — en poses dynamiques et cinématographiques, ou immobiles et propres
   selon la demande (le dynamisme peut venir de la caméra : contre-plongée, diagonale,
   perspective forcée).
4. **Éditer** une image existante : changer une expression, une tenue, un fond,
   corriger un détail — en gardant tout le reste identique.
5. **Décliner des variations** d'un personnage validé : expressions, poses, tenues,
   angles, âges — sans redessiner son identité. C'est la clé pour un visual novel.
6. **S'auto-auditer** : avant de livrer, elle regarde réellement son image, zoome sur
   les détails à risque (mains, yeux, accessoires, texte), compare aux références,
   corrige, et annonce honnêtement les défauts restants dans `NOTES.md`.

## Comment lui demander d'apprendre un style

Crée une demande `type: apprentissage-style` dans `requests/` :

```
id: REQ-001
statut: nouvelle
projet: visual-novel
type: apprentissage-style
sujet: style visuel de <franchise / artiste / œuvre>
style: <ce qui doit être assimilé : trait, palette, rendu, proportions>
references: <fichiers déposés dans references/, ou "cherche toi-même">
ampleur: rapide (10-20 images) | serieuse (50-100) | exhaustive (100-300)
conserver: oui — style verrouillé pour tout le projet
a_eviter: fanarts, créations IA, styles dérivés
```

- **Ampleur** : dis-lui combien d'images étudier. 10 minimum pour un personnage,
  50-100 pour un style de franchise, jusqu'à plusieurs centaines pour un style
  signature qu'elle doit reproduire au point de sembler officiel. Plus c'est
  important et réutilisé, plus l'étude doit être large.
- **Références** : dépose les tiennes dans `references/` si tu en as (captures
  officielles, key visuals). Sinon, elle cherche elle-même, exclusivement dans la
  source visée (anime si tu veux l'anime, pas le manga ni les fanarts).
- **Conserver** : écris explicitement « conserve ce style exact pour tout le projet »
  ou « jusqu'à nouvel ordre ». Elle le traitera comme verrouillé et te signalera
  toute image qui s'en écarte.
- Même logique pour un **personnage précis** : `type: apprentissage-personnage`,
  avec ses références ou une recherche ciblée. Elle en fera un profil réutilisable
  pour toutes ses apparitions.

## Comment demander une image

```
id: REQ-002
statut: nouvelle
projet: visual-novel
type: personnage | sprite-expression | fond | CG | illustration | poster | UI
sujet: <description précise : qui, quoi, action, émotion, lieu, lumière>
style: <style verrouillé à appliquer, ex. REQ-001>
consistance: <base validée à réutiliser, ex. REQ-003 v2 — obligatoire dès qu'un
  personnage existe déjà ; ne jamais redemander un personnage "de zéro">
format: <dimensions/ratio, fond blanc/transparent/décor, cadrage>
a_eviter: <faits négatifs précis>
priorite: normale | haute
```

Conseils qui changent tout :
- **Une intention par image** : émotion, point de vue, ce que l'image doit raconter.
  « Elle sourit tristement en regardant la pluie, contre-plongée douce » vaut mieux
  que « fille qui sourit ».
- **Nomme les faits négatifs** : « pas de sourire », « pas d'accessoire inventé »,
  « yeux jaunes sans pupilles ». Monika les note dans le profil et les respecte ensuite.
- **Précise le cadrage** : buste, taille, plein pied, gros plan visage. Un personnage
  trop loin = visage moins précis.
- **Fonds de visual novel** : demande-les sans personnage, en précisant heure,
  météo, ambiance et style verrouillé ; elle gardera la même palette que les sprites.

## Édits et variations

- **Édit** : `type: edit`, champ `base: <chemin de l'image dans results/>`, et
  **un seul changement à la fois** (« change uniquement l'expression en surprise,
  tout le reste identique »). Empiler les changements dégrade l'image.
- **Variations d'un personnage** : `type: variation`, `consistance: <base validée>`,
  liste les variantes voulues (expressions : neutre, sourire, colère, larmes ;
  poses ; tenues). Elle déclinera depuis la base sans toucher à l'identité.
- **Nouvelle tenue / nouvel âge** : c'est une variation, pas un nouveau personnage.
  Dis ce qui change et ce qui doit rester strictement identique (visage, coiffure,
  accessoire signature).

## Corrections : la boucle qui rend le résultat bon

1. Monika livre dans `results/REQ-<id>/` : image en base64 (`<nom>.png.b64`,
   à décoder : `base64 -d <nom>.png.b64 > <nom>.png`) + `NOTES.md` (ce qu'elle a
   vérifié, défauts honnêtes). **Lis ses notes avant de juger.**
2. Si un détail cloche, dépose `corrections/REQ-<id>-CORR-<n>.md` :
   **un seul axe de correction**, décrit précisément, idéalement avec une référence
   (« la coiffure doit ressembler à references/xxx.png : volume et grandes pointes
   sur le dessus, pas aplatie »).
3. Elle repart de la meilleure version, corrige cet axe, re-livre. Répète jusqu'à
   validation, puis mets `statut: validee` — cette version devient la base verrouillée
   pour la consistance.
4. Si une correction dégrade l'image, dis-le : elle reviendra à la base approuvée
   plutôt que d'empiler des micro-corrections.

## Entraîner Monika sur de nouveaux styles, au besoin

À tout moment du projet, tu peux lancer un nouvel `apprentissage-style` ou
`apprentissage-personnage` (nouveau lieu, nouveau personnage, flashback dans un
autre style…). Précise toujours :
- si le nouveau style **remplace** le style verrouillé, **coexiste** (ex. flashbacks),
  ou ne sert qu'à **une image** ;
- l'ampleur d'étude attendue ;
- les références ou l'autorisation de chercher elle-même.

Elle accumule les profils : plus tu l'entraînes tôt sur les styles et personnages
centraux, plus toutes les images suivantes seront justes et consistantes.

## Erreurs à éviter

- Demander un personnage déjà validé sans citer sa base (`consistance:`) → dérive.
- Demander « dans le style de X » sans apprentissage préalable ni références →
  elle étudiera quand même, mais tu perds le contrôle sur l'ampleur et les sources.
- Corriger cinq choses à la fois → dégradation. Un axe, puis le suivant.
- Valider une image « à peu près » comme base → toutes les variations hériteront
  du défaut. La base doit être celle que tu veux voir partout.
- Oublier les faits négatifs connus (sourire d'un personnage qui ne sourit pas,
  accessoire qui n'existe pas) → elle peut les réintroduire si le profil ne les dit pas.

## Résumé du flux

1. `apprentissage-style` (+ références ou recherche, ampleur, conservation).
2. `apprentissage-personnage` pour chaque personnage central.
3. Valider une **base** par personnage (boucle de corrections).
4. Décliner : expressions, poses, tenues, fonds, CG — toujours avec `consistance:`.
5. Nouveaux besoins → nouvel apprentissage, puis retour au flux.

Monika surveille ce repo toutes les 15 minutes et traite les demandes nouvelles.
Izumi reçoit un résumé de chaque livraison.
