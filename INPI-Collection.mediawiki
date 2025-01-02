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
| INPI_URL | default | /api-gateway.inpi.fr | Nom de domaine (Host) du serveur hébergeant les servic |
| INPI_AUTH | default | /services/uaa/api/authenticate | Service de génération du Token XSRD  |
| INPI_LOGIN | default | /auth/login | Service de connexion aux APIs |
| INPI_BRAND | default | /services/apidiffusion/api/marques/search | Service de recherche des marques  |

>Un token XSRF (Cross-Site Request Forgery) est un mécanisme de sécurité utilisé pour protéger les applications web contre les attaques CSRF. Ces attaques exploitent la session d’un utilisateur authentifié pour exécuter des actions non autorisées à son insu. Le serveur génère un jeton unique (XSRF token) lors de l'authentification, qui est envoyé au client via un cookie ou dans un en-tête. Ce token doit ensuite être inclus dans chaque requête de l'utilisateur. En vérifiant ce jeton, le serveur s'assure que les requêtes proviennent de la source légitime et non d’un tiers malveillant, garantissant ainsi l’intégrité des actions.

![image](https://github.com/user-attachments/assets/743e7578-390f-4c6d-8cdd-185e8f5828c2)

> La priorité est donnée à `Current value` !

## **Créer une requête GET dans Postman** :

1. Dans l'espace de travail (`Copilot Workspace`), créez une nouvelle requête (+).
1. Sélectionnez l'environnement (`Copilot series Env`) où les variables ont été définies.
1. Choisissez la méthode GET.
1. Complétez l'URL en utilisant les variables (`https://{{INPI_URL}}{{INPI_AUTH}}`).
1. Une fois l'URL complétée, cliquez sur `Send`.
1. Observez le résultat.


> `https://api-gateway.inpi.fr/services/uaa/api/authenticate` devient : `https://{{INPI_URL}}{{INPI_AUTH}}` 


![image](https://github.com/user-attachments/assets/14550632-c1e8-48f5-b445-f1fc1f369124)


    


# **Étape 2 : Créer une variable d'environnement Postman**


## **Extraire le XSRF-TOKEN des cookies**


1. Accéder aux cookies : Après avoir envoyé la requête GET, ouvrez l’onglet Cookies dans la réponse.
1. Identifier le cookie : Recherchez le cookie nommé `XSRF-TOKEN`.
1. Copier (manuellement) la valeur : Notez la valeur du cookie (exemple : `ef8c431c-baf8-434d-8883-e0cf4fa520a1` dans notre cas).


>[!TIP]
>[Je suis intéressé](https://www.linkedin.com/in/rodrigue-yengo/) si vous avez une méthode pour automatiser la récupération de la valeur du cookie nommé XSRF-TOKEN.

![image](https://github.com/user-attachments/assets/f784b870-b882-4c9b-8954-4b1dd3861879)

>[!WARNING]
>Il est donc important de mettre en place un mécanisme de rafraîchissement des tokens dans vos scripts Postman.


Enfin, enregistrez la requête (GET), attribuez-lui le nom '`GET-XSRF-TOKEN`', créez une collection Adhoc intitulée '`Copilot-Coll`' et placez-y la requête (`https://{{INPI_URL}}{{INPI_AUTH}}`).

![image](https://github.com/user-attachments/assets/a4be2d5b-6619-4120-aa6f-a5f49bd162a5)


> [!TIP]
> Dans Postman, une collection de requêtes permet d'organiser, regrouper et gérer plusieurs requêtes API de manière structurée. Elle facilite l'exécution de tests automatisés, la documentation et le partage de requêtes entre différents utilisateurs ou équipes, tout en permettant de configurer des environnements et des variables spécifiques.

| Collection de requêtes |
| --- | 
| ![image](https://github.com/user-attachments/assets/af38ef62-db59-423d-a937-8ed44c6b81b8) |



## Définir un nouvelle variable (`XSRF-TOKEN`) dans l'environnement `Copilot series Env`

1. **Ouvrir l'onglet "Environnements"**
2. Sélectionnez l'environnement de `Copilot series Env` créé à l'étape 1 (Récupération du XSRF-TOKEN initial).
3. **Modifiez `Copilot series Env`, en ajoutant une nouvelle variable** :
    - Nom de la variable : `XSRF-TOKEN`
    - Type : `secret`
    - Valeur initiale : Coller la valeur du `XSRF-TOKEN` récupérée à l'étape 1 (Récupérer le XSRF-TOKEN initial).



| Variable | Type | Variable | Description |
| --- | --- | --- | --- |
| INPI_URL | default | api-gateway.inpi.fr | Nom de domaine (Host) du serveur hébergeant les services |
| INPI_AUTH | default | /services/uaa/api/authenticate | /services/uaa/api/authenticate |
| INPI_LOGIN | default | /auth/login | Service de connexion aux APIs  |
| INPI_BRAND | default | /services/apidiffusion/api/marques/search | Service de recherche des marques |
| **XSRF-TOKEN** | secret | ....................... | ....................... |


> [!NOTE]
> La valeur de la variable d'environnement XSRF-TOKEN doit être identique à celle du cookie portant le même nom (cf. étape précédente.)..


![image](https://github.com/user-attachments/assets/70c7e7f8-7eea-49ba-8f9d-1899f0834be6)


# **Étape 3 : Créer une requête POST pour l'authentification**


## **Créer un dossier dans  `Copilot-Coll`**

1. **Ouvrir l'onglet "Collections"**
2. Faites un clic droit sur la collection `Copilot-Coll`, puis sélectionnez l'option `Add folder`.
3. **Nommer ce nouveau dossier `POSTS`


| Nouveau dossier `POSTS` |
| --- |
| ![image](https://github.com/user-attachments/assets/c84fd3e4-4847-46d2-8ef3-3846891781a5) |


> [!TIP]
>Les "folders" dans les collections de Postman permettent d'organiser les requêtes en groupes logiques, apportant ainsi un niveau d'organisation supplémentaire par rapport aux collections, ce qui facilite la gestion et la navigation.

## **Créer une nouvelle requête POST dans Postman**

1. Faites un clic droit sur le dossier `POSTS`, puis sélectionnez l'option `Add request`. 
2. Nommez la requête `POST-LOGIN`
3. Choisissez la méthode `POST` et utilisez l'URL suivante : https://api-gateway.inpi.fr/auth/login.

> [!NOTE]
> `https://api-gateway.inpi.fr/auth/login`devient `https://{{INPI_URL}}{{INPI_LOGIN}}`

## **Configurer les en-têtes de la requête `POST-LOGIN` **

Configurez les en-têtes dans l'onglet 'Headers' comme indiqué ci-dessous :


```
Accept: application/json, text/plain, */*
X-XSRF-TOKEN: {{XSRF-TOKEN}} (utiliser la syntaxe de variable Postman)
Content-Type: application/json
Cookie: XSRF-TOKEN={{XSRF-TOKEN}}
```

| Modifier les en-têtes |
| --- |
| ![image](https://github.com/user-attachments/assets/3cbcdd60-c037-48e3-968a-a62209c3a5b8) |


> [!WARNING]
> {{XSRF-TOKEN}} doit préalablement avoir été être défini en tant que variable d'environnement.


|  Clef | Valeur | Description |
| --- | --- | --- |
| Accept |  application/json, text/plain, */* | Indique les formats de réponse acceptés par le client |
| X-XSRF-TOKEN |  {{XSRF-TOKEN}} | En-tête de sécurité utilisé pour prévenir les attaques CSRF, contenant le jeton XSRF. |
| Content-Type |  application/json | Spécifie que le corps de la requête est en format JSON |
| Cookie |  XSRF-TOKEN={{XSRF-TOKEN}} | Cookie contenant le jeton XSRF pour valider les requêtes sécurisées |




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


| Le Corps (Body) |
| --- |
| ![image](https://github.com/user-attachments/assets/807bf656-cc96-4fea-b35e-0b6d9164472b) |



> [!WARNING]
> "Le login et le mot de passe ne doivent pas être laissés en clair, même lorsqu'ils sont placés dans le corps d'une requête. Il est donc essentiel de transformer ces deux valeurs en variables d'environnement, conformément aux bonnes pratiques de sécurité..

Pour variabiliser et sécuriser le username et le mot de passe nécessaires à la connexion, vous devez ajouter ces deux valeurs en tant que variables d'environnement (secret) :
1. Sélectionnez la valeur du 'username', faites un clic droit, puis cliquez sur 'Set as variable', puis 'Set as new variable'.
2. Sélectionnez la valeur du 'passworde', faites un clic droit, puis cliquez sur 'Set as variable, puis 'Set as new variable'.

> [!WARNING]
> Vous devez choisir la bonne collection et être dans le bon environnement.

![image](https://github.com/user-attachments/assets/25f0e3c7-30d2-4f45-847a-109182b55afb)

![image](https://github.com/user-attachments/assets/33fafdd0-c176-4c91-a9f4-c57ae092b0d2)

![image](https://github.com/user-attachments/assets/b6f517e7-62d7-43ee-9eba-37ff03e1c4bf)



| Variable | Type | Variable | Description |
| --- | --- | --- | --- |
| INPI_URL | default | api-gateway.inpi.fr | Nom de domaine (Host) du serveur hébergeant les services |
| INPI_AUTH | default | /services/uaa/api/authenticate | /services/uaa/api/authenticate |
| INPI_LOGIN | default | /auth/login | Service de connexion aux APIs  |
| INPI_BRAND | default | /services/apidiffusion/api/marques/search | Service de recherche des marques |
| **XSRF-TOKEN** | secret | ....................... | ....................... |0
| **INPI_USR** | secret | ....................... | ....................... |
| **INPI_PWD** | secret | ....................... | ....................... |


> [!NOTE]
> Pour vous assurer que tout fonctionne, exécutez la requête. Elle devrait renvoyer un statut '200 OK' et fournir les deux tokens : access_token et refresh_token.

![image](https://github.com/user-attachments/assets/9c9f20ba-5b76-4e23-9336-ba331efabb98)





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

## **Générer des tests avec l'assistant IA**

Dans un but purement didactique les tests vont porter sur la vérification de l'existence de certaines valeurs présentées dans le tableau ci-dessous. Ces valeurs ne doivent pas être nulles.

| Champs | Type | Exemple | Description |
| --- | --- | --- | --- |
| Mark | string | BANJO PILOT |  |
| ApplicationNumber | number | 3443678 |  |
| DEPOSANT | string | MICROSOFT CORPORATION |  |
| ukey | string |  |  |
| imageHref | string | https://api-gateway.inpi.fr/services/apidiffusion/api/marques/image/EU3443678 |  |
| xmlHref | string | https://api-gateway.inpi.fr/services/apidiffusion/api/marques/notice/EU3443678 |  |



Pour lire les valeurs des champs "Mark", "ApplicationNumber", et "DEPOSANT" à partir du contenu JSON dans Postman en utilisant des tests JavaScript, vous pouvez utiliser le script suivant dans l'onglet Tests de Postman.



En savoir plus sur [Postbot.](https://www.postman.com/product/postbot/)  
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