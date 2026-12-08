# Voices

Shema can read in six voices, three men and three women. Choose one in **Settings > Voice** (under Shema).

| Voice | What it sounds like | Made with |
| --- | --- | --- |
| Bella | A young American woman, clear and gentle | Kokoro-82M (Apache 2.0) |
| George | A deep, warm British man | Kokoro-82M (Apache 2.0) |
| Lewis | A warm British man | Kokoro-82M (Apache 2.0) |
| Ruby | A young Scottish woman, soft and clear | Piper, VCTK corpus (CC BY 4.0) |
| Nevaeh | A young American woman, warm and soft (coming soon) | Kokoro-82M (Apache 2.0) |
| Danny | An Irish man, warm and unhurried (coming soon) | Piper, VCTK corpus (CC BY 4.0) |

Every voice has word timings, so Lamplight works with all of them.

## Adding a voice

1. On the [Releases page](https://github.com/SorcerTek/Root-Word/releases), download the voice's **Old Testament** zip, **New Testament** zip, or both (for example `shema-bella-old-testament-v0.9.1.zip`).
2. Unzip them. Each one holds a `rootword` folder.
3. With the card in your computer's card reader, copy that `rootword` folder onto the top of the card. It merges into `rootword/shema/`.
4. Eject the card, put it back in the Tab5, and choose the voice in Settings > Voice.

Each voice is about 2 GB (about 1.5 GB for the Old Testament and 0.5 GB for the New), so check that your card has room. You can take just one Testament.

## How a voice is stored

Each voice is a folder in `rootword/shema/` (for example `kokoro-bella`), with one folder per book (`01` to `66`). Each chapter is an MP3 file (`001.mp3`) with a `.tim` file of word timings beside it. `voice.txt` holds the name, the line shown in Settings, and the credit shown on the About page.
