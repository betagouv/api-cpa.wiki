Welcome to the api-cpa wiki!

[Note d'architecture générale]
Spécifications de l’interface CPA

Architecture générale

Nous souhaitons mettre en place une interface simple et sécurisée; permettant de relier les acteurs invités à contribuer à la construction du CPA :
les fournisseurs de données telles que la CDC, l’Union Retraite, ou Pôle Emploi ;
les services, imaginés lors de l’événement « Hackathon CPA » à l’école 42
Dans le document ci-dessous, nous décrivons l’architecture du système que nous souhaitons mettre en place.






Architecture technique

Côté ré-utilisateur (les services)

Les ré-utilisateurs ont un besoin de donnée pour fournir aux citoyens les services fixés par la loi CPA. 
La sécurisation des informations personnelles est assurée par le dispositif d’authentification et d'identification FranceConnect. Ce dispositif impose aux ré-utilisateurs d'en implémenter le protocole basé sur OpenID. 
Des exemples d'implémentation d'OpenID appliqués à FranceConnect sont déjà disponibles à l'adresse suivante : https://doc.integ01.dev-franceconnect.fr/code-fs 

Les échanges de données sont chiffrés avec le protocole de sécurisation SSL/TLS.
Une documentation complète de l’interface sera fournie aux ré-utilisateurs et des exemples d’implémentation dans différents langages seront proposés sur notre portail Internet.
Notre équipe se tiendra à disposition continuellement durant leur phase de développement.




Côté fournisseur

Afin de mettre en place notre interface, nous avons besoin de nous accorder avec la CdC sur une méthode d’accès à ses données. 

C’est très simple. L’architecture est la suivante :
mur FC
tunnel de confiance CPA-CdC
un mécanisme de requête de la base de données CPF
2/

3/ Plusieurs scénarios possibles selon les architectures
Vous disposez d’un frontal web permettant de requêter la base, nous nous adaptions à votre format
Vous ne disposez pas d’un frontal web devant votre BDD, nous pouvons vous aider : nous sommes disposés à mettre en place avec vous la solution la plus adaptée.

Pas de stockage de données personnelles à notre niveau, dès lors que votre frontal peut répondre en moins de 3 secondes.


Architecture juridique

CNIL responsabilité, CGU partenaires