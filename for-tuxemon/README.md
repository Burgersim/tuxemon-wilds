# For Tuxemon: follower sprites and German descriptions

Made for [Tuxemon Wilds](https://github.com/Burgersim/tuxemon-wilds) from Tuxemon's monster
designs and given back to the [Tuxemon project](https://github.com/Tuxemon/Tuxemon)
(see [Tuxemon issue 3674](https://github.com/Tuxemon/Tuxemon/issues/3674)).

**Licence:** CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/), like the
designs they are based on.
**Credit:** Burgersim (Tuxemon Wilds), based on Tuxemon's monster designs; the original
artist of each monster as listed in Tuxemon's `ATTRIBUTIONS.md`.

## Follower sprites (`followers/<slug>.png`)

Overworld walking sprites for all 393 numbered Tuxemon, one sheet per monster, named by
Tuxemon's slug.

- **Layout:** 4 × 4 frames. Rows from the top: walking down, up, left, right (right is the
  left row mirrored). Columns: stand, step A, stand, step B.
- **Frame size:** 16, 24 or 32 px square, by the monster's height (up to about 1.8 m
  16 px, up to about 4 m 24 px, above that 32 px); a sheet is 64, 96 or 128 px wide.
  A 16 × 20 px human figure is about 1.7 m tall at this scale.
- **Style:** chibi (big head, small body, few colours), outlines in a dark shade of the
  part they border.

**How they were made, so you can decide whether they fit your rules:** they were made
with AI help. For many monsters, PixelLab (an AI pixel-art tool) first turned the
battle sprite into rough views from several sides. Those views were only templates and
weren't used themselves. Every sheet was then drawn pixel by pixel as a text "letter
picture" (one letter per pixel) by Claude, Anthropic's AI assistant, under Burgersim's
direction, and rendered from that. Close relatives often share a body with
other colours.

## German descriptions

German Tuxepedia texts for all 393 species, written new rather than translated word for
word (Tuxemon's German file had gaps and mixed pronouns). A monster is always "es", and
names are in normal case (Miesel, not MIESEL). They were written with Claude's help.

- `descriptions_de.po`: in the `msgid "<slug>_description"` form of
  `mods/tuxemon/l18n/de_DE/LC_MESSAGES/base.po`.
- `descriptions_de.json`: the same texts as `{slug: text}`.
- `names_de.json`: our German monster names (`{slug: name}`; 199 keep the English name).
  The descriptions name other monsters by these German names ("Bausand", "Meisling"); with
  Tuxemon's English names, those few words need swapping.
