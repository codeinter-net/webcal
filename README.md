# WebCal — Générateur de calendriers personnalisables

WebCal est une application web gratuite et open source permettant de créer des calendriers personnalisés destinés à l'impression. Elle fonctionne directement dans le navigateur, sans compte utilisateur, sans publicité, sans framework et sans serveur applicatif.

## Fonctionnalités

- Formats A5, A4, A3, A2 ou dimensions libres, en portrait ou paysage.
- Choix des mois et années de début et de fin, y compris sur plusieurs années.
- Personnalisation des marges, couleurs, bordures, polices, tailles et positions.
- Présentation en colonnes mensuelles alignées en haut.
- Jours fériés nationaux français, saints du jour et numéros de semaine ISO 8601.
- Nombre de jours écoulés et restants dans l'année.
- Affichage des quatre principales phases lunaires.
- Vacances scolaires des zones A, B et C, sous forme de bandes colorées, avec saisie manuelle des périodes.
- Sauvegarde locale des paramètres et import/export au format JSON.
- Impression ou export PDF via le navigateur.

## Utilisation

WebCal est une application web autonome, entièrement développée en HTML, CSS et JavaScript.

Elle ne nécessite aucune installation, aucune dépendance externe, aucune base de données et aucun traitement côté serveur.

Il suffit de copier les fichiers dans un répertoire accessible depuis un serveur web, local ou distant, puis d'ouvrir la page index.html dans un navigateur.

L'ouverture directe des fichiers HTML (protocole file://) est déconseillée, car certains navigateurs ne garantissent pas le partage du stockage local (localStorage) entre les différentes pages de l'application.

Aucun accès à Internet n'est nécessaire pour une utilisation locale.

Les paramètres sont conservés dans le navigateur, sans transmission à un serveur. Utilisez l'export JSON pour les sauvegarder ou les transférer vers un autre navigateur.

## Organisation du code

| Fichier | Rôle |
| --- | --- |
| `index.html` | Formulaire de paramétrage |
| `calendrier.html` | Page de génération et d'impression |
| `parametres.js` | Paramètres par défaut et stockage local |
| `formulaire.js` | Gestion du formulaire et import/export JSON |
| `calendrier.js` | Génération du calendrier dans le DOM |
| `dates.js` | Calculs calendaires |
| `saints.js` | Dictionnaire des saints du jour |
| `style.css` | Styles de l'application |

Le calendrier est construit en JavaScript natif, avec des éléments positionnés en coordonnées absolues et des dimensions exprimées en millimètres.

## Limites et conventions

- Les phases lunaires sont calculées à partir d'un cycle moyen : leurs dates sont approximatives.
- Les jours fériés correspondent au calendrier national français, hors particularités locales.
- Les vacances scolaires sont saisies manuellement, à raison d'une période par ligne (`J/M-J/M`). Les bornes sont inclusives et les périodes se répètent chaque année pour les calendriers pluriannuels.
- Les polices disponibles dépendent du navigateur et du système. La saisie manuelle reste possible.
- Les positions des informations étant indépendantes, il appartient à l'utilisateur d'ajuster les tailles et positions pour éviter les chevauchements.

## Développement

WebCal a été conçu à partir d'un cahier des charges détaillé rédigé par son auteur. Le code a été généré avec l'assistance de ChatGPT, puis testé et ajusté au fil de plusieurs itérations.

Les suggestions, signalements de problèmes et contributions sont les bienvenus via les Issues et Pull Requests de GitHub.

## Licence

WebCal est un logiciel libre distribué sous licence GNU General Public License version 3 (GPL-3.0).

Vous êtes libre d'utiliser, de copier, de modifier et de redistribuer ce logiciel, y compris à des fins commerciales, dans le respect des conditions de cette licence.

Toute version dérivée distribuée doit rester sous licence GNU GPL v3 et son code source doit être mis à disposition conformément aux conditions de cette licence.

Ce logiciel est fourni sans aucune garantie.

Le texte intégral de la licence est disponible dans le fichier LICENSE ainsi que sur le site officiel du projet GNU.

## Données tierces

Les données du calendrier des saints contenues dans le fichier saints.js sont issues de la page Wikipédia Calendrier des saints en France.

Ces données ont été adaptées pour les besoins de l'application et sont distribuées sous licence Creative Commons Attribution – Partage dans les mêmes conditions 4.0 International (CC BY-SA 4.0).

Les auteurs du contenu original sont identifiables dans l'historique de la page Wikipédia.
