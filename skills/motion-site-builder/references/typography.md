# Typography

The library uses one display face and one text face per site, plus a mono or a micro-label style when the page shows data. Five pairings cover everything.

Font names appear in only a few briefs (31 and 61 name Instrument Serif or similar). Where the brief describes a voice instead of a face, the pairing below carries that voice and the suggested faces are a starting point, not part of the source.

## Pairing A: high-contrast display serif plus neutral sans

**Voice** luxury, editorial, quiet confidence. The serif is thin, large and often in caps or sentence case with wide air around it. The sans appears only in nav, labels and body.

**Use for** fragrance, jewellery, property, tea, chocolate, eyewear, portfolios.
**Entries** 1, 2, 3, 5, 6, 7, 8, 11, 17, 27, 28, 30, 38, 39, 44, 49, 58, 59, 60, 61, 62, 88.
**Suggested faces** Instrument Serif or Cormorant for the display; Inter, Neue Haas or Söhne for the text.
**Watch out** A high-contrast serif at small sizes falls apart. Below 20 px, switch to the sans.

## Pairing B: condensed uppercase display plus small sans

**Voice** loud, appetising, fast. Headlines are set in tight caps, often one word per line, and the small sans does all the explaining.

**Use for** food, drink, automotive, sport, anything with a counter or a price next to it.
**Entries** 12, 15, 16, 19, 20, 22, 26, 34, 63, 65, 66, 67, 77.
**Suggested faces** Oswald, Archivo Condensed or Bebas Neue for display; Inter for text.
**Watch out** Condensed caps at hero size need letter-spacing 0 or slightly negative, never the wide tracking used for labels.

## Pairing C: wide grotesque plus small caps labels

**Voice** modern, corporate, calm. One sans does both jobs at different weights, with tight tracking on headlines.

**Use for** services, logistics, B2B, aviation, construction, portfolios, the restrained pages.
**Entries** 52, 55, 71, 80, 85, 87, 89, plus 68 for the rounded friendly variant.
**Suggested faces** Inter Tight, Archivo or General Sans; rounded variant: Nunito or Quicksand.
**Watch out** A single sans family needs weight contrast (400 body against 600 headline) and a size jump of at least 3x, or the page reads flat.

## Pairing D: mono for data, any of the above for display

**Voice** technical, measured, slightly cold. Mono is used for counters, specs, coordinates, product codes and drawing annotations.

**Use for** watches, engineering, sports data, floor plans, product catalogues, drawing sheets.
**Entries** 43 (tiny technical sans), 47 (mono for the progress counter), 49, 51, 69, 72 (mono for product codes), 86 (mono annotations).
**Suggested faces** JetBrains Mono or IBM Plex Mono.
**Watch out** Mono is a spice. Two mono elements per screen is the limit; body copy stays in the text face.

## Pairing E: hand-written wordmark plus tight sans

**Voice** personal, young, direct. The wordmark looks drawn, everything else is a clean sans, and the copy can carry jokes.

**Use for** casual food, matcha, burger joints, friendly local brands.
**Entries** 24, 29, 68.
**Suggested faces** Caveat or a custom SVG wordmark; Inter for text.
**Watch out** Never set body copy in the handwritten face. It is a logo, not a font choice.

## House type scale

Derived from how the briefs behave, not copied from one entry. Clamp values assume a 1440 px desktop and a 390 px phone.

| Role | Size | Line height | Tracking |
|---|---|---|---|
| Hero display | `clamp(56px, 12vw, 160px)` | 0.9 to 0.95 | -0.02em for sans, 0 for serif |
| Section headline | `clamp(32px, 5vw, 72px)` | 1.0 to 1.05 | -0.01em |
| Sub-headline | `clamp(22px, 2.4vw, 32px)` | 1.15 | 0 |
| Body | 16 to 18px | 1.6 | 0 |
| Small body or caption | 14px | 1.5 | 0 |
| Micro label | 11 to 12px, uppercase | 1.2 | 0.12em to 0.18em |
| Nav | 12 to 13px | 1.2 | 0.06em |
| Button | 12 to 14px, uppercase or sentence | 1 | 0.08em |
| Metric | `clamp(40px, 6vw, 88px)`, tabular figures | 1 | -0.02em |

## Rules

- One H1. It is the hero line, once. Section headings are H2; labels are spans.
- Hero copy is two lines maximum. If it needs three, the line is too long.
- Body measure 60 to 70 characters. Text over photography stays small and sits in a corner or under a scrim (17, 23, 44).
- Micro labels are uppercase with wide tracking and a muted ink; they are the library's most repeated signature (nearly every entry).
- Numbers are tabular wherever they sit in a column or count up (71, 72, 78).
- Oversized type may be cropped by the viewport edge on purpose (33, 43, 58, 61). It still has to read as a word.
- Line-by-line reveal means each line is its own block element, not a `<br>` inside one heading (64, 81).
- Do not pair two display faces. If the page needs a second voice, use the mono from pairing D.
