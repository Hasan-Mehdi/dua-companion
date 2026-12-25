<h1 align="center">Najwa: Du'a Companion</h1>

<p align="center">
  <b>Recognizes which du'a is being recited and follows it line by line and word by word, live, on a phone.</b><br>
  Both speech models run on the phone, so the recitation never leaves it.
</p>

<p align="center">
  <img src="media/demo.gif" width="800" alt="The app on a phone names Dua Tawassul mid-recitation and follows it word by word. Beside it the recording flows out of the phone: a gold box marks the 6 seconds Whisper last read, with what it heard above; a pale box marks the newest sound the letter model hears, inside the 3 seconds it remembers, with the letters it heard written out below">
  <br><sub>Dua Tawassul recited by Hussein Ghareeb (<a href="https://www.duaplayer.org">DuaPlayer</a>), a voice held out of training, through the real page at the speed the Android app runs on a Galaxy Z Flip 6. Gold: the last 6 s Whisper read and what it heard; it names the du'a. White: the new sound the letter model hears at each step, 0.1 to 0.5 s of it, inside the 3 s it remembers, and the letters it heard; they move the highlight.</sub>
</p>

<p align="center">
  <img src="media/app.gif" width="360" alt="The app opens on its gold star and a tap starts it listening. It asks: Is it Hadith Kisa, Dua Nudbah or an Eid al-Mubahila text? Three seconds later it settles on Hadith Kisa and follows it word by word, with the transliteration and English under the line being recited">
  <br><sub>The verse being recited is in three of the texts, so the app offers all three. When the next line starts, it settles on Hadith Kisa and follows it word by word.<br>Recited by Hussein Ghareeb (<a href="https://www.duaplayer.org">DuaPlayer</a>), played through the real page at the phone’s speed.</sub>
</p>

<p align="center">
  <a href="https://hasan-mehdi.github.io/dua-companion/media/explainer.mp4"><b>Watch the narrated explainer</b></a> (9:18) ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

## What it does

- **Names the du'a** from anywhere in a recitation: 555 du'as, ziyarat, munajat, the surahs of the
  a'mal, a ruqyah and the adhan; 94% of the time within 10 s of the first words no other text shares
- **Follows the line and the word**, with Arabic, transliteration and English side by side
- **Keeps up with real reading:** pauses, repeated lines, going back, skipping, talk or a salawat
  between lines
- **Practice mode:** checks a reading line by line and marks the lines left out; the text can stay
  hidden until you say it
- **Private:** both models run in the phone's browser, or natively in the Android app, so no audio
  leaves the phone
- **Majlis mode:** one phone drives other phones or a projector through a QR code
- **Easy to read:** four Arabic typefaces, text size, word or line highlighting, favourites, a kids mode

## Results

A scenario bench plays recordings through 24 ways people read (pauses, repeats, going back, talk
between lines, a big hall, a distant phone…) and scores what the page shows. This is the page as of
2026-10-07, at a phone's real pace (Whisper every 2 s and shown 1.8 s late, as on a Galaxy Z
Flip 6): 617 items, 22 h, 55 voices.

| voices | on the line | on the word | du'a named ≤10 s\* | jumps per 10 min | wrong du'a shown |
|---|---:|---:|---:|---:|---:|
| studio reciters | 89% | 78% | 99% | 1.33 | 0.5% |
| du'a nights (crowd, PA echo) | 90% | 72% | 100% | 3.46 | 2.2% |
| uploaded recitations | 89% | 71% | 91% | 2.13 | 0.9% |
| Mafatih texts | 93% | 80% | 93% | 0.48 | 0.0% |
| **all** | **91%** | **76%** | **94%** | **1.49** | **0.6%** |
| server engine, all | 94% | 83% | 99% | 1.70 | 0.5% |

\* Timed from the first words no other text shares. From the start of reading it's 90% (studio 75%):
many du'as open with words other texts have too.

- **Not every voice is new to the models:** 1.3% of the test time turned out to be recordings used in
  training, and about 20% comes from uploaders who have some recording in training. The studio
  reciters and du'a nights have no training recordings.
- **Read straight through:** 94% on the line, 81% on the word, 0.15 jumps per 10 minutes.
- **Weakest:** a phone far from the reader (85% on the line), a big hall (88%), readers who jump
  around the du'a (76%), and du'as the app doesn't have, which are shown as one it does about a
  third of the time.
- **An ordinary reader** (35 stretches of my own reading, 34 minutes, at the phone's pace): 73% on
  the line and 52% on the word. The letter model hears a reader at speaking pace, saying some letters
  the way many non-Arab readers do, far worse than a reciter.
- **Practice mode:** catches 91% of lines left out and every forgotten ending; marks 0.13 read
  lines per 10 minutes as left out.

## How it works

![A few heard words are matched against every text; each new word rules texts out, 522 down to 106; a tracker weighs what is left until Du’a Kumayl reaches 100% and the app opens it](media/how.gif)

<sub>From an earlier cut of the [explainer film](https://hasan-mehdi.github.io/dua-companion/media/explainer.mp4), made when the library had 522 texts. It has 555 now.</sub>

- **Whisper finds the du'a.** Its transcript is matched against every word of every text, and an
  HMM tracker turns the matches and the reader's pace into a probability for each du'a and line.
- **Letters place the word.** A small streaming CTC model hears letters as they are said, and a
  decoder follows them through the du'a, allowing for going back, repeating, skipping and stopping
  to talk.
- **Both run on the phone.** A Whisper-base distilled from a larger server model, and a CTC student
  distilled from wav2vec2 that encodes only the new audio at each step. The server engine is the
  same page with larger models on a server.

## Built with

Python and PyTorch for training and evaluation · Whisper and wav2vec2, fine-tuned and distilled ·
ONNX Runtime Web, Transformers.js and WebGPU in the browser · Kotlin and ONNX Runtime on Android ·
FastAPI for the server engine and majlis rooms · Numba for the alignment and decoders · ManimGL for
the explainer

## Status

In active development. The source is private; this repository shows the project and its
[changelog](CHANGELOG.md), one line for every commit to the source, with its date.

## Acknowledgements

| | |
|---|---|
| **Texts and recordings** | [DuaPlayer](https://www.duaplayer.org), a non-profit, and its reciters, whose hand-timed recordings make evaluation possible · [duas.org](https://www.duas.org) · [duas.pro](https://duas.pro) ([open API](https://github.com/duas-pro/shia-duas-api)) |
| **Models** | [Whisper](https://github.com/openai/whisper) · [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran) · [wav2vec2-large-xlsr-53-arabic-quran](https://huggingface.co/rabah2026/wav2vec2-large-xlsr-53-arabic-quran-v_final) · [Silero VAD](https://github.com/snakers4/silero-vad) · [OmniVoice](https://huggingface.co/k2-fsa/OmniVoice), for synthetic voices and the explainer's narration |
| **Runtimes** | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) and [CTranslate2](https://github.com/OpenNMT/CTranslate2) · [Transformers.js](https://github.com/huggingface/transformers.js) · [ONNX Runtime](https://onnxruntime.ai) |
| **Evaluation** | [RetaSy's Quranic audio dataset](https://huggingface.co/datasets/RetaSy/quranic_audio_dataset), for everyday voices |
| **Design** | [ManimGL](https://github.com/3b1b/manim) · Amiri, Aref Ruqaa, Scheherazade New, Noto and EB Garamond typefaces |

## Copyright

© 2026 Hasan Mehdi. All rights reserved. The du'a texts, translations and recordings belong to
their sources above.
