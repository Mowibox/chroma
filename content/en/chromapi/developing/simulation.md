---
title: "Simulation"
description: "Run Chromapi in MuJoCo, without the robot."
summary: "Run Chromapi in MuJoCo, without the robot."
date: 2026-11-12
lastmod: 2026-11-28
draft: false
weight: 20
toc: true
icon: "computer"
contributors: ["Ousmane THIONGANE"]

seo:
   title: ""
   description: "Run Chromapi in the MuJoCo simulator, without the robot: test your Python code and your moves on a simulated quadruped before using the real one."
   canonical: ""
   noindex: false
   robots: "index, follow"
---

<p align="center">
    <img src="/chroma/gifs/chromapi_sim_dance.gif" alt="Chromapi dancing in the MuJoCo simulator" />
</p>

Don't have the robot yet, or want to experiment with movements on Chromapi without risking breaking it? There is a simulated version of Chromapi in [MuJoCo](https://mujoco.org/): the same code drives the simulated robot and the real one.

## Prerequisites

* Chromapi's SDK must be installed with the `sim` extra: see the [SDK installation]({{< relref "chromapi/developing/sdk-installation/" >}}) page.

## Running the examples

The [`examples/`](https://github.com/Mowibox/chromapi/tree/main/examples) folder contains a few programs to try Chromapi out. They are not included in the pip package: download them from the repository, or install the SDK [from source]({{< relref "chromapi/developing/sdk-installation/#installing-the-sdk" >}}). Open the simulation first, in a terminal:

```bash
chromapi sim
```

Then run the examples in a second terminal:

```bash
python examples/walk.py              # a round trip: forward, sideways, quarter turn
python examples/dance.py             # dance in place
python examples/gamepad.py           # drive with a controller paired to the PC
```

With the simulation closed, the same programs drive the real robot: run on it, or from your computer on its network.

## Web app in simulation

The [web app]({{< relref "chromapi/getting-started/web-app/" >}}) also works with the simulated robot, with the command:

```bash
chromapi run --sim
```

It opens the simulation if it is not open yet. The web app is then available at [`https://localhost:5000`](https://localhost:5000). Its certificate is self-signed: on the first visit, the browser shows a security warning that you must accept to continue.

## In your code

```python
from chromapi.chromapi import Chromapi

with Chromapi(sim=True) as robot:
    robot.wake_up(wait=True)
    robot.walk_distance(0.3)  # [m]
    robot.rest()
```

With this code, the MuJoCo window opens (if it is not open yet), the robot stands up, walks forward 30 cm then lies down.

Without `sim=True`, `Chromapi()` drives the Chromapi of your computer if one runs (on the robot, the robot itself; on your computer, the simulation opened beforehand with `chromapi sim`), else the real robot.

| Code | Drives |
| :--- | :--- |
| `Chromapi()` | The Chromapi of this computer (the robot, or the simulation opened with `chromapi sim`), else the robot on the network |
| `Chromapi(sim=True)` | The simulation on this computer, opened if it is not yet |
| `Chromapi(host="chromapi-xxxx.local")` | The robot named `chromapi-xxxx`, from any computer on its network |
| `Chromapi(backend="mujoco", launch_viewer=True)` | *Advanced:* a simulation inside your program only, closed with it |
| `Chromapi(backend="hardware")` | *Advanced:* run on the robot, the motherboard directly in your program |

{{< callout context="caution" title="Simulation or robot?" icon="outline/alert-triangle" >}}
On your computer, with no simulation open, `Chromapi()` drives the real robot if it is on your network: it says so (`driving chromapi-xxxx, the robot on the network`). To be sure to stay in simulation, write `Chromapi(sim=True)`.
{{< /callout >}}

## chromapid, the Chromapi daemon

On the robot as on your computer, one program owns Chromapi: **chromapid** (the *d* stands for *daemon*, a program running in the background). It runs the control loop, the walk and the moves, and keeps the robot safe. Your script, the web app and the controller send it commands: none of them drives the servos directly.

On your computer, open the simulation with:

```bash
chromapi sim              # the MuJoCo window, robot lying down
chromapi sim --follow     # the camera follows the robot ("Esc" releases it)
chromapi sim --headless   # no window (Ctrl+C to stop it)
```

* **The simulation stays open between runs** of your script, and the robot stays where it is: the next run starts from there. To start from scratch, close the window and open it again.
* **One script drives Chromapi at a time.** A second one can read Chromapi's state, but its commands are refused (`Another script is driving Chromapi`). On the robot, the web app waits while your script drives, and the controller is your script's.
* **When your script ends, Chromapi stops where it stands**: a standing robot stays standing, it never collapses. On Ctrl+C or an error, it lies down first.

The simulation only accepts programs from your own computer.

## Differences with the real robot

| On the robot | In simulation |
| :--- | :--- |
| Ring of 18 LEDs | The ring shows the average color of the 18 LEDs |
| Robot speaker | Sound goes in and out through the computer |
| Battery charge | Not simulated: `battery_percent` is `None` |
| Servo temperature | Not simulated |
| Camera and microphone | Not simulated |

Walking is open-loop: the robot does not measure the distance it actually travels. Distances therefore differ a little between simulation and a real floor, which is more or less slippery.
