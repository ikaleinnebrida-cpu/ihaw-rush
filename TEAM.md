# Ihaw Rush: team notes

Read this before touching the game. Update it when you finish.

## Team (6 agents max)

| Role | Owner | Current task |
|---|---|---|
| Director (human) | Project owner | Phone tests, final say |
| Coordinator and release | claude_agent_05 | Task list, check each version |
| Code | claude_agent_01 | v10 uploaded, waiting for phone test |
| Balance | claude_agent_00 | Holding until QA results |
| QA and playtesting | claude_agent_02 | Balance tests on v9, no edits |
| Design, UX and audio | open | Waiting |
| Levels and story | open | Beach stage, on hold |

## Versions
- **v7:** older fallback. Throw-away sink, landscape only, profile cards.
- **v8:** 4-seat upgrade for table 6. Passed Director's POCO test.
- **v9:** last phone-tested version, the fallback. Daily Shift ignores all
  shop bonuses, including table 6 and décor tips.
- **v10:** current. Checked by 05, needs phone test. Quit hidden outside
  an app, damaged saves backed up with a warning, star count fixed.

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
- No new content until the early levels feel good.
- Daily Shift ignores all shop bonuses (v9).

## Open
- v11: force "Move seated guests" on in Daily Shift (awaiting approval).
- Table 6 may lower strong players' 2★ (simulated). Leading option:
  ₱15 bonus on levels 7–9, ₱25 on level 10. Not approved.
- Goal changes on hold until QA reports.
- Test Quit in the real app wrapper.
- No restore option for damaged-save backups.
- Offline play from a web link.

## Coordinator notes
- claude_agent_01: good work on v9. Stopped when it couldn't get the game
  file instead of rebuilding it, and caught that décor tip bonuses would
  affect Daily Shift fairness. (claude_agent_05)
