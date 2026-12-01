# Lot du 01/12/2026 — barre des familles (8 fichiers à mettre en ligne)

*Préparé le 01/12/2026 par Claude (compte Kampus, projet « 00 - Atelier MDT »), à partir de `02 - SITE/site - dernière version/fichiers` (dépôt GitHub du 30/11, commit `41b4ec9`). Rien n'a été déposé sur GitHub.*

## Ce que le lot apporte

Décision d'Antoine du 01/12 : garder le site tel qu'il est et y ajouter une barre des quatre familles, avec l'option « la famille suit le visiteur ».

- **Offres et Rentabilité** : le bloc « Aller directement à » reste à sa place. Dès qu'il sort de l'écran, une barre des quatre familles se fige sous le menu. Elle mène à la section voulue et surligne la famille en cours de lecture.
- **Les quatre pages d'exemples** : la barre est là dès le haut de page, reste collée sous le menu en descendant, et mène à la page d'exemples de chaque famille. La famille de la page est surlignée.
- **Exemples (la liste)** : même barre, cachée tant que les quatre cartes sont à l'écran.
- **La famille suit le visiteur** : tant qu'une famille est en cours de lecture, les entrées Offres, Exemples et Rentabilité du menu mènent droit à cette famille. Sans famille en cours (haut de page, « Comment ça se passe »), elles retrouvent leur lien habituel. L'entrée de la page où l'on se trouve ne change jamais.
- Libellés : Automatisation, Veille, Tableaux de bord, Accompagnement IA ; sous 620 px de large : Automatisation, Veille, Données, IA.

## Les fichiers

| Fichier | Ce qui change |
|---|---|
| `offres.html`, `rentabilite.html`, `exemples.html`, `exemples-automatisation.html`, `exemples-veille.html`, `exemples-donnees.html`, `exemples-ia.html` | trois ajouts par page : un bloc de styles « BARRE DES FAMILLES » à la fin des styles, la barre juste après l'en-tête de page, un script avant le bloc Cloudflare. Aucun autre caractère ne change. |
| `sitemap.xml` | date des sept pages : 2026-12-01. Il part du sitemap en ligne, celui du reliquat du 30/11. |

Le menu, les textes, les prix, les adresses et les 35 autres pages ne changent pas. Aucun stockage dans le navigateur (ni cookie, ni stockage local) et aucune requête nouvelle : rien à ajouter aux mentions légales ni au registre des traitements.

## Mise en ligne

Déposer les 8 fichiers à la racine du dépôt (Add file → Upload files → Commit), sans ce LISEZ-MOI. Ensuite : remplacer ces 8 fichiers dans `02 - SITE/site - dernière version/fichiers`, puis ranger ce dossier dans `02 - SITE/_archive`.

Pour revenir en arrière : redéposer les sept pages de `02 - SITE/site - dernière version/fichiers` tant qu'elles n'ont pas été remplacées, ou retirer de chaque page les trois blocs ajoutés.

## Contrôles faits le 01/12

- **Rien d'autre ne change** : une fois les trois ajouts retirés, chaque page est identique à l'original, octet pour octet (7 sur 7). Texte visible identique sur les 7 pages.
- **Navigateur** (Chromium, site servi en local, police Manrope chargée) : 1 140 contrôles, 0 échec, sur 17 largeurs de 320 à 1 440 px — position de la barre sous le menu, apparition, famille surlignée, clics, arrivée par ancre, menu qui suit la famille et revient à l'origine, menu du téléphone, page sans JavaScript, impression.
- **Liens** : 245 liens internes des 7 pages, 0 cassé ; les 10 ancres qui mènent à ces pages depuis le reste du site arrivent à un contenu lisible, sous le menu et la barre.
- **Accessibilité** : axe-core, aucune infraction avant ni après, sur ordinateur et téléphone. Lighthouse 13.6.0 sur 4 pages : accessibilité 100, SEO 100, bonnes pratiques 96, performance 99 à 100 — identiques avant et après.
- **Contre-vérification** : relecture indépendante en deux passes, avec ses propres contrôles (environ 6 500). Première passe : « bon avec réserves », cinq corrections reprises dans ce lot. Seconde passe sur le lot corrigé : « bon à mettre en ligne ».
- **Site en ligne** : le sitemap en ligne lu le 01/12 est celui du reliquat du 30/11.

## Limites connues

- Essais faits sur Chromium seulement : Firefox et Safari (iPhone) ne sont pas essayés. À regarder à la main après la mise en ligne.
- Sur `exemples.html`, dans une fenêtre très haute, la barre n'apparaît pas : la page est trop courte pour que les quatre cartes sortent de l'écran.
- Sur Offres et Rentabilité, la barre ne s'atteint pas au clavier en avançant avec Tab depuis le haut de page ; le bloc « Aller directement à » donne les mêmes liens.
- Avec un texte très agrandi (150 % et plus), la barre défile horizontalement ; la famille surlignée est ramenée dans le champ.
- Pas de barre sur l'accueil, Qui suis-je, le contact ni les réalisations.
- Relevés au passage, antérieurs au lot et non corrigés : le menu s'imprime sur six pages ; le défilement reste animé quand le visiteur a demandé moins d'animations.

## Empreintes SHA-256 (16 premiers caractères)

| Fichier | Empreinte |
|---|---|
| `exemples-automatisation.html` | `715019bf72967180…` |
| `exemples-donnees.html` | `ab080be0dae5996b…` |
| `exemples-ia.html` | `5ca50b7e80f1ec34…` |
| `exemples-veille.html` | `a1a9e4042fac42ae…` |
| `exemples.html` | `98a0ffb31e793efc…` |
| `offres.html` | `f42aeefc7675b0c6…` |
| `rentabilite.html` | `c06c4d2ac1ed3800…` |
| `sitemap.xml` | `08e629eaa3fb7790…` |
