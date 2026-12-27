# TFT Ascend

A personal Teamfight Tactics coach for Windows. I built it for my own use, to get better between games. It is not distributed and has no other users, so this page only describes it.

## What it does

- **Workshop**: enter a board to compare comps, ways to spend gold, augments and positions, with the reasons for each.
- **Practice**: play a run with real shop odds and scripted results, then see what the coach would have done each round.
- **Item builder and reference**: what components make, who suits each item, and where each fact comes from.
- **Game plans**: save a comp as a checklist.

## In development: my match history

This part will use the Riot Games API. It is designed but not built yet.

| API | Used for |
|---|---|
| ACCOUNT-V1 | Finding my own PUUID from my Riot ID |
| TFT-MATCH-V1 | Downloading my own finished matches |

It will review my final boards, show my average placement by comp, and compare my board with the others in the same game.

## Fair play and privacy

- All coaching is off whenever TFT is running.
- It does not read game memory or traffic, control the mouse or keyboard, or track opponents.
- It does not show win rates for augments or Legends.
- Other players' names and IDs will be removed before a match is stored. Matches will stay on my PC.
- The API key will be kept in Windows Credential Manager and sent only to Riot over HTTPS. It will never be in the code.
- Matches will download only when I press a button, within the limits of a personal key.

## Built with

Python, FastAPI and SQLite, with a React and TypeScript interface. Everything runs locally.

## Legal

TFT Ascend isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
