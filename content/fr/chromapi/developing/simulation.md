---
title: "Simulation"
slug: "simulation"
description: "Faire tourner Chromapi dans MuJoCo, sans le robot."
summary: "Faire tourner Chromapi dans MuJoCo, sans le robot."
date: 2026-11-12
lastmod: 2026-11-28
draft: false
weight: 20
toc: true
icon: "computer"
contributors: ["Ousmane THIONGANE"]

seo:
   title: ""
   description: "Faites tourner Chromapi dans le simulateur MuJoCo, sans le robot : testez votre code Python et vos mouvements avant de passer au vrai quadrupède."
   canonical: ""
   noindex: false
   robots: "index, follow"
---

<p align="center">
    <img src="/chroma/gifs/chromapi_sim_dance.gif" alt="Chromapi danse dans le simulateur MuJoCo" />
</p>

Vous n'avez pas encore le robot ou vous voulez expérimenter des mouvements sur Chromapi sans prendre le risque de le casser ? Sachez qu'il existe une version simulée de Chromapi sur [MuJoCo](https://mujoco.org/) : le même code pilote le robot simulé et le robot réel.

## Prérequis

* Le SDK de Chromapi doit être installé avec l'option `sim` : voir la page [Installation du SDK]({{< relref "chromapi/developing/sdk-installation/" >}}).

## Lancement des exemples

Le dossier [`examples/`](https://github.com/Mowibox/chromapi/tree/main/examples) contient quelques programmes pour découvrir Chromapi. Ils ne sont pas inclus dans le paquet pip : téléchargez-les depuis le dépôt, ou installez le SDK [depuis les sources]({{< relref "chromapi/developing/sdk-installation/#installation-du-sdk" >}}). Ouvrez d'abord la simulation, dans un terminal :

```bash
chromapi sim
```

Puis lancez les exemples dans un second terminal :

```bash
python examples/walk.py              # un aller-retour : avant, côté, quart de tour
python examples/dance.py             # danse sur place
python examples/gamepad.py           # pilotage avec une manette appairée au PC
```

Simulation fermée, les mêmes programmes pilotent le vrai robot : lancés sur lui, ou depuis votre ordinateur sur son réseau.

## Application web en simulation

L'[application web]({{< relref "chromapi/getting-started/web-app/" >}}) fonctionne aussi avec le robot simulé, avec la commande :

```bash
chromapi run --sim
```

Elle ouvre la simulation si elle ne l'est pas déjà. L'application est alors disponible sur [`https://localhost:5000`](https://localhost:5000). Son certificat est auto-signé : à la première visite, le navigateur affiche un avertissement de sécurité qu'il faut accepter pour continuer.

## Dans votre code

```python
from chromapi.chromapi import Chromapi

with Chromapi(sim=True) as robot:
    robot.wake_up(wait=True)
    robot.walk_distance(0.3)  # [m]
    robot.rest()
```

Avec ce code, la fenêtre MuJoCo s'ouvre (si elle ne l'est pas déjà), le robot se lève, avance de 30 cm puis se couche.

Sans `sim=True`, `Chromapi()` pilote le Chromapi de votre ordinateur s'il y en a un (sur le robot, le robot lui-même ; sur votre ordinateur, la simulation ouverte au préalable avec `chromapi sim`), sinon le robot réel.

| Code | Pilote |
| :--- | :--- |
| `Chromapi()` | Le Chromapi de cet ordinateur (le robot, ou la simulation ouverte avec `chromapi sim`), sinon le robot du réseau |
| `Chromapi(sim=True)` | La simulation de cet ordinateur, ouverte si elle ne l'est pas encore |
| `Chromapi(host="chromapi-xxxx.local")` | Le robot nommé `chromapi-xxxx`, depuis n'importe quelle machine de son réseau |
| `Chromapi(backend="mujoco", launch_viewer=True)` | *Avancé :* une simulation dans votre programme seul, fermée avec lui |
| `Chromapi(backend="hardware")` | *Avancé :* lancé sur le robot, la carte mère directement dans votre programme. |

{{< callout context="caution" title="Simulation ou robot ?" icon="outline/alert-triangle" >}}
Sur votre ordinateur, sans simulation ouverte, `Chromapi()` pilote le vrai robot s'il est sur votre réseau : il le signale (`driving chromapi-xxxx, the robot on the network`). Pour être sûr de rester en simulation, écrivez `Chromapi(sim=True)`.
{{< /callout >}}

## chromapid, le démon de Chromapi

Sur le robot comme sur votre ordinateur, un seul programme possède Chromapi : **chromapid** (le *d* veut dire *daemon*, un programme qui tourne en arrière-plan). Il fait tourner la boucle de contrôle, la marche, les mouvements, et protège le robot. Votre script, l'application web et la manette lui envoient des commandes : aucun ne pilote directement les servomoteurs.

Sur votre ordinateur, ouvrez la simulation avec :

```bash
chromapi sim              # la fenêtre MuJoCo, robot couché
chromapi sim --follow     # la caméra suit le robot (« Échap » la libère)
chromapi sim --headless   # sans fenêtre (Ctrl+C pour l'arrêter)
```

* **La simulation reste ouverte entre deux lancements** de votre script, et le robot reste où il est : le lancement suivant repart de là. Pour repartir de zéro, fermez la fenêtre et rouvrez-la.
* **Un seul script pilote Chromapi à la fois.** Un deuxième peut lire l'état de Chromapi, mais ses commandes sont refusées (`Another script is driving Chromapi`). Sur le robot, l'application web attend pendant que votre script pilote, et la manette est à votre script.
* **Quand votre script se termine, Chromapi s'arrête là où il est** : un robot debout reste debout, il ne s'effondre jamais. Sur Ctrl+C ou une erreur, il se couche d'abord.

La simulation n'accepte que les programmes de votre propre ordinateur.

## Différences avec le robot réel

| Sur le robot | En simulation |
| :--- | :--- |
| Anneau de 18 LEDs | L'anneau affiche la couleur moyenne des 18 LEDs |
| Haut-parleur du robot | Le son entre et sort par l'ordinateur |
| Charge de la batterie | Non simulée : `battery_percent` vaut `None` |
| Température des servomoteurs | Non simulée |
| Caméra et microphone | Non simulés |

La marche est en boucle ouverte : le robot ne mesure pas la distance qu'il parcourt réellement. Ainsi les distances parcourues diffèrent un peu entre la simulation et le sol réel, qui glisse plus ou moins.
