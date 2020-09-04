## Jeu de données

### Champs de base

### Les "`extras`"

L'attribut `extras` permet de stocker librement des valeurs arbitraires.
Ce sont des champs par conventions plutôt que des champs formels.

#### Conventions connues/utilisées

- `harvest:source_id`: identifiant du moissonneur utilisé (en cas de moissonnage)
- `harvest:remote_id`: identifiant sur la plateforme moissonnée (en cas de moissonnage)
- `harvest:domain`: domaine de moissonnage (en cas de moissonnage)
- `harvest:last_update`: date du dernier moissonnage (en cas de moissonnage)
- `uri`: URI RDF (moissonnage DCAT)
- `dct:identifier`: identifiant RDF (moissonnage DCAT)
- `ods:url`: page de consultation OpenDataSoft (moissonnage OpenDataSoft)
- `ods:references`: ?
- `ods:has_records`: indique si le jeu de données contient des données (toujours à `true` puisque ceux sans données sont ignorés lors du moissonnage
- `remote_url` URL de consultation du jeu de données sur la plateforme distante (en cas de moissonnage CKAN ou ODS)

## Ressource

### Champs de base

### Les "`extras`"

L'attribut `extras` permet de stocker librement des valeurs arbitraires.
Ce sont des champs par conventions plutôt que des champs formels.

#### Conventions connues/utilisées

- `check:status`: le code HTTP retourné par la dernière vérification de l'URL de la ressource
- `check:date`: la date de la dernière vérification de l'URL de la ressource
- `check:available`: booléen indiquant la disponibilité de l'URL de la ressource lors de sa dernière vérification
- `check:checker`: indique si un vérificateur de lien particulier doit être utilisé pour cette ressource (ex : `no_check` pour une ressource qui ne doit pas être vérifiée)


#### Exemples

```json
{
  "check:available": true, 
  "check:date": "2017-10-20T15:38:18.452680", 
  "check:status": 200, 
  "check:url": "http://files.data.gouv.fr/sirene/sirene_2017291_E_Q.zip"
}
```

```json
{
  "check:available": false, 
  "check:date": "2017-10-20T15:38:18.452680", 
  "check:status": 404, 
  "check:url": "http://files.data.gouv.fr/no_file_here"
}
```