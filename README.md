<p align="center"><img src="docs/banner.png" alt="NORA: Narrow OFDM Radio Autoencoder. Neural digital voice for HF radio, an experiment in 1.4 kHz."></p>

<p align="center"><img alt="Experimental" src="https://img.shields.io/badge/status-experimental-d3261d?style=flat-square&labelColor=14130f"> <img alt="MIT license" src="https://img.shields.io/badge/license-MIT-cdc9be?style=flat-square&labelColor=14130f"> <img alt="Plain C99" src="https://img.shields.io/badge/plain-C99-1c4a9c?style=flat-square&labelColor=14130f"> <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-none-f2c61b?style=flat-square&labelColor=14130f"></p>

<p align="center"><b><a href="#listen">Listen</a></b> &nbsp;·&nbsp; <b><a href="docs/using_nora.md">Use it in your program</a></b> &nbsp;·&nbsp; <b><a href="docs/waveform.md">The signal</a></b> &nbsp;·&nbsp; <b><a href="docs/results.md">Results</a></b> &nbsp;·&nbsp; <b><a href="https://github.com/ibelinp/mondrian-vocoder">Mondrian, the flagship</a></b></p>

<p align="center"><b>N</b>arrow <b>O</b>FDM <b>R</b>adio <b>A</b>utoencoder</p>

<p align="center">by Pieter Ibelings (N4IP)</p>

> [!WARNING]
> **NORA is not Mondrian, and the two cannot talk to each other.** NORA is a different,
> narrower signal. A Mondrian or Mondrian Lite station hears nothing from a NORA station, and
> the other way round. Both ends must run NORA.

