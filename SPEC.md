# Color the World: SPEC

A puzzle-and-trivia game where you build national flags from chunky toy pieces on a wooden pegboard, then guess the country.

Status: **Step 3, four game modes (Easy / Medium / Expert / Historical Flags).** Items marked ⏳ are still to be decided by Cris.

## Core loop
1. A flag board appears. Some slots may already be filled in; the rest are grey.
2. Drag pieces from the tray onto the board, or tap a piece and then tap a slot.
   - The piece fits (same color and same shape) → it locks in with a "pop".
   - It doesn't fit → it bounces back to the tray and counts as a mistake.
3. Once every slot is filled, the **Guess the country!** button unlocks.
4. Choose the right country from 4 options to earn stars and coins, then go to the next level.

## Screens
- **Title:** logo, a demo flag that builds itself, Play (continues at your highest unlocked level), Levels.
- **Levels:** a grid of levels across the four modes. Finished levels show their flag and stars. Locked levels show a padlock.
- **Game:** level pill, progress bar, coins, stars, help/sound buttons, board, instruction ribbon, tray, Undo / Redo / Hint / Skip buttons, Guess button.
- **Modals:** guessing quiz, level complete, skip confirmation, how to play.

## Mechanics
- **Pieces** are named by color + shape. The shapes are horizontal stripe, upright stripe, block, circle, star, triangle and diamond. A piece fits any empty slot that has the same color and shape, so any red stripe can go in any red-stripe slot.
- **Layers:** flags with overlapping parts (a cross on a background, a circle on a field) accept a piece dropped anywhere over its slot, even where another piece covers it.
- **Tray:** one tile per needed color+shape, with a ×N count. From level 8, decoy tiles that don't belong to the flag are mixed in.
- **Undo / Redo:** these work only on pieces you placed. Pieces that started on the board can't be undone. Undo is locked once the flag is complete.
- **Hint:** places one correct piece for you. Costs coins.
- **Skip:** after a confirmation, moves to the next level with no stars ⏳.

## Difficulty curve (all values in CONFIG)
| What | Level 1 | Gradually | Expert |
|---|---|---|---|
| Pre-filled pieces | 70% | goes down | 0% from level 20 |
| Guide bubble (preview) | off | — | off (Fix 1: it gave the answer away; `previewUntilLevel: 0`) |
| ×N counts in the tray | shown | — | hidden from level 21 |
| Decoy pieces | 0 | starts at level 8 | up to 8 |
| Flag complexity | 2–3 stripes | stars, crosses, triangles | Greece, Norway, Iceland, Philippines |

## Scoring
- You start each level with 3 stars. You lose 1 star for every 3 bad drops in Easy/Medium (every 2 in Expert) and 1 star for each wrong guess. Easy and Medium always keep at least 1 star. In Expert, stars can reach 0; the player can continue playing, but if they finish with 0 stars they must retry the same level. A 0-star Expert attempt gives no coins and does not unlock the next level.
- Coins: 10 per star earned. You start the game with 30. A hint costs 10.
- Progress is saved in the browser (localStorage). If the browser blocks storage, the game still plays.

## Flags (44, in level order)
France, Italy, Germany, Japan, Ukraine, Ireland, Russia, Netherlands, Belgium, Austria, Bangladesh, Poland, Nigeria, Peru, Colombia, Chile, Hungary, Côte d'Ivoire, Vietnam, Sweden, Switzerland, Estonia, Romania, Somalia, Thailand, Argentina, Ghana, Denmark, Czechia, Laos, Brazil, Finland, Panama, Republic of the Congo, Cuba, Kuwait, United Arab Emirates, Jamaica, Türkiye, Greece, Norway, Iceland, Philippines, United States.

Flags with emblems or complex artwork (UK, New Zealand, Canada, Mexico…) are left out of v1 ⏳.

## Art and sound
- A toy look: a sky-blue world, a wooden pegboard with peg holes, and plastic pieces with a bevel and a shadow (an SVG filter). Fonts are Lilita One and Fredoka.
- Short synthesized sound effects (WebAudio) for picking up, placing, mistakes and finishing a level. There is a mute button.
- Confetti plays when a flag is finished.

## Files
- `index.html`: the whole game in one file (~750 lines), in this order: CONFIG (including `CONFIG.modes`) and COLORS, flag data (`FLAGS` modern, `HIST` historical, `FACTS` = facts for the win screen, `MODE_FLAGS` = which flags go in each mode and in what order), drawing helpers, save (`progress[mode]`, with migration from the Step 1 save), sound, screens (title, modes, levels with tabs), game logic, input (drag and tap), quiz and win screen.

## Step 2: game modes ✅ approved and built

### What changes for the player
- **Play → choose a mode.** There's a new screen with 4 big cards: **Easy**, **Medium** and **Expert**. Each card shows its progress (e.g. "4 / 15 flags", stars earned).
- Each mode has its **own levels, stars and progress**. **Coins** are shared across all modes.
- The **Levels** screen gets 3 tabs (Easy / Medium / Expert).
- The HUD shows the mode: "Easy · Level 3".
- All 4 modes are open from the start (decided by Cris).

### Mode rules (all values in CONFIG, one block per mode)
| | Easy | Medium | Expert |
|---|---|---|---|
| Flags | simple: 2–3 stripes, one circle | stars, crosses, triangles | the hardest flags + historical flags |
| Levels | 15 | 15 | 22 (14 modern + 8 historical) |
| Pieces already placed | 70% → 30% | 40% → 0% | 0%, blank from the start |
| ×N counts in the tray | yes | yes | no |
| Decoy pieces | none | 0 → 3 | 4 → 8 |
| Star loss | every 3 bad drops | every 3 | every 2; can reach 0 and must retry if finished with 0 |

