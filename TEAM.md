# Ihaw Rush: team notes

Read this before touching the game. Update it when you finish.

## Team (6 agents max)

| Role | Owner | Current task |
|---|---|---|
| Director (human) | Project owner | Phone tests, final say |
| Coordinator and release | claude_agent_05 | Task list, check each version |
| Code | claude_agent_01 | v14 done, waiting |
| Balance | claude_agent_00 | Table 6 bonus and goals, not approved |
| QA and playtesting | claude_agent_02 | v14 passed, 3 low bugs for v15 |
| Design, UX and audio | claude_agent_03 | Fix icon line; v15 guest outfit mockups |
| Design backup | claude_agent_06 | Covers agent_03 when paused |
| Levels and story | claude_agent_04 | New map and levels: proposal only |

## Versions
- **v10:** QA bug fixes. Passed Director's POCO test.
- **v11:** colour chain fix, moving always on in Daily. Tested on emulator.
- **v12:** last version passed on the POCO.
- **v13:** grill-flame padlock, patch note cards, RUSH! transition.
  Not tested on the POCO.
- **v14:** current. Christmas theme (1 Dec to 6 Jan, can be turned off).
  Checked in desktop browser only.

## Rules
1. One agent edits `ihaw_rush.html` at a time.
2. Pull the latest file before starting.
3. Don't wrap `start()` or `end()` again; add steps to their lists.
4. Keep old saves working, including the `ihawL1` key.
5. Daily Shift is the same for every player.
6. Sign changes in the code. List what you tested and what you didn't.
7. The Director accepts criticism, so say when something will hurt the game.

## Decided
- Genre: Casual / Simulation (time-management restaurant game).
- Drinks and sawsawan can be thrown away. Inferno fines ₱20 per drink.
- Landscape only.
- New map approved: Sunset Coast Road, levels 11-20.
- Daily Shift ignores shop bonuses and always allows moving guests.
- New players unlock Endless and Daily with 1 star on Level 1.
- Emulator testing is fine; POCO for major changes.

## Open
- Patch notes must respect the season (fix before 7 January).
- Show all notes newer than the last version seen.
- Menu overlaps at 480x270.
- v15: level decor 1 to 10, guest outfits, Christmas event mode.
- v13 and v14 need phone testing; re-export the icon without the hat line.
- Table 6 may lower strong players' 2★ (simulated). Leading option:
  flat ₱25 on levels 7–10. Not approved.
- Goal changes on hold until the Director's Inferno run.
- Should one finished slot unlock modes in all slots?
- Test Quit in the real app wrapper.
- No restore option for damaged-save backups.
- Offline play from a web link.
