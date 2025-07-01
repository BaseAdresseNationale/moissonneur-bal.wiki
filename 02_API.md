# Contrôle d'accès

L'api moissonneur est principalement utiliser par l'application [BAL-admin](https://github.com/BaseAdresseNationale/bal-admin) afin d'administrer le moissonneur-bal

Certaines routes sont protégé par un token.
Le jeton doit être passé à l'API via l'en-tête HTTP `Authorization`.
> Exemple : 
>`Authorization: Bearer f66gdjfehfv66DBD`

# Points d'accès

https://plateforme-bal.adresse.data.gouv.fr/moissonneur/api

> Les routes protégées sont marquées d'un petit cadena sur le swagger