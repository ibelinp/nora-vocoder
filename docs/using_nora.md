# Using NORA V1 in your own program

NORA here means V1. **For a new program use [NORA V2](../v2/docs/using_nora.md)**; add V1 only to talk to stations that have nothing newer.

Everything is in `c/nora.h`. Speech is 16 kHz mono float within +/-1. The radio side
is 8 kHz mono float: ordinary audio, into and out of an SSB radio.

**It does not work with Mondrian or Mondrian Lite on the air.** Offer it as a separate mode named
"NORA V1".

## Adding it

- Add `c/nora.c`, `c/nora.h`, `c/rx.inc` and `c/notch.inc`. Only `nora.c` is compiled; it
  includes the two `.inc` files.
- Compile with `-O3 -ffast-math`, in debug builds too: without optimization it is
  several times slower.
- Ship `weights/nora.bin` with your program and give its path to `nora_open`, which
  returns NULL if it cannot read it. The weights files of Mondrian and Lite are refused.

### Next to Mondrian in one program

Every function here starts with `nora_` and every constant with `NORA_`, so the library links next to the one of
[Mondrian](https://github.com/ibelinp/mondrian-vocoder) without clashes. The calls are the same in both. Each has a file
`rx.inc` and `notch.inc`, so keep them in separate folders.

A receiver only hears its own signal. To listen for both modes, run both receivers on the same audio.

## Rules

- Use one `nora_t` from one thread at a time.
- Run one receiver at a time per process: some working memory is shared between
  receivers, also of different `nora_t`. Mondrian's library has its own.
- Do not call it on a real-time audio thread. The receiver works in lumps of 120 ms of
  signal. When it locks it can hand over up to ten frames at once. Keep some speech queued
  ahead of the speaker.
- Call `nora_tx_reset` before a transmission, and `nora_rx_reset` after transmitting
  or changing frequency.

## Transmitting

1. `nora_tx_set_id(m, "W1AW", "FN31")`. The grid may be `""`. It returns -1 for a callsign it
   cannot send: up to two characters, a digit, up to three letters.
2. Give `nora_tx` speech as it comes, in pieces of any size. `out` needs room for
   `n / 2 + 1024` samples.
3. At the end call `nora_tx_end` and send that too, or the last word is lost. `out` needs
   room for 2048 samples.

Into the radio:

- Upper sideband. The signal is at 800 to 2200 Hz, so the filter must pass about 650 to 2350 Hz: at
  least 1.7 kHz wide and centered on 1500 Hz.
- **Turn off the speech processor, equalizer and noise reduction.** Use the data mode if the
  radio has one.
- Set the level so that the ALC does not move. The signal's peaks are about 3 dB above its
  average.
- The stream may not have gaps.

## Receiving

1. Give `nora_rx` the radio's audio at 8 kHz, in pieces of any size and at any level that
   does not clip. `out` needs room for `NORA_RX_MAX_OUT(n)` samples.
2. It returns 0 while there is no signal. It finds one by itself up to 150 Hz off tune, as long as the
   radio's filter passes all of it.
3. Play what comes out as it is. Turn off noise reduction, noise blanker and notch in the radio.

A receive filter of 1.7 to 1.8 kHz keeps out neighbors the narrow signal makes room for. Leave more if stations
are off tune.

`nora_rx_status` gives lock, SNR in 3 kHz, tuning error, callsign and grid. The other calls in
`nora.h` are for displays.

To show your station on the live map of who is on the air, see [reporting.md](reporting.md).

## Example and tests

`c/nora_cli.c` is a complete small program: files in, files out. `make -C c check` compares the library
with reference values from the trained networks; run it after changing compiler or processor.

## On the air

In many countries amateur transmissions may not hide their meaning. The signal is specified
in [waveform.md](waveform.md), and the code and weights are public. Check the rules where
you are before you transmit.