> [!IMPORTANT]
> **Mondrian sounds better.** If you have room for its 2.4 kHz signal, use
> [Mondrian](https://github.com/ibelinp/mondrian-vocoder). NORA scored lower in every condition
> measured here, on strong and weak signals. It is an experiment to find out where a narrower
> signal might help.

## What it is

NORA is a narrow experiment based on [Mondrian](https://github.com/ibelinp/mondrian-vocoder).
Your voice goes through an ordinary SSB transmitter as a signal about 1.4 kHz wide, and
comes back as 16 kHz speech. It works like Mondrian, with 29 carriers instead of 47 and networks
the size of Mondrian Lite's.

| | NORA | Mondrian | Mondrian Lite |
|---|---|---|---|
| Works on the air with | **only NORA** | Mondrian and Lite | Mondrian and Lite |
| Carriers | 29 | 47 | 47 |
| Audio range | 800 to 2200 Hz | 350 to 2650 Hz | 350 to 2650 Hz |
| Width, 99% of the power | 1.42 kHz | 2.29 kHz | the same signal |
| Width at -26 dB | 1.67 kHz | 2.56 kHz | the same signal |
| Values sent per 30 ms of speech | 52 | 88 | 88 |
| Weights file | 3.1 MB | 15 MB | 3.2 MB |
| Wideband PESQ, clean | **1.98** | **2.36** | **2.21** |
| Status | experiment | v1.0 | v1.0 |

![Transmit spectrum of both signals](docs/spectrum.png)

## Why try it

- **It takes less room**: about 60% of Mondrian's width, for crowded bands and narrow filters.
- **Each carrier is stronger.** The same transmitter power is shared by fewer carriers, which
  gives each one 2.1 dB more.

The price is fewer values to describe the voice with, and fewer carriers to fall back on when
fading takes some out. In the simulations the price is larger than the gain: Mondrian keeps the better score
even at -4 dB, though the gap shrinks from 0.38 on a clean channel to 0.10 there.

**I have used NORA on the air and it works very well.** Tried so far on 17, 15 and 10 m, over a very weak but
stable channel. There are no on-air measurements yet: every number on this page is from a simulated HF channel, and there has been no formal listening test. Reports are welcome.

## How good is it?

![Speech quality against signal strength](docs/quality.png)

Mean of 24 clips; higher is better. All three have the same average power.

- **Against Mondrian**: lower everywhere.
- **Against FreeDV RADE V2**: a tie in PESQ, within 0.06 in every condition in the figure. RADE V2 deserves
  credit for that: it needs only 820 Hz, a little over half the width of this signal. PESQ says little about the character of a voice.
  **To my ear, NORA sounds better than RADE V2: more natural, with less stringiness.** That is my own
  listening, not a formal test.

![Speech lost on weak signals](docs/dropouts.png)

How much speech drops out during 50-second overs. NORA holds on longer than RADE V2 at -8 dB
in noise and at -6 dB in moderate fading; elsewhere in the figure they are close. Mondrian is not in
this figure because its published receiver is older and does not have the weak-signal changes made here.

All the numbers, and what they do not say, are in [docs/results.md](docs/results.md).

## Listen

Simulated HF, the same talker and the same channel for both. GitHub offers the files for download.

| | Original | NORA | Mondrian |
|---|---|---|---|
| Low-voiced man, 0 dB | [WAV](docs/audio/low_voiced_man_original.wav) | [WAV](docs/audio/low_voiced_man_0dB_nora.wav) | [WAV](docs/audio/low_voiced_man_0dB_mondrian.wav) |
| Low-voiced man, 5 dB, fading | | [WAV](docs/audio/low_voiced_man_5dB_fading_nora.wav) | [WAV](docs/audio/low_voiced_man_5dB_fading_mondrian.wav) |
| Japanese woman, 0 dB | [WAV](docs/audio/japanese_woman_original.wav) | [WAV](docs/audio/japanese_woman_0dB_nora.wav) | [WAV](docs/audio/japanese_woman_0dB_mondrian.wav) |
| Japanese woman, 5 dB, fading | | [WAV](docs/audio/japanese_woman_5dB_fading_nora.wav) | [WAV](docs/audio/japanese_woman_5dB_fading_mondrian.wav) |

## Try it

```sh
make -C c
make -C c check
c/nora tx weights/nora.bin example/speech.wav onair.wav W1AW FN31
c/nora rx weights/nora.bin onair.wav out.wav
```

`onair.wav` is what goes into the radio. Speech files are 16 kHz and radio files 8 kHz, 16-bit mono.

## Use it in your program

Three source files and one weights file, nothing else:

```c
#include "nora.h"

nora_t *m = nora_open("weights/nora.bin");

/* transmit: 16 kHz speech in, 8 kHz audio for the radio out */
nora_tx_reset(m);
nora_tx_set_id(m, "W1AW", "FN31");
n = nora_tx(m, speech, count, modem);
n = nora_tx_end(m, modem);                      /* when you stop talking */

/* receive: 8 kHz audio from the radio in, 16 kHz speech out */
n = nora_rx(m, modem, count, speech);           /* 0 while there is no signal */
nora_rx_status(m, &status);                     /* lock, SNR, tuning, callsign */
```

Compile `c/nora.c` with `-O3 -ffast-math` and link the maths library. Its functions have their own
names, so one program can hold both NORA and Mondrian. Buffers, threads and radio settings are in [docs/using_nora.md](docs/using_nora.md).

**Please show it as "NORA" in your program**, not as a kind of Mondrian, so that nobody waits for an
answer from a station that cannot hear them.

| One core of an Apple M5 Max | |
|---|---|
| Transmit | 3.7 ms per second of speech |
| Receive | 12 ms per second |
| Memory | 21 MB |
| Delay, mouth to ear | 319 ms, plus sound card and radio |

It has not been timed on a small processor.

## How it works

```mermaid
flowchart LR
    A([Your voice]) --> B[Encoder<br>0.4 M weights] --> C[OFDM<br>29 carriers] --> D{{SSB radio<br>and the ionosphere}} --> E[Receiver<br>sync, equalizer] --> F[Decoder<br>2.5 M weights] --> G([Your voice again])
    style A fill:#f2c61b,stroke:#14130f,color:#14130f
    style G fill:#f2c61b,stroke:#14130f,color:#14130f
    style B fill:#1c4a9c,stroke:#14130f,color:#ffffff
    style F fill:#1c4a9c,stroke:#14130f,color:#ffffff
    style C fill:#f3efe4,stroke:#14130f,color:#14130f
    style E fill:#f3efe4,stroke:#14130f,color:#14130f
    style D fill:#d3261d,stroke:#14130f,color:#ffffff
```

There is no bitstream and no conventional speech codec. The encoder turns every 30 ms of speech into 26
complex numbers, which go straight onto the carriers as amplitude and phase. The decoder turns what
is received back into speech, and is told how good each carrier is. Both were trained together through a
simulated HF channel. The [Mondrian repository](https://github.com/ibelinp/mondrian-vocoder) explains the ideas in more detail.

![Frame structure](docs/frame.png)

| | |
|---|---|
| Carriers | 29, spaced 50 Hz, 800 to 2200 Hz |
| Symbol | 20 ms + 4 ms cyclic prefix |
| Frame | 1 pilot symbol + 4 data symbols = 120 ms |
| Voice | 26 carriers per data symbol, for 30 ms of speech |
| Slow data | 3 carriers per data symbol, 25 bit/s: callsign and grid every 4.8 s |
| Peak-to-average power | 3.1 dB |
| Tuning | finds a signal up to 150 Hz off tune |
| Lock | 0.2 s on a good signal, about 0.7 s at -6 dB |

The full specification is in [docs/waveform.md](docs/waveform.md).

## It may change

This is an experiment. The signal and the weights may change without staying compatible, or the
idea may be dropped. If you build on it, note which weights file you used:

```
bb8011b88d141eff438d658d1449bb492ee36a0eb068b167cccff1e56512c124  weights/nora.bin, 24 December 2026
```

<details>
<summary><b>What is in this repository</b></summary>

| Path | What |
|---|---|
| `c/` | the library (`nora.h`, `nora.c`, `rx.inc`), a command-line tool, tests, a simulated HF channel |
| `weights/nora.bin` | the trained networks, 8-bit |
| `example/` | a speech file to try |
| `docs/` | how to use the library, the signal, the results, listening samples |

The code that trained the networks is not included.

</details>

## Credits

NORA is built on [Mondrian](https://github.com/ibelinp/mondrian-vocoder), whose README lists
all the sources. It was written by Pieter Ibelings (N4IP) with Claude.

Sending speech as learned continuous values, with no bitstream, was brought to HF voice by
David Rowe (VK5DGR) and Jean-Marc Valin with the Radio Autoencoder
([arXiv:2505.06671](https://arxiv.org/abs/2505.06671)), on the air in FreeDV since 2024.

The networks use ConvNeXt blocks (Z. Liu et al., 2022), an inverse-STFT output after Vocos (H. Siuzdak, 2023),
harmonics plus noise as in DDSP (J. Engel et al., 2020), and were trained with HiFi-GAN style
discriminators (J. Kong et al., 2020). The callsign packing is the 28-bit scheme of FT8 (J. Taylor,
S. Franke and W. Somerville). The training speech is LibriSpeech, the CSTR VCTK Corpus 0.92 and FLEURS, all CC BY 4.0.

## License

The code and the weights are MIT, see [LICENSE](LICENSE). The voice recordings in `example`,
`c/testdata` and `docs/audio` are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); who made
them and what was changed is in [example](example/README.md) and [docs/audio](docs/audio/README.md).
