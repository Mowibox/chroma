---
title: "Les origines du cri de Chromapi"
slug: "origine-du-cri"
description: "Comment le cri de Chromapi a été construit à partir de trois sons, puis nettoyé étape par étape : coupe-bande, réduction de bruit, passe-bande."
summary: "Ici, je raconte comment le cri de Chromapi a été construit : d'où vient-il et comment je suis passé d'un son brut au cri final."
date: 2026-12-13
lastmod: 2026-12-13
draft: false
toc: true
categories: []
tags: ["chromapi", "audio", "son", "traitement du signal", "filtrage"]
contributors: ["Ousmane THIONGANE"]
pinned: false
homepage: false
seo:
  title: ""
  description: "Comment le cri de Chromapi a été construit à partir de trois sons, puis nettoyé étape par étape : coupe-bande, réduction de bruit, passe-bande."
  canonical: ""
  noindex: false
  robots: "index, follow"
---

Lorsque Chromapi se réveille, il pousse un petit cri. Ce cri est le mélange de trois sons, que j'ai ensuite retravaillés via plusieurs traitements audio. Cette note de conception retrace sa fabrication ainsi que les inspirations ayant mené à ce résultat final.

## Un mélange de trois sons

### Anchwatt

Il faut commencer par savoir que j'apprécie beaucoup les jeux Pokémon, et plus particulièrement les versions Noir et Blanc (et Noir et Blanc 2). Et pendant mes sessions de jeu, j'y ai découvert le cri d'Anchwatt :

<p align="center">
    {{< img src="images/cry-anchwatt.png" alt="Tynamo sprite" sizes="(max-width: 250px) 100vw, 250px" >}}
    </br>
    <audio controls src="/chroma/sounds/cry-anchwatt.ogg"></audio>
    </br>
    <em style="font-size: 0.95em;">Anchwatt © Nintendo / Creatures Inc. / GAME FREAK inc. Image : <a href="https://www.pokepedia.fr/Anchwatt">Poképédia</a>.</em>
</p>

Et j'avais totalement accroché ! Je m'étais également dit que lorsque je construirais une version de Chromapi plus poussée avec de l'audio, son cri ressemblerait à celui d'Anchwatt. C'est pourquoi le cri d'Anchwatt constitue la base de celui de Chromapi.

### Statitik

Et quitte à partir d'un son de Pokémon, autant en mélanger plusieurs. J'ai alors voulu prendre le cri de Mygavolt :

<p align="center">
    {{< img src="images/cry-mygavolt.png" alt="Galvantula sprite" sizes="(max-width: 250px) 100vw, 250px" >}}
    </br>
    <audio controls src="/chroma/sounds/cry-mygavolt.ogg"></audio>
    </br>
    <em style="font-size: 0.95em;">Mygavolt © Nintendo / Creatures Inc. / GAME FREAK inc. Image : <a href="https://www.pokepedia.fr/Mygavolt">Poképédia</a>.</em>
</p>

En plus d'être l'un de mes Pokémon préférés, il correspond parfaitement à la thématique de Chromapi, qui est un robot araignée alimenté à l'électricité. Mais son cri ne collait pas trop avec celui d'Anchwatt, alors j'ai trouvé une alternative :

<p align="center">
    {{< img src="images/cry-statitik.png" alt="Joltik sprite" sizes="(max-width: 250px) 100vw, 250px" >}}
    </br>
    <audio controls src="/chroma/sounds/cry-statitik.ogg"></audio>
    </br>
    <em style="font-size: 0.95em;">Statitik © Nintendo / Creatures Inc. / GAME FREAK inc. Image : <a href="https://www.pokepedia.fr/Statitik">Poképédia</a>.</em>
</p>

