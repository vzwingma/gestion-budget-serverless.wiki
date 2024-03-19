# Diagrammes C4

## C1 - Contexte

![Diagramme C1](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C1/C1.png)

## C2 - Conteneurs "Application Budgets"

![Diagramme C2](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C2/C2_budget.png)

## C3 - Composant "Paramétrages"

![Diagramme C3](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C3_ms_params/C3_microservice_params.png)

## API

## Documentation for the ParametragesResource Class

The `ParametragesResource` class is a REST controller that provides endpoints for managing operation categories. Here's a brief overview of the methods in this class:

- `getCategories()`: This method retrieves the list of operation categories.

- `getCategorieById(String idCategorie)`: This method retrieves the operation category for a specific category ID.

The class also includes `preMatchingFilter(ContainerRequestContext requestContext)` and `postMatchingFilter(ContainerResponseContext responseContext)` methods, which are used for request and response filtering.

Each method is annotated with JAX-RS and MicroProfile OpenAPI annotations to define the HTTP method, path, security roles, and API documentation.