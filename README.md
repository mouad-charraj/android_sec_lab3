# LabSec3 - Burp Suite et proxy Android


## Auteur

CHARRAJ Mouad

## Objectif

Ce lab montre la configuration de Burp Suite comme proxy pour observer le trafic d'un emulateur Android. Le travail reste limite a l'observation du trafic et a la lecture des requetes.

## Demarche

Burp Suite est lance avec le module Proxy. L'interception est gardee desactivee au debut pour ne pas bloquer la navigation. Le listener Burp est ensuite verifie afin de confirmer que le proxy ecoute correctement sur la machine hote.

L'adresse IP locale de la machine hote est identifiee avec les informations reseau Windows. Cette adresse est utilisee dans les parametres Wi-Fi de l'emulateur Android avec le port du listener Burp. Une fois le proxy configure, le navigateur de l'emulateur est utilise pour generer du trafic HTTP.

Dans Burp, l'onglet HTTP history permet de verifier que les requetes passent bien par le proxy. Une requete est ensuite ouverte pour lire la methode HTTP, l'URL, les headers, les cookies et les parametres.

Pour l'interception active, le mode Intercept est utilise seulement pendant une courte sequence. La requete est observee, puis l'interception est desactivee afin de garder un environnement stable.

La partie HTTPS est abordee par le principe du certificat CA de laboratoire. Ce certificat sert uniquement dans l'emulateur de test et ne doit pas etre conserve apres le lab.


## Auteur

CHARRAJ Mouad

## Preuves

### Burp Suite en mode Proxy

![Burp Proxy](<screens/Capture d'écran 2026-06-01 091544.png>)

Burp est ouvert dans le module Proxy. L'interception est desactivee pour laisser passer le trafic pendant la configuration.

### Verification du listener

![Proxy listener](<screens/Capture d'écran 2026-06-01 091634.png>)

Le listener Burp est verifie avant de configurer Android. Cette etape confirme que le proxy est disponible sur la machine hote.

### Adresse IP de la machine hote

![Adresse IP hote](<screens/Capture d'écran 2026-06-01 091728.png>)

L'adresse IPv4 locale est recuperee pour permettre a l'emulateur d'envoyer son trafic vers Burp.

### Configuration du proxy Android

![Proxy Android](<screens/Capture d'écran 2026-06-01 091954.png>)

Le proxy est configure manuellement dans les parametres Wi-Fi de l'emulateur avec l'adresse de la machine hote et le port Burp.

### Trafic visible dans Burp

![HTTP history](<screens/Capture d'écran 2026-06-01 092053.png>)

Les requetes apparaissent dans HTTP history. La chaine de capture entre l'emulateur et Burp est donc valide.

### Lecture d'une requete

![Detail requete](<screens/Capture d'écran 2026-06-01 092142.png>)

La requete est ouverte pour examiner les informations utiles: methode, URL, headers, cookies et parametres.

### Certificat dans Android

![Certificat Android](<screens/Capture d'écran 2026-06-01 092248.png>)

L'ecran de certificat montre la partie liee a HTTPS. Le certificat CA de labo sert uniquement a l'environnement de test.

## Resultat

Burp Suite recoit le trafic de l'emulateur Android. Les requetes HTTP sont visibles dans l'historique et peuvent etre analysees sans modifier le trafic.


## Auteur

CHARRAJ Mouad
