# motion-websites

122 animated-site reels (WhatsApp, 17 Oct - 30 Dec 2026), each turned into a numbered pair of files: a **brief PDF** and the **video** of the reel. The briefs are written so Claude Code can rebuild the motion without watching the video.

## The skill (installs once)

`skills/motion-site-builder/` is a Claude Code skill built from these briefs. It holds the house style extracted from all 88: 14 section archetypes, 8 palette families, 5 type pairings, 12 motion recipes with the timings from the briefs, and an index of every entry. With it installed, Claude builds from the library without re-reading the PDFs.

```bash
git clone https://github.com/laurentiualinolteanu/Motion-website.git ~/Motion-website
mkdir -p ~/.claude/skills
ln -s ~/Motion-website/skills/motion-site-builder ~/.claude/skills/motion-site-builder
```

Then type `/motion-site-builder` in Claude Code, or just ask for an animated one-page site and it loads by itself. To skip the clone, copy the folder instead (`cp -r ~/Motion-website/skills/motion-site-builder ~/.claude/skills/`); the skill then reads the two or three briefs it needs from this repo on GitHub. Full steps: `skills/motion-site-builder/INSTALL.md`.

## What is in the folder

One numbered pair per entry, same number on both files, so they sort in the same order as the source list:

```
61. Brief Sable.pdf      61. Video Sable.mp4
62. Brief ERA Residences.pdf   62. Video ERA Residences.mp4
...
```

Read the pair as: **brief first, video next**. The brief is the text; the video is the motion reference (timing, easing, what actually moves).

## How to use it from Claude Code

```bash
git clone https://github.com/laurentiualinolteanu/Motion-website.git
cd Motion-website
ls "61."*                      # the pair for entry 61
```

Then ask for what you want with the number and the brand, for example:

> Read `61. Brief Sable.pdf`. Build the scroll animation it describes as a Next.js + GSAP page. Use `61. Video Sable.mp4` only to check timing and easing.

