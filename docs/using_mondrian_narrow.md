# Using Mondrian Narrow in your own program

Everything is in `c/mondrian.h`. Speech is 16 kHz mono float within +/-1. The radio side
is 8 kHz mono float: ordinary audio, into and out of an SSB radio.

**It does not work with Mondrian or Mondrian Lite on the air.** Offer it as a separate mode named
"Mondrian Narrow".

## Adding it

- Add `c/mondrian.c`, `c/mondrian.h` and `c/rx.inc`. Only `mondrian.c` is compiled; it
  includes `rx.inc`.
- Compile with `-O3 -ffast-math`, in debug builds too: without optimisation it is
  several times slower.
- Ship `weights/mondrian_narrow.bin` with your program and give its path to `mondrian_open`, which
  returns NULL if it cannot read it. The weights files of Mondrian and Lite are refused.

### Next to Mondrian in one program

Both libraries use the same function names, `mondrian_open` and so on, so they cannot simply be linked
together. Rename one of them with a small file of your own, compiled instead of its `mondrian.c`:

```c
/* narrow.c */
#define mondrian_open          narrow_open
#define mondrian_close         narrow_close
#define mondrian_tx_set_id     narrow_tx_set_id
/* ... one line for every function in mondrian.h ... */
#include "narrow/mondrian.c"
```

Declare the renamed functions in a header of your own. Or build each library as a separate shared library
and load them with `dlopen` and `RTLD_LOCAL`.

A receiver only hears its own signal. To listen for both modes, run both receivers on the same audio.

## Rules

- Use one `mondrian_t` from one thread at a time.
- Run one receiver at a time per process: some working memory is shared between
  receivers, also of different `mondrian_t`. A renamed copy of the flagship has its own.
- Do not call it on a real-time audio thread. The receiver works in lumps of 120 ms of
  signal. When it locks it can hand over up to ten frames at once. Keep some speech queued
  ahead of the speaker.
- Call `mondrian_tx_reset` before a transmission, and `mondrian_rx_reset` after transmitting
  or changing frequency.

## Transmitting

1. `mondrian_tx_set_id(m, "W1AW", "FN31")`. The grid may be `""`. It returns -1 for a callsign it
   cannot send: up to two characters, a digit, up to three letters.
2. Give `mondrian_tx` speech as it comes, in pieces of any size. `out` needs room for
   `n / 2 + 1024` samples.
3. At the end call `mondrian_tx_end` and send that too, or the last word is lost. `out` needs
   room for 2048 samples.

Into the radio:

- Upper sideband. The signal is at 800 to 2200 Hz, so the filter must pass about 650 to 2350 Hz: at
  least 1.7 kHz wide and centred on 1500 Hz.
- **Turn off the speech processor, equalizer and noise reduction.** Use the data mode if the
  radio has one.
- Set the level so that the ALC does not move. The signal's peaks are about 3 dB above its
  average.
- The stream may not have gaps.

## Receiving

1. Give `mondrian_rx` the radio's audio at 8 kHz, in pieces of any size and at any level that
   does not clip. `out` needs room for `MONDRIAN_RX_MAX_OUT(n)` samples.
2. It returns 0 while there is no signal. It finds one by itself up to 150 Hz off tune, as long as the
   radio's filter passes all of it.
3. Play what comes out as it is. Turn off noise reduction, noise blanker and notch in the radio.

A receive filter of 1.7 to 1.8 kHz keeps out neighbours the narrow signal makes room for. Leave more if stations
are off tune.

`mondrian_rx_status` gives lock, SNR in 3 kHz, tuning error, callsign and grid. The other calls in
`mondrian.h` are for displays.

## Example and tests

`c/mondrian_cli.c` is a complete small program: files in, files out. `make -C c check` compares the library
with reference values from the trained networks; run it after changing compiler or processor.

## On the air

In many countries amateur transmissions may not hide their meaning. The signal is specified
in [waveform.md](waveform.md), and the code and weights are public. Check the rules where
you are before you transmit.
