---
title: "Dépannage et FAQ"
slug: "depannage"
description: "À chaque problème sa solution."
summary: "À chaque problème sa solution."
date: 2026-11-12
lastmod: 2026-11-29
draft: false
weight: 10
toc: true
icon: "first-aid-kit"
contributors: ["Ousmane THIONGANE"]

seo:
   title: ""
   description: "Dépannage et FAQ de Chromapi : les problèmes les plus courants rencontrés avec le robot quadrupède et la solution à chacun d'eux."
   canonical: ""
   noindex: false
   robots: "index, follow"
---

Avant de consulter cette page, regardez sur Chromapi ce qui ne va pas via **"Settings › Diagnostics"** dans l'application web, ou `chromapi health` en SSH. Chaque problème y est nommé, avec des pistes sur ce qu'il faut faire.

Si cela ne suffit pas, l'option **"Settings › Help › Support report"** (ou `chromapi report`) écrit un rapport que vous pourrez joindre à votre message sur [Discord](https://discord.gg/SUQTs6QV3M). Il ne contient ni mot de passe ni configuration réseau.

## Connexion

### L'application web ne s'ouvre pas

* Au premier démarrage, le système met quelques minutes à se configurer. Patientez.
* Votre appareil doit être **sur le même réseau Wi-Fi** que le robot.
* L'adresse commence par `https://` et se termine par `:5000`.
* S'il y a plusieurs robots sur le réseau, utilisez le nom propre au vôtre : voir [Retrouver le robot sur le réseau]({{< relref "chromapi/getting-started/installation/#retrouver-chromapi-sur-le-réseau" >}}).
* Si elle s'est arrêtée sur une erreur : éteignez et rallumez le robot, ou lancez `sudo systemctl restart chromapi@$USER` en SSH.

### La page affiche « Not ready »

chromapid, le programme qui pilote Chromapi, démarre (une dizaine de secondes) ou s'est arrêté sur une erreur (l'anneau devient rouge, il redémarre seul). Le Wi-Fi, la mise à jour, le rapport et les boutons d'alimentation restent accessibles. Si cela dure, redémarrez le robot (**"Power › Restart"**) et joignez un rapport (**"Settings › Help › Support report"**) à votre message sur Discord.

Pour un programme qui ouvre le port série sans le SDK (pyserial seul, un autre langage), arrêtez chromapid en SSH : `sudo systemctl stop chromapid@$USER` ; il revient avec `sudo systemctl start chromapid@$USER` ou au prochain allumage.

### La page affiche « A script is driving Chromapi »

