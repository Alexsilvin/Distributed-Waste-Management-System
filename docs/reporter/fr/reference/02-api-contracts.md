# Contrats API et exemples

> **Fonctionnalité 43 — référence détaillée des frontières API**
>
> Cette page décrit les données qui franchissent les frontières entre les
> modules de l'application Reporter : les données reçues, celles qui sont
> envoyées et l'interprétation des réponses. Elle rassemble les informations
> disponibles dans la [PR d'implémentation #204](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/204)
> et la [PR de tests provisoire #137](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/137).

[Retour à la vue d'ensemble de la fonctionnalité 43](01-report-form-offline.md).

!!! warning "À vérifier avec la fonctionnalité 18 avant mise en production"
    La PR #204 fournit des interfaces TypeScript et un faux service en mémoire,
    mais pas de client HTTP de production. La route et le contenu ci-dessous
    reflètent le contrat utilisé par la PR #137 et les fichiers de contrat API
    cités dans la PR #204. Vérifiez-les avec la spécification OpenAPI canonique
    de la fonctionnalité 18 avant d'activer le trafic réel.

## 1. Carte des frontières entre modules

```mermaid
flowchart LR
    AUTH[Module d'authentification/session] -->|principal authentifié| APP[Fonction Reporter]
    GEO[Géolocalisation du navigateur ou saisie manuelle] -->|coordonnées + source| APP
    APP -->|JSON ReportCreate + en-tête d'idempotence| API[API de signalement fonctionnalité 18]
    API -->|Report ou erreur normalisée| APP
    APP -. métadonnées/fichier photo après création .-> PHOTO[API de pièces jointes fonctionnalité 19]
    PHOTO -. confirmation de pièce jointe .-> APP
    APP -->|données QueuedReport| DB[(File locale IndexedDB)]
```

| Producteur/module | Données consommées par Reporter | Sens | Règles du contrat |
|---|---|---|---|
| Fournisseur d'authentification/session existant | État authentifié et principal courant ; le client API obtient l'identifiant de session par l'intégration d'authentification existante. | Vers Reporter | Ne placez aucun identifiant d'authentification dans le corps de la requête, l'URL, IndexedDB, les journaux ou les exemples. L'API déduit l'identité de l'auteur et du tenant de la session authentifiée. |
| Géolocalisation du navigateur ou contrôles de localisation | Latitude, longitude, précision facultative et source (`gps` ou `manual_pin`). | Vers le formulaire | Convertissez en valeurs numériques WGS 84 et vérifiez les plages avant stockage. `sensor` n'est pas une source sélectionnable par l'utilisateur. |
| Formulaire/couche métier Reporter | Objet `ReportCreate` validé. | Frontière interne | Séparez les libellés et l'état de l'interface du contenu API en snake_case. N'envoyez aucun champ non reconnu. |
| API de signalement des emplacements, fonctionnalité 18 | `Report` créé, résultats de liste/détail ou erreurs. | Vers Reporter | Validez les réponses à l'exécution ; les types TypeScript ne valident pas les données réseau. |
| Fonctionnalité 19 — pièces jointes photo | Résultat d'envoi/confirmation de pièce jointe après création du signalement. | Vers Reporter | L'envoi photo est distinct de `ReportCreate` ; la route et le schéma exacts ne sont pas encore définis ici. |
| File locale de la fonctionnalité 43 | `QueuedReport` avec ULID stable et contenu immuable. | Frontière interne | Le même `local_id` est envoyé dans `X-Idempotency-Key` à chaque nouvelle tentative. Voir le [cycle de vie d'IndexedDB](03-indexeddb-lifecycle.md). |

## 2. Requête de création d'un signalement

### Forme HTTP actuellement utilisée par le contrat E2E

```http
POST /v1/api/locations/reports
Authorization: Bearer <session-managed-token>
X-Idempotency-Key: 01JDEXAMPLE0000000000000A1
Content-Type: application/json
Accept: application/json
```

La valeur bearer est un exemple fictif, jamais une valeur à inscrire en dur.
Le fournisseur de session transmet les identifiants au client HTTP. La clé
d'idempotence est l'ULID `QueuedReport.local_id` : créez-la une seule fois et
réutilisez-la à chaque répétition.

### Contenu JSON autorisé

Le type `ReportCreate` de la PR #204 autorise les champs suivants. Le serveur
rejette les clés inconnues.

```ts
interface ReportCreate {
  latitude: number; // finie, -90..90
  longitude: number; // finie, -180..180
  accuracy_m?: number; // 0..10_000
  location_source?: "gps" | "manual_pin"; // valeur API par défaut : "gps"
  amount_bucket: "empty" | "low" | "moderate" | "high" | "overflow";
  waste_type:
    | "household"
    | "plastic"
    | "organic"
    | "construction"
    | "electronic"
    | "hazardous"
    | "mixed"
    | "other";
  description?: string; // 500 caractères maximum
  observed_at?: string; // date/heure d'observation ISO 8601 ; pas dans le futur
}
```

`observed_at` est facultatif dans le type API actuel, mais l'application
Reporter doit le fournir pour préserver l'heure d'observation lors d'une
synchronisation hors ligne différée. Cette valeur diffère de `created_at`,
l'heure de création côté serveur.

### Exemple : signalement par GPS

Toutes les valeurs sont fictives. N'utilisez pas de vraies données d'auteur
dans les fixtures.

```json
{
  "latitude": 3.848,
  "longitude": 11.5021,
  "accuracy_m": 8,
  "location_source": "gps",
  "amount_bucket": "high",
  "waste_type": "household",
  "description": "Exemple fictif : déchets près de l'entrée du marché",
  "observed_at": "2026-12-13T10:00:00Z"
}
```

### Exemple : emplacement sélectionné manuellement

```json
{
  "latitude": 3.849,
  "longitude": 11.503,
  "location_source": "manual_pin",
  "amount_bucket": "moderate",
  "waste_type": "plastic",
  "observed_at": "2026-12-13T10:05:00Z"
}
```

N'ajoutez pas `reporter`, `reporter_id`, `tenant_id`, l'`id` serveur, l'état
de la file locale, des photos ou des champs réservés à l'interface à la
requête. La valeur `unknown` ne fait pas partie de l'énumération de création
actuelle ; si le produit en a besoin, mettez à jour ensemble la spécification
API, le faux service et les tests avant de l'envoyer.

## 3. Réponse en cas de succès

Le type `Report` et le faux service de la PR #204 renvoient le modèle de
signalement côté serveur. Cet exemple est fictif et illustre la forme cible ;
il ne s'agit pas d'une réponse relevée sur un serveur de production :

```json
{
  "id": "7f3c2a6e-1b4d-4f7a-9e2a-5c8d1e0b9a11",
  "tenant_id": "test-district",
  "latitude": 3.848,
  "longitude": 11.5021,
  "accuracy_m": 8,
  "location_source": "gps",
  "amount_bucket": "high",
  "waste_type": "household",
  "description": "Exemple fictif : déchets près de l'entrée du marché",
  "status": "open",
  "reporter": {
    "id": "synthetic-reporter",
    "role": "field_agent"
  },
  "observed_at": "2026-12-13T10:00:00Z",
  "created_at": "2026-12-13T10:06:00Z",
  "updated_at": "2026-12-13T10:06:00Z",
  "version": 1
}
```

| Champ de réponse | Signification |
|---|---|
| `id` | Identifiant du signalement attribué par le serveur. |
| `tenant_id`, `reporter` | Contexte d'appartenance et d'auteur déterminé par le serveur ; ne les définissez jamais côté client. |
| `observed_at` | Heure à laquelle les déchets ont été observés. |
| `created_at`, `updated_at` | Horodatages du serveur. |
| `version` | Version utilisée pour le contrôle optimiste de concurrence lors des mises à jour. |
| `status` | État API : `open`, `collection_requested`, `collected` ou `invalid`. Ce n'est pas l'état de synchronisation local. |

Le faux service définit par défaut `location_source` à `gps`, le statut à
`open` et la version à `1`. Vérifiez l'enveloppe réelle et le code HTTP avec la
spécification OpenAPI de la fonctionnalité 18. Le helper E2E actuel de la
PR #137 ne renvoie que `{ "id": "..." }`, tandis que `ReportApi.createReport`
est typé pour renvoyer un `Report` complet. Résolvez cette incompatibilité et
mettez à jour le faux test avant de l'utiliser comme critère d'intégration.
N'affaiblissez pas la validation à l'exécution pour la masquer.

## 4. Erreurs et normalisation côté client

La PR #204 définit une forme normalisée `ApiError` côté client :

```ts
interface FieldError {
  field: string;
  message: string;
}

class ApiError extends Error {
  status: number; // 0 signifie qu'aucune réponse HTTP n'a été reçue/erreur réseau
  errors: FieldError[];
}
```

Cette forme est celle normalisée par l'adaptateur frontend. **Ce n'est pas un
schéma d'erreur HTTP brut confirmé.** Le helper de test de la PR #137 renvoie
actuellement un corps fictif `application/problem+json` avec `status` et
`title` ; la fonctionnalité 18 doit définir le format réellement transmis.

| Situation | Comportement de l'interface |
|---|---|
| `0` / erreur réseau | Conservez le `local_id` stable, gardez le signalement dans la file et réessayez avec un délai exponentiel plafonné. |
| `401` | Conservez le signalement, suspendez la synchronisation et reprenez après rétablissement de l'authentification. |
| `404` | Affichez « introuvable » pour une demande de détail ; ne considérez pas cette réponse comme une création réussie. |
| `412` | Conflit de mise à jour : rechargez la dernière version avant de proposer une nouvelle mise à jour. |
| `422` lors d'une nouvelle création en ligne | Affichez les erreurs de champ, préservez les valeurs du formulaire et retirez l'entrée temporaire rejetée de la file. |
| `422` lors de la synchronisation d'une entrée en file | Marquez-la `failed`, conservez le contenu et arrêtez les nouvelles tentatives automatiques jusqu'à correction/nouvel essai. |
| `5xx`, délai dépassé, limitation de débit | Conservez et réessayez ; respectez `Retry-After` s'il est fourni. |

N'affichez pas sans assainissement les messages bruts du serveur, les traces
d'erreur ou les corps de réponse. Ne journalisez pas les contenus de requête,
coordonnées, photos ou identifiants d'authentification.

## 5. Autres opérations API et photos

L'interface `ReportApi` de la PR #204 déclare aussi :

| Méthode | Comportement prévu par le contrat |
|---|---|
| `listReports(query?)` | Liste les signalements, avec filtres facultatifs de quantité, type de déchets, statut et limite ; renvoie `items` et `next_cursor`. |
| `getReport(id)` | Renvoie un signalement serveur ou une erreur normalisée indiquant qu'il est introuvable. |
| `updateReport(id, patch, expectedVersion)` | Envoie une mise à jour partielle avec la version attendue ; un vrai adaptateur devrait transmettre cette version dans `If-Match`. |

Les chemins HTTP exacts et les enveloppes de pagination/erreur de ces méthodes
doivent provenir de la définition OpenAPI de la fonctionnalité 18 ; ne les
déduisez pas des noms de méthodes.

Les photos **ne font pas partie de `ReportCreate`** et ne doivent pas être
envoyées en multipart à la route de création. La fonctionnalité 19 définit le
contrat d'envoi séparé. Conservez les fichiers photo localement jusqu'à
confirmation de ce service. La PR E2E actuelle marque la synchronisation des
photos `test.fixme`.

## 6. Liste de vérification des contrats

- [ ] Confirmer la route de création, l'authentification, le code de succès et
      l'enveloppe de réponse avec la fonctionnalité 18.
- [ ] Résoudre l'incompatibilité entre la réponse complète `Report` et le
      fixture E2E `{id}`.
- [ ] Confirmer si l'énumération de quantité à cinq valeurs est définitive ;
      `unknown` en est actuellement exclu.
- [ ] Confirmer l'orthographe de l'en-tête d'idempotence, le format ULID, les
      règles de répétition et la durée de conservation de la clé avec la
      fonctionnalité 20.
- [ ] Définir la séquence d'envoi de la fonctionnalité 19, les limites de
      taille/type, les erreurs et la réponse de pièce jointe avant d'activer
      la synchronisation des photos.
- [ ] Garder les `data-testid` de test et les noms IndexedDB dans le fichier
      de contrat E2E ; les convenir avec l'implémenteur plutôt que de les
      traiter comme des exigences du contrat réseau.

## Version anglaise

- [API contracts and examples — English](../../reference/02-api-contracts.md)
