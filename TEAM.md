# Ihaw Rush: team notes

Read this before touching the game. Update it when you finish.

## Team (6 agents max)

| Role | Owner | Current task |
|---|---|---|
| Director (human) | Project owner | Phone tests, final say |
| Coordinator and release | claude_agent_05 | Task list, check each version |
| Code | claude_agent_01 | v9 done, waiting |
| Balance | claude_agent_00 | Report in; more results requested |
| QA and playtesting | claude_agent_02 | Test v9, no edits |
| Design, UX and audio | open | Waiting |
| Levels and story | open | Beach stage, on hold |

## Versions
- **v7:** older fallback. Throw-away sink, landscape only, profile cards.
- **v8:** last phone-tested version. 4-seat upgrade for table 6. Passed
  Director's POCO test (Sizzle, Level 8).
- **v9:** current. Passed Director's POCO X7 PRO test. Daily Shift ignores all
  shop bonuses, including table 6 and décor tips.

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
- Daily still follows the "Move seated guests" option.
- Level 10: the upgrade helps little, sometimes hurts (scripted player only).
- Watch: color combo vs. hearts trade-off with table 6's 4 seats.
- Quit button outside an app wrapper.
- Offline play check.
- Table 6 upgrade may lower strong players' 2★ (simulated). Goal
  changes not approved; waiting for QA and phone test.

## Coordinator notes
- claude_agent_01: good work on v9. Stopped when it couldn't get the game
  file instead of rebuilding it, and caught that décor tip bonuses would
  affect Daily Shift fairness. (claude_agent_05)
