# MP3-Mandarin-ABT-LXX-TC-a

Verse-by-verse Bible audio dataset in MP3 format with Mandarin narration for the **Accord Bible Translation of the Septuagint — Traditional Chinese — alternate text (ABT-LXX-TC-a)**.

This repository contains the *alternate text* edition of the ABT-LXX-TC audio, generated from a parallel/refined rendering of selected books. For the complete ABT-LXX-TC audio dataset, see [`MP3-Mandarin-ABT-LXX-TC`](https://github.com/accordbible/MP3-Mandarin-ABT-LXX-TC).

## Dataset Overview

- **Translation:** Accord Bible Translation of the Septuagint — Traditional Chinese — alternate text (ABT-LXX-TC-a; based on Rahlfs 1935)
- **Language / Voice:** Mandarin Chinese (`zh-CN-XiaoxiaoNeural`)
- **Coverage:** 6 books, 52 chapters (1,475 verse MP3 files): Judges A, Daniel (Theodotion), Bel (Theodotion), Susanna (Theodotion), and Tobit S (complete), plus Joshua A (partial — chapters 15, 18 and 19 only)
- **Archives:** 6 `.zip` files (~0.08 GB total; each archive is under 99 MB to comply with GitHub file size limits)
- **Format:** MP3 (native MP3 output streamed by `edge-tts`)

### Directory & File Structure

Extracting the `.zip` archives into a single directory produces one folder per chapter and one MP3 file per verse:

```text
<book>_<chapter>/ABT-LXX-TC-a_<book>_<chapter>_<verse>.mp3
```

For example, Daniel 1:1 is stored at:

```text
27_1/ABT-LXX-TC-a_27_1_1.mp3
```

Archive filenames use the LXX book numbers used by the source text, e.g. `27_Daniel_Theodotion.zip`, `88_Tobit_S.zip`.

## How It Was Generated

This audio dataset was synthetically generated using AI text-to-speech rather than human narration:

- **Script:** [`build_audio_mandarin_edge.py`](https://github.com/accordbible/data/blob/main/scripts/audio/build_audio_mandarin_edge.py)
- **Speech Model:** Microsoft Edge TTS (`edge-tts`), voice `zh-CN-XiaoxiaoNeural`
- **Encoding:** `edge-tts` streams MP3 audio directly; each verse is written as its own `.mp3` file
- **Source Text:** Plain verse text read from `ABT-LXX-TC-a.bible` (`VersesPlain` table), with markup tags stripped before synthesis

## License

<a href="https://github.com/accordbible/MP3-Mandarin-ABT-LXX-TC-a">MP3-Mandarin-ABT-LXX-TC-a</a> © 2026 by <a href="https://github.com/accordbible">AccordBible</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International</a><img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;">
