# NORA V2 waveform specification

This describes the signal of NORA V2 as of 25 December 2026. **It is not compatible with NORA V1 (1.4 kHz wide)
or with Mondrian.** Everything here is fixed by the transmitter; the voice cells hold continuous values
produced by the encoder network, which is defined by the weights file. The reference code is `c/nora2.c`,
and the tables named below are in `c/tables.h`.

## Numerology

Modem sample rate 8000 Hz. The transmitter produces a complex baseband signal; the audio fed to an SSB (USB)
transmitter is its real part.

| Quantity | Value |
|---|---|
| FFT size | 288 (carrier spacing 27.78 Hz) |
| Cyclic prefix | 32 samples (4 ms) |
| Symbol | 320 samples (40 ms) |
| Carriers | 29, FFT bins 40 to 68 (1111 to 1889 Hz), numbered c = 0..28 |
| Frame | 3 symbols s = 0..2 (120 ms, 960 samples) |

A frame has 87 cells, numbered 29 s + c: 9 pilots and 78 others.

## Pilots

There is no pilot symbol. Every symbol carries three pilots, in different places:

| Symbol | Carriers |
|---|---|
| 0 | 0, 10, 19 |
| 1 | 6, 16, 26 |
| 2 | 3, 13, 23 |

Their values are 1, i, -1 or -i, one set for even and one for odd frames (`PILOT`). Frames are counted from 0 at the start of
a transmission.

## Voice frame

The encoder gives 38 real numbers for every 30 ms of speech, taken as 19 complex values (real, imaginary, real, ...) and scaled to
unit mean power. Four such vectors, 120 ms of speech, make a frame. Vector j = 0..3 fills every fourth of the 78 other cells in
increasing order, starting at the j-th (`CELL`), so each one is spread over all three symbols and the whole band. The last
two of the 78 cells are left empty.

## Start frame

Frame 0 carries no voice. All its cells are known to the receiver, each 1, i, -1 or -i, with the pilots of an even frame among them (`START`).

## Callsign frame

There is no separate data channel. When the voice pauses, the transmitter may send a callsign frame in place of a voice frame;
which pauses it uses is up to the transmitter. Send few: each is a gap for the decoder and can make a soft click. `nora2.c` waits for 0.36 s of pause and
sends at most one every 10 s. A transmission ends with four of them.

- The pilots of symbols 0 and 2 are multiplied by -1. This tells a callsign frame from a voice frame.
- 24 of the 78 cells carry a marker (`ID_MARK`), with one of two sets of values (`ID_MARKS`): the first during a transmission, the second in
  the four frames that end it.
- The other 54 cells (`ID_DATA`) carry the 108 bits of the code word, two to a cell: bit a on the real and bit b on the imaginary part,
  ((1 - 2a) + i (1 - 2b)) / sqrt(2). Bit n of this sequence is bit `ID_PERM[f][n]` of the code word, with f = 0 in even and 1 in odd
  frames.

The code word:

1. Information, 43 bits, most significant bit first: callsign (28 bits), grid (15 bits).
   - Callsign: six characters c0..c5, right-aligned so that c2 is the digit;
     n = ((((i0*36 + i1)*10 + i2)*27 + i3)*27 + i4)*27 + i5 with alphabets
     c0: space,0-9,A-Z; c1: 0-9,A-Z; c2: 0-9; c3..c5: space,A-Z.
   - Grid "AB12": n = ((A*18) + B)*100 + 12 with A, B = 0..17; 32400 = none.
2. CRC, 11 bits: polynomial x^11 + x^9 + x^8 + x^7 + x^2 + 1 (0x385 without the top bit), initial value 0, result XORed with 0x5A5.
3. The 54 bits pass a rate 1/2, constraint length 7 convolutional encoder (polynomials 133 and 171 octal), tail-biting: the
   encoder starts in the state given by the last 6 bits. 108 coded bits.

Every callsign frame holds the whole code word, so a receiver can add up several.

## Peak reduction

Each symbol is scaled to unit mean power per carrier and its pilots are put in. Then, four times: compute the time signal at 4x oversampling (1152-point
inverse FFT), limit its magnitude to 1 dB over the RMS value keeping the phase, transform back, keep only the 29 carriers, scale to
unit mean power and put the pilots back. This is done for every kind of frame. Receivers do not need to know it.

## Time signal

For each symbol: 288-point inverse FFT with the carriers in bins 40..68; prepend the last 32 samples; append the first 4 samples;
apply a raised-cosine ramp over the first 4 and last 4 samples; overlap the 4-sample tails of consecutive symbols. The stream then passes a
101-tap linear-phase band-pass filter (Kaiser window, beta 2.4, edges 1026 and 1974 Hz).

Measured on speech: 953 Hz occupied bandwidth at -26 dB, 797 Hz for 99% of the power, 3.5 dB peak-to-average power (0.1% exceedance).

## What a receiver has to do

Not normative, but this is what the reference receiver does: look for the start frame, and for listeners who come in later for the moving pilots, added up over up to 16
frames; follow tuning and timing; estimate the channel at every cell from the pilots of three frames before to one frame after, for the signal strength and fading speed that fit best;
equalize (MMSE); tell callsign frames by their pilots and marker; and hand the decoder network, for every 30 ms, the 19 equalized values and
log10 of the SNR of each. For a callsign frame or a frame that is missing the decoder gets zeros with a log10 SNR of -2, and fills in by itself.
Transmitters from before 27 December 2026 send up to two a second. If another callsign frame came at most four frames before, the voice is still in a pause: then the decoder gets the end of the voice frame before
once more, or there would be a soft click at every callsign.
On weak signals the channel is estimated from the pilots of up to 17 frames, of which only one comes after the frame being decoded.
