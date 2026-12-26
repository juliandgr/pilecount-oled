# PILECOUNT.OLED

Embedded Scientific Instrument / Retro-Futurist OLED redesign of [juliandgr/pilecount](https://github.com/juliandgr/pilecount) for field pile-driving inspection.

## Features
- **Pure OLED `#000000` Hardware UI**: Zero cards, zero shadows, `JetBrains Mono` / `IBM Plex Mono` (`tabular-nums`), `#E6F0F5` primary traces, `#A5C9D8` Ice Blue status bar, `#415A66` Slate Blue history, and `#D94E1F` Burnt Orange DelDOT 605.3.8 alerts (`>120 BPF`).
- **Mode 1 (`M01:SCOPE`)**: 60 FPS live acoustic oscilloscope with Web Audio API microphone streaming (`[MIC]`), `.m4a`/`.wav`/`.mp3` file ingestion (`[FILE]`), manual strike tap (`[+1 BLOW]`), and Foot-by-Foot Lap Depth Tracker (`[NEXT FT]`, `Space`/`Enter`) with `C5 -> E5` earbud chime.
- **Mode 2 (`M02:LOG`)**: Foot-by-foot barometric-style blow log and one-click `[CSV]` IDR export.
