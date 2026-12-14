# Interface de signalement : formulaire et synchronisation hors ligne

> **Fonctionnalité 43 — spécification d'implémentation**
>
> Cette page décrit le produit, l'architecture, les interactions et la
> vérification de l'interface Reporter de DWMS. Elle doit permettre à une
> personne ou à un assistant de développement de réaliser la fonctionnalité
> sans devoir inventer ses comportements fondamentaux.

| Propriété | Spécification |
|---|---|
| Objectif | 1 — collecter des informations sur les emplacements de déchets |
| Fonctionnalité | 43 — formulaire de signalement et fonctionnement hors ligne |
| Branche d'implémentation du catalogue | `feat/obj1/fr-form` |
| Branche de tests du catalogue | `test/obj1/fr-offline-e2e` |
| Cible de déploiement | Application web statique distribuée par un CDN |
| Dépendance du catalogue | Fonctionnalité 18 — API de signalement des déchets |
| Capacités API requises | Pièces jointes photo de la fonctionnalité 19 et idempotence de la fonctionnalité 20 lorsqu'elles sont activées par l'API |
| Fonctionnalité ultérieure | Fonctionnalité 44 — PWA, internationalisation et accessibilité |
| Stack frontend | Voir l'état des lieux ci-dessous, fondé sur les éléments disponibles |
| Utilisateurs principaux | Agents de terrain et citoyens authentifiés |

## Stack technique et état des PR

