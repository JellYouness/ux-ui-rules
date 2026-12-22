# Youness's UX/UI rules

Living rulebook built from Instagram reels and other sources Youness supplies or approves.
Each rule is restated in our own words. Source IDs match `sources.md`.
**Must** means a requirement. **Prefer** means a strong default that can yield to a stated reason.
Unless a rule says Must, treat it as Prefer.
Rules under **Rare moments only** are off by default. See that section for when they apply.
Each rule's reason, do, and do-not example are in `examples.md`, under the same rule name.

## Layout, spacing, and optical alignment

- **Spacing scale.** Take every margin, padding, and gap from one short scale, for example 4, 8, 12, 16, 24, 32, 48, 64px. Use the project's own scale if it has one. Values derived by formula, such as optical button padding and concentric radii, are exempt. [S17]
- **Breakpoints follow content.** Start from the narrowest layout and add a breakpoint where the content stops fitting, not at named device sizes. Everything works at 320px wide without horizontal page scrolling, except content that needs two dimensions, such as data tables and maps. [S17]
- **Few alignment lines.** Count the distinct lines elements align to on a screen, then move elements onto lines that already exist instead of creating new ones. Fewer alignment lines read as calmer and more organized, even when nothing is added or removed. The example sidebar dropped from 6 lines to 3. Applies to sidebars, navbars, and settings pages. [S15]
- **Concentric corners.** For a rounded element nested inside another, set the inner radius to the outer radius minus the gap or padding between them, so the curves stay parallel. [S2, S6]
- **Optical centering.** Center shapes by how they look, not by their bounding box. Nudge a play triangle slightly right until it looks centered in its circle. [S6]
- **Optical overshoot.** Let a round shape extend slightly past a flat shape of the same nominal size, so both read as the same size. [S6]
- **Proximity grouping.** Keep related items closer to each other than to neighboring groups, for example a price nearer its own product than the next product. [S6]
- **Divider insets.** Start list dividers at the text edge, past avatars or leading icons, instead of running them full width. [S6]
- **Shared baseline.** Align a large price and its smaller unit or currency on one baseline. [S6]
- **Focal cropping.** Crop photos around the focal point, keeping the subject's eye in view instead of blindly center-cropping. [S6]
- **Honest bar lengths.** Start magnitude bar charts at zero so bar lengths do not exaggerate differences. [S6]

## Typography

- **Type scale.** Take font sizes from one short scale, for example 12, 14, 16, 20, 24, 32, 48px, with body text at 16px or larger. Use the project's own scale if it has one. Separate levels by size or weight clearly enough that the order is obvious. [S17]
- **Tabular figures.** Use tabular (fixed-width) numerals for timers, counters, prices, and anything that updates live, so digits do not change width and shake the layout. [S6]
- **Balanced headings.** Balance multi-line headings so lines have similar length instead of one full line and one orphan word. [S6]
- **Optical kerning.** Tighten the gap between angled letter pairs such as A and V where the default spacing looks loose. [S6]
- **Hanging punctuation.** Hang opening quotes outside the left text edge so the text block keeps a clean vertical edge. [S6]

## Color and visual style

- **OKLCH palettes.** Build color palettes in OKLCH instead of HSL, so equal lightness values actually look equally light across hues. [S2]
- **OKLCH gradients.** Interpolate gradients in OKLCH, for example `linear-gradient(90deg in oklch, blue, orange)`, so midpoints do not turn grey. [S2]
- **Alpha borders.** Use translucent border colors such as `rgb(0 0 0 / 0.12)` instead of solid hex, so borders blend into any background. [S2]
- **Simultaneous contrast.** Check a gray on its actual background before trusting it. The same gray reads differently on light and dark surfaces, so adjust per surface. [S6]
- **One accent / one primary button.** Give only the main action the bold accent fill, and keep one primary button per screen or section. Secondary actions stay quieter so the primary path is obvious. [S6, S9]
- **Tinted neutrals.** Mix a touch of the brand color into flat grays instead of using pure neutral gray everywhere. [S6]
- **Text over photos.** Put a dark scrim, usually fading up from the bottom, behind white headlines over photos so the text stays readable. [S6]
- **Dark mode depth.** Show depth in dark mode with lighter surfaces, lifting a sheet one shade above its backdrop, because shadows barely register on dark backgrounds. [S2, S6]
- **Solid drawing.** Give flat elements a sense of depth and volume, through shading, layering, or how they respond to interaction, instead of leaving them weightless. [S10]

