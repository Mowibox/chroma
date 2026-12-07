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

Chromapi possède deux logiciels à tenir à jour : le **SDK**, sur le Raspberry Pi, ainsi que le **firmware**, sur la carte mère. De manière générale, le firmware est livré avec son SDK associé : on met donc à jour le SDK d'abord, puis le firmware.

## Versions installées

{{< tabs "versions" >}}
{{< tab "Application web" >}}

**"Settings › About"** affiche les versions du SDK et du firmware :

<p align="center">
    <img loading="lazy" decoding="async" src="/chroma/images/chromapi/chromapi_first_start3.png" alt="Settings › About" width="380" />
</p>

{{< /tab >}}
{{< tab "Ligne de commande" >}}

En SSH, la commande ci-dessous affiche les versions du SDK et du firmware :

```bash
chromapi version
```

{{< /tab >}}
{{< /tabs >}}

## Mise à jour du SDK

Depuis la version 1.1.0, Chromapi se met à jour en quelques clics sur l'application web, ou en une commande :

{{< tabs "sdk" >}}
{{< tab "Application web" >}}

{{< steps >}}
{{< step >}}
Lorsqu'une nouvelle mise à jour est disponible, elle est indiquée par un point rose.

<p align="center">
    <img loading="lazy" decoding="async" src="/chroma/images/chromapi/chromapi_update1.png" alt="Settings › Updates : une mise à jour de Chromapi est disponible" width="380" />
</p>
{{< /step >}}
{{< step >}}
Pour mettre à jour Chromapi, commencez par le coucher, puis dans **"Settings › Updates"**, appuyez sur **"Update Chromapi"**.
{{< /step >}}
{{< step >}}
Le robot télécharge la version, vérifie sa signature, l'installe avec ses fichiers système (services, réseau), puis redémarre. Laissez-le allumé jusqu'au bout : la page se rechargera d'elle-même.
{{< /step >}}
{{< /steps >}}

{{< /tab >}}
{{< tab "Ligne de commande" >}}

Couchez Chromapi, puis en SSH :

```bash
chromapi update           # installe la dernière version, après confirmation
chromapi update --check   # dit seulement si une version plus récente existe
```

{{< /tab >}}
{{< /tabs >}}

{{< callout context="note" title="Sécurité" icon="outline/shield-check" >}}
Seules les versions signées par l'équipe de Chromapi (par "équipe" je veux dire moi-même) sont installées, et jamais une version plus ancienne. Si la nouvelle version ne démarre pas, le robot revient de lui-même à la précédente après quelques démarrages.
{{< /callout >}}

### Mise à jour depuis une version antérieure à la version 1.1.0

Sur l'application web, les versions qui précèdent la version 1.1.0 (1.0.x) ne possèdent pas encore la fonctionnalité de mise à jour du SDK. Pour les mettre à jour, il faut passer par SSH, puis le bouton prendra le relais pour les futures mises à jour :

```bash
cd ~/chromapi
git fetch --tags
git checkout v1.1.0
./deploy/setup_rpi.sh
sudo reboot
```

{{< callout context="caution" title="Astuce" icon="outline/bulb" >}}
Vos calibrations de Chromapi se conservent au fil des mises à jour : elles sont enregistrées à part, dans le fichier `~/.config/chromapi/calibration.yaml`.
{{< /callout >}}

## Flash du firmware

Lorsque le SDK contient un firmware plus récent que celui présent sur la carte mère, l'application web le signale également d'un point rose. Pour flasher le nouveau firmware :

{{< tabs "firmware" >}}
{{< tab "Application web" >}}

{{< steps >}}
{{< step >}}
Couchez Chromapi : les servomoteurs se relâchent pendant l'opération.
{{< /step >}}
{{< step >}}
Dans **"Settings › Updates"**, lancez **"Flash the firmware"**.
{{< /step >}}
{{< step >}}
Laissez la carte mère allumée jusqu'à la fin.
{{< /step >}}
{{< /steps >}}

{{< /tab >}}
{{< tab "Ligne de commande" >}}

Couchez Chromapi (les servomoteurs se relâchent pendant l'opération), puis en SSH :

```bash
chromapi flash
```

{{< /tab >}}
{{< /tabs >}}

{{< callout context="danger" title="Attention" icon="outline/alert-square-rounded" >}}
Ne coupez jamais l'alimentation pendant la mise à jour du firmware. Si elle est interrompue, relancez-la.
{{< /callout >}}

## Vérification des versions

Les versions installées peuvent être vérifiées avec les commandes suivantes :

```bash
chromapi version
chromapi health
```

`chromapi version` doit afficher la même version du protocole pour le SDK et le firmware. Si elles diffèrent, l'un des deux n'est pas à jour.

## Repartir d'une image neuve

Pour repartir de zéro, [flashez à nouveau]({{< relref "chromapi/getting-started/installation/" >}}) la carte SD avec la dernière image de Chromapi OS. Les calibrations seront alors à refaire : voir le [premier démarrage]({{< relref "chromapi/getting-started/first-start/" >}}).
