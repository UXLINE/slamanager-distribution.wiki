[Mise en place](https://github.com/UXLINE/slamanager-distribution/wiki)  ·  [Pilotage et alertes](https://github.com/UXLINE/slamanager-distribution/wiki/Pilotage)  ·  [Droits et échanges JSON](https://github.com/UXLINE/slamanager-distribution/wiki/Echanges)

## Repérer les engagements en difficulté

Dans **Outils > SLA/OLA Manager > Pilotage**, choisissez la période, le référentiel et, si nécessaire, le groupe actuellement affecté. Les chiffres portent sur les tickets résolus ou clos que votre profil peut consulter dans l’entité active.

[![SLA Manager · Taux par objectif actif et accès aux tickets](https://github.com/UXLINE/slamanager-distribution/raw/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/tuiles.png)](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/tuiles.png)

Sur cette capture, la cible a été réglée à **91 %**. La tuile **S2 bloquant sans impact · Prise en charge sous 1 h** affiche un taux de respect de **70 %**. Sur les dix prises en charge mesurées, sept sont dans le délai et trois en retard. Cliquez sur cette tuile pour retrouver les tickets concernés. La GTR de S2 se lit sur une tuile séparée. En S4, seule la GTR apparaît, car le contrat ne fixe aucun délai chiffré de prise en charge.

### Paramétrer les alertes

Dans **Paramètres**, ajustez les trois seuils communs ou renseignez les trois valeurs d’un engagement particulier. Les valeurs par défaut donnent les états suivants.

| Taux de respect | État |
| --- | --- |
| 90 % et plus | Conforme |
| De 75 % inclus à moins de 90 % | Sous cible |
| De 50 % inclus à moins de 75 % | Alerte |
| Moins de 50 % | Critique |

Effacez les trois seuils spécifiques pour revenir aux valeurs communes. Un nouvel objectif natif hérite des seuils communs. Les alertes des tuiles sont visuelles. Pour déclencher des courriels, configurez les niveaux d’escalade dans GLPI.

## Lire le graphique de résolution

[![SLA Manager · Respect des SLA de résolution sur quarante tickets fictifs](https://github.com/UXLINE/slamanager-distribution/raw/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/graphique.png)](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/graphique.png)

Ici, 34 tickets sur 40 ont été résolus dans les délais, soit **85 %**. Les tickets sans objectif mesurable figurent dans la légende et sont exclus du taux de respect. Dans **Paramètres > Couleurs des graphiques**, modifiez les séries ou effacez une couleur pour retrouver celle du thème GLPI.

## Du résultat au ticket

[![SLA Manager · Liste filtrée sur la prise en charge en 20 min des incidents S1](https://github.com/UXLINE/slamanager-distribution/raw/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/tickets.png)](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/tickets.png)

La capture montre le détail de la **GTI de S1**. Le filtre vise l’identifiant de l’engagement sélectionné. Cliquez sur un numéro pour ouvrir le ticket GLPI. Si un engagement est absent, contrôlez la règle active, l’entité, les droits sur les niveaux de service et le groupe OLA.

Le **parcours observé** donne l’ordre des affectations et le nombre de groupes distincts. Un passage N1, N2, N1 représente trois étapes et deux groupes. Un retour au groupe initial ne suffit pas à prouver une erreur. Les affectations simultanées ou incomplètes sont écartées des calculs de transfert. La collecte ne garantit pas la reconstruction du passé. Dans **Paramètres**, renseignez les niveaux des groupes pour les indicateurs N1.

## Mesurer la qualité de la réponse

**FCR confirmé** · Le plugin compte une solution unique acceptée explicitement par un demandeur distinct de l’auteur, sans autre réponse publique, refus ou réouverture observée. Le dénominateur est le nombre de tickets résolus visibles. Sans cas interprétable, le taux reste indisponible. Aucun champ FCR à remplir. Pour les canaux mail et portail, une réponse ou une acceptation hors GLPI ne peut pas être déduite.

**Escalade erronée** · Dans Fields, utilisez le champ existant **Erreur de qualification**, actif, de type Oui/Non, dans un bloc Ticket lisible par le profil et l’entité. Vérifiez qu’un seul champ correspond. Le calcul porte sur les tickets transférés entre groupes distincts. Dix Oui et trente Non donnent 10 / 40, soit **25 %**. Une valeur absente reste à qualifier. Un Non enregistré par défaut compte comme Non. Sans accès, le taux reste indisponible.

L’intégration a été vérifiée avec Fields 1.24.5 sous GLPI 11.0.11 et Fields 1.25.1 sous GLPI 12.0.1. Les essais ont couvert le transfert N1 vers N2, les réponses Oui et Non, puis la perte du droit de lecture du champ.

[Mise en place](https://github.com/UXLINE/slamanager-distribution/wiki)  ·  [Pilotage et alertes](https://github.com/UXLINE/slamanager-distribution/wiki/Pilotage)  ·  [Droits et échanges JSON](https://github.com/UXLINE/slamanager-distribution/wiki/Echanges)