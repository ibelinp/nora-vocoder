# Results

Everything measured here comes from a channel simulator, and none of it replaces listening or
testing on the air. SNR is in 3 kHz and every signal has the same average power.
"Fading" is two paths 2 ms apart fading at 1 Hz, "fast fading" the same at 2 Hz. "Fast, 4 ms" is 2 Hz with paths 4 ms apart.

That last one is hard on RADE V2 at any signal strength, and the reason is the echo and not the speed of the fading: its receiver
(FreeDV's C version, unchanged) starts each symbol 2 ms into a guard interval of 4 ms, and its signal has no pilots to measure the channel with.

## Speech quality

![Speech quality against signal strength](quality.png)

Wideband PESQ against the original recording, mean of 24 clips, higher is better. Sixteen clips are from
speakers and languages kept out of training; the other eight are clips used for comparisons during development. The first 1.5 s, in which the receivers lock, and the
last 0.5 s are not counted.

| Channel | Mondrian | NORA V1 | **NORA V2** | RADE V2 | V2 minus RADE V2 |
|---|---|---|---|---|---|
| 20 dB | 2.28 | 1.93 | **1.98** | 2.09 | -0.11 ± 0.12 |
| 10 dB | 2.19 | 1.95 | **1.95** | 2.06 | -0.10 ± 0.13 |
| 5 dB | 2.13 | 1.85 | **1.92** | 1.93 | -0.01 ± 0.13 |
| 0 dB | 1.86 | 1.67 | **1.79** | 1.74 | +0.06 ± 0.11 |
| -2 dB | 1.71 | 1.56 | **1.66** | 1.62 | +0.04 ± 0.10 |
| -4 dB | 1.55 | 1.42 | **1.54** | 1.47 | +0.07 ± 0.09 |
| -6 dB | 1.29 | 1.26 | **1.41** | 1.31 | +0.10 ± 0.07 |
| -8 dB | 1.17 | 1.16 | **1.24** | 1.33 | -0.09 ± 0.29 |
| 20 dB fading | 2.18 | 1.90 | **1.93** | 1.93 | -0.01 ± 0.13 |
| 10 dB fading | 2.05 | 1.81 | **1.86** | 1.85 | 0.00 ± 0.12 |
| 6 dB fading | 1.95 | 1.71 | **1.70** | 1.78 | -0.08 ± 0.12 |
| 3 dB fading | 1.79 | 1.56 | **1.64** | 1.64 | 0.00 ± 0.10 |
| 0 dB fading | 1.53 | 1.41 | **1.49** | 1.48 | +0.01 ± 0.11 |
| -2 dB fading | 1.37 | 1.30 | **1.39** | 1.36 | +0.02 ± 0.08 |
| -4 dB fading | 1.20 | 1.21 | **1.27** | 1.27 | +0.01 ± 0.06 |
| 20 dB fast fading | 2.14 | 1.84 | **1.90** | 1.86 | +0.04 ± 0.14 |
| 10 dB fast fading | 2.02 | 1.72 | **1.79** | 1.80 | -0.01 ± 0.10 |
| 6 dB fast fading | 1.92 | 1.63 | **1.68** | 1.67 | +0.01 ± 0.10 |
| 3 dB fast fading | 1.74 | 1.51 | **1.59** | 1.58 | +0.01 ± 0.07 |
| 0 dB fast fading | 1.53 | 1.37 | **1.41** | 1.43 | -0.02 ± 0.06 |
| -2 dB fast fading | 1.41 | 1.29 | **1.33** | 1.34 | -0.01 ± 0.06 |
| -4 dB fast fading | 1.24 | 1.23 | **1.24** | 1.26 | -0.02 ± 0.06 |
| 20 dB fast, 4 ms | 2.09 | 1.79 | **1.76** | 1.10 | +0.66 ± 0.11 |
| 10 dB fast, 4 ms | 1.95 | 1.73 | **1.73** | 1.11 | +0.62 ± 0.09 |
| 6 dB fast, 4 ms | 1.85 | 1.64 | **1.71** | 1.10 | +0.61 ± 0.15 |
| 3 dB fast, 4 ms | 1.71 | 1.53 | **1.52** | 1.09 | +0.43 ± 0.08 |
| 0 dB fast, 4 ms | 1.43 | 1.38 | **1.41** | 1.09 | +0.33 ± 0.07 |
| -2 dB fast, 4 ms | 1.32 | 1.29 | **1.30** | 1.10 | +0.20 ± 0.09 |
| -4 dB fast, 4 ms | 1.19 | 1.18 | **1.21** | 1.11 | +0.09 ± 0.10 |

± is twice the standard error over the clips. Mondrian is the published version, with its published receiver.

## Words understood

![Words understood](words.png)

Share of words that a speech recognizer (Whisper small.en) gets wrong, against what it writes down from the original recording. 24 English
sentences, 786 words, from speakers kept out of training, and not used in choosing between versions of the network. Other speech goes first, so the time to lock is not counted. Lower is better.

| Channel | Mondrian | NORA V1 | **NORA V2** | RADE V2 | V2 minus RADE V2 |
|---|---|---|---|---|---|
| 0 dB | 3% | 5% | **2%** | 7% | -5 ± 4 |
| -4 dB | 17% | 15% | **5%** | 15% | -10 ± 5 |
| -6 dB | 56% | 36% | **14%** | 35% | -21 ± 8 |
| -8 dB | 95% | 83% | **38%** | 93% | -54 ± 7 |
| 3 dB fading | 7% | 6% | **6%** | 8% | -2 ± 3 |
| 0 dB fading | 21% | 13% | **16%** | 14% | +3 ± 6 |
| -3 dB fading | 47% | 32% | **29%** | 35% | -7 ± 8 |
| 10 dB fast fading | 1% | 2% | **2%** | 4% | -2 ± 2 |
| 6 dB fast fading | 2% | 4% | **3%** | 5% | -3 ± 2 |
| 3 dB fast fading | 5% | 5% | **8%** | 9% | -1 ± 5 |
| 0 dB fast fading | 14% | 12% | **13%** | 17% | -4 ± 5 |
| -3 dB fast fading | 41% | 33% | **32%** | 41% | -9 ± 10 |
| 10 dB fast, 4 ms | 2% | 3% | **4%** | 76% | -71 ± 9 |
| 6 dB fast, 4 ms | 3% | 2% | **7%** | 82% | -75 ± 8 |
| 3 dB fast, 4 ms | 6% | 8% | **8%** | 91% | -83 ± 7 |
| 0 dB fast, 4 ms | 19% | 20% | **15%** | 96% | -81 ± 6 |
| -3 dB fast, 4 ms | 56% | 45% | **40%** | 99% | -59 ± 10 |

A recognizer is not a listener, and it guesses missing words from the context as people do.

## Blind listening

**The version published here against RADE V2.** One listener, the author, compared the two over eight simulated signals, from 20 dB down to -6 dB in noise and from 10 dB down to -3 dB
in 1 Hz fading, without knowing which was which. Both receivers were already locked when each clip started, and "can't tell" was a choice.

| | NORA V2 | RADE V2 | Can't tell |
|---|---|---|---|
| More natural | **8** | 0 | 0 |
| Easier to understand | **8** | 0 | 0 |

**Earlier tests.** The author picked the best and the worst of three voices without knowing which was which: NORA V2, NORA V1 and FreeDV RADE V2,
each through its own receiver over the same simulated channel, from 20 dB down to -6 dB, with and without fading. These versions of V2 were from
earlier in its training than the one published here.

| | Signals | NORA V2 best / worst | NORA V1 best / worst | RADE V2 best / worst |
|---|---|---|---|---|
| Training step 50,000 | 6 | 4 / 0 | 2 / 0 | 0 / 6 |
| Training step 80,000 | 8 | 2 / 0 | 6 / 0 | 0 / 8 |

The two NORAs were close, and some signals were hard to tell apart.
In one signal of the second test NORA V1 had locked 50 Hz off, and all three were given other noise there before the test.
The version published here was then compared with NORA V1 and with an earlier version of itself (a blend of two training steps), without RADE V2:

| Signals | NORA V2 best / worst | NORA V1 best / worst | Earlier version best / worst | Worst: can't tell |
|---|---|---|---|---|
| 8 | 2 / 1 | 5 / 3 | 1 / 3 | 1 |

NORA V1, 1.42 kHz wide, was picked as best most often, but also as worst as often as any. The listener found some of the signals very hard to tell apart.
Eight signals are too few to separate voices this close. In all these tests the one listener made NORA and knows how these voices sound, so none of them is a formal test.

## Speech lost on weak signals

![Speech lost on weak signals](dropouts.png)

Twelve overs of 50 seconds, 20 Hz off tune. Lost means more than 15 dB too quiet, or missing. Lower is better.

| Channel | Mondrian | NORA V1 | **NORA V2** | RADE V2 | V2 minus RADE V2 |
|---|---|---|---|---|---|
| 0 dB | 0.4% | 0.4% | **0.1%** | 0.8% | -0.6 ± 0.3 |
| -2 dB | 0.5% | 0.5% | **0.2%** | 1.1% | -0.9 ± 0.4 |
| -4 dB | 0.9% | 0.7% | **0.4%** | 1.4% | -1.0 ± 0.5 |
| -6 dB | 13.5% | 1.5% | **0.6%** | 2.8% | -2.2 ± 1.1 |
| -8 dB | 63.6% | 5.0% | **1.5%** | 32.7% | -31.2 ± 6.5 |
| 5 dB fading | 1.2% | 0.6% | **0.4%** | 0.8% | -0.4 ± 0.4 |
| 2 dB fading | 2.3% | 1.2% | **0.6%** | 1.3% | -0.7 ± 0.7 |
| 0 dB fading | 4.2% | 1.5% | **1.1%** | 1.9% | -0.8 ± 1.3 |
| -3 dB fading | 12.0% | 3.4% | **1.5%** | 4.1% | -2.6 ± 1.9 |
| -6 dB fading | 40.5% | 10.2% | **4.4%** | 15.0% | -10.7 ± 4.1 |
| 10 dB fast fading | 0.8% | 1.2% | **0.1%** | 0.7% | -0.5 ± 0.4 |
| 5 dB fast fading | 1.1% | 0.9% | **0.2%** | 0.9% | -0.6 ± 0.3 |
| 2 dB fast fading | 1.4% | 1.3% | **0.4%** | 1.2% | -0.8 ± 0.3 |
| 0 dB fast fading | 1.9% | 1.4% | **0.7%** | 2.0% | -1.3 ± 0.7 |
| -3 dB fast fading | 8.5% | 3.4% | **1.8%** | 3.9% | -2.1 ± 1.6 |
| 10 dB fast, 4 ms | 0.7% | 1.2% | **0.6%** | 8.5% | -7.9 ± 1.6 |
| 5 dB fast, 4 ms | 1.0% | 1.4% | **0.6%** | 9.2% | -8.6 ± 1.4 |
| 2 dB fast, 4 ms | 1.8% | 2.0% | **0.8%** | 10.3% | -9.5 ± 1.2 |
| 0 dB fast, 4 ms | 2.7% | 2.3% | **1.4%** | 11.8% | -10.4 ± 2.9 |
| -3 dB fast, 4 ms | 10.4% | 5.5% | **2.0%** | 19.9% | -17.9 ± 2.8 |

This counts whether sound comes out, not whether it is understood: V2's decoder fills in where it receives nothing.
The method undercounts long gaps, for all alike: in a test with 20% of the speech cut out it found 13%.

## Finding the signal

| Channel | Time to lock, median | Slowest 10% |
|---|---|---|
| 20 dB | 0.48 s | 0.48 s |
| -2 dB, 30 Hz off tune | 0.48 s | 0.48 s |
| -6 dB | 0.48 s | 0.48 s |
| -8 dB | 0.48 s | 2.28 s |
| 3 dB fading | 0.48 s | 0.96 s |
| -2 dB fading | 0.48 s | 1.92 s |

40 tries each, `c/lock_test`. It locked every time, and never on noise. It finds signals up to 150 Hz off tune.

## Width on the air

![Transmit spectrum](spectrum.png)

| | 99% of the power | 99.9% of the power |
|---|---|---|
| Mondrian | 2.29 kHz | 2.38 kHz |
| NORA V1 | 1.42 kHz | 1.52 kHz |
| **NORA V2** | **0.80 kHz** | **0.87 kHz** |
| RADE V2 | 0.82 kHz | 1.62 kHz |

Mean of six talkers, straight from each transmitter, before the radio. RADE V2 is FreeDV's C library with its transmit filter on, as it comes. That filter passes 300 to 2700 Hz, so the skirts stay.
An overdriven transmitter widens any of these signals.

## Capture range

![How far off tune each receiver still decodes](tuning.png)

| | Decodes when off tune by up to |
|---|---|
| Mondrian | 225 Hz |
| NORA V1 | 150 Hz |
| **NORA V2** | **150 Hz** |
| RADE V2 | 30 Hz |

Measured at 10 dB without fading, four overs of 12 s at each offset, in both directions. At -4 dB, tried in steps of 25 Hz, both NORAs still decoded at every offset up to 150 Hz; V1 lost up to 13% of the speech at the edges, V2 1% at most.
RADE V2 has an indicator that says which way to tune. The limit is in its design: it measures the tuning to within half its carrier spacing, 31 Hz.

## A carrier on top

A steady carrier on top of the signal, as often heard on HF. Speech lost, by the carrier's strength against the signal:

| | none | -5 dB | equal | +5 dB | +10 dB |
|---|---|---|---|---|---|
| NORA V1 | 0.6% | 0.6% | 0.6% | 2.0% | 2.3% |
| **NORA V2** | **0.1%** | **0.1%** | **0.2%** | **0.1%** | **0.2%** |
| RADE V2 | 1.8% | 2.0% | 35% | 45% | 46% |

8 dB SNR, no fading, four overs of 20 s, the carrier at a different place in the band in each and starting after the over does.
Both NORA receivers look for steady lines and subtract them. Without that V1 would lose 62% and V2 24% at +10 dB.
It takes them up to about half a second to be sure of a line, so Morse code on top is removed only in part: with a keyed carrier 3 dB stronger than the signal both lose about 8%.

## What comes out when there is no NORA V2 signal

| Input | Sound that comes out |
|---|---|
| Noise | none |
| RADE V2's signal | about 1.5 seconds a minute |
| An SSB voice | about 2.5 seconds a minute |
| NORA V1's signal | 0 to 0.6 seconds a minute |

The other way round, V1's receiver gave no sound on a V2 signal. Six overs of 50 s at 20, 0 and -6 dB and at 5 dB fading, each way.

## What these numbers do not say

- Real ionospheres, radios, interference and operators are not in the simulator, and nothing was measured in its first test on the air.
- There has been no formal listening test with several listeners, and PESQ was not made for neural voices.
- Interference from neighboring signals was not simulated, although a crowded band is one of the
  reasons to use a narrow signal.