## Components and interaction

- **Icon and text weight.** Match an icon's stroke width to the weight of the text beside it, and keep stroke thickness consistent across a row of icons. [S2, S6]
- **Must: tap targets.** Make tap targets at least 44px in both directions. When the visible icon is smaller, extend the hit area, for example with a `::before` layer, without enlarging the icon. Links inside running text are exempt. [S4, S17]
- **Must: error feedback beyond color.** Never signal an error by color alone. Pair the error color with a text message or an icon. For a wrong password, also shake the field (translateX through 0, -10, 10, -6, 6, -3, 0px over about 360ms), except under reduced motion. [S3, S17]
- **Full-height sections.** Use `100dvh` instead of `100vh` for full-height sections, because `100vh` breaks with mobile Safari's collapsing chrome. [S2]
- **Icons need labels.** Pair icons with a visible text label unless the icon is universally understood in context. Do not make users guess what an icon-only control does. [S9]
- **Sticky action bar.** On long product or checkout pages, keep the main action (and price, where relevant) in a sticky bar that stays reachable while scrolling, instead of forcing a scroll back to find it. [S9]
- **Live preview.** When a choice changes how something looks or is configured, show the result updating live as the user chooses, instead of making them submit to see it. [S9]
- **Recently viewed.** Where users browse many items, offer a recently viewed list so they can get back to something they already looked at without searching again. [S9]
- **Toast timer pauses on hover.** Hovering or focusing a toast pauses its auto-dismiss timer, so it cannot vanish while the user is reading or reaching for it. [S14]
- **Toast duration scales with length.** Give longer toast text more time on screen, in proportion to how long it takes to read, instead of one fixed duration for every message. [S14]
- **Stack toasts, fan out on hover.** When several toasts arrive at once, stack them compactly and fan them out on hover, instead of covering the screen with a column of notifications. [S14]
- **Dedupe repeated toasts.** If the same toast fires repeatedly, show it once with a count instead of spawning a new copy each time. [S14]
- **Error toasts stay until dismissed.** Error toasts do not auto-dismiss; they stay until the user closes them, so an important failure is never missed. [S14]

## Buttons: optical padding

- **Derive button padding, do not eyeball it.** Set vertical padding relative to font size and derive horizontal padding from it plus the half-leading, so the optical distance from the edge to the cap height equals the side padding at any size. [S8]

  ```css
  button {
    --py: 0.5em;
    --px: calc(var(--py) + (1lh - 1cap) / 2);
    gap: var(--px);
    padding: var(--py) var(--px);
  }
  .icon {
    height: 1lh;
    aspect-ratio: 1;
    margin-inline: calc(var(--py) - var(--px));
  }
  ```

- **Concentric button icon.** Size a button icon to one line-height and pull it in with `margin-inline: calc(var(--py) - var(--px))`, so the space around the icon is equal on all sides and the icon-to-label gap matches. Fixed pixel margins break when the font size changes. [S7, S8]
- **Must: pill buttons need optical compensation.** In a fully rounded pill, the semicircular end cuts into the label's padding, so equal nominal padding looks unequal. Add back the missing area, `r × (1 − π/4)` where `r` is the real half-height radius, as extra margin on the label end. Youness marked this one important. [S7]

  ```css
  button {
    --py: 0.5em;
    --px: 1em;
    --pill: calc(var(--py) + 0.5lh); /* true half-height radius */
    --r: var(--pill); /* never 999px in the formula */
    padding: var(--py) var(--px);
    gap: max(var(--py), var(--px) - (1lh - 1cap) / 2);
    border-radius: 999px;
  }
  .icon {
    width: 1lh;
    height: 1lh;
    --edge: calc(var(--py) - var(--px));
  }
  .label {
    --edge: calc(var(--r) * (1 - pi / 4) * var(--r) / var(--pill));
  }
  button > :first-child { margin-inline-start: var(--edge); }
  button > :last-child { margin-inline-end: var(--edge); }
  ```

