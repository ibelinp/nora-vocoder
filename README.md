<p align="center"><img src="docs/banner_both.png" alt="NORA: Narrow OFDM Radio Autoencoder. Neural digital voice for HF radio, in 0.8 or 1.4 kHz. By N4IP."></p>

<p align="center"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-cdc9be?style=flat-square&labelColor=14130f"> <img alt="Plain C99" src="https://img.shields.io/badge/plain-C99-1c4a9c?style=flat-square&labelColor=14130f"> <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-none-f2c61b?style=flat-square&labelColor=14130f"></p>

<p align="center"><b><a href="#listen">Listen</a></b> &nbsp;·&nbsp; <b><a href="v2/README.md">NORA V2</a></b> &nbsp;·&nbsp; <b><a href="V1.md">NORA V1</a></b> &nbsp;·&nbsp; <b><a href="v2/docs/results.md">Results</a></b> &nbsp;·&nbsp; <b><a href="https://github.com/ibelinp/mondrian-vocoder">Mondrian</a></b></p>

<p align="center"><b>N</b>arrow <b>O</b>FDM <b>R</b>adio <b>A</b>utoencoder</p>

<p align="center">by Pieter Ibelings (N4IP)</p>

Digital voice for HF through an ordinary SSB radio. There is no bitstream and no conventional speech codec: a neural network turns
the voice straight into the amplitude and phase of 29 carriers, and another one turns what is received back into a voice.

## Use NORA V2

**NORA V2 is the one to use**, on the air and in new programs. The first version, [NORA V1](V1.md), stays here for the stations and programs that have it.

- **Narrower:** 0.80 kHz, a little over half of V1.
- **Better on weak signals:** in simulation at -6 dB, 89% of the words come through, against 64% for V1.
- **Tried on the air:** on 26 December 2026 it carried a contact between Sacramento and Atlanta on 20 m, on a strong signal. The day before, it was first received by a listener in the UK, through a KiwiSDR.

