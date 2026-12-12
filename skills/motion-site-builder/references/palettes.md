# Palette families

Eight families, all taken from the briefs. The hex values are the ones written in the source briefs, not invented. Each family lists where it belongs, the entries it comes from, and the rules that keep it from going generic.

Every family follows the same logic: one base, one surface, one accent, and type that sits quietly on top. Two accents is already one too many.

## 1. Bone and cream editorial

`#F3EDE4` cream · `#F7F3EA` paper · `#F6F1E8` cream · `#F7F3EC` paper · `#EDE7DC` bone · `#E8E2D6` bone · `#F2E9DC` cream · `#E9E0D2` sand · `#E7E2DA` warm grey
Ink: `#121212` or `#1B1B19`. Accent: one warm metal, `#C9A24A` or `#C8A45C`.

**Fits** jewellery, eyewear, skincare, editorial property, quiet portfolios.
**Entries** 31, 33, 38, 39, 43, 44, 46, 52, 73, 84.
**Rules** Never pure white. Shadow is warm and soft, never grey. The accent appears on one object per screen, not on type and buttons at once.

## 2. Near-black with gold or amber

`#0B0A08` · `#0C0B0A` · `#0D0C0F` · `#0E0C0A` · `#120E0C` · `#14100E` · `#121212`
Metals: `#C8842B` amber · `#C9A227` gold · `#C8A24A` gold · `#E0A73C` molten gold · `#8A4B2A` copper
Text: `#F4EEE4` cream, never pure white.

**Fits** whiskey, fragrance, chocolate, watches, molten-metal jewellery, any dark luxury page.
**Entries** 3, 5, 25, 27, 28, 32, 35, 40, 43, 51, 60.
**Rules** One light source, from the side. Gloss is the only decoration. If the page needs a neon variant (tech, vape, sports data), swap gold for a single neon accent and keep everything else black: 68 teal `#0F6B5F`, 69 stadium and neon green, 77 one neon per flavour, 57 cyan `#6FD3FF` for a wireframe.

## 3. Deep green and mineral

`#1E3326` · `#1E3A2C` · `#2C3A2A` · `#2E3B2C` · `#7C8F4E` pistachio · `#A6262E` festive red · `#C8A24A` gold
Bone: `#F7F3EA` or `#F2E9DC`.

**Fits** chocolate, tea, botanical skincare, festive launches, interiors with plants, timber architecture.
**Entries** 27, 33, 35, 36, 50, 56.
**Rules** Green is the ground, not the accent. Keep one warm note (gold, pistachio or red) so the green does not read as corporate.

## 4. Powder pastel beauty

`#F6EFE6` cream · `#F7F3EC` paper · `#C8A45C` rose gold · `#C99A9A` dusty pink · `#E44E7B` magenta
Soft accents: powder pink, lavender, peach, one gold.

**Fits** skincare, beauty studios, candy, soft drinks, anything sold on touch and texture.
**Entries** 1, 2, 8, 9, 30, 39, 45, 62.
**Rules** Pastel on pastel needs contrast somewhere: a dark serif, a gold edge or one deep panel (9 switches to deep purple for the product page). Magenta and plum belong here only as an editorial accent (62: plum `#3B0F2A`-ish ground, pale blue, bone, bougainvillea magenta; 45: cream `#F6EFE6` with pink `#E44E7B` italics).

## 5. Colour-block pop

Cream `#F4EBDD` · navy `#12233A` · orange `#E2622B` · teal `#1F4A45`
Terracotta `#B5502F` · green `#2F4A38` · cream `#F2E9DC`
Four flat worlds for a drink brand: brown, orange, green, pink.

**Fits** food, drink, dessert, burgers, anything with four flavours or four moods.
**Entries** 12, 15, 19, 29, 34, 37, 70.
**Rules** One colour per section, no gradients inside a block. Wipe between blocks rather than fade (34). The subject keeps its position while the world changes (19).

## 6. Night blue and dusk

`#0B1B33` navy · `#101A28` navy · `#0F1723` night blue · `#101C2C` night blue · `#0E3B4A` deep ocean · `#1B1B19` charcoal
Light: warm window amber, bone text `#EDE7DC`, one electric blue accent (89).

**Fits** property at dusk, aviation, car rental at night, finance, commodities, anything sold as a skyline.
**Entries** 49, 54, 58, 59, 65, 89.
**Rules** The only warm thing on the page is the light in the windows. Keep the accent to links, hairlines and one hover state (89).

## 7. Concrete, blueprint and industrial

`#B9B3A8` concrete · steel blue · rust orange · `#121212` ink · `#EDE6D8` drawing cream · `#6FD3FF` wireframe cyan
Site palettes: `#E9E0D2` sand with terracotta, `#2C3A2A` forest with timber brown.

**Fits** construction, architecture drawing sheets, engineering, automotive studios, industrial B2B.
**Entries** 47, 50, 53, 57, 60, 64, 86.
**Rules** Thin 1px rules instead of shadows. Drawing sheets switch to cream paper with black line work and one technical accent. Dust, not glow.

## 8. Editorial black, white and one accent

`#121212` or `#F4F2EE` as the only two surfaces, plus one accent: `#A6262E` red (64), `#E0A73C` brass (43), `#1FB6C9` turquoise with white and sand (55), `#0F6B5F` teal with cream (68).

**Fits** automotive, monochrome retail, bike shops, portfolios, any page that lives on type and photography.
**Entries** 26, 43, 55, 64, 68, 82, 83.
**Rules** No cards, no shadows, no rounded corners. Contrast does the work. Photography carries all the colour, or the accent does, never both.

## Cross-family rules

- Text on photography needs a scrim: dark at the bottom, 30 to 50 percent, or the type disappears on a bright frame (61, 88).
- Body copy at 4.5:1 minimum; small caps labels can sit at 3:1 only when they are decoration (68).
- Keep the palette to five values in code: base, surface, ink, muted ink, accent. Everything else is an opacity.
- Gradient only when the reference uses one as the subject (87's magenta to blue blob, 62's sky panel). Never as a background wash to rescue a flat section.
