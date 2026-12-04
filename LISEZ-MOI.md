# Lot du 01/12/2026 (2) — pied de page, réalisations par famille, la famille suit le visiteur

Préparé le 01/12/2026, recontrôlé et retouché le 04/12/2026 (voir « Version du 04/12 » en fin de document). À déposer à la racine du dépôt GitHub du site, en remplacement des fichiers du même nom. **Ne pas déposer ce LISEZ-MOI.**

## À savoir avant de déposer

- **42 fichiers** : 41 pages HTML et `sitemap.xml`. Aucun fichier à supprimer, aucun nouveau fichier.
- **Base du lot** : le site tel qu'il est en ligne — dépôt du 30/11, reliquat du 30/11 et lot « barre des familles » du 01/12. Recontrôlé le 04/12 à 15 h 30 : les 42 pages, `sitemap.xml` et `robots.txt` en ligne sont identiques à la base du lot, octet pour octet (dernière mise en ligne : 01/12 à 13 h 35). Si une page est modifiée sur GitHub avant le dépôt, me le dire : le lot l'écraserait.
- `404.html` n'est pas dans le lot : elle n'a ni menu ni pied de page, elle reste telle quelle.
- Rien à ajouter aux mentions légales ni au registre des traitements : aucun stockage dans le navigateur, aucun outil nouveau, aucune donnée collectée.

## Ce que le lot change

**1. Pied de page (41 pages).** La ligne unique est remplacée par un plan du site en quatre colonnes, identique sur toutes les pages, et une ligne basse.

| Offres | Preuves | Atelier MDT | Contact |
|---|---|---|---|
| Traitement automatisé des demandes | Les huit réalisations | Qui suis-je | Échanger 30 minutes |
| Veille en abonnement | Les 22 exemples | Questions fréquentes | antoine@atelier-mdt.fr |
| Tableaux de bord et études | Les démonstrations | Articles | 07 43 68 80 97 |
| Accompagnement IA | Les deux brochures | Organismes de formation | LinkedIn, Malt, Fiche Google |
| Tous les prix | | | Rennes et à distance |
| Ce que ça rapporte | | | |

Ligne basse : « Atelier MDT · Automatisation · Veille · Tableaux de bord · Accompagnement IA », Mentions légales, CGV. Quatre colonnes au-dessus de 760 px de large, deux en dessous, une seule sous 360 px. Tous les liens de l'ancien pied de page sont repris.

**2. Réalisations par famille (`realisations.html`).** Chaque carte porte sa famille à côté de son numéro (« RÉALISATION 04 · VEILLE »). Rien n'est masqué, l'ordre des cartes ne change pas. Quand on arrive par `realisations.html#famille-auto`, `-veille`, `-data` ou `-ia`, la page s'ouvre sur la première carte de la famille et les cartes de cette famille sont encadrées en ambre.

| Famille | Cartes |
|---|---|
| Automatisation | 01, 02, 03 |
| Veille | 04 |
| Tableaux de bord et études | 05, 07, 08 |
| Accompagnement IA | 06 |

**3. La famille suit le visiteur, sur 24 pages de plus.** Sur les 8 fiches de réalisation, les 10 démonstrations et les 6 articles, les entrées Réalisations, Offres, Exemples et Rentabilité du menu mènent à la famille de la page. Exemple : depuis la démonstration de veille, « Offres » ouvre l'offre de veille, « Rentabilité » le calcul de la veille, « Réalisations » la réalisation de veille. Sur les 7 pages qui portent la barre des familles, l'entrée Réalisations suit désormais elle aussi.

| Famille | Pages |
|---|---|
| Automatisation | fiches 01, 02, 03 · `exemple-automatisation` · articles « demandes de devis » et « tâches répétitives » |
| Veille | fiche 04 · `exemple-veille` · article « tendances du secteur » |
| Tableaux de bord et études | fiches 05, 07, 08 · les 7 `exemple-tableau-de-bord-…` · article « tableau de bord des ventes » |
| Accompagnement IA | fiche 06 · `exemple-accompagnement-ia` · articles « consigne IA » et « IA laissée tomber » |

