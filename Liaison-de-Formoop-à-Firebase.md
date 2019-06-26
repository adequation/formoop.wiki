Le but de cette notice est de pouvoir lier l’application Formoop à une base de données Firebase.

En suivant les étapes de configuration, vous serez en mesure de lire et écrire dans la base de données, mais aussi de vous connecter à Formoop avec un compte personnel.

# Création d'un nouveau projet Firebase

Rendez-vous sur firebase.google.com et connectez vous à l’aide d’un compte Google.
Accédez à la console Firebase, puis créez un nouveau projet.

![01 - Ajouter un nouveau projet](https://imgur.com/OsRg1SC.png)

![02 - Nouveau projet configuration](https://imgur.com/PDp8wad.png)

# Création et configuration de la base de données

Sur le menu de gauche, rendez-vous dans l’onglet “Database” puis créez une base de données.

![03 - Cloud Firestore](https://imgur.com/lojaXuw.png)

Choisissez le mode test.

![04 - Configuration BDD](https://imgur.com/KiKNeXs.png)

Rendez-vous dans la partie “Realtime Database”, puis dans l’onglet Règles.

![05 - Realtime Database](https://imgur.com/gVnSYLE.png)

Modifier les règles “.read” et “.write” en “true” de manière à pouvoir écrire et lire dans la base de données sans configuration supplémentaire (cf capture). Publiez.

![06 - Règles changées](https://imgur.com/rqWgu1x.png)

Si vous le souhaitez, il est possible de modifier les règles d’interactions avec la base de données à tout moment en se rendant dans l’onglet “Règles”.

# Configuration de l'authentification par Firebase

Sur le menu de gauche, rendez-vous dans l’onglet “Authentication”, puis configurez un mode de connexion.

![07 - Authentification](https://imgur.com/VPYKPHf.png)

Activez l’authentification par e-mail et mot de passe en sélectionnant la ligne “Adresse e-mail/Mot de passe”.

![08 - Configuration authentification](https://imgur.com/GAqiehQ.png)

Enregistrez.

# Liaison entre Formoop et Firebase

Sur le menu de gauche, rendez-vous dans l’onglet “Project Overview”. 

![09 - Project Overview](https://imgur.com/qNX5wzF.png)

La partie supérieure est consacrée à l’ajout du lien entre la base de données et une application. 

![10 - Overview partie supérieure](https://imgur.com/Fo7JDs7.png)

Cliquez sur l'icône “Web”, puis entrez le nom de votre application.

![11 - Overview icônes](https://imgur.com/anPKhhD.png)

![12 - Ajouter Firebase à une app](https://imgur.com/F84iopu.png)

Le code permettant de se connecter à la base de données depuis une application web apparaît.

![13 - Ajouter à une app code](https://imgur.com/5RdaKQ7.png)

Copiez le code de la variable firebaseConfig (Surligné en bleu sur la capture d’écran).

![14 - Ajouter à une app code surligné](https://imgur.com/MfhBQpr.png)

Rendez-vous dans le dossier /src de Formoop, et créez un fichier firebaseConfig.js

Collez le code copié précédemment et modifiez la déclaration de la variable, en exportant la variable en tant que constante (cf capture).

![15 - Ajouter à une app code editeur](https://imgur.com/k3HC79j.png)


La configuration est maintenant terminée, Formoop est donc prêt à être utilisé !