- **Compensation follows the content.** Each child defines its own `--edge` and the button applies it to whichever child sits at an end, so moving the icon to the other side keeps the optical spacing correct. Never feed the `999px` pill hack into the radius formula. [S7]

## Forms, flows, and states

- **Main button in one spot.** Keep the primary button in the same place across every step of a flow, full width where the layout allows, so users never hunt for Continue. [S5]
- **Must: labels above inputs.** Give every field a visible, persistent label above it. Placeholder text alone is not a label, because it disappears while typing. Use the placeholder only for an example value. [S5, S16]
- **Requirements before typing.** Show input requirements up front, before the user types, not as an error after failure. For passwords, list each rule (for example length and a number) under the field and check them off live as they are met. [S16]
- **Name the button for its outcome.** Label the primary button with what happens when it is tapped, for example "Create account" instead of "Submit", so the result is never a guess. [S16]
- **Must: errors explain the fix.** Error messages say how to fix the problem, for example the expected format, and are tied to the field with `aria-describedby`. Never show a bare "Invalid input". [S5]
- **Inline validation.** Validate each field inline as the user completes it, and confirm when it is fixed, instead of waiting until submit to reveal every error at once. [S9]
- **Total price upfront.** Show the full total, including fees and shipping where they apply, as early as possible. Do not surprise users with extra costs at the last step. [S9]
- **Forgiving search.** Make search tolerate typos, partial words, and synonyms, and suggest close matches instead of returning a dead-end "no results" for a near miss. [S9]
- **Address autocomplete.** Offer address autocomplete that fills city, region, and postal code from a few typed characters, while still letting the user edit every field manually. [S9]
- **Smart defaults.** Prefill the most likely choice so the common path needs no work, for example the user's country, a quantity of 1 (never 0), and the recommended plan preselected. Defaults stay easy to change. [S9]
- **Preserve scroll position.** When a user returns to a list or page, restore where they left off instead of dumping them back at the top. [S5]
- **Show progress.** In multi-step flows, show which step the user is on and how many remain, for example "Step 2 of 3" with a progress bar. [S5]
- **Obvious selected states.** Make the selected option unmistakable with a radio-style indicator or equivalent, not a subtle shade difference. [S5]
- **Separate destructive actions.** Keep Delete far from Save, styled as destructive, so a slip does not destroy work. [S5]
- **Empty states teach.** An empty state explains what happened and offers a next step, such as a shorter search or popular links. Never leave a dead end. [S5]
- **Explain disabled buttons.** If a button is disabled, say why right next to it, for example "Accept the terms to continue". [S5]
- **Readable line length.** Keep body text to about 45 to 75 characters per line, for example `max-width: 65ch` with `line-height: 1.6`. [S5]

## Interaction principles

- **Fitts's law.** Make important targets big and close. A full-width primary button beats a tiny distant target. [S1, S10]
- **Hick's law.** Fewer choices means faster decisions. Trim menus to the options people actually need instead of listing everything. [S1, S10]
- **Doherty threshold / optimistic UI.** Respond to user actions in under 400ms, optimistically if the server is slower, so the interface never feels like it is waiting. Fill the heart before the server answers, and roll back visibly if it fails. [S1, S10, S12]
- **Stage the focus.** When a dialog opens, dim or push back everything behind it so only one thing asks for attention. [S1]
- **Von Restorff effect.** The one item that looks different from the rest is the one people notice and remember. Make the important thing distinct, and do not make everything distinct or nothing stands out. [S10, S13]
- **Peak-end rule.** People judge an experience by its best moment and how it ends, so invest in the peak and make the final step feel complete and satisfying. [S10, S13]
- **Skeleton screens over spinners.** While content loads, show a skeleton in the shape of the coming layout instead of a spinner, so the wait feels shorter and the page does not jump when content arrives. [S12, S13]
- **Layout stability / reserve space.** Reserve space up front for images and late-loading content, for example with `aspect-ratio`, so text and controls do not jump around as things load. [S12, S13]
- **Blur-up images.** Show a blurred low-resolution version of an image first and sharpen it as the full image loads, instead of leaving an empty gap. [S12]
- **Update the part, not the page.** When something changes, update just that list or region in place instead of reloading the whole page and losing the user's place. [S12]
- **Undo over confirmation.** For actions that can be reversed, prefer an undo option afterwards, for example a toast with Undo after deleting, over a confirmation dialog before, so people can move fast and still recover. For actions that cannot be undone, such as deleting an account or sending money, confirm first and name exactly what will happen. [S13, S17]
- **Labour illusion.** When work takes a moment, show it happening, for example the steps being checked or results being gathered, instead of an unexplained wait, so the result feels earned and trustworthy. Do not fake a long wait for instant work. [S13]

