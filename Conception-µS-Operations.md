# Diagrammes C4

## C1 - Contexte

![Diagramme C1](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C1/C1.png)

## C2 - Conteneurs "Application Budgets"

![Diagramme C2](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C2/C2_budget.png)

## C3 - Composant "Opérations"

![Diagramme C3](https://github.com/vzwingma/gestion-budget-ihm/wiki/schemas/C3_ms_budgets/C3_microservice_operations.png)

## API

### Documentation de la classe BudgetsResource

La classe `BudgetsResource` est un contrôleur REST qui fournit des points de terminaison pour la gestion des budgets et des opérations liées à ceux-ci. Voici un bref aperçu des méthodes de cette classe :

- `getBudget(String idCompte, Integer mois, Integer annee)`: Cette méthode récupère le budget pour un compte, un mois et une année spécifiques.

- `getBudgetSolde(String idCompte, Integer mois, Integer annee)`: Cette méthode récupère le solde du budget pour un compte, un mois et une année spécifiques.

- `getBudget(String idBudget)`: Cette méthode récupère le budget pour un ID de budget spécifique.

- `reinitializeBudget(String idBudget)`: Cette méthode réinitialise le budget pour un ID de budget spécifique.

- `isBudgetActif(String idBudget, Boolean actif)`: Cette méthode vérifie si un budget est actif ou non.

- `setBudgetActif(String idBudget, Boolean actif)`: Cette méthode définit le statut actif d'un budget.

- `createOperation(String idBudget, LigneOperation operation)`: Cette méthode crée une nouvelle opération dans un budget.

- `createOperationIntercomptes(String idBudget, String idCompte, LigneOperation operation)`: Cette méthode crée une nouvelle opération inter-comptes dans un budget.

- `updateOperation(String idBudget, String idOperation, LigneOperation operation)`: Cette méthode met à jour une opération dans un budget.

- `deleteOperation(String idBudget, String idOperation)`: Cette méthode supprime une opération d'un budget.

- `libellesOperationsCompte(String idCompte)`: Cette méthode récupère les libellés des opérations pour un compte spécifique.

La classe comprend également les méthodes `preMatchingFilter(ContainerRequestContext requestContext)` et `postMatchingFilter(ContainerResponseContext responseContext)`, qui sont utilisées pour le filtrage des requêtes et des réponses.

Chaque méthode est annotée avec des annotations JAX-RS et MicroProfile OpenAPI pour définir la méthode HTTP, le chemin, les rôles de sécurité et la documentation de l'API.
