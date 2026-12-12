# Motion recipes

The library is scroll-driven, not click-driven. Almost nothing moves on a timer: scroll position is the clock, and the page is a film the visitor scrubs. Twelve recipes cover it, with the timings the briefs actually specify.

## Principles

1. **Scroll is the timeline.** Map progress to the animation (image sequence index, video `currentTime`, mask position, path offset), so the page never runs ahead of the visitor (63, 57).
2. **One beat per scroll step.** Never two scenes changing at once (65). A step is roughly 80 to 100 vh of scroll (70).
3. **Hold before releasing.** The first step holds the hero for about 1.5 s of scroll so the opening is seen (61), or one full scroll step (63, 65, 66, 67, 78).
4. **No bounce.** Easing is ease-out or a custom cubic-bezier that settles. Bounce is reserved for playful brands (24).
5. **Text arrives after the image.** The line appears about 200 ms after the image settles (65, 88).
6. **Slow everything.** A 10 second scale on a still, a 30 second marquee, a 1.2 s crossfade. Fast motion reads cheap.

## 1. Scroll-scrubbed sequence

**What** An image sequence (or a muted video whose `currentTime` is mapped to progress) driven 1:1 by scroll. The workhorse of the library.

**How** Preload the frames, map `scrollProgress * (frames - 1)` to the frame index or to `video.currentTime`. Scrub must be linear and must never run backwards faster than forwards (57).

**Timings** Linear, no easing on the scrub itself. Labels and callouts fade in over 0.4 to 0.6 s as each stage lands.

**Entries** 12, 13, 20, 22, 26, 32, 40, 46, 53, 57, 63, 66, 67, 74, 78, 84.

**Note** An image sequence at 12 to 24 fps of scroll reads smoother than a video scrub on Safari, and it survives `prefers-reduced-motion` by simply showing one frame.

## 2. Pinned scene with theme swap

**What** The stage stays fixed, the world changes: background colour, subject variant and copy swap together.

**How** Pin the section, then crossfade or wipe between states at fixed progress thresholds. The subject keeps its position; only its content changes (19).

**Timings** 0.8 to 1.2 s crossfade. Wipe, not fade, between flat colours (34). 400 ms for a lighting scheme swap (76).

**Entries** 15, 19, 30, 34, 35, 36, 42, 70.

## 3. Mask and clip reveal

**What** An image or block is revealed by a mask: clip-path wipe from the bottom, a doorway opening, shutters closing over a frame.

**How** Animate `clip-path: inset()` or a masked container. Keep the mask on the same element for the whole sequence so it reads as one camera move (45).

**Timings** 0.8 s ease-out for a single image reveal (73); 0.6 to 0.8 s for section-level reveals (62); 1.2 s for a full scene change (81).

**Entries** 45 (shutters), 55 (doorway), 62 (upward wipe), 68 (images clip in from the bottom), 73, 81.

## 4. Layered parallax

**What** Two or three planes move at different speeds. Used sparingly; it is a scene device, not a background treatment.

**How** Foreground, subject, background as separate layers. Text can live on its own layer between them, with a flipped copy for a water reflection (59).

**Timings** Sky or clouds 0.2x, subject 1x, foreground or bird 1.6x (75). Mist overlay 0.3x (81). Nothing faster.

**Entries** 59, 75, 81.

**Note** Never parallax text against text. No parallax on the hero video (61).

## 5. Text reveal

**What** The library's most repeated motion. Lines rise and fade, or mask in from below, or reveal word by word.

**How** Per-line elements, not one heading with `<br>`. Word-by-word only for short manifestos (31, 32). For a line mask, wrap each line in an overflow-hidden box and translate the inner span from 100% to 0.

**Timings** Fade up 16 to 24 px over 0.6 s ease-out, triggered at 70% viewport (61, 62, 83, 88). Line mask 0.4 to 0.6 s, staggered 60 to 80 ms between lines (64, 81). Word reveal 400 ms between verse lines (75).

**Entries** 31, 32, 61, 62, 64, 75, 81, 83, 88.

## 6. Counters and metrics

**What** A number counts up once when it enters, then stays.

**How** IntersectionObserver, animate 0 to target over 600 ms with an ease-out, `font-variant-numeric: tabular-nums`. Never loop.

**Timings** 600 ms, once (69). Text after the counter settles.

**Entries** 47, 65, 69, 71, 65 (delivery window), 85.

## 7. Marquee and ticker

**What** A continuously moving strip of words: a headline marquee, a banner over a product, a footer ticker.