If you have room for 2.3 kHz and a good signal, use [Mondrian](https://github.com/ibelinp/mondrian-vocoder): it sounds better.

| | [**NORA V2**](v2/README.md) | [NORA V1](V1.md) |
|---|---|---|
| Use it for | **everything new** | talking to stations that only have V1 |
| Width, 99% of the power | **0.80 kHz** | 1.42 kHz |
| Audio range | 1100 to 1900 Hz | 800 to 2200 Hz |
| Used on the air | yes, on 20 m | yes, on 20, 17, 15 and 10 m |
| Delay, mouth to ear | 510 ms | 319 ms |
| Transmit / receive, ms per second of speech | 20 / 27 | 3.7 / 12 |
| Weights file | 6.9 MB | 3.1 MB |
| In your program | `v2/c/`, names start with `nora2_` | `c/`, names start with `nora_` |

Both were trained at home on one Apple Mac Studio (M5 Max, 36 GB).

> [!WARNING]
> **V1, V2 and [Mondrian](https://github.com/ibelinp/mondrian-vocoder) cannot talk to each other.** Both ends must run the same one.
> One program can hold V1 and V2 together.

## How they compare

Mondrian is the wide one, 2.3 kHz. [RADE V2](https://github.com/drowe67/radae) is FreeDV's radio autoencoder, 0.82 kHz: the same idea in the same width as NORA V2.
All numbers are from a simulated HF channel, at the same average power.

![Words understood](v2/docs/words.png)

Words a speech recognizer gets right, of 786 in 24 sentences not used in choosing the network:

| | -4 dB | -6 dB | -8 dB | 0 dB fading | -3 dB fading | 0 dB fast fading | -3 dB fast fading |
|---|---|---|---|---|---|---|---|
| Mondrian | 83% | 44% | 5% | 79% | 53% | 86% | 59% |
| NORA V1 | 85% | 64% | 17% | 87% | 68% | 88% | 67% |
| **NORA V2** | **94%** | **89%** | **64%** | **87%** | **77%** | **89%** | **73%** |
| RADE V2 | 85% | 65% | 7% | 86% | 65% | 83% | 59% |

- **In steady noise V2 is clearly ahead** of the other three: at -8 dB it still gets as much through as RADE V2 and V1 do at -6 dB.
- **Under fading V1, V2 and RADE V2 are too close to call at 0 dB and up.** At -3 dB V2 is ahead of RADE V2, and Mondrian falls behind in 1 Hz fading.

![Speech quality against signal strength](v2/docs/quality.png)

Wideband PESQ, mean of 24 clips. Mondrian is best on good signals: if you have the room and the signal, use it. V2 and RADE V2 are level nearly everywhere, V1 is a little lower. PESQ says little about the character of a voice, so please [listen](#listen).

![Speech lost](v2/docs/dropouts.png)

How much speech drops out during 50-second overs. V2 loses the least. When the two paths are 4 ms apart, RADE V2 loses about a tenth of the speech even on good signals, the other three do not. All the numbers, and what they do not say, are in [v2/docs/results.md](v2/docs/results.md).

![How far off tune each receiver still decodes](v2/docs/tuning.png)

How far off tune a signal may be and still be decoded. **NORA locks by itself up to 150 Hz off**, five times as far as RADE V2, also on weak signals.

A steady carrier on top of the signal is found and removed by both receivers: in simulation, one 10 dB stronger than the signal costs V1 about 2% of the speech and V2 under 1%. [The numbers](v2/docs/results.md#a-carrier-on-top).

![Transmit spectrum](v2/docs/spectrum.png)

The signals as they go to the radio, before its own filter. NORA V2 and RADE V2 are equally wide where nearly all the power is, but **NORA V2 falls off steeply at the edges**.
RADE V2 has low skirts, 25 to 30 dB down, from 300 to 2700 Hz. They hold about 0.4% of its power, which a close neighbor may notice on a strong signal.

In a blind test over eight simulated signals the author found NORA V2 more natural and easier to understand than RADE V2 in **all eight**.
That is one listener, who made NORA; [the details](v2/docs/results.md#blind-listening). Judge for yourself:

## Listen

The same talker over the same simulated channel. GitHub offers the files for download.
The originals: [low-voiced man](v2/docs/audio/low_voiced_man_original.wav), [Japanese woman](v2/docs/audio/japanese_woman_original.wav).

| | | 0 dB | -4 dB | 5 dB, fading |
|---|---|---|---|---|
| Low-voiced man | Mondrian | [WAV](v2/docs/audio/low_voiced_man_0dB_mondrian.wav) | [WAV](v2/docs/audio/low_voiced_man_-4dB_mondrian.wav) | [WAV](v2/docs/audio/low_voiced_man_5dB_fading_mondrian.wav) |
|  | NORA V1 | [WAV](v2/docs/audio/low_voiced_man_0dB_nora1.wav) | [WAV](v2/docs/audio/low_voiced_man_-4dB_nora1.wav) | [WAV](v2/docs/audio/low_voiced_man_5dB_fading_nora1.wav) |
|  | **NORA V2** | [WAV](v2/docs/audio/low_voiced_man_0dB_nora2.wav) | [WAV](v2/docs/audio/low_voiced_man_-4dB_nora2.wav) | [WAV](v2/docs/audio/low_voiced_man_5dB_fading_nora2.wav) |
|  | RADE V2 | [WAV](v2/docs/audio/low_voiced_man_0dB_rade.wav) | [WAV](v2/docs/audio/low_voiced_man_-4dB_rade.wav) | [WAV](v2/docs/audio/low_voiced_man_5dB_fading_rade.wav) |
| Japanese woman | Mondrian | [WAV](v2/docs/audio/japanese_woman_0dB_mondrian.wav) | [WAV](v2/docs/audio/japanese_woman_-4dB_mondrian.wav) | [WAV](v2/docs/audio/japanese_woman_5dB_fading_mondrian.wav) |
|  | NORA V1 | [WAV](v2/docs/audio/japanese_woman_0dB_nora1.wav) | [WAV](v2/docs/audio/japanese_woman_-4dB_nora1.wav) | [WAV](v2/docs/audio/japanese_woman_5dB_fading_nora1.wav) |
|  | **NORA V2** | [WAV](v2/docs/audio/japanese_woman_0dB_nora2.wav) | [WAV](v2/docs/audio/japanese_woman_-4dB_nora2.wav) | [WAV](v2/docs/audio/japanese_woman_5dB_fading_nora2.wav) |
|  | RADE V2 | [WAV](v2/docs/audio/japanese_woman_0dB_rade.wav) | [WAV](v2/docs/audio/japanese_woman_-4dB_rade.wav) | [WAV](v2/docs/audio/japanese_woman_5dB_fading_rade.wav) |

## Try it

**In a program already:** [Horizon-FREEDV](https://github.com/hb9tih/Horizon-FREEDV) for Windows, by HB9TIH, has NORA V1, NORA V2 and Mondrian.

```sh
make -C v2/c
v2/c/nora2 tx v2/weights/nora2.bin example/speech.wav onair.wav W1AW FN31
v2/c/nora2 rx v2/weights/nora2.bin onair.wav out.wav
```

`onair.wav` is what goes into the radio. [How to use V2 in your program](v2/docs/using_nora.md). If you add only one NORA, add V2.
For V1 see [its own page](V1.md).
To put your station on the [live map](https://hamdv.rfcake.com), report it as `NORAV1` or `NORAV2`: [how to report](docs/reporting.md).
Please show them as "NORA V1" and "NORA V2", so that nobody waits for an answer from a station that cannot hear them.

For trying a receiver there is a [test recording](https://github.com/ibelinp/nora-vocoder/releases/tag/test-recording-1): two minutes of a simulated band with NORA V1, NORA V2, Mondrian, RADE V2 and SSB
in one 192 kHz IQ file, with fading, drift, static and a carrier.

## Versions

V2 is the current version. V1 and V2 stay as they are: their signals and weights will not change. The programs may get better: V2's
[were last improved on 27 December 2026](v2/docs/results.md#what-changed-on-27-december-2026), and still work with the older ones. Anything new that does not work with them on the air gets a new number.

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
`testdata` and `docs/audio` are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); who made
them and what was changed is in [example](example/README.md), [docs/audio](docs/audio/README.md) and [v2/docs/audio](v2/docs/audio/README.md).

If you use NORA in your program, please mention NORA by Pieter Ibelings (N4IP).
