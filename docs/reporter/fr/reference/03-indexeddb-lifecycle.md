# Cycle de vie d'IndexedDB

> **Fonctionnalité 43 — référence détaillée sur la file locale durable**
>
> Cette page décrit le parcours d'un signalement dans le stockage du navigateur,
> sa synchronisation, sa récupération et son nettoyage. La file résiste aux
> rechargements, mais ne constitue pas une sauvegarde serveur ; les données du
> navigateur peuvent toujours être effacées ou évincées.

[Retour à la vue d'ensemble de la fonctionnalité 43](01-report-form-offline.md).

!!! warning "Les noms de base et de magasin dans la PR E2E sont provisoires"
    La PR provisoire #137 suppose actuellement la base `dwms-reporter` et le
    magasin d'objets `outbox`. Son auteur précise que ces noms doivent être
    convenus avec l'implémenteur. Conservez les noms utilisés par les tests
    dans `tests/e2e/reporter/contract.ts` ; si l'implémentation en choisit
    d'autres, mettez à jour ce fichier de contrat unique avec l'implémenteur.

## 1. Frontière de stockage

Utilisez IndexedDB pour les enregistrements structurés et les données binaires
des photos. N'utilisez pas `localStorage` pour la file et ne sérialisez pas les
images en base64.

Le contrat de file actuellement cité dans les PR #204 et #137 est :

```ts
interface QueuedReport {
  local_id: string; // ULID ; stable pour toutes les nouvelles tentatives
  payload: ReportCreate; // instantané immuable de la requête API
  queued_at: string; // date/heure ISO 8601 UTC
  state: "pending" | "syncing" | "failed" | "synced";
  attempts: number;
}
```

`payload.observed_at` correspond à l'heure d'observation des déchets ;
`queued_at` correspond à l'heure où le navigateur a enregistré le signalement.
Ne remplacez jamais l'heure d'observation par l'heure de synchronisation. La
file contient les signalements qui ne sont pas encore entièrement synchronisés.
Pour un signalement sans photo, la confirmation serveur vide l'entrée de la
file et affiche une confirmation. Avec des photos, conservez le signalement et
les fichiers jusqu'à confirmation de toutes les pièces jointes par la
fonctionnalité 19.

## 2. Proposition de base et de magasins d'objets

Le nom exact de la base et des magasins ne relève pas du contrat API.
L'organisation suivante est une proposition d'implémentation ; convenez-en
avec l'implémenteur de la fonctionnalité 43 et l'auteur E2E avant d'en faire
une dépendance des tests.

| Magasin | Clé et index | Données |
|---|---|---|
| `outbox` | Clé : `local_id` ; index : `queued_at`, `state` | `QueuedReport`, complété si nécessaire par des métadonnées documentées de nouvelle tentative/bail. |
| `attachments` | Clé : `attachment_id` ; index : `local_id` | `Blob` original, nom/type/taille de fichier non sensibles et état d'envoi. Gardez les fichiers séparés des contenus JSON. |
| `meta` | Clé : identifiant de métadonnée stable | Marqueur de migration et métadonnées de coordination entre onglets/liaison au compte. N'y stockez aucun identifiant d'authentification. |

Si l'implémentation commence avec un seul magasin `outbox`, ajoutez les
magasins au moyen d'une migration versionnée au lieu de changer silencieusement
le contrat de test. Gardez `payload` identique au `ReportCreate` canonique ;
les métadonnées locales ne doivent pas apparaître dans le JSON de la requête.

### Proposition de fiche de pièce jointe locale

Il s'agit d'une proposition de stockage uniquement, et non du schéma API de
la fonctionnalité 19 :

```ts
interface LocalAttachment {
  attachment_id: string;
  local_id: string;
  blob: Blob;
  filename: string;
  media_type: string;
  size_bytes: number;
  state: "pending" | "uploading" | "failed" | "uploaded";
}
```

Validez les fichiers avant leur stockage afin d'informer l'utilisateur, puis
laissez le serveur vérifier indépendamment ses propres limites. N'ajoutez
aucun champ réservé à l'envoi de pièces jointes dans `ReportCreate`.

## 3. Cycle de vie

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Pending: signalement valide enregistré dans IndexedDB
    Pending --> Syncing: un onglet réserve l'entrée
    Syncing --> Pending: échec temporaire ou suspension d'authentification
    Syncing --> Failed: rejet définitif d'une entrée en attente
    Failed --> Pending: nouvel essai ou correction par l'utilisateur
    Syncing --> Confirmed: API accepte le signalement et les pièces requises
    Confirmed --> [*]: supprimer l'entrée et les fichiers locaux
```

Lors d'une nouvelle soumission en ligne, une entrée locale en cours de
traitement peut être créée avant la requête afin de permettre une reprise sûre
après un délai dépassé. Si l'API renvoie `422` pour cette nouvelle soumission,
supprimez l'entrée temporaire rejetée, gardez les valeurs modifiables dans le
formulaire et affichez les erreurs de champ. Si une entrée déjà en attente
hors ligne reçoit `422` lors d'une nouvelle tentative, conservez-la avec
l'état `failed` afin que l'utilisateur puisse la vérifier/corriger.

### Séquence de création et de synchronisation

1. Validez le formulaire et créez un ULID `local_id`.
2. Capturez une seule fois `observed_at` et conservez sa valeur à chaque
   nouvelle tentative.
3. Dans une transaction d'écriture IndexedDB, stockez le `payload` API
   immuable et `QueuedReport`. Si des photos sont sélectionnées, stockez-les
   dans la même transaction dans le magasin des pièces jointes.
4. Validez la transaction avant d'afficher « Enregistré sur cet appareil » ou
   d'envoyer la requête. En cas d'échec de transaction, n'annoncez pas une
   réussite et n'envoyez pas le signalement.
5. Réservez la plus ancienne entrée éligible, enregistrez l'état `syncing` et
   un bail expirant, puis validez. Effectuez la requête HTTP hors transaction
   IndexedDB.
6. Envoyez `payload` avec `X-Idempotency-Key: <local_id>`.
7. En cas d'erreur réseau/temporaire, enregistrez l'état `pending`,
   incrémentez `attempts` et conservez le contenu et les fichiers.
8. En cas de rejet définitif d'une entrée déjà en attente, enregistrez
   `failed` et des détails d'erreur sûrs à afficher. Ne réessayez pas en boucle
   une erreur `422` inchangée.
9. Après une réponse positive du signalement, envoyez les pièces jointes via
   la fonctionnalité 19. Gardez chaque fichier local jusqu'à confirmation de
   son envoi. Après acceptation du signalement et de ses pièces jointes,
   supprimez l'entrée et les fichiers locaux.
10. Si l'API a accepté le signalement mais que la réponse s'est perdue,
    réessayez avec le même `local_id` ; l'idempotence serveur doit empêcher
    les doublons.

Aucune transaction IndexedDB ne doit rester ouverte pendant `fetch`, l'envoi
d'un fichier ou toute autre attente réseau.

## 4. Coordination entre onglets et récupération au démarrage

- Réservez une seule entrée éligible à la fois et traitez-les selon l'ordre
  FIFO de `queued_at`, avec `local_id` comme critère de départage déterministe.
- Enregistrez un bail/réservation à expiration avant la requête afin que deux
  onglets ne soumettent pas simultanément la même entrée. L'événement
  `online` du navigateur ne prouve pas que l'API est joignable.
- Au démarrage, examinez les entrées `syncing` périmées. Si leur bail a
  expiré, remettez-les à `pending` et réessayez avec la même clé d'idempotence.
- Utilisez une transaction pour acquérir la réservation et changer l'état ;
  libérez la réservation par transaction après avoir enregistré le résultat.
- Si le compte change, suspendez les signalements associés au principal
  précédent. Ne les envoyez jamais silencieusement sous le nouveau compte.
  Stockez uniquement l'identifiant minimal et non secret nécessaire à ce
  contrôle, en dehors du `payload` API.

## 5. Version du schéma et migrations

1. Ouvrez la base avec une version entière explicite. La version IndexedDB de
   la base est celle du schéma ; n'ajoutez pas de `schemaVersion` différent à
   `ReportCreate`.
2. Créez les nouveaux magasins et index uniquement dans `onupgradeneeded`.
3. Effectuez les migrations de façon transactionnelle et préservez chaque
   entrée `pending`/`failed` et chaque pièce jointe. Ne videz jamais la file
   comme raccourci de migration.
4. Testez les mises à niveau depuis une base vide et depuis chaque version
   précédente prise en charge, y compris avec des entrées dans les états
   `pending`, `syncing` et `failed`.
5. Fermez les connexions lors de `versionchange` afin qu'un autre onglet puisse
   effectuer la mise à niveau. Demandez à l'utilisateur d'actualiser la page
   si un ancien onglet bloque la migration.
6. Si la base a été créée par une version plus récente de l'application, ne la
   supprimez pas et ne réinterprétez pas son contenu. Affichez un message de
   mise à jour requise et conservez les données.
7. Si une entrée est mal formée ou contient une version de contenu non prise
   en charge, mettez-la en quarantaine pour récupération/diagnostic au lieu
   de la supprimer silencieusement.

## 6. Quota, conservation et suppression à la demande

- Le quota et l'éviction du navigateur ne sont pas garantis. Les estimations
  de stockage ne sont qu'indicatives et ne garantissent pas la réussite d'une
  écriture ultérieure.
- Gérez explicitement `QuotaExceededError`. N'envoyez pas avant réussite de
  l'écriture durable et n'affichez pas une fausse confirmation.
- Ne supprimez pas automatiquement les signalements `pending` ou `failed`
  selon leur âge ou leur nombre de tentatives. Demandez confirmation avant de
  supprimer un signalement non envoyé et ses pièces jointes.
- Ne supprimez l'entrée locale d'un signalement confirmé et ses fichiers
  qu'après confirmation de l'API. Le message utilisateur « Synchronisé » peut
  rester temporairement ; l'historique à long terme vient du serveur.
- L'effacement des données du site, la navigation privée, un changement de
  navigateur/appareil ou l'éviction du stockage peut supprimer des
  signalements uniquement locaux. Expliquez-le clairement et ne présentez pas
  IndexedDB comme une sauvegarde.
- Ne stockez dans IndexedDB aucun jeton d'accès, mot de passe, en-tête
  d'autorisation complet ni donnée personnelle superflue. Le stockage du
  navigateur n'équivaut pas au stockage serveur chiffré.

Si l'application utilise `navigator.storage.persist()`, traitez-le comme une
demande au mieux, jamais comme une garantie ni comme un remplacement de la
gestion du quota.

## 7. Liste de vérification

- [ ] Un signalement en attente survit au rechargement et à la réouverture d'un
      onglet.
- [ ] Une écriture locale échouée ne déclenche ni requête réseau ni message de
      réussite.
- [ ] Une nouvelle tentative conserve `local_id`, `payload` et `observed_at`.
- [ ] Une synchronisation réussie sans photo vide la file locale.
- [ ] Les photos restent présentes jusqu'à confirmation par la fonctionnalité 19.
- [ ] Une erreur API `401` conserve le signalement et suspend la synchronisation
      jusqu'au rétablissement de l'authentification.
- [ ] Un signalement en file rejeté avec `422` reste dans l'état `failed` ;
      une nouvelle soumission en ligne rejetée avec `422` est retirée de la
      file et son formulaire reste modifiable.
- [ ] Les erreurs réseau et `5xx` réessayables ne provoquent pas de boucle
      rapide.
- [ ] L'ordre FIFO est maintenu et deux onglets ne transmettent pas
      simultanément la même entrée.
- [ ] Les baux expirés sont récupérés après rechargement/crash sans changer la
      clé d'idempotence.
- [ ] Les migrations préservent les signalements en attente et les pièces
      jointes ; les versions non prises en charge ne sont pas effacées.
- [ ] La suppression explicite efface le signalement et ses fichiers locaux liés.
- [ ] Les tests utilisent les mêmes noms de base/magasin que
      `tests/e2e/reporter/contract.ts`.

## Version anglaise

- [IndexedDB lifecycle — English](../../reference/03-indexeddb-lifecycle.md)
