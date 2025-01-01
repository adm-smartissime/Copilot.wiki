L'Institut National de la Propriété Industrielle ([INPI](https://data.inpi.fr/)) met à disposition un [service OPENDATA](https://data.inpi.fr) permettant d'accéder aux informations sur les marques déposées, les brevets, etc. Ce guide vous explique comment utiliser cette API via Postman pour effectuer des recherches de marques.

> Le service nécessite un Token XSRF

## **Prérequis**

### Un compte utilisateur sur le site de l'INPI avec accès aux API.

La création d'un compte sur le site de l'INPI est gratuite et relativement simple. Il vous suffit de vous rendre sur le site de l'INPI, de remplir le formulaire de création de compte, puis de valider votre adresse en cliquant sur le lien de vérification envoyé par email. Cette étape permet de créer un compte d'accès au site de l'INPI.


Pour accéder aux services, il est nécessaire de faire une demande explicite. Cela se fait également via un formulaire lorsque vous souhaitez accéder à des services (API) pour lesquels vous n'avez pas encore reçu d'accès.

<img src="https://content.pstmn.io/8948f452-c84d-45cb-9ea0-b851b227aa8e/aW1hZ2UucG5n" alt="Demande%20de%20téléchargement%20et%20de%20réutilsation%20des%20données" width="1157" height="914">

### Postman installé sur votre machine.

Créez un compte Postman, si ce n'est pas déjà fait. Un compte gratuit est largement suffisant. Ensuite, téléchargez Postman sur votre ordinateur. Vous avez également la possibilité d'utiliser la version web si vous le souhaitez.

## **Objectif**

Automatiser la récupération et l'utilisation du token XSRF pour l'authentification aux API PI via Postman.

# **Étape 1 : Récupérer le XSRF-TOKEN initial**

## Créer un environnement

Sur le menu latéral gauche, cliquer sur environnement, puis cliquer sur "Create new environment (**+**)", donner un nom explicite à votre environnement (remplacer `new environment` par `Copilot series` ou tout autre nom à votre convenance).

| Variable | Type | Variable | Type |
| --- | --- | --- | --- |
| INPI_URL | default | https://api-gateway.inpi.fr | https://api-gateway.inpi.fr |
| INPI_AUTH | default | /services/uaa/api/authenticate | /services/uaa/api/authenticate |
| INPI_LOGIN | default | /auth/login | /auth/login |
| INPI_BRAND | default | /services/apidiffusion/api/marques/search | /services/apidiffusion/api/marques/search |




<img src="https://content.pstmn.io/16ef1cca-c90c-42d9-8498-e647e83c866a/aW1hZ2UucG5n" width="1477" height="559">

## **Créer une requête GET dans Postman** :

1. URL : `https://api-gateway.inpi.fr/services/uaa/api/authenticate`
2. Envoyer la requête.
    

## **Extraire le XSRF-TOKEN des cookies** :

1. Dans la réponse, aller dans l'onglet "Cookies".
2. Copier la valeur du cookie `XSRF-TOKEN`.
    

# **Étape 2 : Créer une variable d'environnement Postman**

1. **Ouvrir l'onglet "Environnement"** : Cliquer sur l'icône d'engrenage en haut à droite de Postman, puis "Manage Environments".
2. **Créer un nouvel environnement** (ou modifier un environnement existant) : Donner un nom à l'environnement (ex: "API PI").
3. **Ajouter une variable** :
    - Nom de la variable : `XSRF-TOKEN`
    - Valeur initiale : Coller la valeur du `XSRF-TOKEN` récupérée à l'étape 1.

# **Étape 3 : Créer une requête POST pour l'authentification**

<img src="https://content.pstmn.io/c8443ba6-bd39-4b7a-8daa-4a4be262a09f/aW1hZ2UucG5n" width="1489" height="696">

## **Créer une nouvelle requête POST dans Postman**

`URL : https://api-gateway.inpi.fr/auth/login`

## **Configurer les en-têtes**

``` json
Accept: application/json, text/plain, */*
X-XSRF-TOKEN: {{XSRF-TOKEN}} (utiliser la syntaxe de variable Postman)
Content-Type: application/json
Cookie: XSRF-TOKEN={{XSRF-TOKEN}}

 ```

1. **Configurer le corps de la requête** :
    1. Sélectionner "raw" et "JSON" comme type de corps.
    2. Insérer le JSON suivant, en remplaçant `pnom` et `motdepasse` par vos identifiants

``` json
{  
"username": "pnom",  
"password": "motdepasse",  
"rememberMe": true  
}

 ```

<img src="https://content.pstmn.io/a21a35b4-eda2-4c2a-b9de-bc83358df658/aW1hZ2UucG5n" width="1489" height="696">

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

![image width="1290" height="865"](https://github.com/user-attachments/assets/24acc3e2-cc83-4914-b091-ed1b87cb7c8f)



Le résutat :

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