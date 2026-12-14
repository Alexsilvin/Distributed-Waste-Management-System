# Démarrage rapide pour les développeurs

> **Fonctionnalité 43 — développement et vérification locale**
>
> Cette page fournit les commandes prévues pour le paquet Reporter et ses tests
> Playwright. Elle distingue les commandes déjà présentes dans les PR citées de
> celles qui nécessitent encore l'application React/Vite, qui n'est pas terminée.

[Retour à la vue d'ensemble de la fonctionnalité 43](../reference/01-report-form-offline.md).

!!! warning "L'application n'est pas encore exécutable depuis cette branche de documentation"
    Cette branche ne contient pas `frontend/reporter/package.json` ni
    `tests/e2e/package.json`. Les PR d'implémentation #204 et de tests #137
    étaient ouvertes lors de la vérification des sources. La PR #204 ajoute
    les modèles TypeScript et un faux service API, mais ni point d'entrée de
    page ni script `dev`. Les étapes ci-dessous seront exécutables après
    intégration de ces fichiers ; les tests navigateur nécessitent aussi le
    formulaire.

## 1. Prérequis

| Outil | Version ou exigence |
|---|---|
| Node.js | 20 ou plus, selon les conventions du projet. |
| Corepack | À utiliser pour activer la version de pnpm indiquée par le paquet Reporter. |
| pnpm | Le paquet Reporter déclare `pnpm@12.26.0`. Utilisez pnpm de façon cohérente au lieu de mélanger les gestionnaires. |
| Chromium | À installer avec Playwright avant les tests navigateur. |
| Backend | Inutile pour les tests unitaires avec le faux service de la PR #204 et les tests E2E simulés de la PR #137. La vérification avec l'API réelle nécessite la fonctionnalité 18. |

Vérifiez les versions disponibles :

```bash
node --version
corepack --version
```

Résolvez le désaccord de version TypeScript avant d'intégrer les paquets : la
PR #204 demande TypeScript `^7.0.2`, tandis que `CONTRIBUTING.md` exige la
branche 5.x et que la PR #137 fixe la version à `5.6.3`.

## 2. Vérifier le squelette de l'API Reporter

Après fusion de la PR #204 ou lorsque ses fichiers sont disponibles dans votre
arbre de travail, exécutez les commandes depuis la racine du paquet Reporter :

```bash
cd frontend/reporter
corepack enable
corepack prepare pnpm@12.26.0 --activate
pnpm install --frozen-lockfile
pnpm typecheck
pnpm test
```

Les scripts actuellement fournis par la PR #204 sont :

| Commande | Vérification |
|---|---|
| `pnpm typecheck` | Vérifie la compilation des types API et du faux service sans générer de fichiers. |
| `pnpm test` | Exécute avec Vitest les tests unitaires de `MockReportApi` en mémoire. |

L'auteur indique que ces vérifications passent pour la PR #204 : vérification
des types sans erreur et 13 tests Vitest réussis. Elles ne prouvent pas que
l'interface, le transport HTTP réel, la file IndexedDB ou l'envoi de photos
fonctionnent.

### Démarrer l'application web

Le paquet actuel de la PR #204 ne fournit pas de scripts `dev`, `build` ou
`preview` et n'ajoute pas le point d'entrée de l'application. Cette commande
ne fonctionnera pas tant que la PR d'implémentation n'aura pas ajouté
l'application React/Vite et ses scripts :

```bash
cd frontend/reporter
pnpm run dev -- --host 127.0.0.1
```

Une fois disponible, le serveur de développement affichera son URL locale
(l'URL par défaut des tests E2E est `http://localhost:5173`). Gardez-le actif
dans un terminal. Utilisez la configuration d'exécution et d'API décrite dans
la [vue d'ensemble de la fonctionnalité 43](../reference/01-report-form-offline.md) ;
ne dirigez jamais le développement local vers la production et ne placez
aucun secret dans les variables exposées par Vite.

## 3. Tests Reporter avec Playwright

Après intégration de la PR de test #137, exécutez ces commandes depuis la
racine du paquet E2E :

```bash
cd tests/e2e
pnpm install
pnpm exec playwright install chromium
pnpm run list
```

`pnpm run list` exécute `playwright test --list`. Il confirme que les tests
sont détectés, mais ne les exécute pas.

Lorsque l'application Reporter tourne dans un autre terminal :

```bash
cd tests/e2e
REPORTER_URL=http://localhost:5173 pnpm run test:reporter
```

Par défaut, le paquet de tests utilise `REPORTER_URL=http://localhost:5173`.
Indiquez l'URL réelle si le port est différent. Les spécifications simulent
l'API avec le routage Playwright et la perte de connexion avec
`context.setOffline` ; ces tests E2E simulés ne nécessitent pas le backend.

Le brouillon actuel indique que les tests sont compilables et listables, mais
qu'ils n'ont pas été exécutés contre l'interface réelle. Certains cas restent
en attente :

- La synchronisation hors ligne des photos dépend de la fonctionnalité 19.
- La répétition idempotente côté serveur dépend de la fonctionnalité 20.
- Le démarrage hors ligne sans shell d'application mis en cache relève de la
  fonctionnalité 44.

Ne considérez pas une liste de tests réussie comme un test E2E réussi. Ne
supprimez `test.fixme` qu'après implémentation de la dépendance et réussite du
test correspondant.

## 4. Parcours recommandé avec deux terminaux

Après ajout de la commande de démarrage de l'application :

**Terminal 1 — interface Reporter**

```bash
cd frontend/reporter
pnpm install --frozen-lockfile
pnpm run dev -- --host 127.0.0.1
```

**Terminal 2 — tests navigateur**

```bash
cd tests/e2e
pnpm install
REPORTER_URL=http://localhost:5173 pnpm run test:reporter
```

Utilisez le fichier de verrouillage du paquet lorsqu'il existe. La PR #204
contient un fichier pnpm lock pour le paquet Reporter ; la PR E2E ne définit
pas encore de contrat de workspace ou de fichier de verrouillage partagé.
N'installez pas les dépendances depuis la racine du dépôt sans workspace
configuré.

## 5. Vérification avec l'API réelle

Les tests unitaires avec faux service et les tests E2E simulés vérifient le
comportement client sans backend. Pour contrôler la persistance réelle et
l'idempotence :

1. Démarrez l'API de la fonctionnalité 18 et ses dépendances selon sa procédure
   locale.
2. Configurez l'URL de base de l'API Reporter pour cet environnement local.
3. Utilisez un signalement synthétique et une identité de test.
4. Comparez la réponse de l'API avec le
   [contrat API](../reference/02-api-contracts.md).
5. Réessayez avec le même ULID et vérifiez que la fonctionnalité 20 renvoie le
   signalement existant au lieu d'en créer un doublon.
6. Ne vérifiez les photos qu'après disponibilité de la fonctionnalité 19 ;
   leur envoi et leurs nouvelles tentatives sont distincts de la création du
   signalement.

N'utilisez jamais des identifiants de production ni des données réelles de
citoyens pour une vérification locale.

## 6. Dépannage

| Symptôme | Vérification |
|---|---|
| `frontend/reporter` ou `tests/e2e` est absent | La PR correspondante n'est pas intégrée à cette branche ; passez à une branche contenant l'implémentation intégrée ou attendez sa fusion. |
| `pnpm run dev` n'existe pas | Le squelette API actuel n'a pas de point d'entrée ni de script `dev`. C'est attendu tant que l'interface n'est pas implémentée. |
| Échec de vérification des types | Vérifiez la version fixée du paquet et résolvez le désaccord documenté entre TypeScript 7 et 5.x. |
| `pnpm run test:reporter` ne se connecte pas | Démarrez le serveur Reporter et vérifiez `REPORTER_URL` et le port. |
| Playwright signale l'absence du navigateur | Exécutez `pnpm exec playwright install chromium` depuis `tests/e2e`. |
| Les tests échouent avant l'implémentation de l'interface | La PR #137 est une suite de contrats en cours ; son auteur prévoit des échecs tant que l'implémentation n'existe pas. Distinguez les fonctions manquantes des problèmes du harnais de tests. |
| L'API renvoie 401/422/5xx | Vérifiez la session et suivez le comportement de récupération par statut décrit dans le [guide API](../reference/02-api-contracts.md). |

## 7. Prévisualiser la documentation

Depuis la racine du dépôt, installez les dépendances et démarrez MkDocs :

```bash
python -m pip install -r docs/requirements.txt
python -m mkdocs serve
```

Ouvrez l'URL locale affichée par MkDocs. Pour une vérification stricte comme
en production :

```bash
python -m mkdocs build --strict
```

## Version anglaise

- [Developer quickstart — English](../../guides/02-developer-quickstart.md)
