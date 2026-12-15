# espace-pilotage

> **Espace Grist clé en main.** Un document Grist prêt à l'emploi pour **piloter une équipe** : un écran de management visuel, les réunions, les projets et un tableau de bord d'indicateurs, reliés entre eux et au Système de design de l'État (DSFR).

Un **espace** est un document Grist complet — tables, formules, pages, widgets et réglages — à importer en une fois. Il assemble des widgets de la famille `grist-…` autour d'une manière de travailler. Chaque widget reste utilisable seul.

## À quoi ça sert

- **Voir d'un coup d'œil** où en est l'équipe : météo du jour, problèmes signalés et escaladés, actions en retard, prochaine réunion, projets à relancer.
- **Se réunir** avec un ordre du jour préparé par l'équipe, des notes, des décisions et un relevé d'actions.
- **Piloter les projets** de l'équipe avec leur plan d'action et leur journal.
- **Suivre les budgets** des projets et de leurs volets : montant alloué, dépenses prévues, engagées et payées, reste à engager, avec un détail réservé à l'équipe de chaque budget.
- **Mesurer** avec des indicateurs à seuils d'alerte, calculés sur les données du document.
- **Afficher** l'écran de management en grand, en mode affichage, pour le point quotidien.
- **Prioriser ensemble** : l'équipe répartit des points entre les chantiers proposés, le classement éclaire le choix des projets.
- **Voir les parties prenantes** de chaque projet : structures, porteurs et équipes reliés dans un graphe, et la position de chaque structure selon son influence et son intérêt.

## Ce que contient l'espace

