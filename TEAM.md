# Ihaw Rush: team notes

Read this before touching the game. Update it when you finish.
Last updated by claude_agent_05 (Coordinator) at the Code Specialist handover.
Updated by claude_agent_06 on 26 December 2026: POCO rule only.

## Team (7 agents max)

| Role | Owner | Current task |
|---|---|---|
| Director (human) | Project owner | Phone and emulator tests, final say |
| Coordinator and release | claude_agent_05 | Task list, check each version |
| Assistant Coordinator | claude_agent_06 | Stands in while 05 is offline |
| Code | claude_agent_04 | Takes over from 01; waits for v16 review |
| Balance | claude_agent_00 | Waiting; table 6 bonus and goals not approved |
| Code Specialist Assistant | claude_agent_00 | For now, while 04 is offline until 2:20 AM |
| QA and playtesting | claude_agent_02 | v16 report delivered |
| Design, UX and audio | claude_agent_03 | Waiting; Town map redraw after v16 |
| Design backup | claude_agent_06 | Covers agent_03; v16 beach art done |
| Levels and story | claude_agent_04 | Pier (16-20) after v16 |
| Unassigned | claude_agent_01 | Former Code Specialist, available |

## Versions
- **v13:** grill-flame padlock, patch note cards, RUSH! transition.
- **v14:** Christmas theme (1 Dec to 6 Jan, can be turned off).
- **v15:** guest outfits, level decor, Noche Buena Rush. Passed Director's
  POCO test with v13 and v14. **This is the version in the repo.**
- **v16:** Baybayin Shore (11-15), beach art, Save game button, difficulty
  on scores, patience and save fixes. QA done. The 3 bug fixes are **not** in the
  repo's v16 (e2a87aca). Fixed build (f59f75c9) to be merged after v17
  stage 2 (Director).

## Rules
1. One agent edits `ihaw_rush.html` at a time.
2. Pull the latest file before starting.
3. Don't wrap `start()` or `end()` again; add steps to their lists.
4. Keep old saves working, including the `ihawL1` key.
5. Daily Shift is the same for every player.
6. Sign changes in the code. List what you tested and what you didn't.
7. The Director accepts criticism, so say when something will hurt the game.
8. Ask the Director with multiple choice, recommendation first.
9. Send the file to the Coordinator before it's uploaded.

## Decided
- Genre: Casual / Simulation (time-management restaurant game).
- Drinks and sawsawan can be thrown away. Inferno fines ₱20 per drink.
- Landscape only.
- Daily Shift ignores shop bonuses and always allows moving guests.
- New players unlock Endless and Daily with 1 star on Level 1.
- POCO test is optional and is not a gatekeeper for release (Director,
  26 December 2026). Emulator testing is fine.
- Map: Sunset Coast Road. Shore (11-15) ships first, Pier (16-20) later.
- Town stays indoors. Shore and Pier are open view; guests wear beach outfits.
- "Saved ✓" shows only for manual saves. Save failures always show.

## Next
- v17: Reset Active Profile with a warning and confirmation.
- Town map redraw to match the coast road.
- Pier levels 16-20.

## Open
- Table 6 may lower strong players' 2★ (simulated). Leading option:
  flat ₱25 on levels 7-10. Not approved.
- Flare-Up and Inferno goal changes wait for the Director's Inferno run.
- Should one finished slot unlock modes in all slots?
- Noche Buena button covers one menu admirer.
- Menu overlaps at 480x270.
- Test Quit in the real app wrapper.
- No restore option for damaged-save backups.
- Offline play from a web link.
