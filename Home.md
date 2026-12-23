# <img src="https://raw.githubusercontent.com/UXLINE/slamanager-distribution/refs/heads/main/slamanager/logo.png" width="48" height="48" alt="Logo SLA/OLA Manager"> SLA/OLA Manager pour GLPI 11 et 12

[Mise en place](https://github.com/UXLINE/slamanager-distribution/wiki)  ·  [Pilotage et alertes](https://github.com/UXLINE/slamanager-distribution/wiki/Pilotage)  ·  [Droits et échanges JSON](https://github.com/UXLINE/slamanager-distribution/wiki/Echanges)

**2.0.2** · Version stable UXLINE · GPL-3.0-or-later

[Télécharger le ZIP installable](https://github.com/UXLINE/slamanager-distribution/releases/download/2.0.2/slamanager-2.0.2.zip)  ·  [Version GitHub](https://github.com/UXLINE/slamanager-distribution/releases/tag/2.0.2)  ·  [Sources 2.0.2](https://github.com/UXLINE/slamanager-distribution/tree/2.0.2)

[XML de la Marketplace](https://raw.githubusercontent.com/UXLINE/slamanager-distribution/refs/heads/main/slamanager.xml) · [Contrôles techniques](https://github.com/UXLINE/slamanager-distribution/blob/2.0.2/docs/controles.md) · [Empreintes SHA-256](https://github.com/UXLINE/slamanager-distribution/releases/download/2.0.2/SHA256SUMS)

Le dépôt est public. Sur GLPI Cloud, l’accès depuis la Marketplace dépend du référencement du plugin pour chaque instance. Les demandes d’autorisation doivent passer par le support privé.

Utilisez **Mise en place** pour préparer les règles et **Pilotage** pour suivre les engagements déjà actifs. Les captures de ce guide proviennent de GLPI 11.0.11 et 12.0.1 et utilisent des libellés de démonstration et des données fictives. Cliquez sur une image pour l’agrandir.

## Installer ou mettre à jour

1. Sauvegardez la base, la configuration et le dossier du plugin. En cas de mise à jour, désactivez l’ancienne version sans la désinstaller pour conserver les données.
2. Décompressez le ZIP installable. Remplacez le dossier complet du plugin et ne gardez qu’une seule copie. Le chemin attendu est `plugins/slamanager/setup.php` ou `marketplace/slamanager/setup.php`.
3. Dans **Configuration > Plugins**, installez ou mettez à jour SLA/OLA Manager, puis activez-le. Vérifiez les [droits du profil](https://github.com/UXLINE/slamanager-distribution/wiki/Echanges), rechargez la session et choisissez l’entité de recette.
4. Ouvrez **Outils > SLA/OLA Manager > Bibliothèque**. La préparation produit un brouillon modifiable. Seule la confirmation de la publication modifie les règles GLPI.

## Intitulés des tickets

Depuis la version 2.0.1, un nouvel engagement indique le niveau de service, l’action attendue et le délai. Dans le ticket, **TTO** correspond à la prise en charge et **TTR** à la résolution. La date affichée par GLPI tient compte du calendrier de l’engagement.

[![SLA Manager · Niveaux de services sur un ticket GLPI](https://github.com/UXLINE/slamanager-distribution/raw/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/ticket.png)](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/ticket.png)

### Renommer les engagements déjà actifs

La mise à jour du plugin conserve les noms existants. Avec les droits de publication et de modification des engagements, procédez pour chaque base concernée.

1. Dans **Mise en place**, choisissez la base publiée et ouvrez **Intitulés des tickets**.
2. Comparez les anciens noms avec les nouveaux et vérifiez les durées.
3. Cochez la confirmation, puis cliquez sur **Appliquer les intitulés**. Ouvrez à nouveau un ticket qui utilise ces engagements.

[![SLA Manager · Comparaison des noms avant confirmation](https://github.com/UXLINE/slamanager-distribution/raw/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/intitules.png)](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/intitules.png)

Le changement porte sur les engagements de la publication active et s’affiche sur tous les tickets qui les utilisent. Les échéances, les affectations et les règles sont conservées. Le brouillon reste en attente et ne nécessite aucune publication.

## Choisir une base

### Incidents par sévérité

Cochez les engagements utiles, choisissez un nom de base et vérifiez le calendrier avant de cliquer sur **Préparer les règles sélectionnées**. Le modèle complet génère quatre règles et sept engagements.

[![SLA Manager · Sélection des délais de prise en charge et de résolution](https://github.com/UXLINE/slamanager-distribution/raw/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/bibliotheque.png)](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/bibliotheque.png)

| Incident | Priorité GLPI proposée | Prise en charge (GTI) | Résolution (GTR) |
| --- | --- | --- | --- |
| S1 · Bloquant avec impact métier | 5 · Très haute | 20 min | 4 h |
| S2 · Bloquant sans impact métier | 4 · Haute | 1 h | 8 h |
| S3 · Majeur non bloquant | 3 · Moyenne | 2 h | 16 h |
| S4 · Mineur non bloquant | 2 · Basse | Best effort, sans échéance | 48 h |

**Avant la recette**, vérifiez les priorités produites par le collecteur mail et par le portail. Les règles utilisent le type Incident et la priorité. Elles concernent aussi les autres origines qui répondent aux mêmes critères. Les demandes sont exclues.

Le choix `ticket` reprend le calendrier du ticket. Pour des délais ouvrés, vérifiez dans GLPI les plages du lundi au vendredi de 9 h à 18 h et les jours fériés, puis sélectionnez le calendrier convenu. Le plugin ne crée pas de calendrier.

### SLA et OLA récurrents

Pour composer une autre base, sélectionnez les lignes utiles dans **SLA et OLA récurrents**. La bibliothèque propose onze références SLA et cinq OLA. Pour retrouver les modèles enregistrés dans la version 1.x de l’entité, choisissez **Reprendre la base historique**. Pour une base externe, suivez le [guide des imports](https://github.com/UXLINE/slamanager-distribution/wiki/Echanges).

[![SLA Manager · Choix des SLA et OLA récurrents](https://github.com/UXLINE/slamanager-distribution/raw/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/socle.png)](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/socle.png)

Sous GLPI 11, l’OLA se rattache au ticket. Sous GLPI 12, chaque groupe support peut recevoir une OLA distincte sur le même ticket. Renseignez le groupe de chaque OLA concernée, puis vérifiez les correspondances lors de la simulation.

## Contrôler et publier

1. Dans **Mise en place**, vérifiez le nom de la base et la version du brouillon. Cochez les lignes à publier, puis enregistrez avant d’utiliser **Modifier**. Relisez le type de ticket, la priorité, les critères, le calendrier et les délais.

[![SLA Manager · Brouillon modifiable avant simulation](https://github.com/UXLINE/slamanager-distribution/raw/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/preparer.png)](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/preparer.png)

2. Choisissez **Enregistrer et vérifier**. Examinez les créations, les modifications et les éventuels chevauchements. Sur la capture, les quatre avertissements signalent des règles existantes. Vérifiez leur périmètre avant de confirmer. Utilisez **Tester un ticket fictif** pour vérifier les critères. Si un autre utilisateur a modifié la base, relancez la simulation.

[![SLA Manager · Intitulés présentés pendant la simulation](https://github.com/UXLINE/slamanager-distribution/raw/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/verifier.png)](https://github.com/UXLINE/slamanager-distribution/blob/2fdc569afc5bb943ab1fe5bc03aa51917f79b7e9/docs/images/verifier.png)

3. Après validation, cochez la confirmation et cliquez sur **Publier la révision**. Dans l’entité de test, créez un incident par sévérité pour chaque origine, puis une demande témoin. En S4, vérifiez que seule la résolution possède une échéance.
4. Pour revenir à la dernière version active précédente, utilisez **Historique et retour arrière**. Les engagements déjà affectés aux tickets sont conservés. Une simple désactivation du plugin laisse les règles publiées actives dans GLPI.

## Périmètre de la recette

Les tests d’intégration de la version 2.0.1 couvrent GLPI 11.0.11, 11.0.14, 12.0.1 et 12.0.3. Les parcours web ont été rejoués sur 11.0.11 et 12.0.1. Les origines ont été simulées dans GLPI. Les flux réels et le calendrier du client restent à contrôler.

[Mise en place](https://github.com/UXLINE/slamanager-distribution/wiki)  ·  [Pilotage et alertes](https://github.com/UXLINE/slamanager-distribution/wiki/Pilotage)  ·  [Droits et échanges JSON](https://github.com/UXLINE/slamanager-distribution/wiki/Echanges)