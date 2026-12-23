[Mise en place](https://github.com/UXLINE/slamanager-distribution/wiki)  ·  [Pilotage et alertes](https://github.com/UXLINE/slamanager-distribution/wiki/Pilotage)  ·  [Droits et échanges JSON](https://github.com/UXLINE/slamanager-distribution/wiki/Echanges)

## Qui peut importer, télécharger ou publier ?

Dans **Administration > Profils > SLA/OLA Manager**, accordez la lecture de **Tableau de bord et pilotage** aux profils concernés. Chaque autre opération dispose de droits complémentaires. Reconnectez-vous avec le profil de test après modification des habilitations.

| Besoin | Cases à activer en complément |
| --- | --- |
| Consulter la bibliothèque | Lecture de **Référentiels et imports** |
| Créer une base par import | Lecture et modification de **Référentiels et imports** |
| Réimporter dans un brouillon existant | Droits d’import et lecture et modification de **Brouillons et règles** |
| Télécharger un brouillon | Lecture de **Référentiels et imports** et de **Exporter les brouillons JSON** |
| Utiliser l’éditeur JSON complet | Droits de réimport et d’export |
| Publier une révision | Lecture et modification de **Simulation, publication et historique**, avec les autorisations GLPI natives sur les objets concernés |

**Pour un lecteur de la bibliothèque**, décochez la modification et laissez **Exporter les brouillons JSON** désactivé. Les libellés visibles à l’écran peuvent toujours être recopiés. Limitez aussi la consultation aux profils qui en ont besoin.

## Importer puis relire

1. Dans **Bibliothèque**, choisissez une nouvelle base ou ouvrez **Mes bases > Gérer la base** pour reprendre un brouillon. Pour un premier essai, utilisez [l’exemple JSON des OLA par groupe pour GLPI 12](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/slamanager/examples/groupes-glpi12.json) ou [le modèle CSV](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/slamanager/examples/support.csv) dans une entité de test.
2. Sélectionnez le fichier UTF-8 de 512 Kio maximum. Pour un CSV, utilisez le point-virgule. En cas de modifications simultanées, privilégiez **Signaler le conflit** afin de comparer les valeurs avant toute décision. Le choix de résolution s’applique à tous les conflits de cet import.
3. Cliquez sur **Générer le brouillon**. Relisez les critères, les groupes, les calendriers et les délais. Un import ne déclenche aucune publication. Les modèles historiques JSON 1.0 nécessitent une revue avant activation.

[![SLA Manager · Export d’un brouillon et choix du fichier à réimporter](https://github.com/UXLINE/slamanager-distribution/raw/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/echanges.png)](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/echanges.png)

## Exporter une révision

Dans **Bibliothèque > Mes bases > Gérer la base**, vérifiez l’entité, le nom et la révision, puis utilisez **Exporter le JSON**. Le document contient les règles du brouillon et leurs objectifs. Les noms de clients, de catégories, de groupes et de calendriers peuvent être confidentiels. Évitez les secrets dans les libellés et relisez le fichier avant de le transmettre.

L’export passe par un formulaire lié à la session et à la révision. L’ancienne adresse de téléchargement direct est refusée. L’historique identifie l’utilisateur, l’entité, la révision et la date sans dupliquer le document exporté.

## Contrôles de recette

| Essai | Résultat attendu |
| --- | --- |
| Lecteur sans droit d’export | Pas de téléchargement, ni d’accès à l’éditeur JSON complet |
| Fichier non conforme, propriété répétée ou taille dépassée | Import refusé et aucun nouveau brouillon |
| Révision modifiée ou autre entité active | Export de l’ancienne sélection refusé |
| Import autorisé puis export sans modification | Règles équivalentes après normalisation |
| Utilisateur sans autorisation de publication | Aucune modification des règles natives |

Le plugin interprète les documents comme des données. Le format version 2 contrôle les champs autorisés, les types, la profondeur et le volume, avec 1 à 100 règles et 1 à 16 objectifs par règle. Une règle de structure valide peut malgré tout viser un périmètre métier trop large. Simulez les cas représentatifs avant de publier.

[Résultats et limites des contrôles des versions 2.0.1 et 2.0.2](https://github.com/UXLINE/slamanager-distribution/blob/2.0.2/docs/controles.md) · Ces essais ne garantissent pas l’absence de faille et ne remplacent pas un audit indépendant.

[Mise en place](https://github.com/UXLINE/slamanager-distribution/wiki)  ·  [Pilotage et alertes](https://github.com/UXLINE/slamanager-distribution/wiki/Pilotage)  ·  [Droits et échanges JSON](https://github.com/UXLINE/slamanager-distribution/wiki/Echanges)