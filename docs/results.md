# Results of NORA V1

NORA here means V1. Newer measurements of V1, V2, Mondrian and RADE V2 together are in [the results of V2](../v2/docs/results.md).

Everything measured here comes from a channel simulator, and none of it replaces listening or
testing on the air. SNR is in 3 kHz, every signal has the same average power, and each is received 20 Hz off tune.
"Moderate" is two paths 2 ms apart fading at 1 Hz, "poor" two paths 4 ms apart fading at 2 Hz.

## Speech quality

![Speech quality against signal strength](quality.png)

Wideband PESQ against the original recording, mean of 24 clips, higher is better. Sixteen clips are from
speakers and languages kept out of training; the other eight are clips used for comparisons during development.

| Channel | **NORA** | Mondrian | Mondrian Lite | RADE V2 | NORA minus Mondrian | NORA minus RADE V2 |
|---|---|---|---|---|---|---|
| Clean | **1.98** | 2.36 | 2.21 | 2.05 | -0.38 ± 0.07 | -0.06 ± 0.12 |
| 10 dB | **1.96** | 2.29 | 2.12 | 1.97 | -0.33 ± 0.06 | -0.02 ± 0.13 |
| 5 dB | **1.87** | 2.11 | 2.01 | 1.88 | -0.25 ± 0.07 | -0.02 ± 0.13 |
| 2 dB | **1.79** | 1.98 | 1.90 | 1.74 | -0.19 ± 0.06 | +0.05 ± 0.12 |
| 0 dB | **1.68** | 1.87 | 1.79 | 1.63 | -0.18 ± 0.04 | +0.05 ± 0.10 |
| -2 dB | **1.56** | 1.71 | 1.66 | 1.51 | -0.15 ± 0.07 | +0.06 ± 0.09 |
| -4 dB | **1.42** | 1.52 | 1.47 | 1.39 | -0.10 ± 0.04 | +0.02 ± 0.08 |
| 10 dB moderate | **1.84** | 2.08 | 1.96 | 1.83 | -0.24 ± 0.10 | +0.01 ± 0.11 |
| 5 dB moderate | **1.68** | 1.93 | 1.86 | 1.70 | -0.25 ± 0.09 | -0.02 ± 0.09 |
| 2 dB moderate | **1.57** | 1.74 | 1.69 | 1.54 | -0.16 ± 0.08 | +0.04 ± 0.14 |
| 0 dB moderate | **1.48** | 1.58 | 1.53 | 1.46 | -0.10 ± 0.08 | +0.02 ± 0.12 |
| 10 dB poor | **1.60** | 1.83 | 1.75 | 1.09 | -0.23 ± 0.14 | +0.51 ± 0.13 |

± is twice the standard error over the clips.

- **Mondrian is better in every row**, and so is Mondrian Lite. The gap is largest on good signals and smallest on weak ones.
- **NORA and RADE V2 tie**, except in poor fading at 10 dB, where RADE V2 loses the signal in this
  simulation. RADE V2 needs only 820 Hz.

## Speech lost on weak signals

![Speech lost on weak signals](dropouts.png)

Twelve overs of 50 seconds. Lost means more than 15 dB too quiet, or missing. Lower is better.

| Channel | **NORA** | RADE V2 | Difference |
|---|---|---|---|
| 0 dB | **0.4%** | 0.8% | -0.4 ± 0.4 |
| -2 dB | **0.5%** | 1.1% | -0.6 ± 0.4 |
| -4 dB | **0.7%** | 1.4% | -0.7 ± 0.6 |
| -6 dB | **1.5%** | 2.8% | -1.3 ± 1.1 |
| -8 dB | **5.0%** | 32.7% | -27.7 ± 6.9 |
| 5 dB moderate | **0.6%** | 0.8% | -0.1 ± 0.3 |
| 2 dB moderate | **1.2%** | 1.3% | -0.1 ± 0.6 |
| 0 dB moderate | **1.5%** | 1.9% | -0.4 ± 0.6 |
| -3 dB moderate | **3.4%** | 4.1% | -0.8 ± 1.3 |
| -6 dB moderate | **10.2%** | 15.0% | -4.8 ± 2.4 |
| -8 dB moderate | **26.9%** | 30.3% | -3.4 ± 3.7 |

The method undercounts long gaps, for both alike: in a test with 20% of the speech cut out it found 13%.

Mondrian is left out on purpose. Its published receiver is older and does not have the changes for weak signals
made here, so the table would compare two receivers and not the two signals.

## Finding the signal

| Channel | Time to lock, median | Slowest 10% | On the right frequency 3 s later |
|---|---|---|---|
| 10 dB | 0.19 s | 0.19 s | 100% |
| -6 dB | 0.65 s | 0.84 s | 100% |
| 5 dB moderate | 0.19 s | 0.43 s | 97% |
| -3 dB moderate | 0.67 s | 1.63 s | 100% |
| -6 dB moderate | 1.03 s | 2.93 s | 75% |
| 10 dB poor | 0.19 s | 0.41 s | 100% |

40 tries each, `c/lock_test`. It locked every time, and never on noise. It finds signals up to 150 Hz off tune; at 200 Hz it does not.

## What comes out when there is no NORA signal

| Input | Sound that comes out |
|---|---|
| Noise | none |
| Mondrian's signal, steady or fading | none, in 240 overs of 50 s |
| An SSB voice | about 1.5 seconds a minute |
| A strong signal cut off without its end marker | goes on for about 1.6 s |
| A -3 dB signal cut off without its end marker | goes on for about 2.3 s |

A transmission that ends normally sends an end marker, which mutes the receiver at once.

## Speed, memory, delay

The C library from the command line on one core of an Apple M5 Max, 50 s of speech or more:

| | |
|---|---|
| Transmit | 3.7 ms per second of speech |
| Receive | 12 ms per second |
| Memory | 21 MB |
| Codec and modem, mouth to ear | 319 ms |

## What these numbers do not say

- Real ionospheres, radios, interference and operators are not in the simulator. It has been used on the air, but nothing was measured there.
- There has been no formal listening test, and PESQ was not made for neural voices.
- Interference from neighboring signals was not simulated, although a crowded band is one of the
  reasons to try a narrower signal.
