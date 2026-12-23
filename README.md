# YouTube Desktop Word by Word Subtitles

English

https://github.com/user-attachments/assets/ecdb4bff-67d4-4a30-95a7-b5861702c6c6

*ffmpeg command I used to compress the English video: [here](https://github.com/peteramir/YouTube-Desktop-Word-by-Word-Subtitles/blob/main/ffmpeg_English.txt)*

Arabic

https://github.com/user-attachments/assets/0440bf33-b0fb-4e1b-8b36-f724a28dd32b

*ffmpeg command I used to compress the Arabic video: [here](https://github.com/peteramir/YouTube-Desktop-Word-by-Word-Subtitles/blob/main/ffmpeg_Arabic.txt)*

Follow English or Arabic subtitles as the speaker pronounces each word. Word by Word keeps the spelling, punctuation and capitalization of the original text and uses YouTube’s auto-generated captions to time each word.

English and Arabic are available separately. You can install either language or use both together.

## How it works

Both the userscript and the Chrome extension use two subtitle tracks from the same video. The manual track supplies the words you read. The auto-generated track supplies the timestamps that tell the player when to reveal them.

### When you turn on subtitles

- Open **Settings → Subtitles/CC**. If the video has **English** and **English (auto-generated)**, you’ll see **Word by Word**. For **Arabic** and **Arabic (auto-generated)**, look for **Arabic · Word by Word**.
- Press **C** or click **CC** to turn on word-by-word subtitles automatically. If you’ve installed both editions and the video supports both, English takes priority. You can select Arabic from the same menu.
- Words appear progressively across two rolling lines. The caption box stays in place between sentences. Arabic text runs from right to left.
- You can switch back to the manual or auto-generated track at any time.

### How words get their timestamps

I built a **sequence alignment algorithm** that uses **dynamic programming** based on **Levenshtein distance** (edit distance). It compares the two transcripts in order, accounting for substitutions, extra words and missing words. The timing of the original subtitle lines also helps the algorithm choose between similar matches.

Suppose YouTube hears “iPhone” as two words. The auto-generated track might look like this.

| Auto-generated word | Timestamp |
| --- | ---: |
| I | 0.1 s |
| love | 0.3 s |
| eye | 0.8 s |
| phone | 1.0 s |
| today | 1.7 s |

The manual subtitle reads **“I love iPhone today.”** The matching words “love” and “today” help the algorithm line up the two versions. Here’s what appears on screen after alignment.

| Displayed word | Timestamp |
| --- | ---: |
| I | 0.1 s |
| love | 0.3 s |
| **iPhone** | **0.8 s** |
| today. | 1.7 s |

The spelling comes from the manual track, so you see **iPhone** once. The pause before “today” stays intact.

If the automatic track skips a word entirely, the script estimates its timing using **timestamp interpolation**. For example, if “this” starts at 0.8 s and “phone” starts at 1.0 s, the missing word “new” in “this new phone” appears at 0.9 s. Words with matching timestamps keep their individual timing.

The script also **normalizes text for matching**. In English, it ignores differences in capitalization and punctuation. In Arabic, it accounts for diacritics, variations of alif and different numeral forms. For example, it can match `أَهْلًا` with `اهلا` while displaying the original `أَهْلًا`.

**All word matching happens locally in your browser.** Both versions request caption data directly from YouTube. The Arabic edition may preload both tracks before you press **CC**. Neither version sends the audio or subtitles to an external AI model, translation service or speech recognition API.

### Known limitations

- Both tracks must be available in the same language, and the automatic track must include word timestamps. YouTube’s **Auto-translate** feature doesn’t supply the required track.
- Subtitles may take a moment to load when playback starts.
- Timing is most accurate when the two transcripts follow the same wording. I’ve noticed this can be a problem in some Arabic tutorials, especially when the manual subtitles rephrase whole sentences. Large differences can cause words to appear too early or too late.

### Video demos

These recordings show the original Word by Word feature in TizenTube. The desktop player has a different interface.

#### English subtitles

https://github.com/user-attachments/assets/5c06c035-a02d-4aa0-ae3b-eae7e4725b6c

#### Arabic subtitles

https://github.com/user-attachments/assets/54d68f77-ade2-4d71-87ad-0c52a7596750

## Installation

Choose **one** option per language, then refresh any open YouTube tabs. Both versions use the same word-alignment algorithm.

### Option 1 · Userscript (recommended)

[**Install the English userscript from Greasy Fork**](https://update.greasyfork.org/scripts/612092/YouTube%20Desktop%20%E2%80%93%20Word%20by%20Word%20%28English%29.user.js)

[**Install the Arabic userscript from Greasy Fork**](https://update.greasyfork.org/scripts/612093/YouTube%20Desktop%20%E2%80%93%20Word%20by%20Word%20%28Arabic%29.user.js)

You’ll need a userscript manager such as [Tampermonkey](https://www.tampermonkey.net/). Open the link for your language and confirm the installation.

**Automatic updates** let you receive fixes when YouTube changes its player. Make sure your userscript manager is set to check for and install updates automatically.

### Option 2 · Chrome extension (Manifest V3)

[**Download the extensions and view installation instructions**](https://github.com/peteramir/YouTube-Desktop-Word-by-Word-Subtitles/releases/tag/Release)

Choose this version if you prefer to skip the userscript manager. Download the English or Arabic ZIP from **Assets**. If you want both languages, extract and load each extension separately.

**Manual updates are required.** If Word by Word stops working after a YouTube update, check the release page for a newer version.

## 📺 Watch YouTube on a Samsung TV?

I first built word-by-word subtitles for [my TizenTube fork for Samsung TVs](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0), then brought the feature to desktop.

On the TV, you can follow English and Arabic subtitles word by word, watch videos without ads, skip 10 seconds with one press of the remote and resume playback after an accidental exit.

I tested the TV version on **Samsung Tizen 4.0**. It works with YouTube’s TV interface (Leanback), which the desktop versions above don’t cover.

[**Explore the TV features and installation guide →**](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0)

## My other repos

- [An alternative Youtube app for Samsung TVs Ad-free](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0)

- [Youtube Desktop Playlist Grid](https://github.com/peteramir/YouTube-Desktop-Playlist-Grid)

- [YouTube Desktop Original Video Titles](https://github.com/peteramir/YouTube-Desktop-Original-Video-Titles)

- [Youtube Desktop Premium Logo](https://github.com/peteramir/YouTube-Desktop-Premium-Logo)

## ⚠️ Disclaimer

This unofficial, open-source project is independent of Google and YouTube. Neither company sponsors or endorses it.

This project uses existing YouTube captions. It does not generate new transcripts or translate videos.

All trademarks and logos belong to their respective owners.

## License

The original source code is licensed under the [MIT License](https://opensource.org/license/mit).
