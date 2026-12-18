---
title: "The origins of Chromapi's cry"
slug: "cry-origin"
description: "How Chromapi's cry was built from three sounds, then cleaned up step by step: band-stop filter, noise reduction, band-pass filter."
summary: "Here, I explain how Chromapi's cry was built: where it comes from and how I went from a raw sound to the final cry."
date: 2026-12-13
lastmod: 2026-12-13
draft: false
toc: true
categories: []
tags: ["chromapi", "audio", "sound", "signal processing", "filtering"]
contributors: ["Ousmane THIONGANE"]
pinned: false
homepage: false
seo:
  title: ""
  description: "How Chromapi's cry was built from three sounds, then cleaned up step by step: band-stop filter, noise reduction, band-pass filter."
  canonical: ""
  noindex: false
  robots: "index, follow"
---

When Chromapi wakes up, it lets out a little cry. This cry is a mix of three sounds, which I then reworked through several audio processing steps. This design note walks through how it was made, along with the inspirations that led to the final result.

## A mix of three sounds

### Tynamo

First of all, you should know that I really enjoy the Pokémon games, especially Black and White (and Black and White 2). During my play sessions, I came across Tynamo's cry:

<p align="center">
    {{< img src="images/cry-anchwatt.png" alt="Tynamo sprite" sizes="(max-width: 250px) 100vw, 250px" >}}
    </br>
    <audio controls src="/chroma/sounds/cry-anchwatt.ogg"></audio>
    </br>
    <em style="font-size: 0.95em;">Tynamo © Nintendo / Creatures Inc. / GAME FREAK inc. Image: <a href="https://www.pokepedia.fr/Anchwatt">Poképédia</a>.</em>
</p>

And I was completely hooked! I also told myself that whenever I built a more advanced version of Chromapi with audio, its cry would sound like Tynamo's. That is why Tynamo's cry is the base of Chromapi's.

### Joltik

And since I was starting from a Pokémon sound anyway, I might as well mix several. So I first wanted to use Galvantula's cry:

<p align="center">
    {{< img src="images/cry-mygavolt.png" alt="Galvantula sprite" sizes="(max-width: 250px) 100vw, 250px" >}}
    </br>
    <audio controls src="/chroma/sounds/cry-mygavolt.ogg"></audio>
    </br>
    <em style="font-size: 0.95em;">Galvantula © Nintendo / Creatures Inc. / GAME FREAK inc. Image: <a href="https://www.pokepedia.fr/Mygavolt">Poképédia</a>.</em>
</p>

Besides being one of my favorite Pokémon, it fits Chromapi's theme perfectly: a spider robot powered by electricity. But its cry didn't really match Tynamo's, so I found an alternative:

<p align="center">
    {{< img src="images/cry-statitik.png" alt="Joltik sprite" sizes="(max-width: 250px) 100vw, 250px" >}}
    </br>
    <audio controls src="/chroma/sounds/cry-statitik.ogg"></audio>
    </br>
    <em style="font-size: 0.95em;">Joltik © Nintendo / Creatures Inc. / GAME FREAK inc. Image: <a href="https://www.pokepedia.fr/Statitik">Poképédia</a>.</em>
</p>

Joltik is Galvantula's pre-evolution (and I like this Pokémon too), so the choice came naturally.

### Reachy 2

Finally, I wanted to give a nod to the humanoid robot I worked on during my final-year project: Reachy 2 (my absolute favorite!).

<p align="center">
    {{< img src="images/cry-reachy2.png" alt="Reachy 2 robot" width=300 sizes="300px" class="img-300" >}}
    </br>
    <audio controls src="/chroma/sounds/cry-reachy2-yes.wav"></audio>
    </br>
    <em style="font-size: 0.95em;">Reachy 2 © <a href="https://pollen-robotics.com/reachy-2/">Pollen Robotics</a>.</em>
</p>

