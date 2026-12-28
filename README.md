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
  <img src="media/home.png" width="23%" alt="The home screen: a gold star with a microphone, a calendar button for today, and cards for 126 du'as and 47 ziyarat">
  <img src="media/following.png" width="23%" alt="Dua Tawassul being followed: the word being recited is lit, with its transliteration and English underneath">
  <img src="media/learn.png" width="23%" alt="Learn by heart, in the light look: the first line has been recited from memory and is shown with its English, the second is appearing word by word, the third is still blurred">
  <img src="media/kids-following.png" width="23%" alt="Kids mode: Dua Kumayl followed on a pale blue sky, the line on a white card with a drawn lantern above">
  <br><sub>The home screen, following, Learn by heart (each word comes into view as it is recited) and kids mode.</sub>
</p>

<p align="center">
  <a href="https://hasan-mehdi.github.io/dua-companion/media/explainer.mp4"><b>Watch the narrated explainer</b></a> (8:05) ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

## What it does

- **Names the du'a** from anywhere in a recitation: 559 du'as, ziyarat, munajat, the Sahifa Sajjadiyya,
  what is recited after each prayer and through Ramadan, surahs and the adhan; 96% of the time within
  10 s of the first words no other text shares
- **Follows the line and the word**, with Arabic, transliteration and English together
- **Keeps up with real reading:** pauses, repeated lines, going back, skipping, talk or a salawat
  between lines; lines and passages said many times are counted
- **Learn by heart:** read a few lines aloud, then recite them with the words hidden. Each word
  appears as it is said, what wasn't heard is underlined, and the lines come back on later days
- **Today and tonight:** a card with what is recited on the day by the Islamic calendar, and the a'mal of
  six nights and days, such as the nights of Qadr, followed in order as one
- **Private:** both models run in the phone's browser, or natively in the Android app, so no audio
  leaves the phone
- **Majlis mode:** in the browser version, one phone drives other phones or a projector through a QR code
- **Easy to read:** light and dark, four Arabic typefaces, text size, word or line highlighting,
  favourites, a kids mode, layouts for tablets and folding phones, the whole app in English or Arabic

## Results

A scenario bench plays recordings through 24 ways people read (pauses, repeats, going back, talk
between lines, a big hall, a distant phone…) and scores what the page shows. These are the test
voices with the models the app has now, measured on 2026-12-24 at a phone's real pace (as on a
Galaxy Z Flip 6): 559 readings, 20 h, 53 voices.

| voices | on the line | on the word | du'a named ≤10 s\* | jumps per 10 min | wrong du'a shown |
|---|---:|---:|---:|---:|---:|
| studio reciters (2) | 91% | 80% | 99% | 1.33 | 0.4% |
| du'a nights with a crowd and PA echo (1) | 93% | 76% | 100% | 1.60 | 0.0% |
| uploaded recitations (44) | 90% | 73% | 93% | 2.26 | 0.7% |
| Mafatih texts (9) | 95% | 82% | 96% | 0.50 | 0.1% |
| **all** | **92%** | **78%** | **96%** | **1.30** | **0.3%** |

\* Timed from the first words no other text shares. From the start of reading it's 92% (studio 75%):
many du'as open with words other texts have too.

- **Not every voice is new to the models:** about 1.3% of the test time turned out to be recordings used
  in training, and about 20% comes from uploaders who have some recording in training. The studio
  reciters and du'a nights have no training recordings. The studio and du'a night rows are few voices.
- **Read straight through:** 96% on the line, 82% on the word, no jumps.
- **Weakest:** readers who jump around the du'a (78% on the line), a change to another du'a (83%), a
  salawat between lines (86%), a phone far from the reader (88%) and a big hall (89%). Du'as the app
  doesn't have are shown as one it does about a quarter of the time.
- **Many people in a loud room:** 73% on the line in simulated masjids and halls with people talking, 74%
  in a gathering without a microphone.
- **An ordinary reader** (45 stretches of my own reading, 44 minutes, also used while tuning): 76% on the
  line and 55% on the word. The letter model hears a reader at speaking pace, saying some letters
  the way many non-Arab readers do, far worse than a reciter.
- **Learn by heart**, on recordings its listener was never tuned on: it underlines 0.3% of the words
  reciters did say, 0.6% of mine and 0.5% of ordinary volunteers', and catches 95%, 72% and 76% of the
  words left out. A word that is one or two letters off is mostly missed. Nobody learning a text has been
  measured with it yet.
- **With larger models on a server**, measured in October: 94% on the line and 83% on the word.

## How it works

<p align="center">
  <a href="https://hasan-mehdi.github.io/dua-companion/media/explainer.mp4"><img src="media/explainer.png" width="800" alt="The narrated explainer: a recitation goes to two models. Whisper writes its words, which are searched in every text until the tracker names Du'a Kumayl; the letter model hears single letters, and a decoder lights the word being said"></a>
  <br><a href="https://hasan-mehdi.github.io/dua-companion/media/explainer.mp4"><b>▶ Watch the narrated explainer</b></a> (8:05)
</p>

![A few heard words are matched against every text; each new word rules texts out, 522 down to 106; a tracker weighs what is left until Du’a Kumayl reaches 100% and the app opens it](media/how.gif)

<sub>From an earlier cut of the [explainer film](https://hasan-mehdi.github.io/dua-companion/media/explainer.mp4), made when the library had 522 texts. It has 559 now.</sub>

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