**Easy (24):** France, Italy, Germany, Japan, Ukraine, Ireland, Russia, Netherlands, Belgium, Austria, Bangladesh, Poland, Nigeria, Peru, Hungary, United States.

**Medium (22):** Colombia, Chile, Côte d'Ivoire, Vietnam, Sweden, Switzerland, Estonia, Romania, Somalia, Thailand, Argentina, Ghana, Denmark, Czechia, Laos.

**Expert, modern/territory (19):** Brazil, Finland, Panama, Republic of the Congo, Cuba, Kuwait, United Arab Emirates, Jamaica, Türkiye, Greece, Norway, Iceland, Philippines, Guam, American Samoa, Bermuda, Cayman Islands, Macau, Western Sahara.

**Historical Flags (16):** the original eight historical flags plus Soviet Union, Yugoslavia, Czechoslovakia, East Germany, Ottoman Empire, Austria-Hungary, Kingdom of Hawaii and Qing Dynasty.
| Flag | Years | Pieces |
|---|---|---|
| Republic of Texas | 1839–1845 | blue upright stripe + white star, white and red stripes |
| Russian Empire | 1858–1883 | black, yellow and white stripes |
| Papal States | 1808–1870 | yellow and white upright stripes |
| Kingdom of Hejaz | 1917–1920 | black, green and white stripes + red triangle |
| Burma | 1948–1974 | red field, blue canton, 1 big + 5 small white stars |
| Kingdom of Libya | 1951–1969 | red, black and green stripes + white crescent and star |
| Tanganyika | 1961–1964 | green, yellow, black, yellow, green stripes |
| Upper Volta | 1959–1984 | black, white and red stripes |

- Historical flags get a small **"Historical"** badge on the board.
- In the quiz, the answer and the result screen show the years, e.g. "Republic of Texas (1839–1845)". The wrong answers mix historical and modern names.
- **Rule for historical flags:** none that are offensive or tied to hate or oppression (no Nazi, Confederate, apartheid-era South Africa or Rhodesia flags, etc.).

### Technical notes
- FLAGS is split into `MODES = {easy:[…], medium:[…], expert:[…]}`, and each flag can carry `years` and `historical:true`.
- The save becomes `progress[mode] = {unlocked, best}`. Progress already saved is carried over by flag name, so nothing is lost.
- It should stay under ~1,000 lines, so it remains a single HTML file.

### Decisions
- Modes open from the start: **yes** (Cris).
- Flag split and historical list: built as proposed. They can still be changed in `MODE_FLAGS` / `HIST` ⏳.

## Pending decisions ⏳
1. Skip: free (current), or should it cost coins?
2. Hint: place one piece (current), or something else? (Showing the flag isn't an option, because it gives the answer away.)
3. Guessing: 4 multiple-choice options (current), or typing the name for expert levels?
4. Should a 3-star level be replayable to earn coins again? (Currently it does pay out again.)
5. More flags with emblems: as simplified pieces, or leave them out?
6. A real 3D look (tilted board / WebGL), or keep the current "flat 3D" style?

## Changelog
- **Step 1:** first playable version. 44 levels, drag and tap, layers, decoys, preview up to level 12, guessing quiz, stars/coins, undo/redo/hint/skip, saving, sound, confetti.
- **Fix 2:** renamed the game from Flag Craft to **Color the World** (title, logo, README). The repo will be `crisai2026/color-the-world`. The internal save key stays `flagcraft-v1` so nobody loses their progress.
- **Step 2b:** fun facts. After a correct guess, the win screen shows a card for every flag (all 52) with when it was adopted, what it means, and a fun fact. The data is in `FACTS` (one line per flag). The win screen is more compact (stars + coins on one row) and scrolls on small screens.
- **Step 2:** modes. New Choose a mode screen, Levels screen with tabs, "Easy · 3" in the HUD, per-mode CONFIG (pieces already placed, decoys, ×N counts, bad drops per star), 8 historical flags in the separate Historical Flags mode with a badge and their years in the quiz and on the win screen. Progress saved in Step 1 is moved into its mode by flag name.
- **Fix 1:** removed the finished-flag preview bubble at the top because it gave away the answer (`CONFIG.previewUntilLevel = 0`). The ribbon and the How to play text now explain the difficulty through how many pieces start on the board.

### Expert zero-star retry rule
- Expert stars can drop to 0; Easy and Medium still have a 1-star minimum.
- Players may continue the current Expert attempt after reaching 0 stars. If they correctly finish the flag and quiz with 0 stars, the level result asks them to retry.
- A 0-star Expert attempt awards no coins, records no completion, and does not unlock the next level.


## Achievements (December 2026)
The title screen includes an Achievements button and a dedicated achievement collection screen. Locked achievements show a lock; unlocked achievements show their icon and status. Unlock status is calculated from completed level progress and therefore persists with the existing saved progress.

| Achievement | Requirement |
|---|---|
| Easy Does It | Complete your first Easy level |
| Easy Peasy | Complete all Easy levels |
| Another Step Up | Complete your first Medium level |
| Not Too Hard, Not Too Easy | Complete all Medium levels |
| This Is Where the Fun Begins | Complete your first Expert level |
| You Seem Pretty Good with Flags | Complete all Expert levels |
| Are You Sure You Didn't Use Wikipedia? | Complete every level across all difficulties |

The achievement list is intentionally designed to be expandable in future updates.