## Motion and micro-interactions

- **Fast UI motion.** Keep UI animations under 300ms; dropdowns around 250ms. A 180ms select feels faster than a 400ms one. [S4, S10, S11]
- **Entrances.** Enter from a slight scale down (0.95 to 0.97) with opacity 0. Start popovers at 0.95, never from scale 0. [S3, S4, S11]
- **Button press.** React the moment a button is tapped: scale it to 0.97 while pressed, for example `button:active { scale: 0.97 }` with `transition: scale 150ms ease-out`, instead of waiting for the action to complete. [S3, S4, S12]
- **Easing by direction (slow in, slow out).** Things entering or leaving use ease-out, never ease-in. Things moving within the screen use ease-in-out, easing at both ends so movement looks natural instead of robotic. [S4, S10, S11]
- **Custom easing curves.** Prefer a custom curve such as `cubic-bezier(0.645, 0.045, 0.355, 1)` over the built-in CSS easings. [S4]
- **Transform and opacity first.** Move and scale elements with `transform`, and fade them with `opacity`. Never animate `top` or `left`, so the browser does not redo layout every frame. Three effects in this rulebook are allowed exceptions, kept brief and on small areas: accordion height, crossfade blur, and mask reveals. [S3, S17]
- **GPU hint for shaky motion.** Add `will-change: transform` to elements whose animation stutters, so they stay on the GPU. Apply it to the animating element, not broadly. [S4]
- **Directional steppers.** Slide the next step in from the direction of travel instead of crossfading, so forward and back feel different. [S3]
- **Smooth accordions.** Enable `interpolate-size: allow-keywords` on `:root` so `height: auto` can animate smoothly in accordions. Browsers without support open them instantly, which is an acceptable fallback. This is an allowed exception to transform and opacity first. [S3, S17]
- **Origin awareness.** Things grow out of where they were clicked or tapped, not from an arbitrary center. Set a popover's `transform-origin` to the button that opens it, so it grows out of its trigger. Radix and Base UI expose a CSS variable for this. [S4, S10]
- **Tooltip delay once.** Delay only the first tooltip. Once one tooltip is open, show neighboring tooltips instantly, with no delay and no animation. [S3, S4]
- **No animation for keyboard movement.** Do not animate anything the arrow keys move, such as list or menu highlight movement. [S4]
- **Skip hover animation on frequent controls.** Things people use all day get no hover animation. [S4]
- **Hover without flicker.** Move a child element on hover, not the hovered element itself, so the pointer does not slip off the target and flicker. [S4]
- **Hover only where hover exists.** Put hover effects inside `@media (hover: hover) and (pointer: fine)` so touch screens do not get stuck hover states. [S4]
- **Theme switch without transitions.** Disable transitions while the theme changes, for example `.theme-switching * { transition: none !important }`, so colors snap together instead of crossfading unevenly. [S3]
- **Blur-assisted crossfades.** When a crossfade still feels off, add about 2px of `filter: blur()` during it. For icon swaps, blur the outgoing icon as it fades, around `blur(4px)`. [S1, S2, S4]
- **Stagger groups.** Stagger a group of entering items such as list rows, for example Motion's `stagger(0.07)`, bringing them in one after another instead of animating them all in unison as one block. [S4, S10, S11]
- **Instant swap layout.** When swapping one element for another, let the new one take its place right away, for example AnimatePresence `mode="popLayout"`, instead of waiting for the old one to leave. [S4]
- **Rolling numbers.** Roll changing digits like an odometer instead of swapping them instantly. [S4]
- **Spring handoff on release.** On release of a flick or drag, hand off to a spring that keeps the release velocity, for example `animate(y, 0, { type: "spring", duration: 0.5, bounce: 0, velocity })`, instead of a fixed-duration transition. [S3]

