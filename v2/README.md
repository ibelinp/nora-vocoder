# NORA V2

A signal 0.80 kHz wide for voice over HF. It was first received over the air on 25 December 2026, on 20 m. **Every number here is from a simulated channel.**
It cannot talk to [NORA V1](../V1.md) or to [Mondrian](https://github.com/ibelinp/mondrian-vocoder). How they compare, and samples, are on the [front page](../README.md).

## Try it

```sh
make -C c
make -C c check
c/nora2 tx weights/nora2.bin ../example/speech.wav onair.wav W1AW FN31
c/nora2 rx weights/nora2.bin onair.wav out.wav
```

`onair.wav` is what goes into the radio. Speech files are 16 kHz and radio files 8 kHz, 16-bit mono.

## Use it in your program

Four source files and one weights file, nothing else:

```c
#include "nora2.h"

nora2_t *m = nora2_open("weights/nora2.bin");

/* transmit: 16 kHz speech in, 8 kHz audio for the radio out */
nora2_tx_reset(m);
nora2_tx_set_id(m, "W1AW", "FN31");
n = nora2_tx(m, speech, count, modem);
n = nora2_tx_end(m, modem);                      /* when you stop talking */

/* receive: 8 kHz audio from the radio in, 16 kHz speech out */
n = nora2_rx(m, modem, count, speech);           /* 0 while there is no signal */
nora2_rx_status(m, &status);                     /* lock, SNR, tuning, callsign */
```

Compile `c/nora2.c` with `-O3 -ffast-math` and link the math library. The calls are the same as in V1 with other names, but
`nora2_tx_end` and `nora2_rx` need larger buffers. Those, threads and radio settings are in [docs/using_nora.md](docs/using_nora.md).

| One core of an Apple M5 Max | |
|---|---|
| Transmit | 20 ms per second of speech |
| Receive | 27 ms per second |
| Memory | about 60 MB |
| Opening | 0.2 s |
| Delay, mouth to ear | 510 ms, plus sound card and radio |

It has not been timed on a small processor. The encoder has not been made small yet.

## How it works

```mermaid
flowchart LR
    A([Your voice]) --> B[Encoder<br>4.1 M weights] --> C[OFDM<br>29 carriers] --> D{{SSB radio<br>and the ionosphere}} --> E[Receiver<br>sync, equalizer] --> F[Decoder<br>2.6 M weights] --> G([Your voice again])
    style A fill:#f2c61b,stroke:#14130f,color:#14130f
    style G fill:#f2c61b,stroke:#14130f,color:#14130f
    style B fill:#1c4a9c,stroke:#14130f,color:#ffffff
    style F fill:#1c4a9c,stroke:#14130f,color:#ffffff
    style C fill:#f3efe4,stroke:#14130f,color:#14130f
    style E fill:#f3efe4,stroke:#14130f,color:#14130f
    style D fill:#d3261d,stroke:#14130f,color:#ffffff
```

The encoder turns every 30 ms of speech into 19 complex numbers, which go onto the carriers as they are. The decoder is told how
good each of them is when it arrives, and keeps a memory of what the voice has been like during the over. Both were trained together through a
simulated HF channel.

![Frame structure](docs/frame.png)

| | |
|---|---|
| Carriers | 29, spaced 27.8 Hz, 1111 to 1889 Hz |
| Symbol | 36 ms + 4 ms cyclic prefix |
| Frame | 3 symbols = 120 ms, 3 pilots in every symbol, in changing places |
| Voice | 19 complex values for 30 ms of speech |
| Callsign | in a pause of the voice, at most every 10 s, and at the end of the over; no carrier is set aside for it |
| Peak-to-average power | 3.5 dB |
| Tuning | finds a signal up to 150 Hz off tune |
| Carriers on top | finds and removes up to four steady ones |
| Lock | usually about 0.5 s, down to -8 dB |

The full specification is in [docs/waveform.md](docs/waveform.md).

## Version

V2 stays as it is: a new signal or new weights that do not work with it get a new number. These are the weights of V2:

```
f0582a627f22b99bd21629b6e9443be68f3c33dcb920acb25cd5d50af082ffe6  weights/nora2.bin, 25 December 2026
```

The programs may get better without a new number, as long as every V2 station still hears every other. The present ones are of 27 December 2026:
a better receiver for weak and fading signals, and a callsign that hardly ever clicks in the pauses. Replace `c/rx.inc` and `c/nora2.c`; stations that
have not done so yet keep working with those that have. [What it does better](docs/results.md#what-changed-on-27-december-2026).

<details>
<summary><b>What is in this folder</b></summary>

| Path | What |
|---|---|
| `c/` | the library (`nora2.h`, `nora2.c`, `rx.inc`, `notch.inc`, `tables.h`), a command-line tool, tests, a simulated HF channel |
| `weights/nora2.bin` | the trained networks, 8-bit |
| `docs/` | how to use the library, the signal, the results, listening samples |

The code that trained the networks is not included.

</details>

Credits and license are on the [front page](../README.md#credits).
