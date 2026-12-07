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

Les ressources REST injectent uniquement l'**interface** du port métier (`IXxxAppProvider`). Le service métier injecte uniquement l'**interface** du port de données (`IXxxRepository`). Aucun couplage direct entre les couches. Les ports sont **purs** : aucun type Panache, `org.bson` ni `com.mongodb` dans `business/ports` (les `IXxxRepository` n'étendent plus Panache ; l'adaptateur `spi` déclare `implements IXxxRepository, ReactivePanacheMongoRepository<X>`), règle verrouillée par un `PortsPursArchitectureTest` par module.

## Module `communs`

Bibliothèque partagée par tous les microservices, publiée sur GitHub Packages :

| Package | Rôle |
|---|---|
| `api/AbstractAPIResource` | Base des ressources REST – logique de l'endpoint public `GET <base>/_info` (exposé par le `RootAPIResource` de chaque module) |
| `api/AbstractAPIInterceptors` | Intercepteurs de logging des requêtes/réponses |
| `api/security/AbstractAPISecurityFilter` | Expose l'identité validée par `quarkus-oidc` (email, jeton propagé) et l'`X-Api-Key` |
| `api/security/JwtSecurityFilter`, `api/APIExceptionsHandler`, `spi/SPIExceptionsHandler`, `api/APITraceFilters` | **Providers concrets mutualisés** (découverts par Jandex dans les 4 services) : filtre de sécurité, mappers d'exceptions → HTTP (API et MongoDB), filtres de trace + `[HTTP-METRIC]`. Seuls `RootAPIResource` et `OpenAPIConfig` restent dans chaque module |
| `META-INF/microprofile-config.properties` | **Configuration commune** aux 4 services (Mongo, OIDC, CORS, logs, masquage du jeton) |
| `config/EffectiveConfigLogger` | Log `[CONFIG]` au démarrage : valeurs effectives non sensibles |
| `api/security/JwtRolesAugmentor` | Contrôle strict de l'issuer Google (2 formes), `email` requis, `email_verified=true`, attribution des rôles applicatifs |
| `utils/security/SecurityUtils` | Sanitisation des inputs |
| `api/security/OidcIndisponibleFailureHandler`, `api/security/OidcRequestTimeoutFilter` | OIDC (Google) injoignable ou plus lent que `budget.oidc.request-timeout` (3 s) → **503** générique ; le code JWT maison (`JWTUtils`, cache JWKS…) a été supprimé en Phase 4 |
| `utils/exceptions/` | Exceptions typées : `DataNotFoundException`, `UserNotAuthorizedException`, `BudgetNotFoundException`, `CompteClosedException`, `BadParametersException`, `DonneeCorrompueException`, `ConflictException`, `ModificationConcurrenteException`, `ServiceDistantIndisponibleException` |
| `data/trace/BusinessTraceContext` | Contexte de trace MDC (effacé après chaque réponse) |
| MDC `awsTraceId` (`AbstractAPIInterceptors`) | Identifiant de corrélation entre Lambdas, extrait de `X-Amzn-Trace-Id` (voir [Observabilité](#observabilité-par-les-logs-et-corrélation)) |
| `aws-deploy/` | Templates SAM et configuration API Gateway |

## Patterns clés

**Reactive (Mutiny)** – Toutes les méthodes de service et d'accès aux données retournent `Uni<T>` (valeur unique) ou `Multi<T>` (flux). Ne jamais bloquer avec `.await().indefinitely()` hors des tests.

**Injection CDI** – Uniquement `@Inject` et `@ApplicationScoped`. Pas d'annotations Spring.

**Sécurité** – L'authentification est assurée par l'extension `quarkus-oidc` (mode `service`, Google `https://accounts.google.com`, discovery activée, audience = `client-id`), conformément à [ADR-005](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/005-authentification-jwt-extension-quarkus.md) : signature, `iss`, `aud` et `exp` vérifiés, rotation des clés JWKS gérée par l'extension. Google émettant deux formes d'issuer, `issuer=any` est utilisé et `JwtRolesAugmentor` contrôle strictement les deux formes valides ; il exige aussi `email` et `email_verified=true`, puis attribue les rôles applicatifs à tout utilisateur authentifié. Le filtre de sécurité (`JwtSecurityFilter`, concrétisation d'`AbstractAPISecurityFilter`) est **mutualisé dans `communs`** ; chaque µService déclare `@RolesAllowed` avec des constantes issues de son propre `*APIEnum`. Le rôle `USER_OPERATIONS` est défini dans `OperationsAPIEnum.OPERATIONS_ROLE`, etc.

**Codes HTTP d'authentification** – Jeton absent, invalide ou expiré → **401** (auparavant 403), y compris sur les endpoints `@PermitAll` autres que `/_info` (ex. GET catégories de `parametrages`) quand un jeton invalide est envoyé ; `@PermitAll` sans jeton → 200. **Exception `/_info`** ([ADR-008](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/008-endpoint-info-public-tenant-oidc-desactive.md)) : `/_info` des 4 services répond **200 quel que soit le jeton** (absent, invalide, expiré, `Bearer null`, valide ignoré). Mécanisme : tenant OIDC `info-public` désactivé (`tenant-enabled=false`, `tenant-paths=<BASE>/_info`) et `InfoPublicTenantResolver` (`communs`), qui renvoie `info-public` uniquement pour un chemin finissant par `/_info` et `Default` ailleurs (`null` ne suffit pas : la résolution statique par dernier segment sélectionnerait `info-public` pour une URL finissant par `/info-public`). Les variantes `/_info/`, `/_info;x`, `/_INFO` restent sur le tenant par défaut (401 avec un jeton invalide, échec fermé), de même que `/categories/_info` est 200 sans validation de jeton (`@PermitAll`, figé par un test). Logs « Accès anonyme » et « Clé API non trouvée » en DEBUG pour `/_info`, WARN ailleurs. À revérifier à chaque montée de `quarkus-oidc` (ordre des resolvers). **Google (OIDC) injoignable → 503** (et non plus 500) : `OidcIndisponibleFailureHandler` répond 503 `text/plain` au corps générique « Service d'authentification momentanément indisponible » ; un jeton forgé, expiré ou non signé reste en **401**. `OidcRequestTimeoutFilter` borne chaque requête OIDC (discovery, JWKS) à `budget.oidc.request-timeout=3S` (propriété de `communs`, réglable sans recompiler ; pire cas à froid ~7 s, sous la limite Lambda de 15 s) : un Google lent (> 3 s) donne donc aussi un 503. Le jeton est masqué dans les logs par `quarkus.log.category."io.quarkus.oidc.runtime.OidcProvider".level=ERROR` (à revérifier à chaque montée de version de `quarkus-oidc`). La clé d'API (`ApiKeyRequired` + Usage Plan) est configurée manuellement dans la console AWS. Le code JWT maison et le refresh JWKS ont été supprimés (Phase 4) ; la collection `jwks_auth_signing_keys` n'est plus utilisée (drop à faire par le 👤, QUA puis PROD).

**Appels inter-µServices** – Le µService `operations` appelle `comptes` et `parametrages` via des ports sortants du métier (`IComptesDistantPort`, `IParametragesDistantPort`), implémentés par des adaptateurs SPI (`ComptesServiceAdapter`, `ParametragesServiceAdapter`) qui délèguent à des clients REST MicroProfile (`IComptesRestClient`, `IParametragesRestClient`). Les chemins et noms de paramètres sont partagés avec le serveur via les contrats de `communs` (`ComptesContrat`, `ParametragesContrat`) ([ADR-013](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/013-conformite-hexagonale-ports-sortants-noyau-transverse.md)). Ces appels sont résilients (voir [Configuration commune et résilience des appels](#configuration-commune-et-résilience-des-appels)).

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

### Observabilité par les logs et corrélation

Décision : [ADR-010](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/010-observabilite-par-logs-retrait-opentelemetry.md) (plan 004, Phase 3). OpenTelemetry est **retiré** (il exportait vers un endpoint inexistant) ; Micrometer n'est pas utilisé ; pas de X-Ray. Les logs CloudWatch sont la source unique.

- **MDC `awsTraceId`** : alimenté depuis le `Root=` de l'en-tête `X-Amzn-Trace-Id`, retenu seulement s'il respecte `^1-[0-9a-f]{8}-[0-9a-f]{24}$` (en-tête de 256 caractères au plus). Sinon (absent, invalide, CR/LF) le MDC reste vide, sans erreur. Nettoyé dans un `finally` à la fin de chaque requête (conteneur Lambda réutilisé).
- **Format de log** : `[awsTraceId=%X{awsTraceId}]` (à la place de traceId / spanId / parentId).
- **Propagation** : `operations` ajoute `X-Amzn-Trace-Id: Root=<awsTraceId>` à ses appels vers `comptes` et `parametrages` (le `Root` est revalidé avant envoi ; l'en-tête entrant n'est jamais recopié tel quel). Une requête IHM porte donc le même `awsTraceId` dans les logs des 3 Lambdas.
- **Requête CloudWatch Logs Insights** (groupes de logs de `operations`, `comptes` et `parametrages` ; non exécutée à ce jour, à contrôler en QUA) :

```
fields @timestamp, @log, @message
| filter @message like /awsTraceId=1-67890abc-0123456789abcdef01234567/
| sort @timestamp asc
```

## Base de données : MongoDB Atlas

Les données sont stockées dans **MongoDB Atlas** (accès via Quarkus MongoDB Panache, pattern Repository).

| Collection | µService | Contenu |
|---|---|---|
| `comptes` | comptes | Comptes bancaires par utilisateur |
| `budgets` | operations | Budgets mensuels ; les **opérations sont embarquées** dans `listeOperations` (il n'existe pas de collection `operations`). Champ `version` (verrou optimiste), absent de l'API |
| `categories` | parametrages | Catégories et sous-catégories |
| `utilisateurs` | utilisateurs | Profils et préférences |
| `_migrations` | tous (`communs`) | Suivi des migrations |

**Budgets** : l'`_id` d'un budget est `<idCompte>_<AAAA>_<MM>`. Un budget se lit par `_id` ; le « dernier budget ≤ M » se lit en une requête (égalité sur `idCompteBancaire` + plage d'`_id`, tri décroissant).

**Timeouts et pool du client** (configuration commune de `communs`, 4 µServices, tous profils) : `server-selection-timeout` 5S, `connect-timeout` 3S, `read-timeout` 8S, `max-pool-size` 10, `min-pool-size` 0, `max-connection-idle-time` 60S. `wait-queue-timeout` n'existe pas dans `quarkus-mongodb-client` (constaté en 3.40.1, toujours absent en 4.0.1). L'agrégation des libellés d'opérations n'est bornée que par le `read-timeout` client (pas de limite côté serveur).

### Migrations MongoDB

Mécanisme maison au démarrage de chaque µService ([ADR-002](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/002-migrations-mongodb-maison.md)), rendu sûr en cas de démarrages simultanés par une **réservation atomique par version** ([ADR-006](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/006-reservation-atomique-migrations-mongodb.md)) :

- états `EN_COURS` / `SUCCES` / `ECHEC`, champ `owner`, bail de 5 minutes (non renouvelé) ;
- la chaîne s'arrête sur un `ECHEC`, sur un échec de finalisation, ou si la version est tenue par un autre runner ; elle continue si la version est déjà en `SUCCES` ;
- `V002` crée les index `budgets {idCompteBancaire, annee, mois}` et `utilisateurs {login}` (non unique) ; borné par le `read-timeout`, il passe en `ECHEC` puis est rejoué s'il le dépasse ;
- `V003` (`InitVersionBudgets`) initialise `version = 0` sur les budgets qui n'en ont pas (verrou optimiste) ; idempotente. **À exécuter en QUA avant le trafic** : le code tolère malgré tout une `version` absente.

### Codes HTTP et gestion des erreurs

| Cas | Code |
|---|---|
| Paramètre invalide (dont virement source = destination, virement sans `etat`) | 400 |
| Budget, compte (dont compte inconnu hors virement), compte destination ou utilisateur introuvable | 404 |
| Compte clos (dont virement vers un compte clos) | 406 |
| Virement en création : id d'opération déjà présent sur le compte destination | 409 |
| **Modification concurrente** du budget (verrou optimiste, après 2 relances) : message « Modification concurrente : le budget a été modifié par une autre requête. Veuillez réessayer. » | 409 |
| Google (OIDC) injoignable ou lent à l'authentification (corps `text/plain` générique) | 503 |
| Donnée corrompue (ex. budget sans `mois`) | 500 |
| Toute erreur MongoDB (timeout, indisponibilité, socket, commande…) | 503 |
| Panne ou timeout du service `comptes` / `parametrages`, ou réponse inattendue de l'aval (dont 401 / 403) | 503 |

- **Absence ≠ erreur technique** : un budget absent donne 404 ; une erreur Mongo donne 503 et n'initialise jamais de budget vierge.
- **Compte inactif** : le budget d'un mois sans budget renvoie **200** avec le dernier budget antérieur, `actif=false` (le mois renvoyé peut différer du mois demandé).
- **Compte neuf** : budget vierge. **Écart ≤ 24 mois** : mois intermédiaires créés. **Écart > 24 mois** : solde du dernier budget repris, sans mois intermédiaires.
- **Mode dégradé (affichage seulement)** : erreur Mongo sur le mois précédent → le mois demandé est servi avec le solde stocké, sans enregistrement.
- **Virement interne** ([ADR-007](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/007-coherence-virement-ecriture-sequentielle-compensee.md)) : écritures séquentielles (source puis cible) avec compensation de la source si la cible échoue, sans transaction MongoDB.
- **Verrou optimiste des budgets** ([ADR-011](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/011-integrite-ecritures-budgets-verrou-optimiste.md)) : champ `long version` (`@JsonIgnore`, hors JSON et OpenAPI). Budget existant : `replaceOne` conditionné à la version lue (filtre tolérant version `0` ou absente) ; nouveau budget : `insertOne` (clé dupliquée E11000 = conflit) ; mises à jour ciblées (compensation du virement, admin `overrideLibelles`) : `$inc version`. Sur conflit, le cas d'usage complet est relancé **2 fois au maximum**, puis **409**. Le GET d'un budget n'écrit plus que pour un nouveau budget ou un report de solde M-1 modifié ; sur conflit pendant un affichage, il relit et sert le budget sans erreur. Limite connue (distincte de R2 de l'ADR-007) : si la cible d'un virement est en conflit **et** que la compensation de la source échoue, le virement n'est pas relancé et le message « veuillez réessayer » du 409 est trompeur (reprise manuelle ; échec loggé en ERROR).
- **Dernier accès utilisateur** : utilisateur inconnu → 404 ; la date est écrite par un `$set` ciblé avant l'envoi de la réponse.

Détail : [`docs/ARCHITECTURE.md`](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/ARCHITECTURE.md).

### Résumé de la Phase 1 (plan 004, fiabilité MongoDB)

Réservation atomique des migrations, index V002, timeouts et pool Mongo, lecture des budgets par `_id`, tri des lectures, libellés groupés côté MongoDB, virement séquentiel compensé, dernier accès fiable, mapping des erreurs Mongo en 503 et des données corrompues en 500. Les tests Mongo réels (`*MongoTest`, Testcontainers) sont exclus de tous les builds CI par le profil Maven `ci-sans-mongo` (8 classes, dont les tests de migrations et de verrou optimiste) : à jouer en local avec Docker (commandes dans le [README](https://github.com/vzwingma/gestion-budget-serverless#tests)).

### Résumé de la Phase 2 (plan 004, mutualisation et résilience)

Providers mutualisés dans `communs`, configuration commune et un seul `application.properties` par module (profils Quarkus), timeouts et retry ciblé des appels inter-services, erreurs de l'aval en 503 (compte inconnu en 404), lecture compte / budget en parallèle, cache des catégories, instrumentation `[HTTP-METRIC]` / `[REST-METRIC]`. Montée en **Quarkus 4.0.1**. Les `@QuarkusTest` des modules démarrent MongoDB par Dev Services : Docker est requis pour les jouer.

### Résumé des Phases 3 et 4 (plan 004, observabilité et modernisation ; PR #244)

Retrait d'OpenTelemetry et corrélation des logs par `awsTraceId` (ADR-010) ; suppression du code JWT maison et du refresh JWKS ; Google injoignable ou lent → 503 générique (401 conservé pour un jeton invalide) ; ports sans dépendance à Panache / BSON ; verrou optimiste des budgets avec nouveau code **409 « modification concurrente »** et migration V003 (ADR-011). Restent à faire par le 👤 : V003 en QUA avant trafic, contrôle QUA de la corrélation, drop de `jwks_auth_signing_keys` (QUA puis PROD, `mongoexport` préalable), traçabilité du 409 dans le plan IHM 011.

### Résumé de la Phase 5 (plan 004, alignement de la documentation)

Alignement de `docs/ARCHITECTURE.md`, du README et de ce wiki sur le code : verbes et chemins HTTP des endpoints (`POST` pour la modification d'une opération et de l'état d'un budget, `/budgets/v2/soldes`, `GET` / `DELETE /budgets/v2/{idBudget}`, `/budgets/v2/admin/compte/{idCompte}/operations/libelles/override`, `/_info` des 4 services), structure des dossiers, variables d'environnement SAM, versions de la pile, profil `ci-sans-mongo` (8 classes exclues) et pipelines CI (`build-on-all`, `build-on-master`, `build-on-tags`). Aucune modification de code ni de contrat d'API.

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


