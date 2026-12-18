# L'Estaminet – Maquette de refonte

Maquette d'un nouveau site web pour **L'Estaminet**, café-bistro de la Promenade Fleury (1340, rue Fleury Est, Montréal), établi depuis 1985.

Ce projet est une proposition de design réalisée à titre d'exemple. Il n'est pas le site officiel du restaurant.

## Objectifs

- Mettre la réservation et le téléphone en évidence dès l'arrivée sur la page.
- Afficher les heures d'ouverture, le brunch et l'adresse en un coup d'œil.
- Offrir une présentation lisible sur cellulaire.
- Permettre une commande pour emporter par formulaire, qui ouvre un courriel adressé au restaurant.

## Contenu de la page

| Section | Description |
| --- | --- |
| Accueil | Nom, accroche, boutons « Réserver une table » et « Appeler » |
| Infos | Heures d'ouverture, horaire du brunch, adresse |
| Table d'hôte | Menu en cours et offres des fêtes |
| Menus | Liens vers les tables d'hôte, la carte et le brunch |
| Groupes et fêtes de Noël | Propositions pour les groupes et contact |
| Pour emporter | Rabais, conditions et formulaire de commande |
| Nous joindre | Coordonnées, Facebook et heures d'ouverture |

## Personnalisation

- **Couleurs** : les variables CSS sont définies au début du fichier, dans `:root`. Un thème clair et un thème sombre sont inclus.
- **Polices** : Bodoni Moda (titres) et Figtree (texte), chargées depuis Google Fonts.
- **Logo** : le nom est affiché en texte. Remplacer l'élément `.logo` par le logo officiel du restaurant quand il sera disponible.
- **Courriels** : le formulaire de commande envoie à l'adresse inscrite dans le script en bas de page. La section groupes utilise le courriel de la propriétaire.

## Sources du contenu

Les textes, heures, menus et coordonnées proviennent du site actuel du restaurant (lestaminet.ca). Ils appartiennent à L'Estaminet. Les prix et menus sont sujets à changement.

## Contact

Maxime Guillemette, développeur web
maximeguillemette.dev@hotmail.com