**How** Duplicate the content, translate one copy by -100%, loop. Pause on hover and on reduced motion.

**Timings** 30 s per loop for a small footer ticker (84), 40 s for a wider marquee (83), slower for big headlines (21).

**Entries** 21, 24, 83, 84.

## 8. Slow scale on stills

**What** A photograph that very slowly grows, so a still feels alive without moving the layout.

**How** `transform: scale()` from 1.02 or 1.05 to 1 over 8 to 10 s, starting when the section enters.

**Timings** 1.05 to 1 over 8 s (71); 1.02 to 1 over 10 s (88); 1.05 to 1 over 10 s (76).

**Entries** 71, 76, 88.

## 9. Pointer-driven interaction

**What** The visitor does something: wipes a surface clean, drags to rotate, moves a gradient.

**How** Canvas mask for the wipe, pointer events plus inertia for the drag, a lerp of 0.2 for a gradient that follows the cursor and never fully settles (87). Shared-element transition for tile to product, 0.4 s (72).

**Timings** Wipe follows the pointer exactly, no easing (80). Drag rotation 15 degrees per scroll step on desktop, free on touch (86). Hover lift 4 to 6 px (68, 72, 79).

**Entries** 72, 80, 86, 87, 63.

## 10. SVG path draw

**What** A line draws itself: a blueprint, a bike frame, a thread, a flight route.

**How** `stroke-dasharray` and `stroke-dashoffset` driven by scroll progress. The object fades in at 60 to 70% completion.

**Timings** Scrub with scroll; a triggered draw runs 1.2 s (85 route arc). Bike render appears at 70% progress (78).

**Entries** 58, 78, 79, 85.

## 11. 3D object with idle motion

**What** A real model on the page: a rotating product, a globe, an exploded assembly.

**How** React Three Fiber or a pre-rendered sequence. Idle rotation keeps the page from looking frozen (31). Interaction stops the idle spin (85).

**Timings** Globe 0.02 rad/s (85). Explosion follows the scrollbar exactly (86). Cap the scene at 30 to 60 fps and pause it off-screen (85, 86).

**Entries** 31, 54, 60, 66, 67, 85, 86.

**Note** Prefer an image sequence when no GLB exists; it looks the same on a laptop and costs less (66, 67).

## 12. Section and colour transitions

**What** How one section hands over to the next.

**How** Crossfade stills, wipe colour blocks, slide a panel in from the side.

**Timings** Section crossfade 0.8 s (64); scene crossfade 1.2 s (81); image crossfade with 1 s overlap (83); colour or option change 300 ms (66, 78, 79); shadow settle 200 ms (84).

**Entries** 64, 66, 78, 79, 81, 83, 84.

## Standard values

| Effect | Duration | Easing |
|---|---|---|
| Fade up, section text | 0.6 s | ease-out |
| Fade up, small UI | 0.5 s | ease-out |
| Line mask reveal | 0.4 to 0.6 s | cubic-bezier(0.16, 1, 0.3, 1) |
| Section crossfade | 0.8 s | ease-in-out |
| Scene crossfade | 1.2 s | ease-in-out |
| Colour or option swap | 300 ms | ease-out |
| Shared-element tile to page | 0.4 s | ease-out |
| Counter | 600 ms | ease-out, once |
| Hover lift | 4 to 6 px, 200 ms | ease-out |
| Stagger between items | 40 to 80 ms | none |
| Slow still scale | 8 to 10 s | linear |
| Marquee loop | 30 to 40 s | linear |

Translate distances: 16 px for small UI (66, 83), 20 to 24 px for section text (61, 71, 76), 40 px for scene drift (81).

## Reduced motion

Required in a dozen entries (31, 32, 35, 36, 42, 61, 64, 75, 81, 85, 86, 87). The fallback is always the same idea: keep the content, drop the movement.

- Scrub sequences: show the final frame, or a poster, and let the section scroll normally (61, 85).
- Pinned scenes: unpin and stack the chapters as plain sections.
- Parallax: remove the layers, keep the text (75, 81).
- Marquee: static word, no loop.
- 3D: a still render with a caption.
- Counters: show the final number.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```

That CSS is the floor, not the answer. A scrubbed sequence needs a real static branch in the component, or the page still ships megabytes of frames for nothing.

## Performance

- Lazy-load every frame set below the fold (86).
- Compress to WebP or AVIF, hero under 200 KB (73), total page under 4 MB for a product page (67).
- `will-change: transform` only on the elements that animate, and remove it after the sequence ends.
- One rAF loop for the whole page, not one per section.
