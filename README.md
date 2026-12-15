# Allgemeines – Transkripte

Allgemeine Vorträge: automatisch erzeugte Transkripte (überwiegend Whisper large-v3) von Unterrichtsreihen.
Übernommen am 15.12.2026 aus einer Proton-Drive-Sammlung („YouTube Transcripts“).

| Reihe | Lehrer | Sprache | Lektionen | Hauptfassung | Playlist |
|---|---|---|---|---|---|
| The Calculation of Islamic Prayer Times According to the Four Schools (lecture) | Harun Acaroğlu | Englisch | 1 | `transcripts/The Calculation of Islamic Prayer Times/Harun Acaroglu/Whisper/` | https://youtu.be/5hPjrujvX2k |

## Aufbau

- `transcripts/<Werk>/<Lehrer>/<Fassung>/<NNN> - <Thema> [Video-ID].md` – eine Lektion pro Datei, jeder Absatz beginnt mit `[mm:ss]`.
- Fassungen: `Whisper` (Whisper large-v3), `Merged` (aus mehreren Quellen korrigiert; wo vorhanden die beste Fassung),
  `Jais-ASR`, `Gemini`, `Qwen` (Vergleichstranskripte), `Arqadhi` (redigierte Mitschriften von Freiwilligen).
- `overview.json` (Angaben zur Reihe, Themen je Lektion), `renames.json` (falls vorhanden: Original-YouTube-Titel mit
  Video-ID in `[…]`), `Processing Log.md`, `<Fassung>/Raw Data/` (Rohdaten).

## Hinweise zu den Reihen

### The Calculation of Islamic Prayer Times According to the Four Schools (lecture) – Harun Acaroğlu

English lecture (YouTube channel Vakar Yayınları, 1:53:15): Harun Acaroğlu on his dissertation The Calculation of Islamic Prayer Times, an academic study of prayer time calculation in all four schools. 1 recording.

- A lecture on his dissertation (library/general/books/Harun Acaroglu/The Calculation of Islamic Prayer Times): an academic study of all four schools, not a Shafi'i fiqh source.
- Whisper large-v3, without VAD and without hotwords, language auto (English with Arabic terms). Unreviewed machine output.
- File name and topic set by hand from the YouTube title (2026-12-02); the YouTube title is kept in renames.json.
