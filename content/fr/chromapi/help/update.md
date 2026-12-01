---
title: "Mise à jour"
slug: "mise-a-jour"
description: "Mise à jour du SDK et du firmware de la carte mère."
summary: "Mise à jour du SDK et du firmware de la carte mère."
date: 2026-11-12
lastmod: 2026-11-29
draft: false
weight: 20
toc: true
icon: "refresh"
contributors: ["Ousmane THIONGANE"]

seo:
   title: ""
   description: "Mettre à jour Chromapi : comment mettre à jour le SDK Python du robot, puis le firmware de la carte mère, pour garder le robot à jour."
   canonical: ""
   noindex: false
   robots: "index, follow"
---

Chromapi a deux logiciels à tenir à jour : le **SDK**, sur le Raspberry Pi, et le **firmware**, sur la carte mère. Le firmware est livré avec le SDK : on met donc à jour le SDK d'abord, puis le firmware.

## Connaître les versions installées

Dans l'application web, **"Settings › About"** affiche les versions du SDK et du firmware. En SSH :

```bash
chromapi version
```

## Mettre à jour le SDK

Depuis la version 1.1.0, Chromapi se met à jour en un clic :

1. Couchez le robot.
2. Quand une nouvelle version existe, un point rose apparaît sur le bouton engrenage, et **"Settings › Updates"** propose **"Update Chromapi"**.
3. Le robot télécharge la version, vérifie sa signature, l'installe avec ses fichiers système (services, réseau), puis redémarre. Laissez-le allumé jusqu'au bout : la page revient d'elle-même.

En SSH :

```bash
chromapi update           # installe la dernière version, après confirmation
chromapi update --check   # dit seulement si une version plus récente existe
```

{{< callout context="note" title="Sécurité" icon="outline/shield-check" >}}
Seules les versions signées par l'équipe de Chromapi sont installées, et jamais une version plus ancienne. Si la nouvelle version ne démarre pas, le robot revient de lui-même à la précédente après quelques démarrages.
{{< /callout >}}

### Depuis une version 1.0.x

Les versions 1.0.x n'ont pas encore ce bouton. Mettez-les à jour une fois en SSH, ensuite le bouton prend le relais :

```bash
cd ~/chromapi
git fetch --tags
git checkout v1.1.0
./deploy/setup_rpi.sh
sudo reboot
```

{{< callout context="note" title="Note" icon="outline/info-circle" >}}
Vos calibrations sont conservées : elles sont enregistrées à part, dans `~/.config/chromapi/calibration.yaml`.
{{< /callout >}}

## Flasher le firmware

Quand le SDK contient un firmware plus récent que celui de la carte mère, l'application web le signale.

1. Couchez le robot : les servomoteurs se relâchent pendant l'opération.
2. Dans **"Settings › Updates"**, lancez **"Flash the firmware"**.
3. Laissez la carte mère allumée jusqu'à la fin.

En ligne de commande, robot couché :

```bash
chromapi flash
```

{{< callout context="danger" title="Attention" icon="outline/alert-square-rounded" >}}
Ne coupez jamais l'alimentation pendant la mise à jour du firmware. Si elle est interrompue, relancez-la.
{{< /callout >}}

## Vérifier

```bash
chromapi version
chromapi health
```

`chromapi version` doit afficher la même version du protocole pour le SDK et le firmware. Si elles diffèrent, l'un des deux n'est pas à jour.

## Repartir d'une image neuve

Pour repartir de zéro, [flashez à nouveau]({{< relref "chromapi/getting-started/installation/" >}}) la carte SD avec la dernière image de Chromapi OS. Les calibrations sont alors à refaire : voir le [premier démarrage]({{< relref "chromapi/getting-started/first-start/" >}}).
