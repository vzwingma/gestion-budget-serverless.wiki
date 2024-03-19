# Diagrammes C4

## C1 - Contexte

![Diagramme C1](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C1/C1.png)

## C2 - Conteneurs "Application Budgets"

![Diagramme C2](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C2/C2_budget.png)

## C3 - Composant "Utilisateurs"

![Diagramme C3](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C3_ms_utilisateurs/C3_microservice_utilisateurs.png)

# API

## Documentation for the UtilisateursResource Class

The `UtilisateursResource` class is a REST controller that provides endpoints for managing users. Here's a brief overview of the methods in this class:

- `getLastAccessDateUtilisateur()`: This method retrieves the last access date of a user.

- `getPreferencesUtilisateur()`: This method retrieves the preferences of a user.

The class also includes `preMatchingFilter(ContainerRequestContext requestContext)` and `postMatchingFilter(ContainerResponseContext responseContext)` methods, which are used for request and response filtering.

Each method is annotated with JAX-RS and MicroProfile OpenAPI annotations to define the HTTP method, path, security roles, and API documentation.