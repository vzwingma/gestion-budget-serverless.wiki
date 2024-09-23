## Ajouter un nouveau compte

Pour ajouter un nouveau compte, injecter un document dans la collection `v12-app.comptesbancaires`

Le document doit avoir la forme suivante :
```json
{
	"_id": "<<id_du_compte>>",
	"libelle": "Nom du compte",
	"proprietaire": {
		"_id": {
			"$oid": "5484268384b7ff1e5f26b692"
		},
		"login": "vzwingma",
		"libelle": "Vincent"
	},
	"itemIcon": "img/<<nom de la banque>>.png",
	"ordre": {
		"$numberInt": "<<ordre d'affichage>>"
	},
	"actif": true
}
```

## Initier un nouveau budget

Pour initier un nouveau budget pour un nouveau compte, injecter un document dans la collection `v12-app.budgets
` dans la bdd.

Le document doit avoir la forme suivante :

```json
{
	"_id": "<<id_du_budget>>",
	"actif": true,
	"idCompteBancaire": "<<id_du_compte>>",
	"mois": "NOVEMBER",
	"annee": {
		"$numberInt": "2022"
	},
	"listeOperations": [],
	"dateMiseAJour": {
		"$date": {
			"$numberLong": "1665304684286"
		}
	},
	"soldes": {
		"soldeAtFinMoisCourant": {
			"$numberDouble": "0"
		},
		"soldeAtFinMoisPrecedent": {
			"$numberDouble": "0"
		},
		"soldeAtMaintenant": {
			"$numberDouble": "0"
		}
	},
	"totauxParCategories": {},
	"totauxParSSCategories": {}
}
``` 

où

- `id_du_compte` : est l'identifiant du compte, créé précédemment
- `id_du_budget` : est la concaténation de : "`id_du_compte`\_`annee`\_`n° du mois`"

## Modifier les libellés des opérations

- Tout d'abord, lister tous les libellés des opérations, depuis la base de données MongoDB, via la [pipeline MongoDB](../Opérations-Mongo#liste-des-libellés-des-opérations) 
- Constituer la liste des libellés à changer et leur nouvelle valeur. (s'aider de ChatGPT pour formaliser cela
- Constituer un document JSON présentant cette liste à modifier, sous la forme {avant/apres} suivante : 

```json
[
    { "avant": "*** Alignement ***", "apres": "Alignement" },
    { "avant": "13 eme mois", "apres": "13ème mois" },
    { "avant": "Alignement  ", "apres": "Alignement" },
]
```

- Utiliser l'API d'administration pour founir la liste des opérations à modifier pour le compte