Un script pilote Chromapi (voir l'[installation du SDK]({{< relref "chromapi/developing/sdk-installation/#sur-le-robot" >}})) : la page attend, et la manette est au script. Le bouton **Rest** de la page reprend la main et couche Chromapi.

### Le robot ne rejoint pas le Wi-Fi

Sans réseau connu pendant 45 secondes, Chromapi crée son propre Wi-Fi, au nom du robot : rejoignez-le, puis choisissez votre réseau dans **"Settings › Network"** (voir [Le Wi-Fi de Chromapi]({{< relref "chromapi/getting-started/installation/#le-wi-fi-de-chromapi" >}})).

Sinon, vérifiez le nom et le mot de passe du réseau dans le fichier `network-config` de la carte SD : voir [Ajouter manuellement des réseaux Wi-Fi]({{< relref "chromapi/getting-started/installation/#ajouter-manuellement-des-réseaux-wi-fi" >}}). Le Raspberry Pi 4 rejoint les réseaux en 2,4 GHz. L'application rejoint les réseaux à mot de passe seul : un réseau d'entreprise, qui demande aussi un identifiant (WPA2-Enterprise), se configure en SSH avec `nmcli`.

### Le navigateur affiche un avertissement de sécurité

C'est normal : chaque robot fabrique son propre certificat, que le navigateur ne connaît pas. Choisissez « Avancé » puis « Continuer vers le site ».

### J'ai oublié le code d'accès

En SSH, lancez `chromapi access reset`. Le prochain visiteur choisira un nouveau code.

### Je vois la caméra mais je ne peux pas piloter Chromapi

Un seul appareil pilote à la fois. Les autres voient la caméra et l'état du robot. Vérifiez qu'un autre utilisateur ne pilote pas le robot et que vous n'avez pas d'autres fenêtres ouvertes.

## Alimentation

### Le robot ne s'allume pas

* Vérifiez la polarité des deux batteries dans leur support.
* Rechargez le robot par le port USB-C de la carte mère : après une décharge profonde, la protection coupe les batteries.
* Vérifiez les câbles du support des batteries (J1) et de l'interrupteur (J2).

### Le robot se couche et s'éteint tout seul

La batterie est vide. Chromapi prend un air fatigué sous 30 %, alerte sous 10 %, puis se couche et s'éteint. Rechargez-le.

### Le robot refuse de marcher

Sous 10 % de batterie, Chromapi ne démarre plus de marche. Rechargez-le.

## Servomoteurs

### Un servomoteur ne répond pas

`chromapi health` nomme l'articulation et son identifiant.

* Vérifiez le câble du servomoteur et celui du servomoteur précédent dans la patte.
* Si la vérification signale un servomoteur sur un identifiant inattendu, il n'a pas reçu le sien : relancez **"Set up new servos"** pour ce servomoteur.
* Deux servomoteurs avec le même identifiant ne répondent ni l'un ni l'autre correctement : débranchez-en un et reconfigurez l'autre.

### Le robot est de travers ou une patte est décalée

Les servomoteurs ne sont pas calibrés, ou une patte a été démontée depuis. Relancez **"Calibrate the servos"**, robot posé sur le dos sur une table plane.

### Le robot penche ou dérive en marchant

Relancez **"Calibrate the IMU"**, robot posé sur un sol plan, sans le toucher.

### Un servomoteur chauffe

Au-delà de 60 °C, le diagnostic le signale. Couchez le robot et laissez-le refroidir. Si le même servomoteur chauffe à chaque fois, vérifiez que la patte bouge librement et que rien ne force.

### Les LEDs des servomoteurs clignotent

La batterie est sous 10 % : la LED de statut de la carte mère et les LEDs des 12 servomoteurs clignotent ensemble. Rechargez le robot.

## Carte mère et firmware

### La carte mère ne répond pas

* Vérifiez que la carte mère est allumée et bien clipsée sur le Raspberry Pi.
* En ligne de commande, les commandes empruntent d'elles-mêmes le port série à chromapid. Si l'une d'elles le dit occupé, un autre programme le tient (un script en `backend="hardware"`, par exemple) : arrêtez-le.

### Le firmware et le SDK ne se comprennent pas

Le diagnostic indique que le firmware est trop ancien ou que les versions du protocole diffèrent. [Mettez à jour]({{< relref "chromapi/help/update/" >}}) le firmware.

### La mise à jour du firmware a été interrompue

Relancez **"Flash the firmware"**, et laissez la carte mère allumée jusqu'à la fin.

## Son et image

### Pas de son

* Vérifiez le câble du haut-parleur (J9).
* `chromapi health` vérifie que la carte son est reconnue.

### Pas d'image

Vérifiez la nappe de la caméra : elle doit être bien enfoncée et dans le bon sens, côté caméra comme côté Raspberry Pi.

## Manette

### La manette ne s'appaire pas

La manette doit être en mode appairage (sa lumière clignote rapidement) **avant** de lancer l'appairage. Si elle a déjà été appairée avec un autre appareil, éteignez le Bluetooth de celui-ci.

## Anneau de LEDs rouge

Si l'anneau s'allume en rouge, chromapid, le programme qui pilote Chromapi, s'est arrêté sur une erreur : il redémarre seul. Sinon, redémarrez le robot. Si cela se reproduit, envoyez un rapport de support sur Discord.

## FAQ

### Puis-je utiliser un autre Raspberry Pi ?

Le logiciel est prévu pour les Raspberry Pi 4, 5 et Zero 2 W, mais tous les essais ont été faits sur un Raspberry Pi 4 Model B. Prévoyez quelques adaptations pour les autres modèles.

### Combien de temps dure la batterie ?

De 1 h 10 en marche continue en vitesse nominale à environ 2 h si le robot marche lentement ou reste debout, pour 3 heures de charge.

### Faut-il les microinterrupteurs des pieds ?

Non, la v1 de Chromapi ne les utilise pas.

### Puis-je programmer Chromapi sans le robot ?

Oui, en [simulation]({{< relref "chromapi/developing/simulation/" >}}).

### Où poser une question ?

Sur [Discord](https://discord.gg/SUQTs6QV3M), ou en ouvrant une [issue sur GitHub](https://github.com/Mowibox/chromapi/issues).
