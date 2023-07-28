# Opérations sur AWS

Cette page décrit les différentes étapes et configuration pour le déploiement des backends en mode serverless sur AWS API Gateway et AWS Lambda

## Déploiement avec SAM

### Pipeline GitHub Actions

Le déploiement des microservices est réalisé directement dans [GitHub Actions](https://github.com/vzwingma/gestion-budget-serverless/actions) du projet

La description des étapes est décrite dans le fichier [Build on Master](https://github.com/vzwingma/gestion-budget-serverless/blob/master/.github/workflows/build-on-master.yml) pour les versions Snapshot et dans le fichier [build on Tag](https://github.com/vzwingma/gestion-budget-serverless/blob/master/.github/workflows/build-on-tags.yml) pour les versions Release

Ces pipelines sont représentées dans la figure suivante : 

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/0983c43b-d25e-4a32-a669-0875d7728ee9)

- Build Communs : construit le package Java commun à tous les microservices, et prépare les [fichiers de configuration SAM](https://github.com/vzwingma/gestion-budget-serverless/tree/master/communs/src/aws-deploy)
- Build µS : construit les packages Quarkus natifs de chacun des microservices et les packages sous forme de fonction Lambda
- Deploy Lambda Functions : exécute le déployement sur AWS via SAM

Pour que le déploiement via SAM fonctionne, des paramètres sont définis dans la configuration `settings/secrets/actions` de GitHub: 

| Identifiant | Valeur |
|----|----|
| AWS_ACCESS_KEY_ID | L'identifiant de l'accès AWS (défini dans [IAM](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-west-3#/home) ) |
| AWS_SECRET_ACCESS_KEY | La clé de l'accès AWS (défini dans [IAM](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-west-3#/home) ) |

### CloudFormation - Déploiement avec SAM

Une fois exécutée, le déploiement créé et met à jour une pipeline CloudFormation : 

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/bdc3a089-893b-4bae-9745-759c70cc4873)





## Configuration de l'API Gateway