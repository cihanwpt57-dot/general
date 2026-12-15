# Processing Log: The Calculation of Islamic Prayer Times According to the Four Schools (lecture)

Notes on how this series was processed. `protokoll.py` generates the table; the text around it is written by hand.

## Setup

## Timeline
- 2026-12-02 08:13 (local): Whisper on the local GTX 1070 Ti (large-v3, no VAD): lessons 1-1.
- 2026-12-02 08:13 (local): Validated: 1 OK. Topic and file name set by hand from the YouTube title, YouTube name in renames.json.

## Problems and Findings

## Per Lesson

<!-- TABLE START -->
**Generated from the files (do not edit; the sections above are written by hand):**

- Whisper on **local** (int8_float32): 1 lessons, 2026-12-04 to 2026-12-04, mean runtime 0.4 min
- Model large-v3; language setting not recorded; without VAD; hotwords per lesson 0 to 0
- `Whisper`: 1 transcripts in the text folder, 2 raw data files in OneDrive (`Transcripts\Whisper\Raw Data`)
- `Whisper (original)`: 0 transcripts in the text folder, 1 raw data files in OneDrive (`Transcripts\Whisper (original)\Raw Data`)
- `Whisper (repaired)`: 0 transcripts in the text folder, 0 raw data files in OneDrive (`Transcripts\Whisper (repaired)\Raw Data`)

| No. | Audio | ElevenLabs | Whisper run | Runtime | Words | Words/min | Confidence | Check | Combined | English |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 113 min |  | 2026-12-04 07:36, without VAD | 0.4 min | 17745 | 157 | 0.96 | OK |  |  |
<!-- TABLE END -->

## Language repair (2026-12-04)

Whisper with language auto had written some English passages as an Arabic or Urdu translation. `repair_language.py` (large-v3, local, int8_float32) transcribed them again as English; `review_language.py` then put back the passages where the teacher really read Arabic (the English run had translated or transliterated the reading). Result: 1 passages (0 min) replaced in 1 lessons (1); every passage with its old and new text is in `Whisper\Raw Data\<lesson>.repair.json` (OneDrive). Not listened to.