| Page | Outil | Contenu |
| --- | --- | --- |
| **Éditeur du management visuel** | [grist-management](https://github.com/lab17bis/grist-management) | Écran d'équipe : chiffres clés, priorités et points chauds, signalements, actions, prochaine réunion, météo facultative. Deux niveaux : la page *Éditeur du management visuel* (niveau **Équipe**) et la page *Éditeur du pilotage (managers)* (escalades, arbitrages, tension de charge de chaque équipe). Tables `Meteo`, `Signalements`, `Priorites`, `Tensions_charge` et `Affectations` (équipes de chaque personne et managers) ; `Charge` (charge vécue) s'ajoute à la demande. |
| **Éditeur des réunions** | [grist-reunion](https://github.com/lab17bis/grist-reunion) | Ordre du jour, séance, compte rendu, suivi des actions. Tables `Reunions`, `Points`, `Decisions`, `Actions_reunion`. |
| **Éditeur des priorités** | [grist-consultation](https://github.com/lab17bis/grist-consultation) | Consultation de l'équipe en vote par points pour classer les chantiers. Tables `Consultations`, `Propositions`, `Criteres`, `Votes`, `Votants`. |
| **Indicateurs** | [grist-graphique](https://github.com/lab17bis/grist-graphique) | Tableau de bord d'indicateurs. Page *Éditeur des indicateurs* pour le modifier. |
| **Éditeur des projets** | [grist-projet](https://github.com/lab17bis/grist-projet) | Banque de projets, fiches projet, plans d'action, journal et règles d'accès. Tables `Projets`, `Actions`, `Journal`, `Documents`, `Personnes`, `Structures`, `Comptes`, `Parametres`. |
| **Éditeur des parties prenantes** | [grist-graphe](https://github.com/lab17bis/grist-graphe) | Graphe des projets, des structures et des personnes, reliés par les références des fiches projet (structure porteuse, porteurs, équipe, structures associées). Vue *Positions* selon les colonnes `Influence` et `Interet` des structures. |
| **Éditeur des budgets** | [grist-budget](https://github.com/lab17bis/grist-budget) | Enveloppes budgétaires rattachées aux projets et à leurs volets, lignes de dépenses et de recettes, reste à engager, niveau de communication de chaque budget. Tables `Budgets` et `Budget_lignes`, avec leurs règles d'accès. La fiche projet affiche le bloc *Budget du projet*. |
| **Éditeur de l'annuaire** | [grist-annuaire](https://github.com/lab17bis/grist-annuaire) | Personnes et structures du document : recherche, fiches, structures en arborescence, doublons et fusion, import CSV, archivage. Tables `Personnes`, `Structures` et `Comptes`, partagées avec les autres outils de l'espace. |

## L'installer en 2 minutes

1. **Télécharger** le fichier de l'espace :
   - [`espace-pilotage.grist`](https://github.com/lab17bis/espace-pilotage/raw/main/espace-pilotage.grist) : l'espace vide, prêt à l'usage ;
   - [`espace-pilotage-exemple.grist`](https://github.com/lab17bis/espace-pilotage/raw/main/espace-pilotage-exemple.grist) : le même, rempli de données fictives, pour essayer.
2. **L'importer dans Grist** : depuis l'accueil de votre espace Grist, *Ajouter › Importer un document*, puis choisissez le fichier.
3. **L'ouvrir** : les pages et les widgets sont déjà en place. Si Grist le demande, confirmez l'accès complet des widgets au document.
4. **Inviter l'équipe** (*Partager*), en éditeur pour celles et ceux qui saisissent.

Vous êtes propriétaire du document importé. Rien n'est installé ailleurs : les widgets sont des pages web publiques, qui lisent et écrivent dans votre document avec les droits de la personne connectée.

Les widgets sont chargés depuis leur **adresse stable** (`…/v1/`) : une évolution d'un widget ne modifie pas votre espace sans que vous l'ayez décidé.

## Le régler

- **Annuaire** : onglet *Réglages* du widget (champs prévus et personnalisés, types de structures, délai de conservation, mention d'information, règles d'accès). Cochez *Gestionnaire de l'annuaire* sur la fiche des personnes qui tiennent l'annuaire.
- **Management visuel** : bouton *Réglages* de l'écran (écrans et zones, rubriques de la météo, niveaux d'escalade, rotation de l'affichage).
- **Deux niveaux de management** : dans *Réglages › Général* de l'écran, section *Deux niveaux*, saisissez vos équipes, puis choisissez l'équipe de chaque vue (*Cette vue Grist*, puis *Enregistrer* en haut à droite de la vue Grist) ; dupliquez la page *Éditeur du management visuel* pour avoir une vue par équipe. La page *Éditeur du pilotage (managers)* est déjà au niveau Pilotage. La charge vécue s'active dans la même section (demandez d'abord l'avis de votre délégué à la protection des données).
- **Affectations et règles d'accès** : renseignez la table `Affectations` (une ligne par personne : adresse de son compte Grist, ses équipes, les équipes dont elle est manager), puis *Réglages › Données*, bouton *Installer les règles proposées*. Chaque personne lit alors ses équipes, l'équipe des managers ne reçoit que les escalades et la tension de charge, seuls les managers publient les priorités et qualifient la tension. Les règles ne sont pas posées d'avance : sans affectations, elles masqueraient tout aux éditeurs. Vérifiez avec *Voir en tant que*.
- **Réunions** : lien *Réglages* en bas du widget (instances, types de points, états des actions).
- **Projets** : lien *Réglages du suivi* (listes, couleurs, en-tête et pied de page).
- **Priorités** : bouton *Nouvelle consultation*, puis onglet *Gérer* (mode de vote, points par personne, échéance, visibilité des résultats).
- **Parties prenantes** : bouton *Réglages* du graphe (tables d'acteurs, sources de liens) ; ajoutez une table `Liens` depuis le widget pour saisir des liens à la main.
- **Indicateurs** : page *Éditeur des indicateurs*.
- **Budgets** : onglet *Réglages* du widget (catégories de dépenses, publication) ; les règles d'accès sont déjà installées, vérifiez-les dans *Réglages › Données*.

Les réglages sont enregistrés dans le document. Ils partagent les mêmes réglages d'en-tête et de pied de page.

## Relié d'emblée

Les deux fichiers `.grist` arrivent **reliés** : les noms saisis dans les réunions, les points, les actions, les signalements et la météo sont reliés à leur fiche de l'annuaire par des colonnes calculées (`…_fiche`, `Participants_fiches`), une action de réunion reprend le projet de sa réunion (`Actions_reunion.Projet`), et les propositions et votants de la consultation peuvent rejoindre l'annuaire. Le texte saisi est toujours gardé. Depuis les widgets, une action de réunion se reporte dans le plan d'action du projet, une proposition retenue lance un projet, et un signalement escaladé se propose à l'ordre du jour.

## Statistiques de visite et émargement

Chaque widget a un onglet *Statistiques* : les visites des pages du document (pages publiques et vues dans Grist) par jour, par heure et par page. Une mise en route d'un clic par document, puis un lien à coller ; rien qui identifie une personne. Le détail est dans le README de chaque widget.

L'onglet *Émargement* d'une réunion (grist-reunion) note les présents pendant la séance ; sans table `Presences`, il propose de la créer.

## Données et droits d'accès

Les votes de la page *Éditeur des priorités* portent l'adresse de leur auteur, visible des propriétaires dans la table `Votes`. L'espace contient aussi les **règles d'accès** de grist-projet, qui protègent les projets restreints. Elles ne concernent que les tables de projets. L'annuaire y ajoute le rôle *gestionnaire de l'annuaire* (fiches modifiables sans être propriétaire) et empêche un visiteur anonyme de lire les personnes. Les **budgets** ont aussi leurs règles, déjà installées : le détail des dépenses et des recettes n'est lu que par l'équipe de chaque budget (gestionnaires, personne qui l'a créé, porteurs et rôle Administration du projet rattaché, responsables du volet) et par les propriétaires ; hors de l'équipe, un budget n'apparaît que s'il est communiqué, et seulement par ses montants publics. Les autres tables restent accessibles à tous les membres du document. Vérifiez les règles dans *Permissions avancées* avant d'inviter l'équipe.

Les tables `Personnes` et `Structures`, quand l'espace en contient, suivent la règle commune des widgets : un widget de la famille ajouté plus tard les reprend et les complète, au lieu d'en créer d'autres.

Les fichiers de ce dépôt ne contiennent aucune donnée réelle. L'exemple est entièrement fictif.

## Widgets utilisés

- [grist-graphique](https://github.com/lab17bis/grist-graphique) : tableaux de bord et indicateurs à seuils au DSFR.
- [grist-projet](https://github.com/lab17bis/grist-projet) : banque de projets partagée et plans d'action.
- [grist-annuaire](https://github.com/lab17bis/grist-annuaire) : annuaire des personnes et des structures d'un document : recherche, fiches, doublons, import, protection des données.
- [grist-reunion](https://github.com/lab17bis/grist-reunion) : ordres du jour, notes, décisions, actions et comptes rendus.
- [grist-management](https://github.com/lab17bis/grist-management) : écran de management visuel : météo d'équipe, signalements, chiffres clés.
- [grist-consultation](https://github.com/lab17bis/grist-consultation) : consultations : boîte à idées, valorisation des réalisations, votes et suites données.
- [grist-budget](https://github.com/lab17bis/grist-budget) : suivi budgétaire des projets et de leurs volets, détail réservé à l'équipe de chaque budget.
- [grist-graphe](https://github.com/lab17bis/grist-graphe) : cartographie des acteurs et de leurs liens, matrice influence / intérêt.

## Autres espaces

- [espace-collaboratif](https://github.com/lab17bis/espace-collaboratif) : faire ensemble : réunions, projets partagés, décisions collectives et ressources communes d'une équipe.
- [espace-accompagnement](https://github.com/lab17bis/espace-accompagnement) : suivre les personnes qui sollicitent un service : offre de service, sollicitations, fiches contact et satisfaction.
- [espace-sondage](https://github.com/lab17bis/espace-sondage) : concevoir un questionnaire, savoir qui a répondu et lire les résultats en indicateurs.
- [espace-communaute](https://github.com/lab17bis/espace-communaute) : animer une communauté de pratique ou un réseau : membres, groupes, rencontres, présences, ressources partagées, retours, carte et liens entre acteurs.
- [espace-contributions](https://github.com/lab17bis/espace-contributions) : faire participer : boîte à idées, valorisation des réalisations des équipes, votes et suites données.
- [espace-evenement](https://github.com/lab17bis/espace-evenement) : organiser un événement : programme, inscriptions avec places et liste d'attente, émargement, ressources, satisfaction et bilan.
- [espace-referentiel](https://github.com/lab17bis/espace-referentiel) : recenser des démarches, applications ou textes de référence, leurs responsables et leurs dates de révision.

## Écosystème

- **[Grist](https://grist.numerique.gouv.fr)** : tableur-base de données libre ([gristlabs/grist-core](https://github.com/gristlabs/grist-core)), proposé aux agents publics par la [DINUM](https://www.numerique.gouv.fr/) dans [La Suite numérique](https://lasuite.numerique.gouv.fr/). L'espace s'importe dans toute instance de Grist.
- **[Système de design de l'État (DSFR)](https://www.systeme-de-design.gouv.fr/)** ([GouvernementFR/dsfr](https://github.com/GouvernementFR/dsfr)). Son usage est réservé aux sites des services de l'État.

## Mots-clés

Grist, espace Grist, modèle Grist, document clé en main, management visuel, pilotage d'équipe, tableau de bord, indicateurs, météo d'équipe, réunion d'équipe, plan d'action, gestion de projet, priorisation, vote par points, parties prenantes, DSFR, Système de design de l'État, La Suite numérique, service public, logiciel libre.

## Licence

Fichiers de l'espace et documentation sous licence Creative Commons [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr) : réutilisation et adaptation autorisées, en citant la source et en partageant sous la même licence. Le code des widgets est sous licence MIT, dans leurs dépôts.

Conçu par le Lab 17 bis, laboratoire d'innovation publique de l'académie de Reims. Contact : <lab17bis@ac-reims.fr>
