# Oukoku no Grand Chef — English Patch (3DO)

An English translation of **王国のグランシェフ (Oukoku no Grand Chef)**, the 1996 Japanese 3DO cooking RPG. You play Fal, a young cook travelling the Gourmand Kingdom with Chomira the seasoning fairy, learning recipes and cooking your way toward the title of Grand Chef.

Every piece of on-screen text is in English, and an optional build adds English subtitles for the spoken dialogue.

![Title screen](screenshots/title.png)

![Story scene](screenshots/story-cathedral.png) ![Promotion](screenshots/story-promotion.png)
![Cooking result](screenshots/dish-result.png) ![Choice menu](screenshots/holy-water-menu.png)
![Door sign](screenshots/sign.png) ![Recipe obtained](screenshots/recipe-obtained.png)
![Exam scene](screenshots/story-tasty.png)

## Download

Get the patches from the [Releases](../../releases) page. There are two; pick one.

| Patch | What you get |
|---|---|
| **Oukoku no Grand Chef (English + Subtitles)** | All on-screen text in English, plus English subtitles for 3,577 voice lines (story scenes, shops, cooking, townsfolk) and the opening movie. Adds a small code patch to the game. **Recommended.** |
| **Oukoku no Grand Chef (English)** | All on-screen text in English, with no code changes. The dialogue stays spoken Japanese with no subtitles. |

## How to patch

1. You need your own disc image of the Japanese game: **Oukoku no Grand Chef (Japan).bin**, the single-track Redump-style image (CRC32 `8B29E14C`). This repo does not include the game.
2. Unzip the patch you downloaded and apply the `.bps` to the `.bin` with [Floating IPS (Flips)](https://www.romhacking.net/utilities/1040/) or [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). Save the result as a new `.bin`.
3. Copy the game's `.cue`, give it the same name as the new `.bin`, and change the `FILE` line inside it to the new `.bin` name.
4. Load the `.cue` in a 3DO emulator, such as RetroArch with the Opera core.

Patched CRC32 values: English `6F5ACD57`, English + Subtitles `0A1C5C09`.

## What's translated

- **Menus and windows:** every yes/no and choice prompt, shops, the item-obtained box, the save and load screens, the status and inventory screens, and rank names.
- **Places:** all 108 door signs and the 20 town loading screens.
- **Items:** every ingredient, seasoning, tool, key item, crystal and recipe, including the ingredient packaging icons.
- **Cooking:** the whole cooking screen (buttons, ingredient labels, seasoning lists, the stove heat window, measurements) and the finished-dish result panels.
- **Recipe book:** all 47 recipes and the 91 torn-page strips, rewritten as a proper cookbook with metric measures.
- **Battles:** the level-up message, the EXP/Gold reward box and the summon list.
- **Ending:** the staff roll, redrawn in English inside the ending movie.
- **Subtitles (Subtitles build only):** spoken lines are shown on a dark band at the bottom of the screen, and the opening movie has subtitles drawn into the video.

A few typos in the original game's English art are fixed too, such as "Recipie book" and "Spinach with Sesami Seeds Suace".

The title logo stays as the original art, since it already reads "Grand Chef".

## Names used

The setting is the **Gourmand Kingdom** and **Gourmand Castle**, with the towns **Chinois** and **Amphi**. The characters are **Fal** (the hero), **Chomira** (the seasoning fairy), **Lady Eva**, **Mr. Lee**, **Elder Dana**, **His Holiness Teeba**, **Baron Cloudy** and **Hattori**, the guardian spirit of cooking.

## Testing

Both builds were tested in the Opera 3DO emulator, and every screen was seen in English in-game:

- Every story scene, including the late-game bosses.
- Short townsfolk scenes in every area.
- All three movies.
- All six password menus.
- The cooking screen, the recipe book, and the result screen for all 37 dishes.
- All door signs and choice menus.
- Battles, from the reward windows to the summon list.

The patch hasn't been tried on real 3DO hardware yet. If you play it on a console or an ODE, please open an issue and say how it went.

## Notes

- The subtitles were made by running speech recognition on the game's voice clips, then translating and editing the lines by hand. Recognition sometimes mishears a word, so if a subtitle doesn't match what a character is saying, please open an issue with the scene.
- Password prompts offer English words that match the hints given in the dialogue.

## Reporting problems

Please open an [issue](../../issues) with a screenshot and roughly where you were in the game.

## Support

If you'd like to support my work, you can [buy me a coffee on Ko-fi](https://ko-fi.com/waifoof). It's completely optional: everything here stays free.
