# Organisation
Le code est divisé dans cinq paquets séparés, afin présenter cette Organisation, nous divisons ce contenu en autant de chapitres.

## Authentification
Contient toutes les classes permettant de gérer l'authentification des utilisateurs.
Afin de conserver le token d'authentification d'un utilisateur, nous avons décidé d'utiliser des LiveDatas que nous pouvons ensuite observer. Ceci nous permet d'être notifié en cas de déconnection.
Les deux autres classes dans ce paquets permettent de récupérer une session et un poll depuis le backend grace au token dans la LiveData mentionnée plus tôt.

## Datamodel
Ce paquet contient toutes les classes que l'application récupère depuis le backend. Ces classes sont les suivantes

1. **Answer** : une réponse possible pour une question dans un poll, avec l'état dans lequel elle est (séléctionnée ou non) pour l'utilisateur courant.
2. **Poll** : le poll lié à la session à laquelle le client est connecté.
3. **Question** : une question fasant partie d'une liste de question d'un poll.
4. **Session** : la session à laquelle le client s'est connecté avec le token obtenu
5. **SessionCode** : le code de la session à laquelle l'utilisateur est connecté
6. **Token** : le token obtenu si le SessionCode est correct. Permet de se connecter à un poll.

## Home
Ce paquet contient toutes les classes permettant de modéliser l'activité "Home". Cette activité permettra de demander à l'utilisateur 

## Network


## Poll


## Question


## Utils
