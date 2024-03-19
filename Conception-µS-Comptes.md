# Diagrammes C4

## C1 - Contexte

![Diagramme C1](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C1/C1.png)

## C2 - Conteneurs "Application Budgets"

![Diagramme C2](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C2/C2_budget.png)

## C3 - Composant "Comptes"

![Diagramme C3](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C3_ms_comptes/C3_microservice_comptes.png)

## API

### Documentation for the ComptesResource Class

The `ComptesResource` class is a REST controller that provides endpoints for managing bank accounts. Here's a brief overview of the methods in this class:

- `getComptesUtilisateur()`: This method retrieves the list of bank accounts for a specific user.

- `getCompteUtilisateur(String idCompte)`: This method retrieves the bank account for a specific account ID.

The class also includes `preMatchingFilter(ContainerRequestContext requestContext)` and `postMatchingFilter(ContainerResponseContext responseContext)` methods, which are used for request and response filtering.

Each method is annotated with JAX-RS and MicroProfile OpenAPI annotations to define the HTTP method, path, security roles, and API documentation.