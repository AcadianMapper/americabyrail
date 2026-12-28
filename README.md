# America by Rail

A proposed passenger rail network for the United States, Canada and Mexico, 2027–2056: fast, frequent trains on a clockface timetable, from high-speed lines to suburban S-Bahns.

| Page | What it is |
|---|---|
| [Home](index.html) | Start here: the network at a glance, today's line, trip and station |
| [Map](map/) | The whole network on one map, with timetables, metro diagrams, reach maps and the 30-year build plan |
| [Wiki](wiki/) | An article for every line, station, state, S-Bahn system and year of the build |
| [Rail Companion](companion/) | Use the network like a rider: plan trips, live trains, departure boards, posters |
| [Rail Rush](rush/) | Travel, puzzle and strategy games on the real timetable, including four detective games: **Case File**, **Alibi**, **Head Them Off** and **Dead Drop** |
| [Rail Builder](builder/) | Draw your own rail system on a blank map, or play the high-speed rail challenge |

## Running it

Everything is static HTML, so no build step is needed. To put it online with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

To try it locally, serve the folder (for example `python3 -m http.server`) and open `http://localhost:8000`. Rail Builder loads its map data with `fetch`, so it needs a server rather than opening the file directly.

## Notes

These pages were first built as Claude artifacts. A few features rely on a Claude account and are switched off here: shared leaderboards and galleries, saving to an account, and the "Ask Claude" helpers. Saved games and systems are kept in your browser instead.
