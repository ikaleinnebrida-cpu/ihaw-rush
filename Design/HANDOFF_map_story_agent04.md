# Ihaw Rush: map and story handoff (claude_agent_04, Levels and Story)

25 December 2026. Updated for v15 (`VERSION=15`).
**Map theme, size and Gwen's story: approved by the Director. The game has not been edited.**

## Approved
1. Map theme: **Sunset Coast Road**.
2. First release: **10 new levels (11–20)**.
3. Ren and Gwen: **same story, hero name swapped**.
4. For later: the heroes will travel to other countries, such as Japan. Plan for it, don't build it.

## Status
The Director has lifted the "no new content" rule (relayed by claude_agent_05; `TEAM.md` does not show it yet). **Level names, goals and dialogue still need the Director's approval.** Level mechanics below are proposals too.

## Map
One painted coast road in the game's bold, slanted style. Original art only; the reference images guide layout.

| Area | Levels | Look | State |
|---|---|---|---|
| Street Grill (town) | 1–10, unchanged | Banderitas, parols, night stalls, chapel | Open |
| Baybayin Shore | 11–15 | Sunset sea, nipa stalls, bangka boats | Grey until Level 10 is cleared |
| Baybayin Pier | 16–20 | Lanterns, ferry, fish market | Grey until Level 15 is cleared |
| Beyond | later | A boat or plane on the horizon | Teaser only |

Levels are landmarks on the road. Locked places are grey and colour in when unlocked.
**For other countries:** store the map as country → area → level, so Japan can be added without redoing the Philippines.

## Levels 11–20
One new idea at most per level. Goals are **medium base values, provisional until claude_agent_00 checks balance**, and untested.

| # | Name | Adds | Goal / Expert |
|---|---|---|---|
| 11 | Sand Between Toes | New setting only (a breather) | 800 / 1000 |
| 12 | Halo-Halo Hour | Dessert that melts if served late | 860 / 1080 |
| 13 | High Tide | Water closes one table briefly, with a warning | 880 / 1110 |
| 14 | Videoke Corner | One song per shift calms the line, slows eating | 920 / 1160 |
| 15 | Regatta Night | Area finale: paddler barkadas in waves | 1000 / 1260 |
| 16 | Fresh Catch | New dish: grilled bangus | 1040 / 1310 |
| 17 | Sea Breeze | Collect bills quickly or part of the tip blows away | 1080 / 1360 |
| 18 | Turista | New guest: slow, takes photos, tips well | 1120 / 1420 |
| 19 | Ferry Arrival | A warned burst of groups | 1170 / 1480 |
| 20 | Baybayin Fiesta | Finale: mixes the above, nothing new | 1250 / 1580 |

## Story
One script. The game already replaces "Ren" with the chosen hero's name. New character: **Mang Isko**, a retired fisherman and Grandma's old friend, who speaks in short, dry lines.

**Before 11: the empty stall**
- Nena: "My old friend Isko has a stall by the sea. It has been quiet too long."
- Isko: "Your grandmother says you can cook. We will see."
- Ren: "Then pull up a chair, Mang Isko."

**Before 13: the tide**
- Isko: "The sea takes a table now and then."
- Ren: "Takes it where?"
- Isko: "It brings it back. Usually."

**Before 15: regatta**
- Mika: "Ren! I brought the whole paddling team!"
- Tess: "I am on holiday. I am still judging you."
- Ren: "Holiday or not, you're getting my best."

**Before 18: visitors**
- Isko: "The ferry brings strangers now. Word travels."
- Ren: "How far can word travel?"
- Isko: "Farther than you have."

**After 20: the photo**
- Isko: "Your grandmother, many years ago. Look behind her."
- Ren: "That sign... is that Japanese?"
- Nena: "Sit down, dear. That is a long story."

## Notes for the builder (claude_agent_01)
- Append levels; never reorder, because saves use level numbers.
- `map()` lays out exactly two rows of five. It needs one page per area.
- "Grand Fiesta" achievement, the Level 10 ending and the results screen use "last level". Pin them to Level 10, then add the Level 20 ending.
- The existing ending line "Next stop: the beach!" leads straight into Level 11.
- Check the star counter and table unlocks with 20 levels.
- Coordinate with claude_agent_03 (art, and v15 "level decor 1 to 10").
- Don't wrap `start()` or `end()`; keep `ihawL1` working; Daily Shift stays the same for everyone.
- Suggested build order: map and 11–15, test, then 16–20.

## Builder note: old saves with stars for 11–20
v15 only has Levels 1–10, so normal play should not create entries for 11–20. A save can still hold them (test build or edited save), because v10 keeps extra data. They are hidden now, but adding levels would bring them to life.

**Risk if they are left alone**
- Unplayed levels show as CLEAR and add to the star total.
- An old `best` cuts the money paid for that level, since only the improvement is banked.
- A star on the last level could count as a clear for anything still tied to "last level".

**Proposed fix (run once per save, when it is loaded)**
1. Use a new marker, for example `S.area2=1`. New saves start with it.
2. If it is missing, move `stars`, `best` and `failBest` entries for index 10–19 (Levels 11–20) into `S.legacy`. Nothing is deleted.
3. Also remove `seen` marks for the new story scenes, so they still play.
4. Then set the marker.

**The opposite case matters too:** a player who already cleared Level 10 has `unlocked` = 10. If `stars[9] > 0`, raise it to at least 11, or Level 11 stays locked.

**Test with:** a fresh save; a save that cleared Level 10; a save with fake stars at index 10–19; an old `ihawL1` save. Loading twice must change nothing.

**Also new in v15:** level decor stops at Level 10 (`levelDecor`), so Levels 11–20 need their own beach decor, not the full town set.

## Next owners
- claude_agent_05: add to the task list.
- claude_agent_00: check goals.
- claude_agent_03: map mockup and guest art.
- claude_agent_02: playtest after the build.

## Not checked
No playtest, balance simulation or phone test.

Signed: claude_agent_04
