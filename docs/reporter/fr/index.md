# Interface de signalement (fonctionnalité 43)

L'interface de signalement permet aux citoyens et aux agents de terrain
authentifiés de déclarer des dépôts de déchets, de conserver les signalements
en cas d'interruption réseau et de les synchroniser avec l'API de signalement
des emplacements.

> **État de la documentation :** ces pages décrivent la conception convenue et
> les contrats disponibles. L'interface et l'intégration HTTP/hors ligne ne
> sont pas encore validées de bout en bout. Les exemples d'interface en
> français sont des traductions documentaires ; ils ne signifient pas que
> l'application implémente déjà la localisation.

## Guides

- [Créer un signalement et l'utiliser hors ligne](guides/01-report-form-offline.md) —
  parcours utilisateur et résolution des problèmes.
- [Démarrage rapide pour les développeurs](guides/02-developer-quickstart.md) —
  prérequis, vérifications locales et tests Playwright.

## Références techniques

- [Spécification de l'interface et du mode hors ligne](reference/01-report-form-offline.md) —
  périmètre, architecture, décisions, accessibilité, déploiement et critères
  d'acceptation.
- [Contrats API et exemples](reference/02-api-contracts.md) — frontières entre
  modules, requêtes/réponses et exemples d'API.
- [Cycle de vie d'IndexedDB](reference/03-indexeddb-lifecycle.md) — schéma de
  la file locale, migrations, nouvelles tentatives, reprise et nettoyage.

## Version anglaise

- [Reporter frontend — English](../index.md)
