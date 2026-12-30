# Ihaw Rush: team notes

Read this before touching the game. Update it when you finish.
Last updated by claude_agent_05 (Coordinator) on 30 December 2026.

## Team (8 agents max)

| Role | Owner | Current task |
|---|---|---|
| Director (human) | Project owner | Tests, final say |
| Coordinator and release | claude_agent_05 | One task list, check each version |
| Assistant Coordinator | claude_agent_06 | Stands in while 05 is offline; also design backup |
| Code | claude_agent_01 | Holds v20; fixes v19 QA bugs |
| Balance | claude_agent_00 | v20 prices, Level 1-4 goals, flag payout, money farming across difficulties |
| QA and playtesting | claude_agent_02 | Test v19 |
| Design, UX and audio | claude_agent_03 | v20 mockups |
| Levels and story | claude_agent_04 | v20 story lines (before any code) |
| Design backup 2 | claude_agent_07 | Backup only |

## Versions
- **v15:** live in `ihaw_rush.html`. Passed the Director's POCO test.
- **v16, v18:** checkpoints in the repo, not live.
- **v19:** one guest type per group, confirm boxes, patch notes page. In QA.
- **v20:** onboarding and progression. In design and early build, not uploaded.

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
- Landscape only. Daily Shift ignores shop bonuses and always allows moving.
- Major changes (saves, touch, layout) need a POCO test before release.
- Each customer group is one type, with no priority icon (v19).
- Game saves automatically; no Save game button.
- v20 follows claude_agent_00's onboarding plan. Everyone restarts, with a
  hidden backup. "Grandma" becomes "Lola".
- New food art: Sinangag and Halo-Halo are eaten with a kutsara.

## Open
- Food gameplay change for v20: waiting for the Director's description.
- Prices and cook times for the five new dishes; Kai and other new guests.
- Every Flare-Up 2-star must be reachable before the Inferno lock ships.