- **Pulse to confirm.** Confirm success with a small drawn check plus a pulse on the control itself, instead of instantly swapping its content. [S1]
- **Expand the same element.** Grow a card into its detail view as the same object instead of replacing it with a disconnected screen, so the user keeps their place. [S1]
- **Reveal with masks.** Reveal images and cards with a mask wipe rather than a plain fade when the reveal should feel deliberate. [S1]
- **Frequency of use.** The more often something is used, the less it should animate. Daily tools such as a command palette open instantly. [S1, S4, S10]
- **Interruptible motion.** Let people change their mind mid-animation, for example cancelling a button press by moving off it, instead of locking them in until the animation finishes. [S10]
- **Exits shorter than entrances.** Make exit animations shorter than the matching entrance, so dismissing something feels snappy and gets out of the way. [S11]
- **No bounce on everyday UI.** Keep routine dialogs and controls crisp with ease-out instead of a bouncy spring. Save bounce for rare, playful moments. [S11]

### Rare moments only

These are not defaults. Use one only when both are true: the moment is infrequent and worth celebrating, such as finishing onboarding or completing an order, and the product's tone is playful enough to carry it. Use at most one or two per moment. Never use them on navigation, forms, menus, dialogs, or anything people repeat daily. When unsure, leave them out. [S17]

- **Exaggeration.** Exaggerate feedback at key moments so the moment lands, for example a bigger confirmation pulse than strict realism would suggest. Save it for moments that matter. [S10]
- **Squash and stretch.** Let things squish slightly on impact and stretch in motion, so they feel physical instead of rigid. [S10, S11]
- **Anticipation.** Add a small wind-up before a motion, signalling what is about to happen, instead of starting the main movement cold. [S10, S11]
- **Follow-through.** Let details keep moving a beat after the main element stops, instead of everything freezing at once. [S10, S11]
- **Secondary action.** Add a small supporting flourish that backs up the main action without competing with it. [S10]
- **Arced travel.** Move traveling elements along an arc, not a straight line. At the arc's peak, scale up to about 1.3 and grow the shadow, then settle back. [S4, S10, S11]

## Carousels and drag

- **Edge fade.** Fade carousel edges with a mask, for example `mask: linear-gradient(90deg, transparent, black 15% 85%, transparent)`, to signal more content off-screen. [S2]
- **Overscroll resistance (rubber banding).** Past either end of a carousel or scroll area, add resistance that grows the further the user pulls, stretching past the end, then spring back on release. [S1, S3, S10]

## Accessibility and responsive behavior

- **Must: visible keyboard focus.** Every interactive element shows a clear `:focus-visible` indicator with at least 3:1 contrast against what surrounds it. Never remove an outline without replacing it. [S17]
- **Must: contrast ratios.** Text has at least 4.5:1 contrast with its background, or 3:1 for large text (24px and up, or bold from about 18.7px). Icons and control boundaries needed to understand the interface have at least 3:1. Disabled controls and decoration are exempt. [S17]
- **Must: reduced motion.** Under `prefers-reduced-motion: reduce`, replace movement, scaling, parallax, and shakes with an instant change or a short fade. Keep the feedback itself, and never hide content that waits for an animation. [S17]

Also covered above: tap targets, error feedback beyond color, labels above inputs, hover effects gated to hover-capable pointers, and `100dvh` for mobile full-height sections.

If any rule conflicts with an accessibility need, accessibility wins and the deviation is noted.
