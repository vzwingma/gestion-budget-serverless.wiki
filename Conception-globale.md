# Diagramme global

![Diagramme global](https://raw.githubusercontent.com/wiki/vzwingma/gestion-budget-serverless/schema/diagram-services.png)

# Diagrammes C4

> Les diagrammes C4 sont mutualisés avec le wiki IHM et constituent la référence visuelle commune frontend/backend.

## C1 - Contexte

![Diagramme C1](https://raw.githubusercontent.com/wiki/vzwingma/gestion-budget-ihm/schemas/C1/C1.png)

## C2 - Conteneurs "Application Budgets"

![Diagramme C2](https://raw.githubusercontent.com/wiki/vzwingma/gestion-budget-ihm/schemas/C2/C2_budget.png)

# Architecture hexagonale

Chaque microservice applique le même modèle en couches :

```
api/          → Contrôleurs JAX-RS (REST), enums d'URL, `override/RootAPIResource` (providers sécurité/exceptions/trace : dans `communs`)
business/     → Logique métier (@ApplicationScoped), interfaces de ports, modèles de domaine
spi/          → Adaptateurs base de données (MongoDB Panache), clients REST inter-µServices
config/       → Configuration Quarkus (OpenAPI, hints de réflexion GraalVM)
utils/        → Classes utilitaires métier
```

Les ressources REST injectent uniquement l'**interface** du port métier (`IXxxAppProvider`). Le service métier injecte uniquement l'**interface** du port de données (`IXxxRepository`). Aucun couplage direct entre les couches.

## Module `communs`

Bibliothèque partagée par tous les microservices, publiée sur GitHub Packages :

| Package | Rôle |
|---|---|
| `api/AbstractAPIResource` | Base des ressources REST – endpoint `/info` |
| `api/AbstractAPIInterceptors` | Intercepteurs de logging des requêtes/réponses |
| `api/security/AbstractAPISecurityFilter` | Expose l'identité validée par `quarkus-oidc` (email, jeton propagé) et l'`X-Api-Key` |
| `api/security/JwtSecurityFilter`, `api/APIExceptionsHandler`, `spi/SPIExceptionsHandler`, `api/APITraceFilters` | **Providers concrets mutualisés** (découverts par Jandex dans les 4 services) : filtre de sécurité, mappers d'exceptions → HTTP (API et MongoDB), filtres de trace + `[HTTP-METRIC]`. Seuls `RootAPIResource` et `OpenAPIConfig` restent dans chaque module |
| `META-INF/microprofile-config.properties` | **Configuration commune** aux 4 services (Mongo, OIDC, CORS, logs, masquage du jeton) |
| `config/EffectiveConfigLogger` | Log `[CONFIG]` au démarrage : valeurs effectives non sensibles |
| `api/security/JwtRolesAugmentor` | Contrôle strict de l'issuer Google (2 formes), `email` requis, `email_verified=true`, attribution des rôles applicatifs |
| `utils/security/SecurityUtils` | Sanitisation des inputs |
| `utils/security/JWTUtils` | Parsing JWT maison, **hors chemin d'authentification** (suppression prévue Phase 4 du plan 004) |
| `utils/exceptions/` | Exceptions typées : `DataNotFoundException`, `UserNotAuthorizedException`, `BudgetNotFoundException`, `CompteClosedException`, `BadParametersException`, `DonneeCorrompueException`, `ConflictException`, `ServiceDistantIndisponibleException` |
| `data/trace/BusinessTraceContext` | Contexte de trace MDC (effacé après chaque réponse) |
| `aws-deploy/` | Templates SAM et configuration API Gateway |

## Patterns clés

**Reactive (Mutiny)** – Toutes les méthodes de service et d'accès aux données retournent `Uni<T>` (valeur unique) ou `Multi<T>` (flux). Ne jamais bloquer avec `.await().indefinitely()` hors des tests.

**Injection CDI** – Uniquement `@Inject` et `@ApplicationScoped`. Pas d'annotations Spring.

**Sécurité** – L'authentification est assurée par l'extension `quarkus-oidc` (mode `service`, Google `https://accounts.google.com`, discovery activée, audience = `client-id`), conformément à [ADR-005](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/005-authentification-jwt-extension-quarkus.md) : signature, `iss`, `aud` et `exp` vérifiés, rotation des clés JWKS gérée par l'extension. Google émettant deux formes d'issuer, `issuer=any` est utilisé et `JwtRolesAugmentor` contrôle strictement les deux formes valides ; il exige aussi `email` et `email_verified=true`, puis attribue les rôles applicatifs à tout utilisateur authentifié. Le filtre de sécurité (`JwtSecurityFilter`, concrétisation d'`AbstractAPISecurityFilter`) est **mutualisé dans `communs`** ; chaque µService déclare `@RolesAllowed` avec des constantes issues de son propre `*APIEnum`. Le rôle `USER_OPERATIONS` est défini dans `OperationsAPIEnum.OPERATIONS_ROLE`, etc.

**Codes HTTP d'authentification** – Jeton absent, invalide ou expiré → **401** (auparavant 403), y compris sur les endpoints `@PermitAll` autres que `/_info` (ex. GET catégories de `parametrages`) quand un jeton invalide est envoyé ; `@PermitAll` sans jeton → 200. **Exception `/_info`** ([ADR-008](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/008-endpoint-info-public-tenant-oidc-desactive.md)) : `/_info` des 4 services répond **200 quel que soit le jeton** (absent, invalide, expiré, `Bearer null`, valide ignoré). Mécanisme : tenant OIDC `info-public` désactivé (`tenant-enabled=false`, `tenant-paths=<BASE>/_info`) et `InfoPublicTenantResolver` (`communs`), qui renvoie `info-public` uniquement pour un chemin finissant par `/_info` et `Default` ailleurs (`null` ne suffit pas : la résolution statique par dernier segment sélectionnerait `info-public` pour une URL finissant par `/info-public`). Les variantes `/_info/`, `/_info;x`, `/_INFO` restent sur le tenant par défaut (401 avec un jeton invalide, échec fermé), de même que `/categories/_info` est 200 sans validation de jeton (`@PermitAll`, figé par un test). Logs « Accès anonyme » et « Clé API non trouvée » en DEBUG pour `/_info`, WARN ailleurs. À revérifier à chaque montée de `quarkus-oidc` (ordre des resolvers). Limite connue : JWKS / discovery Google injoignable → 500. Le jeton est masqué dans les logs par `quarkus.log.category."io.quarkus.oidc.runtime.OidcProvider".level=ERROR` (à revérifier à chaque montée de version de `quarkus-oidc`). La clé d'API (`ApiKeyRequired` + Usage Plan) est configurée manuellement dans la console AWS. Le jeton JWT maison, le cache et la collection `jwks_auth_signing_keys` ne servent plus à l'authentification.

**Appels inter-µServices** – Le µService `operations` appelle `comptes` et `parametrages` via des interfaces SPI (`IComptesServiceProvider`, `IParametragesServiceProvider`) implémentées par des clients REST MicroProfile. Ces appels sont résilients (voir [Configuration commune et résilience des appels](#configuration-commune-et-résilience-des-appels)).

## Configuration commune et résilience des appels

Décision : [ADR-009](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/009-mutualisation-communs-et-resilience-appels-inter-services.md) (plan 004, Phase 2).

### Configuration

- **Configuration commune** : `communs/src/main/resources/META-INF/microprofile-config.properties` (ordinal 100) porte le bloc MongoDB, OIDC, CORS, les logs et le masquage du jeton. Chaque module n'a plus qu'**un seul** `application.properties` (ordinal 250) avec ses clés propres (nom, port, catégorie de log, `tenant-paths`, clients REST pour `operations`).
- **Profils Quarkus** `%dev` / `%prod` à la place des anciens profils Maven `dev/` et `prod/` : les tests JVM et natifs lisent la même configuration. Le préfixe `%dev,prod.` écarte des tests la chaîne de connexion MongoDB et l'`auth-server-url` Google.
- **Piège** : ne jamais définir la même clé avec préfixe de profil dans `communs` et sans préfixe dans un module (la version préfixée gagnerait toujours).
- Au démarrage, le log `[CONFIG]` journalise les valeurs effectives non sensibles (jamais de chaîne de connexion ni de jeton).

### Résilience des appels `operations` → `comptes` / `parametrages`

| Élément | Valeur |
|---|---|
| Timeouts | connexion **1,5 s**, lecture **4 s** (un aval lent donne un 503 en moins de 6 s) |
| Retry (`@Retry`, SmallRye Fault Tolerance) | **1 seul**, sur les lectures, uniquement pour une connexion refusée et les codes 429 / 502 / 503 / 504 ; **jamais sur un timeout** ; ni circuit breaker ni fallback |
| 404 de l'aval | **404** |
| Autre code de l'aval (**dont 401 et 403**), timeout, connexion impossible | **503** : un 401/403 de l'aval n'est jamais transmis à l'IHM (elle déconnecterait l'utilisateur) |

- Les échecs de transport (timeout, connexion refusée) sont traduits par un intercepteur CDI, sans réflexion (compatible natif). Toute nouvelle méthode de client doit porter la liaison `@TraductionErreursServiceDistant`.
- Le compte et le budget sont lus **en parallèle** pour les écritures d'opération.
- **Cache des catégories** (`quarkus-cache`, TTL 1 h) : une erreur n'est jamais mise en cache ; le compte n'est pas mis en cache.
- **Instrumentation** : `[HTTP-METRIC] op status durationMs cold` (une ligne par requête entrante) et `[REST-METRIC] client method status|timeout|connect-error durationMs` (appels sortants), catégorie `io.github.vzwingma.finances.budget.metrics` fixée à INFO, jamais d'identifiant ni de jeton. Requêtes CloudWatch Logs Insights : [`docs/ARCHITECTURE.md`](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/ARCHITECTURE.md).
- Pire cas Mongo de 16 s (au-delà des 15 s de la Lambda) : accepté.

## Base de données : MongoDB Atlas

Les données sont stockées dans **MongoDB Atlas** (accès via Quarkus MongoDB Panache, pattern Repository).

| Collection | µService | Contenu |
|---|---|---|
| `comptes` | comptes | Comptes bancaires par utilisateur |
| `budgets` | operations | Budgets mensuels ; les **opérations sont embarquées** dans `listeOperations` (il n'existe pas de collection `operations`) |
| `categories` | parametrages | Catégories et sous-catégories |
| `utilisateurs` | utilisateurs | Profils et préférences |
| `_migrations` | tous (`communs`) | Suivi des migrations |

**Budgets** : l'`_id` d'un budget est `<idCompte>_<AAAA>_<MM>`. Un budget se lit par `_id` ; le « dernier budget ≤ M » se lit en une requête (égalité sur `idCompteBancaire` + plage d'`_id`, tri décroissant).

**Timeouts et pool du client** (configuration commune de `communs`, 4 µServices, tous profils) : `server-selection-timeout` 5S, `connect-timeout` 3S, `read-timeout` 8S, `max-pool-size` 10, `min-pool-size` 0, `max-connection-idle-time` 60S. `wait-queue-timeout` n'existe pas dans Quarkus 3.40.1 (constaté à l'époque, non revérifié sur 4.0.1). L'agrégation des libellés d'opérations n'est bornée que par le `read-timeout` client (pas de limite côté serveur).

### Migrations MongoDB

Mécanisme maison au démarrage de chaque µService ([ADR-002](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/002-migrations-mongodb-maison.md)), rendu sûr en cas de démarrages simultanés par une **réservation atomique par version** ([ADR-006](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/006-reservation-atomique-migrations-mongodb.md)) :

- états `EN_COURS` / `SUCCES` / `ECHEC`, champ `owner`, bail de 5 minutes (non renouvelé) ;
- la chaîne s'arrête sur un `ECHEC`, sur un échec de finalisation, ou si la version est tenue par un autre runner ; elle continue si la version est déjà en `SUCCES` ;
- `V002` crée les index `budgets {idCompteBancaire, annee, mois}` et `utilisateurs {login}` (non unique) ; borné par le `read-timeout`, il passe en `ECHEC` puis est rejoué s'il le dépasse.

### Codes HTTP et gestion des erreurs

| Cas | Code |
|---|---|
| Paramètre invalide (dont virement source = destination, virement sans `etat`) | 400 |
| Budget, compte (dont compte inconnu hors virement), compte destination ou utilisateur introuvable | 404 |
| Compte clos (dont virement vers un compte clos) | 406 |
| Virement en création : id d'opération déjà présent sur le compte destination | 409 |
| Donnée corrompue (ex. budget sans `mois`) | 500 |
| Toute erreur MongoDB (timeout, indisponibilité, socket, commande…) | 503 |
| Panne ou timeout du service `comptes` / `parametrages`, ou réponse inattendue de l'aval (dont 401 / 403) | 503 |

- **Absence ≠ erreur technique** : un budget absent donne 404 ; une erreur Mongo donne 503 et n'initialise jamais de budget vierge.
- **Compte inactif** : le budget d'un mois sans budget renvoie **200** avec le dernier budget antérieur, `actif=false` (le mois renvoyé peut différer du mois demandé).
- **Compte neuf** : budget vierge. **Écart ≤ 24 mois** : mois intermédiaires créés. **Écart > 24 mois** : solde du dernier budget repris, sans mois intermédiaires.
- **Mode dégradé (affichage seulement)** : erreur Mongo sur le mois précédent → le mois demandé est servi avec le solde stocké, sans enregistrement.
- **Virement interne** ([ADR-007](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/007-coherence-virement-ecriture-sequentielle-compensee.md)) : écritures séquentielles (source puis cible) avec compensation de la source si la cible échoue, sans transaction MongoDB.
- **Dernier accès utilisateur** : utilisateur inconnu → 404 ; la date est écrite par un `$set` ciblé avant l'envoi de la réponse.

Détail : [`docs/ARCHITECTURE.md`](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/ARCHITECTURE.md).

### Résumé de la Phase 1 (plan 004, fiabilité MongoDB)

Réservation atomique des migrations, index V002, timeouts et pool Mongo, lecture des budgets par `_id`, tri des lectures, libellés groupés côté MongoDB, virement séquentiel compensé, dernier accès fiable, mapping des erreurs Mongo en 503 et des données corrompues en 500. Les `*MongoTest` (Testcontainers) sont exclus des builds natifs master/tags et joués par `build-on-all` et Sonar.

### Résumé de la Phase 2 (plan 004, mutualisation et résilience)

Providers mutualisés dans `communs`, configuration commune et un seul `application.properties` par module (profils Quarkus), timeouts et retry ciblé des appels inter-services, erreurs de l'aval en 503 (compte inconnu en 404), lecture compte / budget en parallèle, cache des catégories, instrumentation `[HTTP-METRIC]` / `[REST-METRIC]`. Montée en **Quarkus 4.0.1**. Les `@QuarkusTest` des modules démarrent MongoDB par Dev Services : Docker est requis pour les jouer.

## Structure Maven multi-modules

```
gestion-budget-serverless/
├── pom.xml          ← parent (packaging: pom), Quarkus BOM 4.0.1, Java 25 (Mandrel 25 natif — [ADR-003](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/003-upgrade-java25-mandrel25.md))
├── communs/         ← bibliothèque commune → publiée sur GitHub Packages
├── parametrages/    ← µService /parametres/v2/
├── utilisateurs/    ← µService /utilisateurs/v2/
├── comptes/         ← µService /comptes/v2/
└── operations/      ← µService /budgets/v2/ et /budgets/v2/admin/
```

`communs` doit être **buildé et publié en premier** ; les autres modules en dépendent. C'est l'ordre reflété dans le CI (job `build-communs` → jobs `build-quarkus-*`).

## Navigation

- [Home](Home)
- [Conception µS Paramétrages](Conception-µS-Parametrages)
- [Conception µS Utilisateurs](Conception-µS-Utilisateurs)
- [Conception µS Comptes](Conception-µS-Comptes)
- [Conception µS Opérations](Conception-µS-Operations)


