Cette page décrit les différentes étapes et configuration pour le déploiement des backends en mode serverless sur AWS API Gateway et AWS Lambda


# Déploiement avec SAM et Github Actions

## Pipeline GitHub Actions

Le déploiement des microservices est réalisé directement dans [GitHub Actions](https://github.com/vzwingma/gestion-budget-serverless/actions) du projet

La description des étapes est décrite dans le fichier [Build on Master](https://github.com/vzwingma/gestion-budget-serverless/blob/master/.github/workflows/build-on-master.yml) pour les versions Snapshot et dans le fichier [build on Tag](https://github.com/vzwingma/gestion-budget-serverless/blob/master/.github/workflows/build-on-tags.yml) pour les versions Release

Ces pipelines sont représentées dans la figure suivante : 

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/0983c43b-d25e-4a32-a669-0875d7728ee9)

- Build Communs : construit le package Java commun à tous les microservices, et prépare les [fichiers de configuration SAM](https://github.com/vzwingma/gestion-budget-serverless/tree/master/communs/src/aws-deploy)
- Build µS : construit les packages Quarkus natifs de chacun des microservices et les packages sous forme de fonction Lambda
- Deploy Lambda Functions : exécute le déployement sur AWS via SAM


## Configurations

Pour que le déploiement via SAM fonctionne, des paramètres sont définis dans la configuration `settings/secrets/actions` de GitHub: 

| Identifiant | Valeur |
|----|----|
| AWS_ACCESS_KEY_ID | L'identifiant de l'accès AWS (défini dans [IAM](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-west-3#/home) ) |
| AWS_SECRET_ACCESS_KEY | La clé de l'accès AWS (défini dans [IAM](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-west-3#/home) ) |
| DATABASE_NAME | Nom de la base de données |
| DATABASE_URL | URL de la base de données |
| OIDC_JWT_ID_APPUSERCONTENT | l'id de la AppUser chez Google |

_Remarque_ : ces secrets sont transmis au template SAM par `--parameter-overrides` (paramètres SAM `DatabaseUrl`, `DatabaseName`, `OidcJwtIdAppUserContent`), puis exposés aux Lambdas sous les variables d'environnement `QUARKUS_MONGODB_CONNECTION_STRING`, `QUARKUS_MONGODB_DATABASE` et `OIDC_JWT_ID_APPUSERCONTENT`. Les valeurs se saisissent **littéralement**, sans échappement (il n'y a plus de transformation `sed` sur le template). `DATABASE_URL` ne porte pas les options de connexion, le template y ajoute `&ssl=true&authSource=admin&retryWrites=true&w=majority` : `mongodb+srv://<login>:<mot_de_passe>@<url_du_cluster_atlas>.mongodb.net/?...` (voir [`docs/ARCHITECTURE.md`](https://github.com/vzwingma/gestion-budget-serverless/blob/master/docs/ARCHITECTURE.md), section Variables d'environnement).


Pour que le déploiement via SAM fonctionne, des paramètres sont définis dans la configuration `settings/variables/actions` de GitHub: 

| Identifiant | Valeur |
|----|----|
| APP_CONFIG_URL_IHM | URL(s) de la partie IHM pour la configuration CORS |
| APP_CONFIG_URL_BACKENDS | URL vers l'API Gateway pour les flux inter-µServices |
| QUARKUS_LOG_LEVEL | Niveau de log Quarkus |
| MONGODB_LOG_LEVEL | Niveau de log du driver MongoDB |

_Remarque_ : ces valeurs se saisissent **littéralement**, sans échappement (par exemple `http://localhost:3000,http://<nom_du_bucket_S3>.s3-website.eu-west-3.amazonaws.com`) : une valeur pré-échappée casse silencieusement la comparaison d'origine CORS. `APP_CONFIG_URL_BACKENDS` n'est posée que sur la fonction `operations`.


## CloudFormation - Déploiement avec SAM

Une fois exécutée, le déploiement créé et met à jour une pipeline CloudFormation : 

![Pipeline CloudFormation](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/059f8006-46f3-4114-81bf-be7d9fa9e2ba)

Cette pipeline construit 

- une API Gateway 
- une fonction Lambda pour chaque microservice.

![Composants déployés](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/1b3ab8be-5516-48f3-b72f-fad9d87802bf)

Pour chaque fonction Lambda, l'API Gateway est positionnée en frontal pour configurer et sécuriser les sollicitations aux Lambda

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/53935c5f-0539-4e38-8a4a-dcd2fdddb025)



# API Gateway

## Déploiement de l'API Gateway

Une fois déployée, l'API Gateway est privée et ne permet pas d'être sollicitée depuis l'extérieur.
Il faut compléter la configuration de l'API Gateway pour exposer les endpoints

Pour cela, aller dans la console `API Gateway / Ressources` et dans le menu `Actions`, cliquer sur `Déployer l'API`

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/fe8f2558-22fc-4828-8a41-503e7a724041)

Les API sont maintenant exposées via l'URL définie dans l'étape associée.

### Configuration du plan d'utilisation et des clés d'API

**Plan d'utilisation**

Dans la configuration, le plan d'utilisation permet de définir les limites d'utilisation, et les clés d'API associées

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/97390c5e-6518-48f6-9002-1897fd1b3f1a)

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/4e3d8bdc-e6b8-445d-adb4-f104077d1333)

**Configuration de l'API Key**

Pour chacune des ressources, il est nécessaire de configurer la Clé API obligatoire

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/2cf160e0-3ec2-463b-b6f3-009a90c9fc96)

