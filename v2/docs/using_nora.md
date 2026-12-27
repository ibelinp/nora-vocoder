# Using NORA V2 in your own program

Everything is in `c/nora2.h`. Speech is 16 kHz mono float within +/-1. The radio side
is 8 kHz mono float: ordinary audio, into and out of an SSB radio.

**It does not work with NORA V1, with Mondrian or with Mondrian Lite on the air.** Offer it as a separate mode
named "NORA V2".

## Adding it

- Add `c/nora2.c`, `c/nora2.h`, `c/rx.inc`, `c/notch.inc` and `c/tables.h`. Only `nora2.c` is compiled; it
  includes the other two.
- Compile with `-O3 -ffast-math`, in debug builds too: without optimization it is
  several times slower.
- Ship `weights/nora2.bin` with your program and give its path to `nora2_open`, which
  returns NULL if it cannot read it. Other weights files are refused.

### Next to NORA V1 and Mondrian in one program

Every function here starts with `nora2_` and every constant with `NORA2_`, so the library links next to those of NORA V1 and
[Mondrian](https://github.com/ibelinp/mondrian-vocoder) without clashes. Each has a file
`rx.inc` and `notch.inc`, so keep them in separate folders. A receiver only hears its own signal. To listen for V1 and V2, run both receivers on the same audio and play
the one that locked first until it lets go: V2 can give a short stray sound on a V1 signal, up to 0.6 seconds a minute.

## Taking over the changes of 27 December 2026

Replace `c/rx.inc` (receiving) and `c/nora2.c` (the callsign, transmitting). The calls, the weights and the signal are the same, so your program does not change,
and old and new stations work together.
It needs about 18 MB more memory, and `nora2_open` takes 0.2 s in place of 0.13 s on an Apple M5 Max.

## Rules

- Use one `nora2_t` from one thread at a time.
- Do not call it on a real-time audio thread. The receiver works in lumps of 120 ms of
  signal, and can hand over more at once when it locks. Keep some speech queued
  ahead of the speaker.
- Call `nora2_tx_reset` before a transmission, and `nora2_rx_reset` after transmitting
  or changing frequency.

## Transmitting

1. `nora2_tx_set_id(m, "W1AW", "FN31")`. The grid may be `""`. It returns -1 for a callsign it
   cannot send: up to two characters, a digit, up to three letters.
2. Give `nora2_tx` speech as it comes, in pieces of any size. `out` needs room for
   `n / 2 + 1024` samples. The first 120 ms of a transmission find the receiver and carry no voice.
3. At the end call `nora2_tx_end` and send that too, or the last word is lost and the receiver does not know that the over has ended. `out` needs
   room for 6144 samples.

The callsign goes out in the first pause of the voice of 0.36 s or more, then at most every 10 s in such a pause, and at the end of the over. If you talk without a pause, it is sent only at the end.

Into the radio:

- Upper sideband. The signal is at 1100 to 1900 Hz, so the filter must pass about 1000 to 2000 Hz.
- **Turn off the speech processor, equalizer and noise reduction.** Use the data mode if the
  radio has one.
- Set the level so that the ALC does not move. The signal's peaks are about 3.5 dB above its
  average.
- The stream may not have gaps.

## Receiving

1. Give `nora2_rx` the radio's audio at 8 kHz, in pieces of any size and at any level that
   does not clip. `out` needs room for `NORA2_RX_MAX_OUT(n)` samples.
2. It returns 0 while there is no signal. It finds one by itself up to 150 Hz off tune, as long as the
   radio's filter passes all of it.
3. Play what comes out as it is. Turn off noise reduction, noise blanker and notch in the radio. The receiver removes steady carriers by itself.

A receive filter of about 1.2 kHz, centered on 1500 Hz, keeps out neighbors. Leave more if stations are off tune.
The receiver looks only at its own band, so a filter this narrow costs nothing. Older versions of `rx.inc`, without the function `foreign`, needed
1.6 kHz or more: behind a narrower filter they found weak signals up to a few seconds late.

`nora2_rx_status` gives lock, SNR in 3 kHz, tuning error, callsign and grid.

To show your station on the live map of who is on the air, see [reporting.md](../../docs/reporting.md).

## Example and tests

`c/nora2_cli.c` is a complete small program: files in, files out. `make -C c check` compares the library
with reference values from the trained networks; run it after changing compiler or processor.

## On the air

In many countries amateur transmissions may not hide their meaning. The signal is specified
in [waveform.md](waveform.md), and the code and weights are public. Check the rules where
you are before you transmit.