Statitik est la sous-évolution de Mygavolt (et j'aime bien ce Pokémon aussi), donc le choix s'est fait naturellement.

### Reachy 2

Pour finir, j'ai voulu faire un clin d'œil au robot humanoïde sur lequel j'ai pu travailler pendant mon projet de fin d'études : Reachy 2 (c'est mon chouchou !).

<p align="center">
    {{< img src="images/cry-reachy2.png" alt="Reachy 2 robot" width=300 sizes="300px" class="img-300" >}}
    </br>
    <audio controls src="/chroma/sounds/cry-reachy2-yes.wav"></audio>
    </br>
    <em style="font-size: 0.95em;">Reachy 2 © <a href="https://pollen-robotics.com/reachy-2/">Pollen Robotics</a>.</em>
</p>

Le son que vous entendez ci-dessus est l'un des nombreux sons disponibles dans la banque de données des émotions de Reachy 2 (`yes1.wav`). Il y avait plein de sons pour représenter chacune de ses humeurs, et j'ai choisi ce son en particulier car il a pas mal de similitudes avec le cri d'Anchwatt. J'ai d'ailleurs pu contribuer à ce repository ([reachy2_emotions](https://github.com/pollen-robotics/reachy2_emotions)) en y ajoutant moi-même une émotion.

La superposition de ces trois sons donne ce son brut, qui a été mon point de départ :

<p align="center">
    <audio controls src="/chroma/sounds/cry-raw.wav"></audio>
</p>

## Le traitement audio

### Spectrogramme

Maintenant que les trois sons ont été alignés, j'ai réalisé quelques expériences sur le signal audio pour obtenir un rendu plus authentique.

Pour ce faire, j'ai tracé ce qu'on appelle un spectrogramme. Ce dernier permet de représenter visuellement un son, en affichant les différentes fréquences au fil du temps. Voilà par exemple les spectrogrammes côte à côte des trois sons à l'origine du cri de Chromapi :

<p align="center">
    {{< img src="images/cry-sources-spectrograms.png" alt="Spectrograms of the three source sounds" sizes="(max-width: 1200px) 100vw, 1200px" >}}
    </br>
    <em style="font-size: 0.95em;">Spectrogrammes des cris d'Anchwatt et de Statitik, et du « yes » de Reachy 2.</em>
</p>

* Plus la couleur est vive, plus le signal est fort à cette fréquence et à cet instant précis.
* Remarquez les lignes dans les sons d'Anchwatt et de Reachy 2. Leur forme traduit la mélodie du son : la note monte, puis descend, c'est le « Wouhou ! » qu'on entend.
* Chez Statitik, le son est un peu plus diffus puisqu'il ne tient pas vraiment une note précise, il s'agit plutôt d'un grésillement.

La superposition des trois sons, en les décalant légèrement dans le temps pour que leurs débuts tombent ensemble, donne le spectrogramme suivant :

<p align="center">
    {{< img src="images/cry-raw.png" alt="Raw cry spectrogram" sizes="(max-width: 800px) 100vw, 800px" >}}
    </br>
    <em style="font-size: 0.95em;">Spectrogramme du son brut.</em>
</p>

On y retrouve les éléments de chacune des pistes audio. Le son principal démarre vers 1000 Hz (avec une harmonique forte vers 2000 Hz), puis baisse en une demi-seconde. C'est sur ce son que j'ai ensuite appliqué différents filtres pour éliminer certaines parties qui ne me sont pas nécessaires.

### Filtrage coupe-bande

Tout d'abord, j'ai appliqué un filtre coupe-bande (Butterworth d'ordre 4 pour les connaisseurs). Le principe de ce filtre est simple : il supprime toutes les fréquences comprises dans une bande donnée, et laisse passer le reste.

Ici, j'ai supprimé la bande entre 2500 et 7500 Hz, car c'est là que se trouvent probablement les grésillements du cri d'Anchwatt (comme une bille qui tombe sur une table) que je cherchais à éliminer. Sur son spectrogramme, ils apparaissent sous forme de traits verticaux :

<p align="center">
    {{< img src="images/cry-anchwatt-band.png" alt="Anchwatt cry spectrogram with the 2500-7500 Hz band boxed" sizes="(max-width: 800px) 100vw, 800px" >}}
    </br>
    <em style="font-size: 0.95em;">Spectrogramme du cri d'Anchwatt, avec la bande 2500-7500 Hz encadrée.</em>
</p>

<p align="center">
    {{< img src="images/cry-notch.png" alt="Spectrum before and after band-stop filter" sizes="(max-width: 800px) 100vw, 800px" >}}
    </br>
    <em style="font-size: 0.95em;">Spectre audio et spectrogramme après application du filtre coupe-bande.</em>
</p>

À gauche, le spectre audio indique quelles fréquences sont présentes dans tout le son et avec quelle amplitude, avant (violet) et après (orange) application du filtre.

Sur le spectre, la courbe orange plonge dans la zone qui a été supprimée par le filtre, et sur le spectrogramme, il y a maintenant un trou horizontal net. Dans le cri de Chromapi, on n'entend plus ce grésillement :

<p align="center">
    <audio controls src="/chroma/sounds/cry-notch.wav"></audio>
</p>

### Réduction de bruit

La bibliothèque Python [`noisereduce`](https://github.com/timsainb/noisereduce) permet d'estimer le bruit de fond pour le supprimer de la piste audio. Ici, j'en ai retiré la moitié (50 %).

<p align="center">
    {{< img src="images/cry-denoise.png" alt="Spectrum before and after noise reduction" sizes="(max-width: 800px) 100vw, 800px" >}}
    </br>
    <em style="font-size: 0.95em;">Spectre audio et spectrogramme après application de la réduction de bruit.</em>
</p>
<p align="center">
    <audio controls src="/chroma/sounds/cry-denoise.wav"></audio>
</p>

La différence entre le cri avant et après réduction du bruit n'est pas très significative puisque les sons d'origine n'étaient que peu bruités.

### Filtrage passe-bande et normalisation

Enfin, j'ai appliqué un filtre passe-bande sur le signal. Ce filtre fait l'inverse du filtre coupe-bande : il laisse passer toutes les fréquences comprises dans une bande donnée, et supprime le reste.

J'ai choisi de conserver les fréquences entre 300 et 9000 Hz, car c'est dans cette zone que se concentre la majeure partie de l'énergie des trois sons d'origine.

<p align="center">
    {{< img src="images/cry-sources-bandpass.png" alt="Spectrograms of the three source sounds with the 300-9000 Hz band boxed" sizes="(max-width: 1200px) 100vw, 1200px" >}}
    </br>
    <em style="font-size: 0.95em;">Spectrogrammes des trois sons d'origine, avec la bande 300-9000 Hz conservée encadrée.</em>
</p>

J'ai également normalisé le son, c'est-à-dire ramené son pic à l'amplitude maximale.

<p align="center">
    {{< img src="images/cry-bandpass.png" alt="Spectrum before and after band-pass filter" sizes="(max-width: 800px) 100vw, 800px" >}}
    </br>
    <em style="font-size: 0.95em;">Spectre audio et spectrogramme après application du filtre passe-bande et de la normalisation.</em>
</p>

Tout ce qui dépasse 9 kHz s'effondre sur le spectre à gauche, et le spectrogramme est bien plus propre. On obtient ainsi le cri officiel de Chromapi :

<p align="center">
    <audio controls src="/chroma/sounds/cry-bandpass.wav"></audio>
</p>

## En résumé

```mermaid
flowchart TD
    MIX["Mix<br/>Anchwatt + Statitik + Reachy 2"]
    NOTCH["Filtre coupe-bande<br/>(2,5 - 7,5 kHz)"]
    DENOISE["Réduction de bruit<br/>(50 %)"]
    BP["Filtre passe-bande<br/>(300 Hz - 9 kHz)"]
    NORM["Normalisation"]
    CRY(["Cri de Chromapi"])

    MIX -->|"création du timbre"| NOTCH
    NOTCH -->|"retrait du grésillement"| DENOISE
    DENOISE -->|"nettoyage du fond"| BP
    BP -->|"retrait des sons parasites"| NORM
    NORM -->|"mise à niveau du volume"| CRY
```

Toute la chaîne de traitement tient dans un programme Python :

{{< details "Code Python du traitement audio" >}}

```python {title = "audio_processing.py", lineNos=true lineNoStart=1}
import librosa
import noisereduce as nr
import numpy as np
import soundfile as sf
from scipy.signal import butter, filtfilt

INPUT_FILE = "chromapi_raw.wav"
OUTPUT_FILE = "chromapi_scream.wav"

# Band-stop filter
STOP_LOW, STOP_HIGH = 2500, 7500
# Band-pass filter
LOW_CUT, HIGH_CUT = 300, 9000
# Noise reduction
NOISE_PROP_DECREASE = 0.5


def bandstop_filter(x, low, high, sr, order=4):
    nyq = sr / 2
    b, a = butter(order, [low / nyq, high / nyq], btype="bandstop")
    return filtfilt(b, a, x)


def bandpass_filter(x, low, high, sr, order=4):
    nyq = sr / 2
    b, a = butter(order, [low / nyq, high / nyq], btype="band")
    return filtfilt(b, a, x)


signal, sr = librosa.load(INPUT_FILE, sr=None, mono=True)

processed = bandstop_filter(signal, STOP_LOW, STOP_HIGH, sr)
processed = nr.reduce_noise(y=processed, sr=sr, prop_decrease=NOISE_PROP_DECREASE)
processed = bandpass_filter(processed, LOW_CUT, HIGH_CUT, sr)
processed = processed / np.max(np.abs(processed))  # normalisation

sf.write(OUTPUT_FILE, processed, sr)
```

{{< /details >}}

Le fichier obtenu, [`chromapi_scream.wav`](https://github.com/Mowibox/chromapi/blob/main/src/chromapi/assets/audio/chromapi_scream.wav), sert de base à toutes les autres pistes audio de Chromapi. En le découpant, en l'accélérant ou en l'inversant, on obtient de nouvelles émotions qui gardent le même timbre.

**Wouhou !**

🔴🟠🟡🟢🔵🟣

---

## Crédits

* **Rédacteur :** [Ousmane THIONGANE](https://mowibox.github.io/)
* **Relecteur :**
