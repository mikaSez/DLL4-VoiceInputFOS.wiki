# FireSpeech

## Objectif

FireSpeech est une application web permettant de montrer l'utilisation de l'API Web Speech API. Actuellement, l'application fonctionne uniquement sur Google Chrome. 

L'objectif de cette application est donc la reconnaissance vocale. L'application va écouter ce que la personne dit et l'écrire dans l'encadré prévu à cet effet. 

Il est possible de corriger par le clavier ce qui a été écrit. Il est également possible de copier le texte dans le presse-papier afin de le coller où bon vous semble.

## Outils utilisés

L'application est entièrement web. Elle utilise donc les langages suivants : 
* Javascript
* HTML5/CSS3
* Bootstrap

L'application se lance par un serveur, il est donc nécessaire d'avoir installé nodeJS.

## Installation

**Télécharger le dossier _firespeech_ directement sur votre ordinateur.**

Ce dossier contient deux dossiers : _client_ et _server_. 

Le dossier _client_ correspond au dossier contenant l'application. Le dossier _server_ contient uniquement les fichiers utiles au lancement du serveur sécurisé.


**Créer le certificat et la clé.**

La présence du serveur sécurisé permet d'éviter que Chrome demande sans cesse l'accès au microphone. Cela explique la nécessité d'installer nodeJS.

Pour créer le certificat et la clé, rendez-vous sur le lien suivant : [http://www.trustico.fr/ssltools/create/certificate-pem/create-self-signed-ssl-certificate.php](http://www.trustico.fr/ssltools/create/certificate-pem/create-self-signed-ssl-certificate.php).

Le site génère un certificat que vous allez copier dans un fichier nommé _server.crt_ et une clé que vous allez copier dans un fichier nommé _server.key_.

Ces deux fichiers sont à mettre dans un dossier _ssl_ à l'intérieur du dossier _server_.

**Lancer le serveur.**

Afin d'utiliser le serveur, il faut installer le module _express_, nécessaire à l'exécution de l'application. 
* Ouvrir l'invite de commande nodeJS
* Dans le dossier _server_, lancer la commande 

`node server_speech.js`

Le message suivant apparaît dans la console.
![NodeJS](http://img11.hostingpics.net/pics/714044CaptureNode.png)

**Ouvrir l'application.**

Dans le navigateur Chrome, aller à l'adresse **_https://localhost:8080/speech.html_**. 


## Capture d'écran

![FireSpeech Capture](http://img11.hostingpics.net/pics/469549firespeechCap.png)


