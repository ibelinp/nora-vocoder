# Listening samples

| Files | From |
|---|---|
| `low_voiced_man_*` | LibriSpeech train-clean-360, speaker 7832, 7832-114468-0000 |
| `japanese_woman_*` | FLEURS, ja_jp, 18091133708988275999 |

Both are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). `_original` was converted to 16 kHz, trimmed and set to
an even loudness. The others are that recording after the C library and a simulated HF channel, 20 Hz off tune,
set to the same loudness: `_narrow` through Mondrian Narrow, `_mondrian` through the flagship.

`0dB` is noise only at 0 dB SNR in 3 kHz. `5dB_fading` is 5 dB with two paths 2 ms apart fading at 1 Hz.
Neither speaker was used to train the model.