Ensuite, redéployer les ressources.


# Virtual Private Cloud

## Création d'un VPC complet

- Sur VPC

   - Créer un VPC complet avec 
      - 2 zones de disponibilité
      - 2 sous réseaux public
      - 2 sous réseaux privés
      - 1 passerelle NAT
      - 0 point de terminaison VPC

Cela donne la structure suivante : 

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/d6635a2c-7d0e-4d98-abf1-4330d445255a)

- Sur la passerelle NAT

   - Relever l'IP publique de sortie, sur la passerelle NAT - c'est cette IP qui est utilisée par les lambdas pour sortir vers Internet et notamment la BDD Atlas.
   - Cette IP doit être configurée pour être un point d'entrée de la base de données correspondante, dans Atlas


# Lambda

## Configuration dans un VPC

Afin de limiter les accès réseaux autour des Lambda, et notamment l'interface entre les lambdas et la base de données Atlas; les Lambdas sont intégrés dans un VPC

- Sur Lambda / Configuration / Autorisation

   - Ajouter le rôle `AWSLambdaVPCAccessExecutionRole` (cf. ci dessous)

- Sur Lambda / Configuration / VPC

   - Sélectionner le VPC créé, les 2 sous-réseaux privés et le sécurity group par défaut

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/435a3e22-e90d-444b-a192-eb5528d0e954)

   - Réaliser cette opération pour toutes les lambdas

# Gestion des rôles

## APIGateway - Rôle pour utiliser Cloudwatch

- Sur IAM
   - créer un nouveau rôle pour API GAteway

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/016454c8-a507-42ed-84da-7d1af9b5c96b)

   - Vérifier les droits pour créer des logs sur CloudWatch

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/3201a941-e105-4445-94bf-bb5f290610d2)

   - Finaliser la création du rôle sur IAM
   - Copier l'ARN du service 

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/2c17e1bf-b314-469e-ac8b-f582d622e65b)


- Dans le service API Gateway

   - Aller dans Paramètres et ajouter l'ARN du rôle

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/31cd4b54-adea-43e7-a413-90db9b81d403)

## Lambda - Rôle pour associer à un VPC

- Dans le service Lambda

   - Aller dans Paramètres / Autorisations, et suivre le nom du rôle associé, dans IAM

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/2c31a82c-25fc-4020-b8f4-85ac293ff9ef)

- Dans IAM

   - Ajouter l'autorisation `AWSLambdaVPCAccessExecutionRole-xxx` au rôle

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/fe738f64-7cae-4306-979e-53740a5215cc)

   - Réaliser cette opération pour toutes les lambdas