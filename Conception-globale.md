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
api/          → Contrôleurs JAX-RS (REST), enums d'URL, surcharges sécurité/exceptions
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
| `api/security/JwtRolesAugmentor` | Contrôle strict de l'issuer Google (2 formes), `email` requis, `email_verified=true`, attribution des rôles applicatifs |
| `utils/security/SecurityUtils` | Sanitisation des inputs |
| `utils/security/JWTUtils` | Parsing JWT maison, **hors chemin d'authentification** (suppression prévue Phase 4 du plan 004) |
| `utils/exceptions/` | Exceptions typées : `DataNotFoundException`, `UserNotAuthorizedException`, `BudgetNotFoundException`, `CompteClosedException`, `BadParametersException` |
| `data/trace/BusinessTraceContext` | Contexte de trace MDC (effacé après chaque réponse) |
| `aws-deploy/` | Templates SAM et configuration API Gateway |

## Patterns clés

**Reactive (Mutiny)** – Toutes les méthodes de service et d'accès aux données retournent `Uni<T>` (valeur unique) ou `Multi<T>` (flux). Ne jamais bloquer avec `.await().indefinitely()` hors des tests.

**Injection CDI** – Uniquement `@Inject` et `@ApplicationScoped`. Pas d'annotations Spring.

**Sécurité** – L'authentification est assurée par l'extension `quarkus-oidc` (mode `service`, Google `https://accounts.google.com`, discovery activée, audience = `client-id`), conformément à [ADR-005](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/005-authentification-jwt-extension-quarkus.md) : signature, `iss`, `aud` et `exp` vérifiés, rotation des clés JWKS gérée par l'extension. Google émettant deux formes d'issuer, `issuer=any` est utilisé et `JwtRolesAugmentor` contrôle strictement les deux formes valides ; il exige aussi `email` et `email_verified=true`, puis attribue les rôles applicatifs à tout utilisateur authentifié. Chaque µService surcharge `AbstractAPISecurityFilter` et déclare `@RolesAllowed` avec des constantes issues de son propre `*APIEnum`. Le rôle `USER_OPERATIONS` est défini dans `OperationsAPIEnum.OPERATIONS_ROLE`, etc.

**Codes HTTP d'authentification** – Jeton absent, invalide ou expiré → **401** (auparavant 403), y compris sur les endpoints `@PermitAll` quand un jeton invalide est envoyé ; `@PermitAll` sans jeton → 200. Limite connue : JWKS / discovery Google injoignable → 500. Le jeton est masqué dans les logs par `quarkus.log.category."io.quarkus.oidc.runtime.OidcProvider".level=ERROR` (à revérifier à chaque montée de version de `quarkus-oidc`). La clé d'API (`ApiKeyRequired` + Usage Plan) est configurée manuellement dans la console AWS. Le jeton JWT maison, le cache et la collection `jwks_auth_signing_keys` ne servent plus à l'authentification.

**Appels inter-µServices** – Le µService `operations` appelle `comptes` et `parametrages` via des interfaces SPI (`IComptesServiceProvider`, `IParametragesServiceProvider`) implémentées par des clients REST MicroProfile.

## Structure Maven multi-modules

```
gestion-budget-serverless/
├── pom.xml          ← parent (packaging: pom), Quarkus BOM 3.40.1.1, Java 25 (Mandrel 25 natif — [ADR-003](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/adr/003-upgrade-java25-mandrel25.md))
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


