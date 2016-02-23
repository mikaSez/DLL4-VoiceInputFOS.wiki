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

1. Télécharger le dossier "Firespeech" directement sur votre ordinateur.
Ce dossier contient les dossiers suivants : 
* Client
* Server
2. Créer le certificat et la clé.
La présence du serveur permet de lancer l'application sur un serveur sécurisé et ainsi éviter que Chrome demande sans cesse l'accès au microphone. Cela explique la nécessité d'installer nodeJS.
Pour créer le certificat et la clé, rendez-vous sur le lien suivant : [http://www.trustico.fr/ssltools/create/certificate-pem/create-self-signed-ssl-certificate.php](http://www.trustico.fr/ssltools/create/certificate-pem/create-self-signed-ssl-certificate.php)
Le site génère un certificat que vous allez copier dans un fichier nommé server.crt et une clé que vous allez copier dans un fichier nommé server.key.
Ces deux fichiers sont à mettre dans un dossier "ssl" à l'intérieur du dossier "Server".

## Capture d'écran

![FireSpeech Capture](http://img11.hostingpics.net/pics/469549firespeechCap.png)