**4. Annexes.** Ancre `#demonstrations` sur le bloc « Essayer en direct » de `exemples.html` (cible du lien « Les démonstrations ») ; arrêt de l'ancre `#brochure` de l'accueil sous le menu ; `sitemap.xml` : seule la date de `realisations.html` passe au 04/12, jour prévu du dépôt (c'est la seule page dont le corps change).

## Contrôles faits

- Reconstitution inverse : en retirant les ajouts, les 41 pages redeviennent identiques à la version en ligne, octet pour octet.
- 7 409 contrôles dans le navigateur, 0 échec : pied de page sur 41 pages à 19 largeurs (320 à 1 440 px), menu et destination des 24 pages, page Réalisations, pages à barre, liens du pied de page, sans JavaScript, impression.
- Image de chaque page hors pied de page identique avant et après, à 3 largeurs (126 comparaisons) ; seule `realisations.html` change, comme prévu.
- 1 419 liens internes contrôlés, aucune cible manquante. Les six PDF liés (deux brochures, trois programmes, CGV) répondent sur le site en ligne (contrôle du 04/12).
- Accessibilité (axe-core) : 14 défauts avant, 14 après, aucun nouveau. Lighthouse identique avant et après sur 4 pages.
- Contre-vérification par un relecteur indépendant, deux passes : « bon avec réserves » puis, après corrections, « bon à mettre en ligne ».
- 04/12 : fichiers du Drive comparés aux fichiers produits (identiques), nombres du pied de page recomptés sur les pages (8 réalisations, 22 exemples, 10 démonstrations, 2 brochures), aucune phrase du site ne décrit l'ancien pied de page, puis toute la série de contrôles rejouée sur la version retouchée.

## Limites connues

- Contrôlé sur Chromium seulement, pas sur Firefox ni Safari.
- À l'arrivée sur `realisations.html#famille-…`, Chrome donne le focus à la première carte : elle porte un double encadré, les autres cartes de la famille un encadré simple.
- En texte très agrandi (×1,5 et plus) sur téléphone, certains mots du pied de page sont coupés ; c'est le choix qui évite un défilement horizontal de la page.
- « huit », « 22 » et « deux » sont écrits dans le pied de page des 41 pages : à une neuvième réalisation ou un vingt-troisième exemple, les 41 pages sont à régénérer (le générateur est sur le Drive, dans `02 - SITE/Claude outputs`).
- Déjà présent avant ce lot, non corrigé : à la toute première visite sur connexion lente, une arrivée directe sur une ancre d'Offres ou de Rentabilité peut s'arrêter au mauvais endroit, parce que la police se charge pendant le défilement animé.

## Revenir en arrière

Redéposer les fichiers de la version précédente (dossier `site - dernière version/fichiers`, complété du reliquat du 30/11 et du lot « barre des familles » du 01/12), ou annuler le dépôt dans GitHub.

## Version du 04/12

Trois retouches depuis la version du 01/12, qui n'a jamais été déposée ; ses fichiers remplacés sont dans `02 - SITE/_archive`.

- Cartes 05, 07 et 08 de `realisations.html` : l'étiquette « DONNÉES ET ÉTUDES » devient « TABLEAUX DE BORD ET ÉTUDES », le même nom que dans le pied de page et que l'article 8 des CGV. Le lot n'emploie plus qu'un nom pour cette famille.
- L'étiquette passe sous le numéro en dessous de 560 px de large (480 px avant), pour que « Voir les n pièces » reste sur sa ligne avec ce libellé plus long.
- `sitemap.xml` : date de `realisations.html` au 04/12 au lieu du 01/12.

Treize fichiers changent : `realisations.html`, `sitemap.xml` et onze pages dont seul un commentaire du script change (fiches 05, 07, 08, les sept `exemple-tableau-de-bord-…`, l'article « tableau de bord des ventes »).

## Empreintes des fichiers (SHA-256, 16 premiers caractères)

```
9aeab3bf5d5ca41a article-automatiser-demandes-de-devis.html
544e9433da0b8729 article-cout-taches-repetitives.html
ade37712edc534c7 article-ecrire-une-consigne-ia.html
530eb23e44d1de28 article-ia-equipe-laisse-tomber.html
c2167f75b889f40b article-tableau-de-bord-ventes.html
7a594fc266323c81 article-veille-tendances-secteur.html
d3a597c4f47f702c articles.html
cb0af9768c22c404 cgv.html
161906435052a8c9 contact.html
4829c7ca2da5cc6c exemple-accompagnement-ia.html
6e7444d1802abbd5 exemple-automatisation.html
f6806c1f52c29147 exemple-tableau-de-bord-avocats.html
ba00da4a4e7af8ae exemple-tableau-de-bord-coiffure.html
38012d75c9281c84 exemple-tableau-de-bord-electricien.html
10c34074500a5745 exemple-tableau-de-bord-fleuriste.html
cd761de011d70cca exemple-tableau-de-bord-kine.html
406417b3efbcd9a5 exemple-tableau-de-bord-paliers.html
0a6362f7ff1e3d2f exemple-tableau-de-bord-restaurant.html
0b9a20fc60cf77ff exemple-veille.html
1ccc1854148a104d exemples-automatisation.html
f3614b1c6772b205 exemples-donnees.html
5372fe66aeb39e0c exemples-ia.html
30f07e62441ee3d0 exemples-veille.html
623b5f59f339ca53 exemples.html
e3a9fc949e6959bc formations.html
4170814a08763bb9 index.html
3ed72787ac3dbfc9 mentions-legales.html
2660ee420460f636 merci.html
10337c9a25e98e9d offres.html
c70d2f6862bc1893 questions.html
e21446de01181a55 qui-suis-je.html
c08184f767774f30 realisation-01-anniversaires.html
fe3c9d7cd0dd598e realisation-02-devis-b2b.html
95772a2b66e11a27 realisation-03-lots.html
11924f6149c2ae2e realisation-04-veille.html
0f65f4acce96f6ba realisation-05-data.html
c7739c879e537b59 realisation-06-ia.html
0d6a5fc52af3da63 realisation-07-granites.html
e017ef76ea0f9fea realisation-08-benchmark.html
0db036fb92f65c73 realisations.html
441de6934b44da55 rentabilite.html
d016626d631be10d sitemap.xml
```