| Couche | Stack | Éléments disponibles et état |
|---|---|---|
| Squelette d'implémentation Reporter | TypeScript `^7.0.2`, Vite `^8.4.1`, Vitest `^5.1.2`, pnpm `12.26.0` | La [PR #204](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/204) ajoute les types de signalement, l'interface `ReportApi`, un faux service en mémoire, des fixtures et des tests unitaires. Elle n'ajoute **pas** encore le formulaire React, le client HTTP réel ni la file hors ligne. |
| Conventions d'interface du dépôt | React 18, Vite, TanStack Query, `react-hook-form` ; TypeScript 5.x | Exigées par `CONTRIBUTING.md` ; les dépendances React/de formulaire ne figurent pas dans le manifeste décrit par la PR #204. |
| Tests de bout en bout Reporter | Playwright Test `1.49.1`, TypeScript `5.6.3` | La [PR de test provisoire #137](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/137) ajoute des spécifications dans `tests/e2e/reporter/` et un paquet distinct `tests/e2e`. Son auteur indique que les tests se compilent et sont listés, mais qu'ils n'ont pas été exécutés contre l'implémentation réelle. |
| Ce site de documentation | MkDocs `1.6.1`, Material for MkDocs `9.5.49`, `mkdocs-swagger-ui-tag` `0.8.1` | Versions définies dans `docs/requirements.txt`. Le `mkdocs.yml` partagé met en forme les blocs Mermaid, mais ne charge pas le moteur JavaScript Mermaid : les diagrammes apparaissent donc sous forme de code source. Leur rendu exige une modification partagée du site approuvée ou des diagrammes statiques. |

!!! warning "Résoudre le désaccord de version TypeScript"
    Le squelette d'implémentation demande TypeScript `^7.0.2`, alors que
    `CONTRIBUTING.md` spécifie TypeScript 5.x et que le paquet E2E fixe la
    version à 5.6.3. Convenez d'une version prise en charge par les paquets
    Reporter et E2E ainsi que par les conventions du projet avant de considérer
    la stack définitive. Ne laissez pas entendre que React est déjà installé
    simplement parce que le dépôt le recommande.

Les PR étaient ouvertes au moment de l'examen des sources. Elles fournissent
des éléments utiles à l'intégration, mais une interface proposée, un faux
service ou une hypothèse de test ne prouve pas que l'API de production ou le
comportement Reporter sont implémentés. Cette spécification distingue les
éléments des PR, les comportements exigés et les questions d'intégration
encore ouvertes.

Cette fonctionnalité est une **application frontend**, et non un nouveau
microservice backend. Elle doit pouvoir être construite et déployée
indépendamment sous forme de fichiers statiques, communiquer en HTTPS avec
l'API de signalement des emplacements et continuer à accepter des
signalements lorsque l'API ou le réseau est indisponible. L'API est la source
de vérité pour la persistance ; le navigateur conserve la file durable des
signalements dont l'API n'a pas encore confirmé la réception.

## 1. Objectifs, périmètre et frontières

### Objectifs

- Recueillir un signalement complet et validé sur téléphone, tablette ou
  ordinateur.
- Permettre de choisir l'emplacement avec la géolocalisation de l'appareil ou
  une saisie/un choix manuel des coordonnées. La carte ne doit jamais être le
  seul moyen de définir l'emplacement.
- Enregistrer localement chaque signalement valide avant toute transmission
  réseau.
- Conserver les signalements en attente et leurs pièces jointes après un
  rechargement ou un redémarrage du navigateur.
- Synchroniser sans risque et dans l'ordre de création, avec des identifiants
  d'idempotence stables.
- Rendre compréhensibles tous les états et actions de récupération, utilisables
  au clavier et accessibles aux technologies d'assistance.
- Livrer une application statique construite séparément, avec configuration,
  contrôles de santé et vérifications de déploiement documentés.

### Inclus dans la fonctionnalité 43

- Composition du signalement et validation côté client.
- Horodatage de l'appareil et identité issue de la session authentifiée.
- Plusieurs photos facultatives, sous réserve des limites API/serveur.
- File locale durable, cycle de synchronisation, nouvelles tentatives limitées
  et réessai manuel.
- Affichage de la file et des états, avec actions de récupération non
  destructives.
- Frontière du client API, configuration d'exécution, déploiement CDN et tests.

### Explicitement exclu

- Inscription, réinitialisation de mot de passe et implémentation du fournisseur
  d'authentification. L'application utilise la session authentifiée établie
  par le projet.
- Validation serveur, stockage faisant autorité des signalements et des
  photos, implémentation de la déduplication et rendu de carte/GeoJSON.
- Modification ou suppression d'un signalement après son acceptation par le
  serveur.
- Service worker, invite d'installation, cache hors ligne du shell de
  l'application, notifications push et catalogues de traduction : ces sujets
  relèvent de la fonctionnalité 44. La file IndexedDB et le formulaire hors
  ligne restent requis ici.
- Toute affirmation selon laquelle un signalement en file apparaît sur la
  carte partagée avant confirmation de sa synchronisation par l'API.

## 2. Comportement produit

### Champs du signalement

| Champ | Obligatoire | Source et comportement |
|---|---:|---|
| Emplacement | Oui | Latitude/longitude obtenues par géolocalisation du navigateur ou saisies/sélectionnées manuellement. Afficher les coordonnées et leur précision lorsqu'elles sont connues. |
| Quantité estimée | Oui | Une valeur parmi `empty`, `low`, `moderate`, `high` ou `overflow`, conforme au contrat `ReportCreate` actuel. Aucune valeur par défaut implicite. |
| Type de déchets | Oui | Une valeur parmi `household`, `plastic`, `organic`, `construction`, `electronic`, `hazardous`, `mixed` ou `other`, conforme au contrat `ReportCreate` actuel. |
| Description | Non | Texte brut facultatif, 500 caractères maximum. L'afficher comme texte, jamais comme HTML. |
| Photos | Non | Éléments facultatifs envoyés par la capacité pièces jointes de la fonctionnalité 19, et non intégrés au JSON de création de la fonctionnalité 18. Le flux hors ligne des photos n'est pas encore vérifié par la PR #137. |
| Auteur du signalement | Oui | Identité en lecture seule provenant de la session authentifiée ; ne jamais demander ni conserver les identifiants dans le signalement. |
| Heure d'observation | Oui pour la reprise hors ligne | Enregistrer l'heure à laquelle les déchets ont été observés dans `observed_at` (ISO 8601 UTC) et la conserver à chaque nouvelle tentative. L'API rend ce champ facultatif et lui attribue une valeur par défaut s'il est omis ; le client hors ligne doit l'envoyer pour éviter de remplacer l'heure d'observation par l'heure de synchronisation. |

Les coordonnées doivent être des nombres finis dans les limites WGS 84 :
latitude `[-90, 90]` et longitude `[-180, 180]`. Si le fournisseur de
localisation fournit une précision, affichez-la en mètres et conservez-la avec
la position ; le contrat actuel accepte `accuracy_m` de 0 à 10 000. Une
précision médiocre doit être signalée afin que l'utilisateur puisse relancer
le GPS ou saisir la position manuellement ; ne la présentez pas silencieusement
comme exacte.

Le README du projet mentionne une catégorie de carte `unknown`/périmée, mais
le type `ReportCreate` de la PR #204 et les tests de la PR #137 n'autorisent
que les cinq valeurs ci-dessus. N'envoyez pas `unknown` comme quantité à moins
que la personne responsable du contrat API l'ajoute explicitement au schéma
de création et que les tests soient mis à jour. N'intégrez dans aucune
fixture, capture, exemple ou test automatisé l'identité réelle d'un citoyen ou
d'un agent.

### Parcours utilisateur principal

1. L'utilisateur ouvre l'application et voit l'état de sa session et du réseau,
   sans être empêché de consulter les signalements déjà en file.
2. Il commence un nouveau signalement. L'application enregistre l'heure et
   l'associe à l'identité de la personne connectée.
3. Il indique l'emplacement avec le GPS ou les contrôles manuels accessibles,
   choisit le type et la quantité de déchets, et peut joindre des photos.
4. Il vérifie le récapitulatif et envoie le signalement.
5. L'application le valide puis enregistre durablement son instantané et les
   références/fichiers photo locaux dans la file **avant** de lancer une
   requête réseau.
6. Si l'API confirme la réception, l'application affiche `Synchronisé` et
   retire l'entrée de la file non synchronisée. Si l'API est inaccessible,
   elle conserve l'entrée et affiche `Synchronisation en attente` ou `Échec`,
   avec explication et action de récupération. L'envoi éventuel des photos
   suit le contrat distinct de la fonctionnalité 19.
7. Au retour du réseau ou de l'authentification, les signalements éligibles
   sont synchronisés dans leur ordre de création. La personne peut quitter la
   page ; la session suivante reprend à partir d'IndexedDB.

### Modèle de routes

Utilisez des routes client simples ou le modèle de navigation déjà employé par
le squelette :

| Route | Fonction |
|---|---|
| `/reports/new` | Composer et envoyer un signalement. |
| `/reports` | Consulter les signalements locaux en attente, en cours ou en échec ; les signalements confirmés sont disponibles dans la vue venant du serveur et ne sont pas gardés dans la file non synchronisée. |
| `/reports/:localId` | Consulter un signalement en file et les détails de sa synchronisation. |

Les routes doivent être rechargeables directement grâce au repli SPA du CDN.
Ne placez dans l'URL ni coordonnées, ni identité, ni photo, ni jeton d'accès.

### Exigences d'écran et de mise en page

L'application doit ressembler à un outil de terrain prêt à l'emploi, et non à
un formulaire d'administration générique : hiérarchie claire, surfaces
sobres, typographie lisible, espacements maîtrisés et couleur d'accent
modérée. N'utilisez la palette de carte du projet que lorsque sa sémantique
est pertinente ; une couleur seule ne doit pas indiquer un état ou une erreur.

| Vue | Contenu requis |
|---|---|
| Enveloppe de l'application | Nom du produit/de la section, auteur connecté, état de connexion et accès toujours visible au nombre/à la liste des signalements en attente. |
| Nouveau signalement | Titres de section courts, contrôles d'emplacement, type et quantité de déchets, pièces facultatives, contexte de date/auteur, action claire d'enregistrement/envoi. |
| Panneau d'emplacement | Coordonnées, précision ou indisponibilité, action `Utiliser ma position`, relance et alternative accessible par saisie ou repère manuel. |
| Panneau des photos | Sélecteur de fichiers, aperçus, commandes de suppression et contraintes/aide issues de la configuration ou de l'API lorsqu'elles existent. |
| Vérification et envoi | Récapitulatif compréhensible, erreurs de validation et action explicite indiquant que le signalement sera enregistré localement puis synchronisé dès que possible. |
| File d'attente | Date de création, résumé de l'emplacement, quantité/type, état textuel et seules les actions permises pour cet état. |
| Détail du signalement | Récapitulatif complet et résultat de synchronisation. Les entrées en échec proposent une relance et une explication non sensible. |

Sur petit écran, utilisez une seule colonne ; sur grand écran, une disposition
intentionnelle formulaire/récapitulatif à deux colonnes. Les cibles tactiles
doivent être confortables, l'action principale facile à trouver, et aucun
parcours ne doit dépendre du survol. N'imposez pas une carte plein écran :
l'interaction avec une carte est une aide facultative pour choisir
l'emplacement, pas un prérequis à l'envoi.

## 3. Architecture

### Contexte système

```mermaid
flowchart LR
    U[Agent de terrain ou citoyen] -->|HTTPS| CDN[CDN / hébergement statique]
    CDN --> APP[Application web Reporter]
    APP --> AUTH[Fournisseur de session/authentification existant]
    APP --> IDB[(IndexedDB du navigateur\nsignalements + fichiers photo)]
    APP -->|JSON HTTPS : ReportCreate| API[API de signalement\nfonctionnalité 18]
    APP -. envoi facultatif de pièces jointes .-> PHOTO[API photo\nfonctionnalité 19]
    API --> DB[(Stockage faisant autorité)]
    PHOTO --> OBJ[(Stockage des photos)]
    API --> MAP[Consommateurs de carte/signalements]
    NET[Événements réseau et online du navigateur] -. indication d'état .-> APP
```

L'application statique n'a pas son propre serveur d'exécution. Le CDN sert le
shell compilé et ses ressources ; les requêtes API vont à l'API de signalement
déployée séparément. IndexedDB est la file locale durable, et ne remplace pas
le stockage serveur.

### Architecture des composants frontend

```mermaid
flowchart TD
    APP[Enveloppe de l'application / composition des routes] --> SESSION[Fournisseur de session]
    APP --> NETWORK[État réseau et synchronisation]
    APP --> FORM[Route du formulaire]
    APP --> QUEUE[Route de la file locale]
    FORM --> LOCATION[Contrôles de localisation]
    FORM --> ATTR[Attributs des déchets]
    FORM --> PHOTOS[Sélecteur de photos]
    FORM --> REVIEW[Vérification et envoi]
    FORM --> VALIDATION[Validation du formulaire]
    REVIEW --> REPO[Dépôt de signalements]
    QUEUE --> REPO
    QUEUE --> SYNC[Coordinateur de synchronisation]
    NETWORK --> SYNC
    SESSION --> REPO
    REPO --> DB[(Adaptateur IndexedDB)]
    SYNC --> API[Client API de signalement]
    API --> SERVER[API fonctionnalité 18]
```

Séparez l'interface, le stockage durable et le transport. Les composants React
ne doivent ni écrire directement dans IndexedDB ni effectuer des appels
`fetch` ad hoc. Le dépôt gère la persistance et les transitions d'état ;
l'adaptateur API gère la sérialisation, les en-têtes d'authentification, la
validation des réponses et la normalisation des erreurs.

### Cycle de vie d'un signalement

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingSync: valider et enregistrer localement
    PendingSync --> Syncing: le worker réserve le signalement
    Syncing --> Synced: l'API confirme le signalement
    Syncing --> PendingSync: échec temporaire/réseau
    Syncing --> Failed: rejet définitif ou limite de tentatives atteinte
    Failed --> PendingSync: nouvel essai ou correction
    Synced --> [*]: retirer de la file non synchronisée
```

`Draft` est un formulaire en mémoire, pas un signalement validé. La file
utilise les états `pending`, `syncing` et `failed` ; `Synced` est une
confirmation d'interface de courte durée, pas un enregistrement conservé dans
la file. La PR #137 prévoit qu'après un signalement réussi sans photo, la file
et l'entrée IndexedDB soient vides. Enregistrez chaque transition avant de
l'annoncer dans l'interface. Au démarrage, un état `Syncing` doit pouvoir être
récupéré : repassez-le à `PendingSync` après avoir vérifié qu'aucune requête
active ne le possède encore. Lors de l'intégration des envois photo de la
fonctionnalité 19, conservez les fichiers locaux jusqu'à confirmation API ;
la PR E2E marque actuellement ce cas `test.fixme`.

### Séquence d'envoi et de synchronisation

```mermaid
sequenceDiagram
    actor User as Utilisateur
    participant UI as Interface Reporter
    participant Repo as Dépôt de signalements
    participant IDB as IndexedDB
    participant Sync as Coordinateur de synchronisation
    participant API as API fonctionnalité 18

    User->>UI: Envoyer un signalement valide
    UI->>Repo: create(report, photos facultatives)
    Repo->>IDB: Enregistrer payload + local_id + queued_at
    IDB-->>Repo: Écriture durable terminée
    Repo-->>UI: Synchronisation en attente
    UI-->>User: Signalement enregistré localement
    Sync->>Repo: Réserver la plus ancienne entrée éligible
    Repo->>IDB: Définir Syncing avec bail
    Sync->>API: Envoyer payload + même X-Idempotency-Key
    alt L'API confirme la création ou le résultat idempotent antérieur
        API-->>Sync: ID serveur + résultat accepté
        Sync->>IDB: Retirer l'entrée sans photo confirmée
        IDB-->>UI: File vide pour ce signalement
        UI-->>User: Synchronisé
    else Échec réseau/service temporaire
        API--xSync: Délai dépassé, hors ligne ou réponse réessayable
        Sync->>IDB: Repasser à PendingSync avec métadonnées de nouvelle tentative
        IDB-->>UI: État de file mis à jour
        UI-->>User: En attente avec prochaine tentative/état
    else Authentification requise
        API-->>Sync: 401 non autorisé
        Sync->>IDB: Conserver l'entrée et suspendre la synchronisation
        IDB-->>UI: Entrée toujours en file
        UI-->>User: Demander une nouvelle connexion
    else Rejet définitif d'une entrée déjà en file
        API-->>Sync: Réponse non réessayable
        Sync->>IDB: Enregistrer Failed et une erreur sûre
        IDB-->>UI: État de file mis à jour
        UI-->>User: Échec et conseils de récupération
    else Rejet de validation d'une nouvelle soumission en ligne
        API-->>Sync: Détails de validation 422
        Sync->>IDB: Retirer l'entrée rejetée
        IDB-->>UI: Aucune entrée en file
        UI-->>User: Garder les valeurs du formulaire et afficher les erreurs
    end
```

## 4. Décisions d'architecture

Ces décisions concernent l'implémentation de la fonctionnalité 43 ; elles ne
remplacent pas les décisions système relevant de l'API, de l'authentification
ou de la fonctionnalité 44.

### ADR 43-1 — Frontend statique déployé indépendamment

- **Décision :** construire une application monopage TypeScript/React/Vite et
  déployer sa sortie statique versionnée sur CDN/stockage objet. Garder l'URL
  de base de l'API et les paramètres publics non secrets dans la configuration
  d'exécution.
- **Motif :** le catalogue attribue cette fonctionnalité à la classe de
  déploiement edge/CDN ; l'application statique peut être publiée
  indépendamment des conteneurs backend.
- **Conséquences :** aucun secret serveur ni identifiant API privilégié ne
  peut être livré au navigateur. L'hôte doit fournir un repli SPA et des
  en-têtes cache corrects. CORS et l'authentification de l'API doivent
  autoriser l'origine déployée.

### ADR 43-2 — File durable IndexedDB

- **Décision :** utiliser IndexedDB pour les métadonnées de signalement et les
  fichiers binaires photo. Le masquer derrière un dépôt typé et utiliser de
  façon cohérente une petite bibliothèque IndexedDB maintenue ou l'API native.
- **Motif :** le stockage navigateur doit survivre aux rechargements et
  redémarrages et prendre en charge les enregistrements structurés et les
  fichiers. `localStorage` est synchrone, limité aux chaînes et inadapté aux
  pièces jointes.
- **Conséquences :** le quota et l'éviction restent sous le contrôle du
  navigateur. Signalez les erreurs de stockage avant d'affirmer qu'un
  signalement est enregistré ; ne remplacez pas silencieusement un échec par
  une réussite en mémoire seulement. Guidez l'utilisateur en cas de quota
  épuisé. Ne stockez ni identifiants ni données personnelles sans lien.
  Consultez le [cycle de vie IndexedDB](03-indexeddb-lifecycle.md) pour les
  magasins, migrations, reprises, durées de conservation et suppressions.

### ADR 43-3 — Identité ULID stable de la file

- **Décision :** créer un seul ULID `local_id` lorsqu'un signalement devient
  une entrée durable. Réutiliser cette valeur inchangée dans l'en-tête
  `X-Idempotency-Key` à chaque nouvelle tentative.
- **Motif :** un délai dépassé peut survenir après la validation serveur mais
  avant la réception de la réponse par le navigateur. L'API doit renvoyer le
  résultat initial au lieu de créer un doublon.
- **Conséquences :** l'interface client et le contrat de test des PR #204 et
  #137 conviennent de transmettre la clé séparément à `createReport` et de
  l'envoyer dans `X-Idempotency-Key` ; sa valeur est le `local_id` de la file.
  La PR #137 marque le test E2E de répétition serveur sans doublon
  `test.fixme` en attendant la fonctionnalité 20. Ne générez jamais un nouvel
  ID lors d'une relance. Un verrouillage client seul ne suffit pas à dédupliquer.

### ADR 43-4 — Persister avant l'envoi et utiliser une machine à états explicite

- **Décision :** enregistrer localement le signalement complet et ses pièces
  avant transmission. Modéliser la synchronisation avec les états persistés
  décrits dans le [cycle de vie IndexedDB](03-indexeddb-lifecycle.md).
- **Motif :** le signalement ne doit pas être perdu si la connexion tombe
  pendant l'envoi ; l'état visible doit survivre au redémarrage.
- **Conséquences :** l'enregistrement local peut réussir alors que l'envoi
  serveur est en attente. L'interface doit indiquer `Synchronisation en
  attente`, et non prétendre que le serveur a reçu le signalement. Si la
  persistance durable échoue, bloquez l'envoi et expliquez le problème.

### ADR 43-5 — Synchronisation au premier plan et nouvelles tentatives limitées

- **Décision :** démarrer la synchronisation après l'enregistrement local, au
  démarrage de l'application, aux événements `online` du navigateur et lors
  d'une relance explicite. Traiter un signalement à la fois, du plus ancien au
  plus récent. Tant que l'application est ouverte, appliquer un recul
  exponentiel plafonné avec jitter. Ne pas exiger la prise en charge de
  Background Sync.
- **Motif :** la prise en charge et les garanties d'exécution de la
  synchronisation arrière-plan varient selon les navigateurs ; les relances au
  premier plan sont portables et testables.
- **Conséquences :** ne promettez pas une synchronisation immédiate lorsque le
  navigateur est fermé et que le réseau revient. La prochaine ouverture ou
  session en ligne reprend la file. Expliquez clairement ce comportement.

### ADR 43-6 — Adaptateur au contrat API

- **Décision :** faire passer tous les appels distants par un adaptateur API
  versionné. Il suit la forme de l'API de signalement encodée par la PR #204
  et son contrat source `docs/api/locations.yaml` ; la PR #204 ne fournit
  actuellement qu'une interface et un faux service, pas d'adaptateur HTTP de
  production.
- **Motif :** l'interface Reporter ne doit pas dépendre de noms de transport
  ni de détails de réponse serveur dispersés dans les composants.
- **Conséquences :** isolez l'adaptateur de transport. Lors de l'implémentation
  du client HTTP, vérifiez la route de la passerelle, l'authentification et
  l'enveloppe des réponses/erreurs avec le contrat OpenAPI de la fonctionnalité
  18. Voir [Contrats API et exemples](02-api-contracts.md).

## 5. Contrats des modules et guides détaillés

La vue d'ensemble rassemble le produit et les décisions d'architecture. Les
formats réseau concrets et le fonctionnement du stockage navigateur sont
décrits dans des pages spécialisées, afin que chaque contrat ait une source
détaillée unique :

| Guide | Contenu |
|---|---|
| [Contrats API et exemples Reporter](02-api-contracts.md) | Données reçues des modules d'authentification/localisation/API ; JSON `ReportCreate`, en-têtes, réponse, erreurs normalisées, exemples et incompatibilités ouvertes. |
| [Cycle de vie IndexedDB Reporter](03-indexeddb-lifecycle.md) | Stockage `QueuedReport`, proposition de magasins, migration, états de synchronisation, reprise multi-onglets, quota, conservation et suppression. |
| [Démarrage rapide développeur](../guides/02-developer-quickstart.md) | Prérequis, commandes des paquets, configuration Playwright, limites actuelles des PR et aperçu local de la documentation. |

Résumé des frontières d'implémentation :

- La session authentifiée fournit l'identité/les identifiants ; l'identité de
  l'auteur n'est pas un champ du corps de requête.
- Les contrôles GPS/manuels fournissent les coordonnées WGS 84 et une source
  `gps`/`manual_pin`.
- La fonctionnalité 18 reçoit du JSON `ReportCreate`. La fonctionnalité 19
  gère un flux API distinct pour les photos ; celles-ci ne sont pas des champs
  de création de signalement.
- L'envoi hors ligne utilise un contenu immuable et un ULID `local_id` stable,
  transmis dans `X-Idempotency-Key`.
- Validez chaque réponse API à l'exécution. La réponse `Report` complète de la
  PR d'implémentation et la réponse fictive `{ "id": "..." }` de la PR E2E
  doivent encore être harmonisées.

## 6. Vue d'ensemble de la synchronisation

- Enregistrez le contenu de requête immuable et l'identifiant local stable
  avant d'affirmer que le signalement est mis en file ou de l'envoyer.
- Synchronisez en ordre FIFO. Utilisez une réservation inter-onglets à
  expiration ; ne gardez jamais une transaction IndexedDB ouverte pendant
  l'attente réseau.
- Un `401` suspend la synchronisation sans supprimer le signalement. Un `422`
  lors d'une nouvelle soumission en ligne garde le formulaire modifiable et
  retire l'entrée temporaire rejetée ; un `422` sur une entrée déjà en file
  reste visible à l'état `failed`.
- Après validation de la réponse serveur, retirez de la file non synchronisée
  tout signalement confirmé sans photo. Conservez les fichiers photo jusqu'à
  confirmation de leur envoi par la fonctionnalité 19.
- Utilisez l'événement `online` uniquement comme indication de nouvelle
  tentative. C'est la réponse API qui détermine si la synchronisation a réussi.

Consultez le [cycle de vie IndexedDB](03-indexeddb-lifecycle.md) pour les
transactions, reprises, nouvelles tentatives et nettoyages, ainsi que le
[contrat API](02-api-contracts.md) pour les exemples de requêtes/réponses.

## 7. Sécurité, vie privée et traitement des données

- Exigez la session authentifiée établie pour envoyer les requêtes API. Ne
  stockez jamais dans la file les jetons d'accès/renouvellement, mots de passe
  ou en-têtes d'autorisation.
- Associez chaque entrée à l'identité qui l'a créée. Après changement de
  compte, n'envoyez pas le signalement d'une personne sous le compte d'une
  autre. Présentez une procédure de récupération claire sans exposer l'entrée
  au second compte.
- En production, servez l'application et l'API sur HTTPS. Gardez les secrets
  hors des variables `VITE_*` et de tous les bundles client ; la configuration
  runtime frontend est publique.
- Vérifiez côté client le type, la taille, le nombre et le décodage des images
  pour informer l'utilisateur ; le serveur doit appliquer indépendamment
  toutes les contraintes. Ne faites pas confiance au seul type MIME ou à
  l'extension du fichier.
- Affichez les textes saisis comme du texte, jamais du HTML. Évitez de
  journaliser coordonnées, identifiants d'auteur, photos, jetons ou payloads
  complets.
- Assainissez les messages d'erreur avant affichage. N'exposez à l'utilisateur
  ni traces d'exécution ni détails internes du serveur.
- Permettez explicitement et clairement de supprimer un signalement local non
  envoyé et ses photos, avec confirmation. Ne supprimez pas un enregistrement
  pendant sa synchronisation.
- Précisez que la suppression des données du site, la navigation privée,
  l'éviction du stockage ou le changement de navigateur/appareil peut effacer
  des signalements uniquement locaux. IndexedDB n'est pas une sauvegarde.
- Définissez avec la personne responsable de la vie privée la durée de
  conservation et le comportement lors d'un changement de compte ; ne
  collectez pas de données personnelles supplémentaires.

## 8. Accessibilité et exigences de contenu

La fonctionnalité 43 doit satisfaire aux comportements d'accessibilité
ci-dessous. La fonctionnalité 44 porte l'audit formel WCAG AA, la PWA et
l'internationalisation du catalogue ; cela ne justifie pas des contrôles
inaccessibles dans cette fonctionnalité.

- Utilisez des titres, repères, boutons, champs de formulaire et listes
  sémantiques.
- Associez chaque contrôle à un libellé visible. Regroupez les boutons radio et
  cases à cocher liés avec `fieldset` et `legend`.
- Rendez accessibles au clavier toutes les actions de localisation, photo,
  file, nouvelle tentative et suppression. Fournissez une méthode de choix
  d'emplacement sans carte.
- Gardez un indicateur de focus visible et un ordre de tabulation logique. Ne
  piègez pas le focus dans le formulaire ou la carte.
- Expliquez les erreurs en texte et associez-les aux contrôles avec
  `aria-describedby` ; définissez `aria-invalid` lorsque nécessaire. Après un
  envoi invalide, placez le focus sur le résumé des erreurs ou le premier champ
  invalide.
- Annoncez les changements d'état de la file et les résultats de
  synchronisation dans une région dynamique polie. Réservez les annonces
  urgentes aux échecs bloquants nécessitant une attention immédiate.
- Accompagnez les couleurs d'état de texte et/ou d'icônes. N'utilisez jamais la
  couleur, l'épingle de carte ou la position visuelle comme seul indicateur.
- Respectez les préférences de réduction des animations. Ne faites pas d'une
  animation le seul retour d'information.
- Donnez aux images un texte alternatif pertinent ; les aperçus décoratifs ne
  doivent pas générer de bruit répétitif pour les lecteurs d'écran. Nommez
  chaque action de suppression de photo de façon unique.
- Permettez l'agrandissement du texte et la redistribution du contenu sur
  mobile et ordinateur. Évitez que les erreurs ou les états soient tronqués
  ou masqués par des contrôles fixes.
- Rédigez des messages concis et non culpabilisants. Distinguez « enregistré
  sur cet appareil » de « reçu par le serveur ».

### Exemples de messages d'état

| État | Message suggéré |
|---|---|
| Enregistrement local, réseau attendu | « Enregistré sur cet appareil. La synchronisation aura lieu lorsqu'une connexion sera disponible. » |
| Envoi en cours | « Synchronisation du signalement… » |
| Confirmé | « Signalement synchronisé. » |
| Action requise | « Ce signalement n'a pas pu être envoyé. Il est toujours enregistré sur cet appareil. Vérifiez le problème ou réessayez. » |
| Authentification expirée | « Reconnectez-vous pour synchroniser ce signalement. Il restera enregistré sur cet appareil. » |
| Échec de stockage | « Ce signalement n'a pas pu être enregistré sur cet appareil. Libérez de l'espace ou retirez une photo, puis réessayez. » |

## 9. Qualité visuelle et interaction

L'interface Reporter doit être soignée pour un usage public tout en restant
rapide et lisible sur le terrain.

- Définissez un système visuel compact : échelles d'espacement et de
  typographie, rayons, niveaux de surface, anneau de focus, états de champs,
  boutons, étiquettes d'état et tailles d'icônes.
- Utilisez un fond neutre/chaleureux, un contenu très contrasté et une seule
  couleur d'action principale cohérente. Réservez les couleurs sémantiques au
  succès, à l'avertissement et à l'échec, toujours accompagnées de libellés.
- Rendez immédiatement repérables le titre, l'état de connexion et l'accès
  aux signalements en file. La marque décorative ne doit pas détourner
  l'attention de la saisie.
- Distinguez et ordonnez les sections selon le parcours : emplacement, détails
  des déchets, pièces jointes, vérification/envoi.
- Indiquez clairement les états du sélecteur de position : acquisition GPS,
  chargement, autorisation refusée, délai dépassé, indisponibilité, précision
  insuffisante et saisie manuelle.
- Le sélecteur photo doit présenter un état vide, le traitement/la progression,
  les aperçus, la suppression par fichier et des erreurs de rejet accessibles.
- Évitez les doubles envois avec un état désactivé/en cours, sans en faire le
  seul mécanisme contre les doublons.
- Distinguez visuellement et textuellement la confirmation locale de la
  confirmation serveur.
- Réservez les squelettes de chargement aux contenus récupérés à distance.
  Préférez des états vides explicites et des indicateurs intégrés pour les
  actions rapides.
- Utilisez des mises en page CSS adaptatives ; ne dépendez ni de dimensions
  fixes de fenêtre ni d'interactions uniquement disponibles au survol.

## 10. Structure frontend suggérée

Les noms peuvent suivre les conventions existantes du dépôt, mais conservez
les frontières de responsabilité suivantes :

```text
frontend/reporter/
├── src/
│   ├── app/                 # Enveloppe, routes, fournisseurs, configuration runtime
│   ├── features/reports/    # Formulaire, vérification, file, détail, états
│   ├── features/location/   # Géolocalisation et saisie manuelle
│   ├── features/evidence/   # Sélection, aperçus et validation des fichiers
│   ├── domain/              # Types, validation et règles du cycle de vie
│   ├── data/
│   │   ├── api/             # Adaptateur fonctionnalité 18 et normalisation d'erreurs
│   │   ├── storage/         # Schéma IndexedDB, migrations et dépôt
│   │   └── sync/            # Coordinateur, bail et planification des relances
│   └── styles/              # Variables, styles globaux et composants accessibles
├── public/                  # Ressources statiques et métadonnées d'hébergement
├── tests/                   # Tests unitaires, composants et navigateur
├── index.html
├── package.json
└── vite.config.ts
```

Gardez une seule source de vérité pour les transitions d'état et la validation.
Ne dupliquez pas les règles de synchronisation dans les composants
d'interface. Si un squelette Reporter existe déjà dans le dépôt, adaptez sa
structure au lieu de créer des paquets parallèles. Les commandes de préparation
et les limites actuelles sont décrites dans le
[démarrage rapide développeur](../guides/02-developer-quickstart.md).

## 11. Configuration runtime et déploiement

### Configuration

Utilisez une configuration runtime explicite pour les paramètres publics,
notamment :

- URL de base de l'API de signalement.
- Délai d'attente de l'API.
- Étiquette d'environnement de déploiement prise en charge pour le diagnostic.
- Paramètres facultatifs du fournisseur de carte/localisation, si l'application
  inclut une carte.

Utilisez un fichier JSON public (par exemple `/runtime-config.json`) afin de
promouvoir le même build statique entre environnements. Son schéma initial
contient `apiBaseUrl` et les paramètres facultatifs volontairement publics.
Validez le schéma et l'URL au démarrage avant de monter les routes de
signalement. En développement local, fournissez une configuration explicite
et un proxy Vite ou une API simulée ; ne pointez pas silencieusement vers la
production. Affichez un écran d'erreur de configuration clair et faites
échouer le contrôle de déploiement plutôt que d'utiliser une URL de base API
vide. N'intégrez aucun identifiant ni clé API privée.

### Exigences d'hébergement statique/CDN

- Construisez dans un répertoire statique déterministe et déployez de façon
  atomique par version.
- Configurez le repli SPA vers `index.html` pour les routes de l'application.
- Servez les ressources JS/CSS hachées avec des en-têtes de cache immuables à
  longue durée ; gardez le HTML et la configuration runtime revalidables pour
  que les déploiements prennent effet.
- Appliquez des en-têtes de sécurité adaptés (dont une politique CSP stricte
  compatible avec l'authentification), les bons types MIME et HTTPS.
- Configurez CORS de l'API pour des origines déployées explicites, jamais un
  joker avec identifiants.
- N'incluez les source maps que conformément à la politique de confidentialité
  et d'exploitation ; n'y exposez aucun secret.
- Ajoutez une vérification de déploiement du shell, de la configuration runtime
  et de la disponibilité de l'API, sans vrai signalement ni donnée réelle.
- Pour revenir en arrière, restaurez le manifeste de ressources et la
  configuration runtime de la version précédente.

La fonctionnalité 43 n'exige ni service worker ni vérifications
d'installabilité ; celles-ci relèvent de la fonctionnalité 44.

### Interface de développement autonome

Reporter doit avoir son propre paquet et son propre cycle de vie sous
`frontend/reporter/`. L'installation, la vérification des types, les tests et
le build ne doivent dépendre ni du tableau de bord ni d'un conteneur backend.
Les commandes de paquet, le paquet E2E séparé et les limites actuelles sont
décrits dans le [démarrage rapide développeur](../guides/02-developer-quickstart.md).

## 12. Plan de vérification

Utilisez les outils React/Vite, TypeScript, Vitest et Playwright prévus par le
projet lorsqu'ils sont disponibles. Rendez les tests déterministes avec une
fausse API, une horloge contrôlée et des fichiers photo synthétiques. Consultez
le [démarrage rapide développeur](../guides/02-developer-quickstart.md) pour
les commandes et le [guide API](02-api-contracts.md) pour les fixtures.

### Tests unitaires et de composants

- Rejeter les coordonnées absentes/invalides/hors limites, le type ou la
  quantité manquants et les horodatages illisibles.
- N'accepter que les cinq valeurs `amount_bucket` du contrat API actuel et
  vérifier que le formulaire n'envoie pas la catégorie de projet `unknown`.
- Générer un identifiant client et un horodatage stables, conservés aux relances.
- Vérifier le dépôt : `QueuedReport` est durable avant synchronisation ; un
  échec d'écriture locale n'est pas présenté comme une réussite.
- Vérifier les transitions, l'ULID `local_id`, le contenu immuable,
  `observed_at` et la gestion d'un schéma IndexedDB inconnu.
- Vérifier la normalisation des erreurs API, le recul plafonné, `Retry-After`
  et la classification des échecs temporaires/définitifs.
- Vérifier les scénarios d'autorisation GPS refusée, délai dépassé,
  indisponibilité et saisie manuelle.
- Vérifier l'aperçu/la suppression des photos et l'accessibilité des erreurs
  de validation.
- Vérifier les annonces d'état, libellés, ordre clavier, focus visible et
  validations textuelles.

### Scénarios navigateur et de bout en bout

| Scénario | Résultat attendu |
|---|---|
| Envoi hors ligne | Le contenu est enregistré dans IndexedDB comme `QueuedReport` (`local_id`, `payload`, `queued_at`, `state: pending`, `attempts: 0`) ; aucune requête API n'a lieu. |
| Rechargement/réouverture hors ligne | L'entrée reste dans IndexedDB et s'affiche après le chargement. Le démarrage initial sans shell mis en cache relève de la fonctionnalité 44. |
| Retour du réseau | L'entrée la plus ancienne est synchronisée en FIFO ; l'entrée confirmée sans photo quitte la file et l'interface affiche `Synchronisé`. |
| API acceptée mais réponse perdue | La nouvelle tentative renvoie le même `X-Idempotency-Key` (`local_id`) ; la déduplication serveur relève de la fonctionnalité 20. |
| Deux onglets / réseau instable | Le client n'envoie le signalement qu'une fois ; les onglets concurrents ne réservent pas la même entrée. |
| Erreur API 5xx ou rupture réseau | L'entrée reste en file et est réessayée ; les autres entrées gardent l'ordre FIFO. |
| API 422 lors d'un envoi en ligne | Les erreurs de champ sont affichées, le formulaire reste modifiable et le signalement rejeté ne reste pas dans la file. |
| API 422 pendant la synchronisation | L'entrée passe à `failed` ; un contenu inchangé n'est pas réessayé indéfiniment. |
| API 401 pendant la synchronisation | L'entrée est conservée et attend le rétablissement de l'authentification ; aucun identifiant n'est persistant. |
| Quota/écriture IndexedDB en échec | L'interface ne prétend pas avoir enregistré ni n'envoie avant ; elle affiche des conseils de récupération. |
| Changement de compte | Le signalement de l'identité précédente n'est pas envoyé silencieusement sous la nouvelle identité. |
| Navigation au clavier uniquement | Le parcours complet et les actions de récupération fonctionnent sans pointeur. |
| Petit écran et zoom | Formulaire, erreurs, états et actions restent visibles sans découpage horizontal. |

Les tests ne doivent utiliser ni vraie identité, ni service de production,
ni vraie photo, ni secret. Pour les tests hors ligne, contrôlez l'état réseau
du navigateur au lieu de dépendre d'une connexion externe instable.

### Référence de vérification des PR existantes

- **PR d'implémentation #204 :** ajoute les types TypeScript, `ReportApi`,
  `ApiError` et `MockReportApi`, avec validation et répétition idempotente
  dans le faux service. Son auteur indique que `pnpm typecheck` passe et que
  13 tests Vitest réussissent. Elle ne contient pas encore le formulaire, le
  transport HTTP réel ni la file hors ligne.
- **PR E2E provisoire #137 :** utilise Playwright, `page.route` pour simuler
  l'API et `context.setOffline`. Le plan couvre validation, GPS/saisie
  manuelle, liste blanche du contenu, erreurs 422, double envoi, XSS,
  persistance IndexedDB, FIFO, rupture réseau, réponses 401/422/5xx,
  reconnexion instable, deux onglets et réutilisation de la clé d'idempotence.
  L'auteur indique que les tests se compilent et sont listés, mais qu'ils
  n'ont pas été exécutés contre l'implémentation réelle.
- Le contrat de test de la PR #137 conserve les sélecteurs et noms de base/
  magasin IndexedDB dans `tests/e2e/reporter/contract.ts` ; ces noms restent
  provisoires jusqu'à accord entre implémenteur et testeur. Ce ne sont pas des
  champs du contrat API.
- La PR #137 marque `test.fixme` ou exclut la synchronisation des photos
  (fonctionnalité 19), la répétition idempotente serveur (fonctionnalité 20)
  et le démarrage sans réseau (fonctionnalité 44). Ne retirez ces blocages
  qu'après implémentation de la dépendance et réussite du test correspondant.

Le paquet de test de la PR #137 expose `test`, `test:reporter` et `list` sous
`tests/e2e/`. Le paquet d'implémentation de la PR #204 expose `test` (Vitest)
et `typecheck`. Lancez les commandes depuis la racine de chaque paquet ; ne
supposez pas qu'un gestionnaire/workspace unique est établi à la racine.

### Définition de terminé

- [ ] Un utilisateur peut envoyer un signalement valide avec coordonnées GPS
      ou manuelles.
- [ ] Les champs obligatoires et contraintes photo sont expliqués et validés.
- [ ] Le signalement et ses pièces sont durablement enregistrés avant la requête.
- [ ] Chaque signalement a un seul ULID stable `local_id`, réutilisé comme
      `X-Idempotency-Key` à chaque nouvelle tentative.
- [ ] Ordre de file, réservation concurrente, récupération des réservations
      périmées et limites de nouvelles tentatives sont implémentés.
- [ ] Les états `pending`, `syncing` et `failed` sont persistants et visibles
      sous forme textuelle ; la synchronisation réussie est confirmée et
      l'entrée non synchronisée est supprimée.
- [ ] Les changements de compte/authentification ne peuvent pas envoyer les
      données en file au nom d'une autre personne.
- [ ] Les détails API sont harmonisés avec la fonctionnalité 18 et couverts
      par des tests de l'adaptateur.
- [ ] L'envoi photo de la fonctionnalité 19 est séparé du JSON `ReportCreate`
      de la fonctionnalité 18 ; les photos non synchronisées sont conservées
      jusqu'à confirmation.
- [ ] Les versions d'outils sont harmonisées avec `CONTRIBUTING.md` et le
      paquet E2E avant finalisation de l'interface et de l'intégration.
- [ ] Les exigences clavier et technologies d'assistance de cette page sont
      testées.
- [ ] Le build statique autonome, la configuration runtime, le repli CDN et
      les contrôles de déploiement documentés fonctionnent.
- [ ] Tests unitaires/composants/E2E, build et vérification des types passent ;
      aucun identifiant ni donnée personnelle réelle n'est présent.
- [ ] Les liens et diagrammes Mermaid sont rendus sur le site Read the Docs publié.

## 13. Dépendances, risques et décisions d'intégration ouvertes

### Coordination nécessaire

Avant de finaliser l'adaptateur API, l'implémenteur de la fonctionnalité 43
et la personne responsable de l'API de la fonctionnalité 18 doivent convenir
des éléments suivants :

1. Route de création, méthode d'authentification, schéma requête/réponse et
   codes HTTP acceptés.
2. Confirmation de `X-Idempotency-Key` et de l'ULID `local_id` avec la
   fonctionnalité 20 ; l'interface PR et le test s'accordent sur l'en-tête
   client, mais le test E2E de répétition serveur reste `test.fixme`.
3. Maintien de l'énumération de quantité à cinq valeurs dans `ReportCreate`,
   ou mise à jour coordonnée de l'API, du faux service et des tests si
   `unknown` est voulu.
4. Confirmation des huit valeurs de type de déchets et de la source
   `manual_pin` avec le contrat de la fonctionnalité 18.
5. Confirmation du flux photo distinct de la fonctionnalité 19, de ses
   limites et de ses règles de conservation/erreur ; la PR #204 précise que
   `ReportCreate` ne contient pas de photo.
6. Schéma des erreurs réessayables, réponses de limitation de débit et
   comportement `Retry-After`.
7. Origines CORS, proxy de développement local et URL API de production.
8. Identité de l'auteur authentifié et comportement pour les signalements mis
   en file avant déconnexion, expiration du jeton ou changement de compte.

Le catalogue fait dépendre directement la fonctionnalité 43 de la
fonctionnalité 18. Les capacités backend d'envoi photo et de nouvelle tentative
sans doublon relèvent respectivement des fonctionnalités 19 et 20. Vérifiez
leurs contrats livrés ; ne supposez pas que la route de création accepte déjà
des photos multipart ou une clé d'idempotence.

### Risques et mesures d'atténuation

| Risque | Mesure |
|---|---|
| Éviction du navigateur ou suppression des données par l'utilisateur | Expliquer l'état local, garder le nombre de signalements visible et ne jamais présenter le stockage local comme une sauvegarde. |
| API ayant accepté le signalement mais délai dépassé côté client | Identité d'idempotence stable et déduplication serveur obligatoires. |
| Contrat API différent de l'interface/faux service des PR | Garder un adaptateur unique et confirmer route, authentification et réponse avec la fonctionnalité 18/OpenAPI avant intégration. |
| Versions TypeScript différentes entre Reporter et E2E | Résoudre le désaccord de politique TypeScript 7 contre 5.x avant de réunir les paquets. |
| Photos volumineuses épuisant le quota ou la bande passante | Appliquer les limites convenues, afficher taille/progression, conserver le signalement en cas d'échec et éviter l'expansion base64. Ne supprimez aucune preuve silencieusement. |
| Entrée `Syncing` périmée après crash | Bail à expiration, récupération au démarrage et nouvelle tentative idempotente. |
| Changement de compte avec signalements en attente | Associer chaque entrée à son auteur ; suspendre et guider la récupération plutôt que l'envoyer sous un autre compte. |
| Autorisation de localisation refusée ou précision insuffisante | Maintenir une saisie manuelle complète et accessible. |

## 14. Références connexes

- [Documentation Reporter en français](../index.md)
- [Contrats API et exemples](02-api-contracts.md)
- [Cycle de vie IndexedDB](03-indexeddb-lifecycle.md)
- [Démarrage rapide développeur](../guides/02-developer-quickstart.md)

Références du dépôt : `README.md` (objectifs et architecture), `SUB_MODULES.md`
(responsabilité et dépendances des fonctionnalités) et `CONTRIBUTING.md`
(stack frontend et contrôles qualité). Ajoutez ici un lien vers le guide API
canonique ou le document OpenAPI de la fonctionnalité 18 lorsqu'il sera
disponible. D'ici là, traitez les informations API de cette page comme un
contrat d'intégration frontend à convenir, et non comme la preuve qu'une route
a été livrée.

## Version anglaise

- [Report form implementation reference — English](../../reference/01-report-form-offline.md)
