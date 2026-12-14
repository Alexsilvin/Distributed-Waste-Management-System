# Créer un signalement et l'utiliser hors ligne

> **Fonctionnalité 43 — guide utilisateur provisoire**
>
> Ce guide décrit le parcours prévu. Vérifiez l'interface réellement livrée
> avant de considérer les libellés ou commandes comme définitifs : le
> développement de l'interface et des tests de bout en bout est en cours.

## Avant de commencer

- Connectez-vous avec un compte citoyen ou agent de terrain autorisé.
- Autorisez l'accès à la localisation si vous souhaitez utiliser le GPS. La
  saisie manuelle des coordonnées ou une autre méthode accessible doit rester
  disponible.
- Tant que l'application est ouverte, elle peut mettre les signalements en
  attente lorsque le réseau est indisponible. Le premier démarrage sans
  connexion dépendra du service worker prévu dans la fonctionnalité 44.

## Créer un signalement

1. Ouvrez **Nouveau signalement**.
2. Indiquez l'emplacement du dépôt avec le GPS ou le contrôle de localisation
   manuelle. Vérifiez les coordonnées et la précision affichées.
3. Sélectionnez une quantité estimée : **Vide**, **Faible**, **Moyenne**,
   **Élevée** ou **Débordement**. Le contrat actuel de l'API de signalement
   n'accepte pas la catégorie de carte `unknown`.
4. Choisissez un type de déchets : **Ménagers**, **Plastique**, **Organiques**,
   **Construction**, **Électroniques**, **Dangereux**, **Mélangés** ou
   **Autres**.
5. Ajoutez éventuellement une brève description (500 caractères maximum).
6. Vérifiez le récapitulatif et envoyez le signalement. L'application
   enregistre l'heure d'observation ; l'identité de l'auteur provient de la
   session authentifiée.

Les photos sont prévues via l'API de pièces jointes distincte de la
fonctionnalité 19. Elles ne font pas partie de la requête actuelle de création
de signalement de la fonctionnalité 18. Ne supposez pas que l'envoi de photos
est disponible tant que l'application et l'API ne l'ont pas confirmé.

## En cas d'absence de réseau

- L'application doit enregistrer le signalement sur cet appareil et afficher
  **En attente de synchronisation**.
- Laissez l'application ouverte ou revenez-y lorsque la connexion est rétablie.
  Les signalements en attente sont réessayés dans leur ordre de création.
- Après confirmation d'un signalement sans photo, celui-ci est retiré de la
  file locale non synchronisée et indiqué comme synchronisé. L'historique
  ultérieur provient de la vue des signalements enregistrés sur le serveur.
- Un signalement rejeté pendant la synchronisation reste visible avec l'état
  **Échec**. Consultez l'erreur, corrigez le signalement si l'application le
  permet, puis réessayez.
- Si la session expire, reconnectez-vous. Le signalement doit rester conservé
  et sa synchronisation reprendre ensuite.

Ne videz pas les données du site, n'utilisez pas la navigation privée et ne
changez pas d'appareil avant la synchronisation des signalements en attente :
les données du navigateur ne constituent pas une sauvegarde.

## En cas de problème

| Ce que vous constatez | Action recommandée |
|---|---|
| La localisation ne peut pas être obtenue | Réessayez le GPS ou utilisez la saisie manuelle. Vérifiez la latitude, la longitude et la précision. |
| Une erreur de champ apparaît | Suivez le texte affiché près du champ ; les valeurs saisies doivent rester disponibles pour correction. |
| L'état **En attente de synchronisation** persiste | Conservez le signalement sur cet appareil et réessayez lorsque le réseau revient. |
| Une reconnexion est demandée | Reconnectez-vous avec le compte qui a créé le signalement. |
| Une erreur de stockage local apparaît | Suivez les instructions de récupération avant de fermer la page ; le signalement n'a peut-être pas été enregistré. |

## Pour aller plus loin

- [Référence technique de la fonctionnalité 43](../reference/01-report-form-offline.md)
- [Exemples de requêtes et réponses API](../reference/02-api-contracts.md)
- [Stockage local et synchronisation](../reference/03-indexeddb-lifecycle.md)
- [Démarrage rapide pour les développeurs](02-developer-quickstart.md)
