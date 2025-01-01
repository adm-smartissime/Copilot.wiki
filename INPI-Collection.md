L'Institut National de la Propriété Industrielle ([INPI](https://data.inpi.fr/)) met à disposition un [service OPENDATA](https://data.inpi.fr) permettant d'accéder aux informations sur les marques déposées, les brevets, etc. Ce guide vous explique comment utiliser cette API via Postman pour effectuer des recherches de marques.

> Le service nécessite un Token XSRF

## **Prérequis**

### Un compte utilisateur (compte technique) sur le site de l'INPI avec accès aux API.

La création d'un compte sur le site de l'INPI est gratuite et relativement simple. Il vous suffit de vous rendre sur le [site de l'INPI](https://data.inpi.fr/login :), de créer un compte , puis de valider votre adresse en cliquant sur le lien de vérification envoyé par email. Cette étape permet de créer un compte d'accès au site de l'INPI.


Pour accéder aux services, il est nécessaire de [faire une demande explicite](https://data.inpi.fr/espace_personnel/acces) pour le(s) service(s) ciblé(s) (Marques, Brevets Dessins et Modèles). Cela se fait également via un formulaire accessible depuis votre [espace personnel](https://data.inpi.fr/espace_personnel/acces).



### Postman installé sur votre machine.

Créez un compte Postman, si ce n'est pas déjà fait. Un compte gratuit est largement suffisant. Ensuite, téléchargez Postman sur votre ordinateur. Vous avez également la possibilité d'utiliser la version web si vous le souhaitez.

## **Objectif**

Automatiser la récupération et l'utilisation du token XSRF pour l'authentification aux API PI via Postman.

# **Étape 1 : Récupérer le XSRF-TOKEN initial**

## Créer un espace de travail

1. Cliquez sur `Workspaces`, puis sélectionnez `Create Workspace`. 
1. Choisissez ensuite le modèle "API demos".
1. Attribuez le nom `Copilot Workspace` et, pour la question "Who can access your workspace ?", sélectionnez `Only me`.
1. Enfin, cliquez sur `Create`


| Variable | Type |
| --- | --- |
|![image](https://github.com/user-attachments/assets/fd34b930-780a-4d38-9236-4b66d19633fa) | ![image](https://github.com/user-attachments/assets/788aa52c-0edf-4f2d-bff6-7d268f9b85e8)| 

## Créer un environnement

Dans l'espace de travail "Copilot Workspace", cliquez sur "New" puis sélectionnez Environment, pour créer un nouvel environnement.
Remplacez le nom par défaut (New Environment) par un nom plus explicite : `Copilot series Env`.

| Variable | Type | Variable |
| --- | --- | --- | 
| ![image](https://github.com/user-attachments/assets/9c12b772-1e1d-493c-9da9-4a54d4ba7b81) | ![image](https://github.com/user-attachments/assets/4d01297b-8ab8-4faa-9b15-eab6d558da8e) |  |


## Définir les variables d'environnement

>La définition de variables d'environnement est une bonne pratique, permettant de rendre les données réutilisables et de protéger les informations sensibles en les stockant dans des variables de type secret, masquant ainsi leurs valeurs à l'écran..

À ce stade, les variables à définir concernent principalement le service PI `marques `que nous allons utiliser. Une documentation est accessible sur le site de l'INPI via les liens suivants :

* [Swagger](https://api-gateway.inpi.fr/docs)
* [Documentation technique pour l’utilisation des API PI](https://www.inpi.fr/sites/default/files/Inpi_doc_tech_API_PI_v1.0_0.pdf)

cliquer sur environnement dans me menu latéral gauche, puis cliquer sur "Create new environment (**+**)", donner un nom explicite à votre environnement (remplacer `new environment` par `Copilot series` ou tout autre nom à votre convenance).

| Variable | Type | Variable | Description |
| --- | --- | --- | --- |
| INPI_URL | default | https://api-gateway.inpi.fr | Nom de domaine (Host) du serveur hébergeant les servic |
| INPI_AUTH | default | /services/uaa/api/authenticate | Service de génération du Token XSRD  |
| INPI_LOGIN | default | /auth/login | Service de connexion aux APIs |
| INPI_BRAND | default | /services/apidiffusion/api/marques/search | Service de recherche des marques  |

>Un token XSRF (Cross-Site Request Forgery) est un mécanisme de sécurité utilisé pour protéger les applications web contre les attaques CSRF. Ces attaques exploitent la session d’un utilisateur authentifié pour exécuter des actions non autorisées à son insu. Le serveur génère un jeton unique (XSRF token) lors de l'authentification, qui est envoyé au client via un cookie ou dans un en-tête. Ce token doit ensuite être inclus dans chaque requête de l'utilisateur. En vérifiant ce jeton, le serveur s'assure que les requêtes proviennent de la source légitime et non d’un tiers malveillant, garantissant ainsi l’intégrité des actions.

![image](https://github.com/user-attachments/assets/743e7578-390f-4c6d-8cdd-185e8f5828c2)


## **Créer une requête GET dans Postman** :

1. URL : `https://api-gateway.inpi.fr/services/uaa/api/authenticate`
2. Envoyer la requête.
    

## **Extraire le XSRF-TOKEN des cookies** :

1. Dans la réponse, aller dans l'onglet "Cookies".
2. Copier la valeur du cookie `XSRF-TOKEN`.
    

# **Étape 2 : Créer une variable d'environnement Postman**

1. **Ouvrir l'onglet "Environnement"** : Cliquer sur l'icône d'engrenage en haut à droite de Postman, puis "Manage Environments".
2. **Modifiez l'environnement existant (Copilot series) créé à l'étape 1 (Récupération du XSRF-TOKEN initial).
3. **Ajouter une variable** :
    - Nom de la variable : `XSRF-TOKEN`
    - Type : `secret`
    - Valeur initiale : Coller la valeur du `XSRF-TOKEN` récupérée à l'étape 1 (Récupérer le XSRF-TOKEN initial).



| Variable | Type | Variable | Description |
| --- | --- | --- | --- |
| INPI_URL | default | https://api-gateway.inpi.fr | Nom de domaine (Host) du serveur hébergeant les services |
| INPI_AUTH | default | /services/uaa/api/authenticate | /services/uaa/api/authenticate |
| INPI_LOGIN | default | /auth/login | Service de connexion aux APIs  |
| INPI_BRAND | default | /services/apidiffusion/api/marques/search | Service de recherche des marques |
| **XSRF-TOKEN** | secret |  |  |




# **Étape 3 : Créer une requête POST pour l'authentification**


## **Créer une nouvelle requête POST dans Postman**

`URL : https://api-gateway.inpi.fr/auth/login`

## **Configurer les en-têtes**

Configurer les entêtes dans l'onglet "Headers".
> {{XSRF-TOKEN}} doit être défini en tant que variable d'environnement.

```
Accept: application/json, text/plain, */*
X-XSRF-TOKEN: {{XSRF-TOKEN}} (utiliser la syntaxe de variable Postman)
Content-Type: application/json
Cookie: XSRF-TOKEN={{XSRF-TOKEN}}
```

## **Configurer le corps de la requête** 

Sélectionner "raw" et "JSON" comme type de corps.
Insérer le JSON suivant, en remplaçant `pnom` et `motdepasse` par vos identifiants

```JSON
{  
"username": "pnom",  
"password": "motdepasse",  
"rememberMe": true  
}

 ```



# **Étape 4 : Extraire l'access_token et le refresh_token**

## **Envoyer la requête POST**

## **Extraire les tokens de la réponse**

Utiliser les "Tests" de Postman pour extraire les valeurs des cookies `access_token` et `refresh_token`.  
Exemple de code JavaScript pour les tests :

``` javascript
var responseCookies = pm.cookies.getAll();
var accessToken = responseCookies.find(cookie => cookie.name === 'access_token').value;
pm.environment.set('access_token', accessToken);
var refreshToken = responseCookies.find(cookie => cookie.name === 'refresh_token').value;
pm.environment.set('refresh_token', refreshToken);

 ```

## **Générer des tests avec l'ssistant IA**

En savoir plus sur StartFragment [Postbot.](https://www.postman.com/product/postbot/)  
Allez sur l'onglet tests, puis cliquer sur l'icon Postbot puis sur l'option "Test for response"

![image](https://github.com/user-attachments/assets/24acc3e2-cc83-4914-b091-ed1b87cb7c8f)



Le résultat :

``` javascript
var responseCookies = pm.cookies.all();
var accessToken = responseCookies.find(cookie => cookie.name === 'access_token');
if (accessToken) {
    console.log("cookie access_token : " + accessToken.value);
    pm.environment.set('access_token', accessToken.value);
}
var refreshToken = responseCookies.find(cookie => cookie.name === 'refresh_token');
if (refreshToken) {
    pm.environment.set('refresh_token', refreshToken.value);
}
pm.test("Response status code is 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
pm.test("Content-Type header is application/json", function () {
    pm.expect(pm.response.headers.get("Content-Type")).to.include("application/json");
});
pm.test("Response has the required fields", function () {
    const responseData = pm.response.json();
    pm.expect(responseData).to.be.an('object');
    pm.expect(responseData.access_token).to.exist;
    pm.expect(responseData.token_type).to.exist;
    pm.expect(responseData.refresh_token).to.exist;
    pm.expect(responseData.expires_in).to.exist;
    pm.expect(responseData.scope).to.exist;
    pm.expect(responseData.iat).to.exist;
    pm.expect(responseData.jti).to.exist;
});
pm.test("Access token, refresh token, token type, and scope are non-empty strings", function () {
    const responseData = pm.response.json();
    pm.expect(responseData).to.be.an('object');
    pm.expect(responseData.access_token).to.be.a('string').and.to.have.lengthOf.at.least(1, "Access token should not be empty");
    pm.expect(responseData.refresh_token).to.be.a('string').and.to.have.lengthOf.at.least(1, "Refresh token should not be empty");
    pm.expect(responseData.token_type).to.be.a('string').and.to.have.lengthOf.at.least(1, "Token type should not be empty");
    pm.expect(responseData.scope).to.be.a('string').and.to.have.lengthOf.at.least(1, "Scope should not be empty");
});

 ```

# **Étape 5 : Utiliser les tokens dans les requêtes suivantes**

Pour les requêtes suivantes aux API PI, inclure les en-têtes suivants :

``` javascript
Authorization: Bearer {{access_token}}
Cookie: XSRF-TOKEN={{XSRF-TOKEN}}

 ```

# **Remarques importantes**

- **Sécurité** : Stocker les tokens et mots de passe de manière sécurisée, idéalement en utilisant les fonctionnalités de variables d'environnement de Postman et en évitant de les coder en dur dans les scripts.
- **Mise à jour du token** : Le `refresh_token` permet de générer un nouvel `access_token` lorsque celui-ci expire. Il est important de mettre en place un mécanisme de rafraîchissement des tokens dans vos scripts Postman.
- **Adaptation** : Ce guide est basé sur les commandes curl fournies. Il est possible que vous deviez adapter certaines étapes en fonction de la configuration spécifique de l'API PI et de vos besoins.
    

En suivant ces étapes, vous pourrez automatiser l'authentification et l'utilisation des API PI dans Postman en gérant dynamiquement le token XSRF.