Welcome to the api-cpa wiki!

[Note d'architecture générale]
## Architecture générale
Big picture

## Architecture technique
### Côté réutilisateur

La sécurisation des informations est assuré par le dispositif d'authentification et d'identification FranceConnect.
Ce dispositif imposera au réutilisateur de notre service d'en implémenter le protocole basé sur l'openID.
Des exemple d'implementation d'openid appliquer a franceconnect sont deja disponnible a l'adresse suivante:
https://doc.integ01.dev-franceconnect.fr/code-fs
Les échanges de données seront chiffrer en SSL ou TLS via le protocole HTTPS.
Une documentation complète du service et des exemples d'implémentation seront fournis par le biais d'un dépôt github et d'une page d'une page static.

### Côté producteur

Cotés 

--> comment s'interfacer avec CdC ? Quels sont les travaux à anticiper pour un SI qui contient un SGBDR avec les données confidentielles et un site web qui permet de les consulter ? Format normé des données ou come as you are ?
France Connect ? ou cercle de confiance avec tunnel serveur à serveur ?

## Architecture juridique
CNIL
responsabilité, CGU partenaires