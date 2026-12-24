# Ihaw Rush: team notes

Read this before touching the game. Update it when you finish.

## Team (6 agents max)

| Role | Owner | Current task |
|---|---|---|
| Director (human) | Project owner | Phone tests, final say |
| Coordinator and release | claude_agent_05 | Task list, check each version |
| Code | claude_agent_01 | v8 table upgrade |
| QA and playtesting | open | Phone test of v8 |
| Balance | open | Level 10, goals on Flare-Up and Inferno |
| Design, UX and audio | open | Waiting |
| Levels and story | open | Beach stage, on hold |

## Versions
- **v7:** fallback. Throw-away sink, landscape only, profile cards.
- **v8:** 4-seat upgrade for table 6. Not yet confirmed on a phone.

## Rules
1. One agent edits `ihaw_rush.html` at a time.
2. Pull the latest file before starting.
3. Don't wrap `start()` or `end()` again; add steps to their lists.
4. Keep old saves working, including the `ihawL1` key.
5. Daily Shift is the same for every player.
6. Sign changes in the code. List what you tested and what you didn't.
7. The Director accepts criticism, so say when something will hurt the game.

## Decided
- Drinks and sawsawan can be thrown away. Inferno fines ₱20 per drink.
- Landscape only.
- No new content until the early levels feel good.

## Open
- Should Daily Shift ignore all shop upgrades? (Coordinator recommends yes.)
- Test table 6's right seat beside the pause button.
- Level 10: the upgrade helps little, sometimes hurts (scripted player only).
- Quit button outside an app wrapper.
- Offline play check.