The sound above is one of the many sounds available in Reachy 2's emotion database (`yes1.wav`). There were plenty of sounds to express each of its moods, and I picked this one because it has quite a lot in common with Tynamo's cry. I also contributed to this repository ([reachy2_emotions](https://github.com/pollen-robotics/reachy2_emotions)) by adding an emotion myself.

Layering these three sounds gives this raw sound, which was my starting point:

<p align="center">
    <audio controls src="/chroma/sounds/cry-raw.wav"></audio>
</p>

## Audio processing

### Spectrogram

Once the three sounds were aligned, I ran a few experiments on the audio signal to get a more authentic result.

To do this, I plotted what is called a spectrogram. It is a way to visualize a sound by showing its frequencies over time. For example, here are the spectrograms of the three sounds behind Chromapi's cry, side by side:

<p align="center">
    {{< img src="images/cry-sources-spectrograms-en.png" alt="Spectrograms of the three source sounds" sizes="(max-width: 1200px) 100vw, 1200px" >}}
    </br>
    <em style="font-size: 0.95em;">Spectrograms of Tynamo's and Joltik's cries, and of Reachy 2's "yes".</em>
</p>

* The brighter the color, the stronger the signal at that frequency and at that exact moment.
* Notice the lines in Tynamo's and Reachy 2's sounds. Their shape follows the melody of the sound: the note rises, then falls. That is the "Wouhou!" you hear.
* Joltik's sound is more diffuse, since it doesn't really hold a specific note: it is more of a crackle.

Layering the three sounds, shifted slightly in time so that they all start together, gives the following spectrogram:

<p align="center">
    {{< img src="images/cry-raw-en.png" alt="Raw cry spectrogram" sizes="(max-width: 800px) 100vw, 800px" >}}
    </br>
    <em style="font-size: 0.95em;">Spectrogram of the raw sound.</em>
</p>

It contains elements from each audio track. The main sound starts around 1000 Hz (with a strong harmonic around 2000 Hz), then drops within half a second. This is the sound I then applied several filters to, in order to remove the parts I didn't need.

### Band-stop filtering

First, I applied a band-stop filter (a 4th-order Butterworth, for those who know). The idea behind this filter is simple: it removes every frequency within a given band and lets the rest through.

Here, I removed the band between 2500 and 7500 Hz, because that is probably where the crackles of Tynamo's cry (like a marble dropping on a table) that I wanted to get rid of are. On its spectrogram, they show up as vertical lines:

<p align="center">
    {{< img src="images/cry-anchwatt-band-en.png" alt="Tynamo cry spectrogram with the 2500-7500 Hz band boxed" sizes="(max-width: 800px) 100vw, 800px" >}}
    </br>
    <em style="font-size: 0.95em;">Spectrogram of Tynamo's cry, with the 2500-7500 Hz band boxed.</em>
</p>

<p align="center">
    {{< img src="images/cry-notch-en.png" alt="Spectrum before and after band-stop filter" sizes="(max-width: 800px) 100vw, 800px" >}}
    </br>
    <em style="font-size: 0.95em;">Audio spectrum and spectrogram after applying the band-stop filter.</em>
</p>

On the left, the audio spectrum shows which frequencies are present across the whole sound and at what amplitude, before (purple) and after (orange) the filter.

On the spectrum, the orange curve dips in the band removed by the filter, and on the spectrogram there is now a clear horizontal gap. In Chromapi's cry, the crackle is gone:

<p align="center">
    <audio controls src="/chroma/sounds/cry-notch.wav"></audio>
</p>

### Noise reduction

The Python library [`noisereduce`](https://github.com/timsainb/noisereduce) estimates the background noise so it can be removed from the audio track. Here, I removed half of it (50 %).

<p align="center">
    {{< img src="images/cry-denoise-en.png" alt="Spectrum before and after noise reduction" sizes="(max-width: 800px) 100vw, 800px" >}}
    </br>
    <em style="font-size: 0.95em;">Audio spectrum and spectrogram after noise reduction.</em>
</p>
<p align="center">
    <audio controls src="/chroma/sounds/cry-denoise.wav"></audio>
</p>

The difference before and after noise reduction is not very noticeable, since the original sounds were not very noisy to begin with.

### Band-pass filtering and normalization

Finally, I applied a band-pass filter to the signal. This filter does the opposite of the band-stop filter: it lets through every frequency within a given band and removes the rest.

I chose to keep the frequencies between 300 and 9000 Hz, because that is where most of the energy of the three original sounds is concentrated.

<p align="center">
    {{< img src="images/cry-sources-bandpass-en.png" alt="Spectrograms of the three source sounds with the 300-9000 Hz band boxed" sizes="(max-width: 1200px) 100vw, 1200px" >}}
    </br>
    <em style="font-size: 0.95em;">Spectrograms of the three original sounds, with the kept 300-9000 Hz band boxed.</em>
</p>

I also normalized the sound, which means scaling it so that its peak reaches the maximum amplitude.

<p align="center">
    {{< img src="images/cry-bandpass-en.png" alt="Spectrum before and after band-pass filter" sizes="(max-width: 800px) 100vw, 800px" >}}
    </br>
    <em style="font-size: 0.95em;">Audio spectrum and spectrogram after the band-pass filter and normalization.</em>
</p>

Everything above 9 kHz collapses on the spectrum on the left, and the spectrogram is much cleaner. This gives Chromapi's official cry:

<p align="center">
    <audio controls src="/chroma/sounds/cry-bandpass.wav"></audio>
</p>

## Summary

```mermaid
flowchart TD
    MIX["Mix<br/>Tynamo + Joltik + Reachy 2"]
    NOTCH["Band-stop filter<br/>(2.5 - 7.5 kHz)"]
    DENOISE["Noise reduction<br/>(50 %)"]
    BP["Band-pass filter<br/>(300 Hz - 9 kHz)"]
    NORM["Normalization"]
    CRY(["Chromapi's cry"])

    MIX -->|"timbre creation"| NOTCH
    NOTCH -->|"crackle removal"| DENOISE
    DENOISE -->|"background cleanup"| BP
    BP -->|"unwanted sound removal"| NORM
    NORM -->|"volume leveling"| CRY
```

The whole processing chain fits in a single Python program:

{{< details "Python code for the audio processing" >}}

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
processed = processed / np.max(np.abs(processed))  # normalization

sf.write(OUTPUT_FILE, processed, sr)
```

{{< /details >}}

The resulting file, [`chromapi_scream.wav`](https://github.com/Mowibox/chromapi/blob/main/src/chromapi/assets/audio/chromapi_scream.wav), is the base of every other Chromapi audio track. By cutting it, speeding it up or reversing it, I get new emotions that keep the same timbre.

**Wouhou!**

🔴🟠🟡🟢🔵🟣

---

## Credits

* **Writer:** [Ousmane THIONGANE](https://mowibox.github.io/)
* **Reviewer:**