Page 1 of every brief has a paste-ready prompt (in English) describing the animation, section by section, with the scroll beats and the on-screen copy. Paste it as-is into Claude Code, or adapt it. When a value is uncertain (illegible on-screen text, a creator's claim), the brief says so instead of guessing.

To work on several at once, point Claude Code at the whole folder:

> Go through `motion-websites/`. For each `NN. Brief *.pdf`, list the animation idea in one line, and group the ones that fit a hero-section build.

## What each brief contains

- **Page 1** - what the clip shows (duration, setting, device, what moves), the on-screen text in order, the spoken text if there is any, and a shaded **"Brief for Claude (paste as-is)"** box in English.
- **Pages 2+** - one frame per page, each stamped with its timestamp (`t = 0:03`) and a caption of what is on screen at that moment. The frame count follows the reel length: short reels get 7 pages, long ones up to 27.

## Index

| # | Brand / concept | Files | Source |
|---|---|---|---|
| 1 | AURÉLLE (skincare) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1L3wNm8LRE/) |
| 2 | Rosé Atelier (beauty) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1DVgeHXPts/) |
| 3 | VELORA PARFUM | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1MH86rEK7v/) |
| 4 | Floare → seră → sticlă (scroll) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1Us3eR6UoP/) |
| 5 | VESPER (parfum) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/19866eVV3g/) |
| 6 | HARD AGATE (parfum) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1CCnWFG3Y1/) |
| 7 | ETERA (parfum) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1ZTdGUN9Jn/) |
| 8 | Ascenta (skincare cu bujor) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1DvySVkyJi/) |
| 9 | Aera (skincare, Ascenta) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1HEY89Hh6d/) |
| 10 | HIGO (parfum de smochine) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1CFWy2SH19/) |
| 11 | LUNEA PARFUM | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1EdBd7643n/) |
| 12 | MIDNIGHT BREW (cafea) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/19MYR4rYKs/) |
| 13 | Bakery (cinnamon roll) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1F6q91xwwp/) |
| 14 | KAZE RAMEN | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/19jCGrJLzv/) |
| 15 | GRID (waffle dessert) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1JqRaBjEVd/) |
| 16 | ASCENTA (apă cu pepene) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1JKgqSgndV/) |
| 17 | al Canevon (vin, Italia) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/18hD5Lh95Y/) |
| 18 | Organimo (sea moss) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1BX1ec4EYE/) |
| 19 | SWIRL (cafenea) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1C7w3bUL6p/) |
| 20 | SLICE RUSH (pizzerie) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/19mFnedxeR/) |
| 21 | RESTURANTO (template restaurant) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/19nucKe4xQ/) |
| 22 | KAIRO SUSHI | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1CQQ4udph2/) |
| 23 | Cafea, origine (wearebrand) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1KVJNJWyNV/) |
| 24 | More (matcha) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1F75U3oEeS/) |
| 25 | NOIR (cafea) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1M2gzdJ46g/) |
| 26 | All Star Burgers | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/18yuDpUTn3/) |
| 27 | Ciocolată (Abhay) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1QXimxpgd2/) |
| 28 | NOIR & GOLD (ciocolată) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1A44ggH4zK/) |
| 29 | Burger site (wearebrand, text în franceză) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/19p8eyeTU4/) |
| 30 | Glass Berry (tanghulu) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1MXymq9tGE/) |
| 31 | Cafenea (Landingpageworks) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1JbpXA25PY/) |
| 32 | Distilerie de whiskey | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1D3qxM1R29/) |
| 33 | PALMO COCONUT | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1SveT7YtqJ/) |
| 34 | BAYOU (sandwich) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1GEuu6bNxP/) |
| 35 | AURÉA (ceai) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1ChizRrB2e/) |
| 36 | Croissant de Crăciun | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1DVUwxzG8c/) |
| 37 | Restaurant cu taco construit la scroll | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1A9YC5kL6H/) |
| 38 | ATELIER ÉLAN (bijuterii) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/18VEpdqL6r/) |
| 39 | MAISON PEARL (bijuterii) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/19kmh2aK6V/) |
| 40 | AURUM ATELIER (bijuterii) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1A6Ly24cHG/) |
| 41 | Opal (bijuterii, Ascenta) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1CfhFzufVs/) |
| 42 | TEMPUS (ceasuri) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1D25pPP1fp/) |
| 43 | Gilt Foundry (ceasuri) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1CWaAoLbzx/) |
| 44 | MERIDIAN (case de lux) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1CBUrL46VC/) |
| 45 | Imobiliare de lux, Dubai (DX Asad) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1EzWyn8mEs/) |
| 46 | MERIDIAN (vilă: construcție → interior) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1DaGxUdfmJ/) |
| 47 | SOLENNE (design-build) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1KJzxncHHc/) |
| 48 | The Oriel (imobiliare de lux) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1LpAhiT7nk/) |
| 49 | Reposé Residence (SAION Properties) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1DzW9ZU9Yt/) |
| 50 | Omnya Lab Homes | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1MBPuBgbcr/) |
| 51 | NEWGEN INTERIORS | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1Bsb3zduoE/) |
| 52 | Abhay Villa | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1NXHuJjnaW/) |
| 53 | Abhay Constructions | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1EAU6KsYHM/) |
| 54 | NOVA (imobiliare) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1BiS1Zwhka/) |
| 55 | LUXESTATE | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1A6L2hD5nm/) |
| 56 | NEWGEN INTERIORS (al doilea reel) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1K3qrdNw1S/) |
| 57 | Gen W Studio (imobiliare 2027) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1DytQmN6zJ/) |
| 58 | Casă de lux pe coastă (Abhay) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1MXX4UFLDd/) |
| 59 | ARDMERE (arhitectură, Rafael Marcos) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1EXzMMn5FY/) |
| 60 | HALCYON (arhitectură) | _(another agent's range)_ | [reel](https://www.facebook.com/share/r/1KRpwhpmSL/) |
| 61 | Sable | `61. Brief Sable.pdf` + `61. Video Sable.mp4` | [reel](https://www.facebook.com/share/r/19pmJQYE6h/) |
| 62 | ERA Residences | `62. Brief ERA Residences.pdf` + `62. Video ERA Residences.mp4` | [reel](https://www.facebook.com/share/r/18ZbTcwFR4/) |
| 63 | OBSIDIAN Detail Studio | `63. Brief OBSIDIAN Detail Studio.pdf` + `63. Video OBSIDIAN Detail Studio.mp4` | [reel](https://www.facebook.com/share/r/19P8gm27Zj/) |
| 64 | Abbuilds | `64. Brief Abbuilds.pdf` + `64. Video Abbuilds.mp4` | [reel](https://www.facebook.com/share/r/19zVc1Jt7k/) |
| 65 | AURUM Dubai | `65. Brief AURUM Dubai.pdf` + `65. Video AURUM Dubai.mp4` | [reel](https://www.facebook.com/share/r/1dChyHxm1s/) |
| 66 | TERRA ROYALE | `66. Brief TERRA ROYALE.pdf` + `66. Video TERRA ROYALE.mp4` | [reel](https://www.facebook.com/share/r/1KDQdBiKt9/) |
| 67 | VORTEX MOTORS | `67. Brief VORTEX MOTORS.pdf` + `67. Video VORTEX MOTORS.mp4` | [reel](https://www.facebook.com/share/r/1DuTBMrnYY/) |
| 68 | PawVie | `68. Brief PawVie.pdf` + `68. Video PawVie.mp4` | [reel](https://www.facebook.com/share/r/1E3exPc6Cm/) |
| 69 | CICKT | `69. Brief CICKT.pdf` + `69. Video CICKT.mp4` | [reel](https://www.facebook.com/share/r/1MVmb2347c/) |
| 70 | One Hero Four Businesses | `70. Brief One Hero Four Businesses.pdf` + `70. Video One Hero Four Businesses.mp4` | [reel](https://www.facebook.com/share/r/1CKvsPT95R/) |
| 71 | United Carriers | `71. Brief United Carriers.pdf` + `71. Video United Carriers.mp4` | [reel](https://www.facebook.com/share/r/1JTiUuso6u/) |
| 72 | LASTDEPT | `72. Brief LASTDEPT.pdf` + `72. Video LASTDEPT.mp4` | [reel](https://www.facebook.com/share/r/19dgZ1YFnW/) |
| 73 | ICG GALLERY | `73. Brief ICG GALLERY.pdf` + `73. Video ICG GALLERY.mp4` | [reel](https://www.facebook.com/share/r/1FHKsBuXno/) |
| 74 | Thornwick Pest Defense | `74. Brief Thornwick Pest Defense.pdf` + `74. Video Thornwick Pest Defense.mp4` | [reel](https://www.facebook.com/share/r/1Ero5Ludb9/) |
| 75 | The Forgotten Gate | `75. Brief The Forgotten Gate.pdf` + `75. Video The Forgotten Gate.mp4` | [reel](https://www.facebook.com/share/r/1GfCAjQRps/) |
| 76 | Chesapeake Colors | `76. Brief Chesapeake Colors.pdf` + `76. Video Chesapeake Colors.mp4` | [reel](https://www.facebook.com/share/r/1DmnMNiRkU/) |
| 77 | VAPOR X | `77. Brief VAPOR X.pdf` + `77. Video VAPOR X.mp4` | [reel](https://www.facebook.com/share/r/1NVsChADZL/) |
| 78 | APEX CYCLES | `78. Brief APEX CYCLES.pdf` + `78. Video APEX CYCLES.mp4` | [reel](https://www.facebook.com/share/r/1FiUHo6eZw/) |
| 79 | VELOUR | `79. Brief VELOUR.pdf` + `79. Video VELOUR.mp4` | [reel](https://www.facebook.com/share/r/1HqwyCxVdN/) |
| 80 | Kestrel | `80. Brief Kestrel.pdf` + `80. Video Kestrel.mp4` | [reel](https://www.facebook.com/share/r/1KJFBDciv3/) |
| 81 | Empire Fantasy | `81. Brief Empire Fantasy.pdf` + `81. Video Empire Fantasy.mp4` | [reel](https://www.facebook.com/share/r/193htPdfxV/) |
| 82 | Motto Cycle | `82. Brief Motto Cycle.pdf` + `82. Video Motto Cycle.mp4` | [reel](https://www.facebook.com/share/r/19mMgeGhKd/) |
| 83 | Visto | `83. Brief Visto.pdf` + `83. Video Visto.mp4` | [reel](https://www.facebook.com/share/r/1DeKt2ELcu/) |
| 84 | AURELIA | `84. Brief AURELIA.pdf` + `84. Video AURELIA.mp4` | [reel](https://www.facebook.com/share/r/1AMiprxvmw/) |
| 85 | Red Wing | `85. Brief Red Wing.pdf` + `85. Video Red Wing.mp4` | [reel](https://www.facebook.com/share/r/1F7CMqCfgH/) |
| 86 | POV You Mastered 3D Websites | `86. Brief POV You Mastered 3D Websites.pdf` + `86. Video POV You Mastered 3D Websites.mp4` | [reel](https://www.facebook.com/share/r/1JwVKMEeDm/) |
| 87 | Jan Mraz Portfolio | `87. Brief Jan Mraz Portfolio.pdf` + `87. Video Jan Mraz Portfolio.mp4` | [reel](https://www.facebook.com/share/r/1ALuspJCd1/) |
| 88 | Altitude Jets | `88. Brief Altitude Jets.pdf` + `88. Video Altitude Jets.mp4` | [reel](https://www.facebook.com/share/r/1ACXS4K8Rh/) |
| 89 | Montfort Trading | `89. Brief Montfort Trading.pdf` + `89. Video Montfort Trading.mp4` | [reel](https://www.facebook.com/share/r/1EP9eoyAYx/) |
| 90 | Fixing AI Generated Websites (6 makeovers) | `90. Brief Fixing AI Generated Websites.pdf` + `90. Video Fixing AI Generated Websites.mp4` | [reel](https://www.facebook.com/share/r/1DRjT8EDzL/) |
| 91 | NOREN (ramen & night bar) | `91. Brief NOREN Ramen.pdf` + `91. Video NOREN Ramen.mp4` | [reel](https://www.facebook.com/share/r/1A1Erywnb5/) |
| 92 | Volta Restaurant (brandmotion.dev template) | `92. Brief Volta Restaurant.pdf` + `92. Video Volta Restaurant.mp4` | [reel](https://www.facebook.com/share/r/1CLrikDbpu/) |
| 93 | SIP THEORY (six-flavour boba hero) | `93. Brief Sip Theory.pdf` + `93. Video Sip Theory.mp4` | [reel](https://www.facebook.com/share/r/1AGTRad8XT/) |
| 94 | Websites in 2026 (Belvédère + Active Theory) | `94. Brief Websites in 2026.pdf` + `94. Video Websites in 2026.mp4` | [reel](https://www.facebook.com/share/r/1FEUkSa4XK/) |
| 95 | Chronos Type-0 (watch) | `95. Brief Chronos Type-0.pdf` + `95. Video Chronos Type-0.mp4` | [reel](https://www.facebook.com/share/r/1e9Ge9jKJz/) |
| 96 | Skeuomorphism Dashboard (finance app UI) | `96. Brief Skeuomorphism Dashboard.pdf` + `96. Video Skeuomorphism Dashboard.mp4` | [reel](https://www.facebook.com/reel/1041438578355804) |
| 97 | Real-Estate Agents (one-page landing concept) | `97. Brief Real-Estate Agents.pdf` + `97. Video Real-Estate Agents.mp4` | [reel](https://www.facebook.com/share/r/1AC9sFRm59/) |
| 98 | Polar Christmas Desserts (one-product shop concept) | `98. Brief Polar Christmas Desserts.pdf` + `98. Video Polar Christmas Desserts.mp4` | [reel](https://www.facebook.com/share/r/1CR7hsh1Q9/) |
| 99 | Sarab (penthouse tower concept) | `99. Brief Sarab Penthouse.pdf` + `99. Video Sarab Penthouse.mp4` | [reel](https://www.facebook.com/share/r/1JWY4A1FBu/) |
| 100 | AURUM (specialty coffee roastery concept) | `100. Brief AURUM Coffee.pdf` + `100. Video AURUM Coffee.mp4` | [reel](https://www.facebook.com/share/r/1CgftuNYkr/) |
| 101 | VELLORA (luxury handbag brand concept) | `101. Brief VELLORA Handbags.pdf` + `101. Video VELLORA Handbags.mp4` | [reel](https://www.facebook.com/share/r/1Eg9GyqsWS/) |
| 102 | NEPHELE (fictional Dubai tower, residence-selection flow) | `102. Brief NEPHELE Residences.pdf` + `102. Video NEPHELE Residences.mp4` | [reel](https://www.facebook.com/share/r/1CXkFt2NX6/) |
| 103 | RETREAT HOMES (modular home, material pickers + build configurator) | `103. Brief Retreat Homes.pdf` + `103. Video Retreat Homes.mp4` | [reel](https://www.facebook.com/share/r/1EvbxHPMUo/) |
| 104 | STOWBAY (warehouse ops console, 3D digital twin) | `104. Brief Stowbay Dashboard.pdf` + `104. Video Stowbay Dashboard.mp4` | [reel](https://www.facebook.com/share/r/1CPBevMgz4/) |
| 105 | CODEXR UI (delivery-ops dashboard concept) | `105. Brief CODEXR UI.pdf` + `105. Video CODEXR UI.mp4` | [reel](https://www.facebook.com/share/r/1PM1hY7ues/) |
| 106 | ALDER KITCHENS (Perth kitchen-renovation demo, trust-led local-service site) | `106. Brief Alder Kitchens.pdf` + `106. Video Alder Kitchens.mp4` | [reel](https://www.facebook.com/share/r/193fTaD2aa/) |
| 107 | STOWBAY V2 (warehouse ops console, eight-page template promo, dock gantt) | `107. Brief Stowbay V2.pdf` + `107. Video Stowbay V2.mp4` | [reel](https://www.facebook.com/share/r/1CZ3eeuBRq/) |
| 108 | CODE XR ADMIN (agency + real-estate admin console, four-page template promo) | `108. Brief Code XR Admin.pdf` + `108. Video Code XR Admin.mp4` | [reel](https://www.facebook.com/share/r/18kRaq6rDj/) |
| 109 | SABLE V2 (waterfront twin-tower concept, re-cut of 61) | `109. Brief Sable V2.pdf` + `109. Video Sable V2.mp4` | [reel](https://www.facebook.com/share/r/1Fgmwh9LVE/) |
| 110 | ART KITCHENS CABINET (kitchen remodel, Bay Area: scroll-scrubbed build hero + live 3D kitchen builder) | `110. Brief Art Kitchens Cabinet.pdf` + `110. Video Art Kitchens Cabinet.mp4` | [reel](https://www.facebook.com/share/r/1Eba7CdwH1/) |
| 111 | TORRES (architecture & construction studio, waterfront twin-tower concept) | `111. Brief Torres.pdf` + `111. Video Torres.mp4` | [reel](https://www.facebook.com/share/r/1Zcmsd4ise/) |
| 112 | SMASH THE SEAR (smash-burger concept, scroll-scrubbed film hero + sear gauge) | `112. Brief Smash The Sear.pdf` + `112. Video Smash The Sear.mp4` | [reel](https://www.facebook.com/share/r/18sE7mXjMC/) |
| 113 | PIONEER CORN REVOLUTIONIZED (agribusiness campaign, one scroll-driven 3D film from seed to harvest) | `113. Brief Pioneer Corn Revolutionized.pdf` + `113. Video Pioneer Corn Revolutionized.mp4` | [reel](https://www.facebook.com/share/r/1D6LuS2w97/) |
| 114 | FULL STACK (smash-burger concept, scroll-scrubbed burger film + HTML callouts) | `114. Brief Full Stack.pdf` + `114. Video Full Stack.mp4` | [reel](https://www.facebook.com/share/r/1Cg2pGbmzM/) |
| 115 | AMBAR (skincare concept, one vitamin C serum: a palette that travels from blood orange to blush, macro loops, shot off a desk with a phone) | `115. Brief Ambar.pdf` + `115. Video Ambar.mp4` | [reel](https://www.facebook.com/share/r/1JRG27Kwo8/) |
| 116 | WEB-RAND (laptop store concept: one 3D laptop opened, taken apart and re-framed by the scroll over six stages, then a shop grid and a drag-to-rotate product dialog) | `116. Brief Web-rand.pdf` + `116. Video Web-rand.mp4` | [reel](https://www.facebook.com/share/r/1JmMbuWHJJ/) |
| 117 | ARDENA (property-investor dashboard template: five screens of a smoked-glass React app, one card-arrival transition reused on every page, and the src/motion.ts code printed in the frame) | `117. Brief Ardena.pdf` + `117. Video Ardena.mp4` | [reel](https://www.facebook.com/share/r/1F661QGpdw/) |
| 118 | DRIZZL (dessert brand concept: six flavours in one carousel frame, each swipe a chocolate pour that swaps the ground and the word, then a statement screen, a menu laid on a curve, three tone-on-tone statements and a ribbon marquee) | `118. Brief DRIZZL.pdf` + `118. Video DRIZZL.mp4` | [reel](https://www.facebook.com/share/r/1AF7gDRpot/) |
| 119 | ALOKKNIGHT (AI front-desk dashboard concept: seven screens walked by the sidebar, counters and charts filling in, light/dark flip) | `119. Brief Aloknight.pdf` + `119. Video Aloknight.mp4` | [reel](https://www.facebook.com/share/r/1CipAEnAeT/) |
| 120 | FOUNDRA (back-office dashboard template: three screens of a React app, a circular dark-to-light theme flip, a figure strip that pages, count-up figures, and a tasks list that turns into a board) | `120. Brief Foundra.pdf` + `120. Video Foundra.mp4` | [reel](https://www.facebook.com/share/r/1Jc3bpC2r4/) |
| 121 | ALOKKNIGHT (AI front desk for real-estate agents: seven screens walked by the sidebar, a draft reply card with its three checks, a point-cloud house inside the AI chat, dissolve page changes, and a wide shot that pushes in and pulls back) | `121. Brief Aloknight.pdf` + `121. Video Aloknight.mp4` | [reel](https://www.facebook.com/share/r/1MZQCxdj1Z/) |
| 122 | REGENT (luxury menswear concept: one CGI obsidian polo held on a sticky stage through five scroll sections, taken apart into its panels and re-stacked as slices, then macro weave and embossed crest, a numbered single drop at £285, shot off a laptop) | `122. Brief Regent.pdf` + `122. Video Regent.mp4` | [reel](https://www.facebook.com/share/r/1JjmhAfxB5/) |

Entries **61-89** were built from the reels by one pass; **1-60** are the other two ranges, filled in by the other agents in the same folder. **90** to **122** were added on their own, after the rest.

### Appendix: live pages and related reels (not part of the 122)

These are not numbered entries: they are the real, live pages and the extra reels the source list collects separately. Their numbers are positions in that source list, so they are not entry numbers and do not follow on from the index above.

| Source # | Link |
|---|---|
| 90 | https://www.facebook.com/share/r/1CHucxkuem/ |
| 91 | https://www.facebook.com/share/r/155ReJqu8wd/ |
| 92 | https://www.facebook.com/share/r/19tKAd9gNz/ |
| 93 | https://www.facebook.com/share/r/19uTACwWdj/ |
| 94 | https://www.facebook.com/share/r/1Gyvza2xYc/ |
| 95 | https://www.facebook.com/share/r/1RCgmFFmrj/ |
| 96 | https://www.facebook.com/share/r/18rHi4F9GL/ |
| 97 | https://www.facebook.com/share/r/1AFfzKdg1P/ |

## Notes and caveats

- **Audio.** Almost every reel is music only. Only a few carry words: entry 68 has an English voiceover (transcribed in its brief), 66 and 78 have a sung Spanish lyric, 81 has no audio track at all.
- **Not every entry is a site.** 68 is a tutorial-style reel rather than a site showcase, and 86 is a montage of several sites in one clip. Their briefs say so.
- **Two sites, one clip.** 94 shows two pages back to back, a French property development and the Active Theory studio portfolio, with no tutorial and no call to action. Its brief gives one prompt for each pattern.
- **A promo, not a site.** 92 is a promo for brandmotion.dev, a paid template library: it demos one template (a restaurant page) and then shows the copy-the-prompt workflow. Its brief says so.
- **Real templates.** 82 and 83 point at templates that actually exist: `bestwebsitetemplate.com/templates/shopify/spin` and `bestwebsitetemplate.com/templates/webflow/visto`.
- **Creators' claims.** "Made with one prompt", "Claude built this", template scores, revenue figures: those are the creators' claims, unverified, and the briefs label them as such.
- **AI copy slips.** 97 reads perfectly as a layout and not as copy: "Enter tybe", "Satisfactions Clints", "Property sells", "Countries & Cites", "Pasture reviews", "Made is Remarkably Simple", one paragraph reused three times, six identical listings, the same review twice, and a 5.0 badge over four green stars. The brief lists them and tells Claude to write clean copy in the same voice.
- **AI copy slips.** 98 is a five-screen dessert-shop concept whose copy is filler and mostly garbled ("Christmas Dessert Farutiues", "Verne Detistent", "Hevel Crestus", "ETGOE NI NOW"); its brief lists the slips and tells Claude to write clean copy in the same voice. The price $130.90 and the "4.8 (1204 reviews)" row are placeholders.
- **Concepts, and clean copy.** 99 and 100 are among the reels in the set whose copy needs no repairs. 99 is a Dubai penthouse page for a tower called Sarab, filmed off a laptop, with no address bar and no such building behind it (the copy places it at Dubai Harbour, and a search turns up nothing); its brief quotes the copy as written. 100 is a specialty coffee roastery called AURUM, also filmed off a laptop with no browser chrome, and its copy reads as written English throughout, including the stats row (93 °C, 9 bar, 27 s) that matches the body copy.
- **The most complete flow, and it says it is fictional.** 102 is a Dubai tower called NEPHELE, filmed off a laptop like 99 and 100: four dark presentation sections, then a working inventory (floors drawn lit, outlined or dark on the tower itself, a cream floor-plan route, then one residence with its price, view and payment plan). A fixed pill on every screen reads FICTIONAL DEVELOPMENT, "prices and availability are illustrative — why this page exists", which is the honesty device to reuse on any speculative build you show a client. Its brief is the one to read for a developer site.
- **A configurator, and clean copy.** 103 is a modular-home concept with no wordmark, filmed off a laptop like 99, 100 and 102; its own summary line, YOUR RETREAT, and its two models, Retreat 32 and Retreat 48, are what it is filed under here. Three room pages swap materials in place: a hotspot opens a dark card, and picking a variant swaps the photograph behind it. A fourth screen builds the house in isometric (model, finish, interior, three extras, a live summary line, then a review button). Its copy reads as written English throughout, and the footer keeps the honest line for a speculative build: made to order, final specifications and pricing on request. The opening overlay (client wants a non-basic site, the builder says less) is the creator's joke caption, not part of the page.
- **A dashboard, not a site.** 105 is an ad for a React dashboard template (CODEXR UI): a delivery-ops command centre with a live isometric city map, cut as a 9:16 promo with captions and a synthetic voice-over, no browser chrome and no URL. Its brief is the one to read for dashboard or admin UI motion.
- **A demo for a company that is not there.** 106 is a kitchen-renovation site for Alder Kitchens, a Perth business that does not exist: filmed off a laptop like 99-103, it reuses the same invented phone number as the rest of the set, and its site-visit form says so itself (Demo only. No details are sent or saved.). A second screen behind the laptop shows the same template built for a garden-design company in green, which is the useful part: one template, two verticals. The clip is the designer's own promo (send me a DM), so the walk is complete: hero, services, a project carousel, a 3D layout studio, a five-step qualifier and three suburb drawers. Its brief is the one to read for trust-led local-service sites.
- **Illegible text.** AI-generated body copy is often garbled. Where the frames could not be read, the brief marks the text as unreadable instead of inventing words (e.g. 66, 70).
- **An app, not a page.** 104 is a promo for a dashboard template sold as source code (codexrui.com), by the same Code XR as 96: a warehouse console with a 3D digital-twin map, a forklifts screen and a team screen. There is no URL to visit, so treat it as a UI reference like 96, not a page to rebuild. Its motion is the data (camera orbit, moving vehicles, bars drawing in, ticking numbers), not a hero animation.
- **A template promo, and its twin.** 107 is the same STOWBAY console as 104, from the same CodeXr UI seller, re-cut as a 9:16 promo with a voice-over: it is a render rather than a screen recording (no cursor anywhere), and it advertises eight pages while showing three that 104 never showed, a dock gantt, forklifts and reports. The data does not continue from 104 (1,256 pallets against 1,263, 09:40 against 10:00, docks 1/3 against 0/3), so read 104 for the map and this one for the dock plan, the Reports page and the promo grammar.
- **A console, not a site, and a dev build.** 108 comes from the same Code XR seller as 96, 104, 105 and 107 but is a different product: an agency and real-estate admin console called Code XR Admin, for a Ukrainian agency that lists on OLX, with an owner profile, a plan-seat line and four pages (Overview, Finance, Moderation, Announcements). It is a screen recording rather than a render, with a cursor moving along the rail, and a small pill at the bottom left reads localhost:5173/#/finance: a local Vite dev server with hash routes, so there is no URL to visit. Read it for admin-UI motion: route changes as a pale wash rather than a slide, numbers that count up and then keep nudging, and a KPI grid where every figure carries a comparison line.
- **A re-cut, and a design lab.** 109 is the same Sable page as 61, recorded again by a different account: the same hero line, the same two headings, the same four stats (60 storeys each turned 1.5 degrees, 3 sky bridges, 312 residences, 140 m pool), the same closing panel. Read 61 for the page framed over the shoulder; read 109 for the build-up hero video (excavators in sand to the finished towers in one move), the "Say Less" caption pairing and the copy verified against the live page, avivashishta.com/lab/sable. That page is Avi Vashishta's design lab, not a development: there is no building called Sable, and the form says so on submit ("This is a lab, so nothing was sent").
- **Same vertical as 106, a different argument.** 110 is a kitchen-renovation site for Art Kitchens Cabinet, a Bay Area design-build firm that does not exist: filmed off a laptop like 99-103 and 106, with the creator's own caption on the clip ("Client paid $450"). Its hero is a 241-frame WebP sequence scrubbed by scroll, so the kitchen builds itself from a bare shell to finished cabinetry, and the second screen is a live 3D kitchen builder with six steps and a running estimate that re-prices on every click. Read 106 for the trust-led local-service page; read this one for the configurator that quotes a price while you choose.
- **A chapter strip, and no URL.** 111 is an architecture-and-construction studio site called Torres, filmed off a monitor in a dark room rather than a laptop, with Chrome's Spanish automation infobar sitting over the page for the whole clip. The hero never leaves the viewport: it swaps copy and image through three chapters (the build, the architecture, the spaces) with a fixed rail tracking them, and the same two towers appear as render, then wireframe, then axonometric, then floor plan. After that the page turns navy and becomes a document (approach, expertise, project with a four-column meta row, four-step process, FAQ, contact). No address bar and no live page found, so the copy is the clip's own and the smallest labels are marked approximate in the brief.
- **A film you scrub, and a gauge you raise.** 112 is a smash-burger concept called SMASH // THE SEAR, filmed in the hand off a black laptop. The page is framed as a camera viewfinder (timecode, frame counter, section number, corner brackets, sprocket holes), and the hero is a 200-frame image sequence scrubbed by the scroll, so the patty is dropped and pressed by the wheel rather than by playback; the spec sheet and the smash label share that one pinned stage. Read it for the HUD chrome, and for the sear section, where a single value (0 to 230 °C over 280% of scroll) drives the numeral, the bar's height and colour, the glow, and which of three copy blocks is on screen. It is public at smash-burger-omega.vercel.app with no brand behind it: no address, no phone, and one placeholder link.
- **A film you scrub, from seed to harvest.** 113 is Pioneer’s 2020 Corn Revolutionized campaign site, filmed in the hand off a black laptop with the creator’s caption across the top ("Sorry, Claude can’t do this"). It is one continuous 3D film in three chapters (SCIENCE, REAL WORLD TESTING, RESULT) and nothing is scrolled away: a corn plant becomes a DNA strand, the strand becomes a web of teal points, the points drop kernels into a cutaway pot, the seedling grows into a field plant, the camera rises to an aerial grid of test plots, and the story ends on one kernel under an orange sunset. Read it for two things: the headline mechanic, where every line arrives as outlines and fills and the opening word keeps breaking into points of light, and the snap-to-stop scroll, where each wheel flick springs the camera to the nearest complete headline. The page itself is gone (pioneer.com/corn-revolutionized returns a server error, checked 28 December 2026), so the brief is built from the clip and the designer’s own teardown, rickcreates.com, 8 July 2020; it won Awwwards Site of the Day on 8 July 2020 and Site of the Year 2020.
- **A burger you take apart with the scroll, for 43 cents.** 114 is a made-up smash-burger page called Full Stack, and the reel’s argument is a price: the same prompt gives a generic AI page, and 43 cents of API credits (6 + 7 + 30) give the real one. Nothing on the page is 3D. A 6-second AI video of the burger is scrubbed by the scroll, so the wheel takes the burger apart and puts it back together, and the nine callouts (brioche, lettuce, tomato, red onion, pickles, cheddar, cheese sauce, house sauce, toasted bun) arrive in step with it; the wordmark splits, FULL behind the burger and STACK in front. Read it for the cheapest version of the 112/113 technique: a photo from Nano Banana 3, the same photo taken apart, Veo 3.1 Lite filling the seconds in between, and Claude wiring the currentTime to the scroll. The clip also swaps the burger for a keyboard and a watch, which is the argument for the technique over the product. All three shops are made up (the creator’s own description says so), there is no URL to visit, and the page can weigh 20 MB or more and take 4 to 10 minutes to generate.
- **A serum, and a palette that travels.** 115 is a made-up skincare page called Àmbar, shot off a desk rather than a laptop: a monitor on a wooden desk with a warm LED strip behind it, and a hand holding a phone in front of it running the same page in mobile layout, in step with the monitor. There is no voice-over and no caption anywhere, so the whole reel is one continuous scroll from the hero to the footer over a music bed. Read it for the palette: the ground travels from blood orange (#CC1A10 to #DE4702) through skin and pale pink to blush (#EADBE0), so the page reads as a film without a single transition effect, and for the copy shape, which is never more than an eyebrow, a headline with a weight contrast inside the line, one sentence and one pill. All the motion is inside the sections (a drop falling into a serum disc, fingertips pressing the serum into skin), never scrubbed by the scroll: it is the opposite argument to 112, 113 and 114, and the closest relative is the studio's own skincare work in 8, 9, 16 and 41. There is no address bar and no site address in the clip, so treat the brand as a concept.
- **A product you take apart, then buy.** 116 is a gaming-laptop store concept from a studio posting as web-rand (@web.randd), shown as a device mockup rather than a desk shot: a laptop with the page on its screen and a phone below it running the same page in mobile layout, both scrolling in step. One 3D laptop is re-framed six times by the scroll instead of being re-shot: the lid opens on load and the wordmark draws on the wallpaper, the keyboard turns to glass over the glowing board, the machine separates into deck, board and shell, a third fan appears between the two main ones, the copper heat pipes light up, and the air crosses the fans and leaves through the fins. The ground goes from #EDF1F2 to pure black at the second stage, which is what makes the blue glow and the copper read. Read it for the pinned single-object sequence with a counter (1 of 6) and a six-segment rail, and for the store that follows: a four-card grid and a dialog where the same model is dragged and rotated with a hinge slider, so there is no second photo shoot and no second loading state. web-rand.com is live but it is not this page (it serves a WordPress and Shopify developer portfolio for Mamdouh Elsaeed in Mansoura, Egypt, checked 29 December 2026); the demo arrives by comment, so treat the page as a concept and the prices as invented. The product names (ROG Zephyrus G14, Acer Nitro V 15, HP 15, Aspire Lite 15) are real, at prices this studio does not sell, which is the one thing to change before rebuilding it for a client.
- **One transition, five screens, and the code that runs it.** 117 is a real-estate investor dashboard from a studio posting as Code & Chill (@_code_and_chill_): not a website, an app window filmed on black, five screens deep (desk, cities, mortgage, rental yield, listings). The clip is worth keeping because it prints its own motion code in the frame, so the arrival that carries every page change can be read instead of guessed: cards start 26 px low at 0.985 scale and land on opacity 1, y 0, scale 1 over 0.8 s on expo.out, staggered 60 ms in reading order, while the page title wipes in behind a clip-path and the figures count up on the same timeline as their card. Nothing else moves between screens: one arrival, five pages, no second idea. Read it for that, and for the glass: the cards are translucent over a blurred photograph of a warm interior, so the palette reads as the room plus a tint rather than a flat theme. Ardena is a real template, sold at codeandchill.store/templates/ardena for $91 (v1.0.1, updated 4 November 2026, React + CSS + GSAP, 119 KB gzipped) and live at demo.codeandchill.store/ardena (checked 30 December 2026), where the desk now reads 3,588,852 EUR against the clip's 4,893,386 EUR: same build, new sample numbers, so copy the structure and not the figures.
- **A dashboard with a story.** 119 is a seven-screen operations dashboard concept for a home-services company, from Alokknight Technologies, a custom-software studio in India, shown as one floating app card on a blurred olive ground rather than a page in a browser. The cursor walks the sidebar through the owner's overview, the day's schedule, a live van map, an AI call transcript, the crew, the month's reports and a quote written on the doorstep, and every screen fills in as it arrives: counters count, chart lines draw, transcript bubbles and quote line items land one at a time. Its argument is one night's call, not a feature list: Sunday 11:52 PM, the AI answers, books Ray for 8 AM, and the quote is ready before the tech leaves. The domain on screen (aloknight.com) does not resolve; the studio's real site is alokknight.com, with a double k, checked 30 December 2026. All the data is sample data and the app says so on screen, so read it as a UI reference like 104, 105, 107 and 108, not as a page to rebuild.
- **A dashboard you can buy, and its flip.** 120 is a back-office dashboard from the same studio as 117, Code & Chill (@_code_and_chill_): Foundra, a React app template sold at codeandchill.store/templates/foundra for $91 (v1.0.0, updated 30 November 2026, React + Vite + CSS + GSAP + Vitest, 152 KB gzipped), and again filmed as an app window on black rather than a page in a browser. Where 117 printed its motion code in the frame, this one spends its middle second on a theme change: the cursor clicks the sun in the header and a circular reveal takes the dark theme away from that corner in about a third of a second, the payroll card inverting from deep green to pale, which is the only saturated object in the window. The rest is a walk through three screens: a dashboard whose four figures count up on arrival and whose strip pages to two more behind a chevron, a tasks page that turns from a list into a board grouped by category, and a company page that is still fading in when the clip ends. Read it for the flip, the paging strip and the one-saturated-object rule; read 117 for the arrival and the code. The live demo at demo.codeandchill.store/foundra has moved on from the clip ($134,707 for the bank balance against $143,624, 15.0 months of runway against 16.0), so copy the structure and not the figures.
- **A lead desk you say yes to.** 121 is the same studio as 119, Alokknight Technologies, and it makes the opposite case: 119 is a light dashboard for a home-services company, this one is dark with a violet accent and is built for a real-estate agent's inbox. Seven screens are walked in the clip (Lead desk, Yes list, Inbox, AI chat, Money and limits, Ava, Helpers), picked from a sidebar that also lists Team, Listings and Settings, and each one arrives as a page change rather than a scroll: the outgoing screen dissolves into the next through a soft band that sweeps down the card while the new screen is already drawing underneath. The argument is one line, what if AI answered every home buyer in your inbox, and the card at the top of the Lead desk shows it as three green checks on a single draft reply: the reply is written, the calendar is checked, the viewing slots are found. Read it for two things. The first is the chat screen, where the AI's answer about a property is a point cloud that assembles into a wireframe house and then into a line drawing, so a text answer arrives as a small 3D animation instead of a paragraph. The second is the framing: the clip opens and closes on a wide shot where the whole app is one small card on a dark ground, pushes in at 4.4 s and pulls back at 23.6 s, so the same screens are shown once as an object and once as a place. Helpers (Ava, Builder, House facts) are drawn as staff with avatars rather than as features, which is the cheapest way to make an automation look like a team, and the counters carry the claim (Lead desk, a Yes list of 15, an inbox of 31). The domain on the end card, aloknight.com with one k, does not resolve; the studio's real site is alokknight.com with a double k, checked 30 December 2026. All names and numbers are sample data and the clip says so on screen, so read it as a UI reference like 119, 104 and 107.
- **A polo that comes apart, and one object carrying a whole brand.** 122 is a menswear concept for an invented house, REGENT, filmed off a black laptop with the room reflected in the glass and the creator's own "Websites in 2027" sticker over the top of the frame. There is no address bar, no URL and no live page: searching for REGENT or The Obsidian Polo on 30 December 2026 turns up nothing but unrelated polo shops, so read it as a design demo and treat the £285, the size run and "Edition No 214" as props. What is worth keeping is the structure. One CGI polo holds the centre of a sticky stage for the whole page while the scroll changes only the camera and the state of the model: it floats, then explodes into its panels, then the panels re-stack as vertical slices either side of the placket, then the camera goes inside the weave, then into the embossed crest. The copy column flips sides each time (left, right, left, right, then centred) and that is the only layout change on the page. Every headline, numeral, price and button label arrives as five stacked copies that collapse into one sharp line, which carries the whole "tailored from shadow" voice for almost no code. The audio is music only. The account (Gilt Foundry) sells a 3D-website workflow through a comment-to-DM gate ("comment GAME"), so the clip is a promo, not a client case study.
- **A carousel that pours.** 118 is a made-up dessert brand, DRIZZL, shot off a laptop in a dark room: Belgian waffles and chocolate bowls in six flavours, one full-viewport frame each, with the flavour word (STRAWBERRY, BELGIAN, PISTACHIO, BISCOFF, OREO, BANANA) set at 80% of the width behind the floating product and the format named in the copy block in front of it. Read it for the transition: a swipe is a glossy chocolate pour that covers the whole screen while the ground changes colour underneath it, 1.3 s each way, so a carousel reads as a material rather than a slider, and for the tone-on-tone statement screen (Crunch worth getting… in the coral of its own ground), which is the cheapest designed-looking screen in the clip. The menu is laid on a curve rather than a row, and the ribbon marquee snakes in an S. Ten of the twenty-nine seconds are the creator's own Higgsfield MCP tutorial, not the page, and there is no URL anywhere in the clip, so treat the brand as a concept.
- **Downloads.** All 29 reels in the 61-89 range downloaded and converted (H.264 + AAC, 720 px wide, faststart) so they play in a browser and in WhatsApp. None of the links failed.
