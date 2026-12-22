# Reasons and examples

One row per rule in `rules.md`, under the same section and rule name. `rules.md` is the authority. If a row here disagrees with it, follow `rules.md` and fix the row.

## Layout, spacing, and optical alignment

| Rule | Why | Do | Do not |
| --- | --- | --- | --- |
| Spacing scale | Repeated distances read as one system and stop one-off guesses | 16px inside cards, 32px between them, both from the scale | 13px here, 18px there, 21px on the next card |
| Breakpoints follow content | Devices change, but content always breaks at its own width | Switch to two columns when cards reach a comfortable width | Add a breakpoint per phone model |
| Few alignment lines | Each extra edge is one more thing the eye must sort out | Align sidebar labels, headings, and badges to one left line | Indent every group by a different amount |
| Concentric corners | Parallel curves look like one object | 20px outer radius, 8px padding, 12px inner radius | 20px radius on both card and inner image |
| Optical centering | Visual weight differs from the bounding box | Nudge a play triangle right until it looks centered | Trust the box center for a triangle |
| Optical overshoot | Round shapes look smaller than square ones of equal height | Draw a circle slightly taller than the square beside it | Force both to exactly 24px |
| Proximity grouping | People read closeness as belonging | Price 4px from its product, 24px from the next one | Equal gaps between price, product, and next product |
| Divider insets | The line follows the text column, so rows read as one list | Start the divider where the name starts | Run the line under the avatar to the screen edge |
| Shared baseline | A common baseline makes number and unit one phrase | Set "49" and "/month" on the same baseline | Vertically center the small unit beside the number |
| Focal cropping | Faces and subjects carry the meaning of a photo | Set `object-position` on the subject's face | Center-crop and cut off the head |
| Honest bar lengths | Bar length is read as quantity | Start the axis at 0 | Start at 90 so 95 looks double 92 |

## Typography

| Rule | Why | Do | Do not |
| --- | --- | --- | --- |
| Type scale | A few distinct sizes make the hierarchy obvious | 16px body, 20px subheading, 32px title | 15, 16, 17, and 18px on one screen |
| Tabular figures | Equal digit widths keep live numbers still | `font-variant-numeric: tabular-nums` on a timer | Proportional digits in a countdown |
| Balanced headings | Even lines look deliberate and scan faster | `text-wrap: balance` on headings | Leave one word alone on the last line |
| Optical kerning | Angled pairs leave visible holes in large text | Tighten "AV" in a logo or hero title | Accept the default gap at 96px |
| Hanging punctuation | The letters, not the quote mark, form the edge | Pull the opening quote into the margin | Let the quote mark indent the first line |

## Color and visual style

| Rule | Why | Do | Do not |
| --- | --- | --- | --- |
| OKLCH palettes | Equal lightness values look equally light | Keep L fixed and change the hue | Expect HSL yellow and blue at 50% to match |
| OKLCH gradients | The midpoint keeps its color | `linear-gradient(90deg in oklch, blue, orange)` | Blend blue to orange in sRGB through grey |
| Alpha borders | Translucent lines adapt to what is behind them | `rgb(0 0 0 / 0.12)` | `#e5e5e5` on every background |
| Simultaneous contrast | Surroundings change how a gray looks | Tune the gray separately for light and dark surfaces | Reuse one gray everywhere unchecked |
| One accent / one primary button | A single loud element shows the way forward | Filled "Continue", quiet "Back" | Three filled buttons side by side |
| Tinted neutrals | A hint of brand hue ties grays to the palette | Slightly blue grays with a blue brand | Pure `#808080` beside a warm brand |
| Text over photos | Photos vary, so text needs a steady background | Dark gradient behind a white headline | White text straight on a bright sky |
| Dark mode depth | Shadows disappear on dark surfaces | Make the sheet one shade lighter than its backdrop | Rely on a black shadow on near-black |
| Solid drawing | Depth cues tell people what can be handled | Layer or shade a card that can be dragged | Leave a draggable card flat and lifeless |

## Components and interaction

| Rule | Why | Do | Do not |
| --- | --- | --- | --- |
| Icon and text weight | Matching strokes make icon and label one unit | 1.5px icon stroke beside regular text | Hairline icon beside bold text |
| Tap targets | Fingers are imprecise and misses are frustrating | 20px icon with a 44px hit area | 20px icon with a 20px hit area |
| Error feedback beyond color | Some people cannot distinguish the error color | Red border plus icon and message | Red border alone |
| Full-height sections | Mobile browser bars change the visible height | `min-height: 100dvh` | `height: 100vh` with a button hidden at the bottom |
| Icons need labels | Most icons have more than one meaning | Archive icon with the word "Archive" | A lone box icon |
| Sticky action bar | The action stays available when the decision is made | Price and "Add to cart" fixed at the bottom on mobile | Make people scroll back up to buy |
| Live preview | Seeing the result removes guesswork | Recolor the product as a swatch is chosen | Show the color only after saving |
| Recently viewed | Returning is easier than searching again | Row of the last items opened | Make people repeat the search |
| Toast timer pauses on hover | Pointing or focusing signals the message is in use | Pause while hovered or focused | Dismiss it under the pointer |
| Toast duration scales with length | Longer text takes longer to read | Short time for "Saved", longer for two sentences | 3 seconds for everything |
| Stack toasts, fan out on hover | Messages stay available without covering the page | Compact pile that expands on hover or focus | Six toasts down the side of the screen |
| Dedupe repeated toasts | Repeats add noise, not information | "Connection lost (3)" | Three identical toasts |
| Error toasts stay until dismissed | A missed failure can cost people their work | Keep "Upload failed" until it is closed | Fade it out after 3 seconds |

## Buttons: optical padding

| Rule | Why | Do | Do not |
| --- | --- | --- | --- |
| Derive button padding, do not eyeball it | Line height adds hidden space above and below text | Compute `--px` from `--py`, `1lh`, and `1cap` | Pick 10px and 20px by feel |
| Concentric button icon | Relative values hold when the font size changes | Icon at `1lh` with the calculated inline margin | `margin-left: -4px` at every size |
| Pill buttons need optical compensation | The round end cuts into the space beside the label | Add the calculated margin on the label end | Equal nominal padding on both ends |
| Compensation follows the content | The icon can sit on either side | Let each child define its own `--edge` | Hardcode extra padding on the right |

## Forms, flows, and states

| Rule | Why | Do | Do not |
| --- | --- | --- | --- |
| Main button in one spot | A fixed position becomes automatic | "Continue" at the bottom on every step | Bottom right, then center, then top |
| Labels above inputs | Placeholders vanish while people type | "Email" above, `name@example.com` inside | "Email" only as the placeholder |
| Requirements before typing | People can get it right the first time | List password rules and check them off live | Reveal the rules after a failed submit |
| Name the button for its outcome | A specific verb removes doubt | "Create account" | "Submit" |
| Errors explain the fix | Knowing it is wrong does not say what is right | "Use the format DD/MM/YYYY" | "Invalid input" |
| Inline validation | Fixing one field in context is easier than many later | Check the email when the field loses focus | List eight errors after submit |
| Total price upfront | Late costs break trust | Show shipping on the cart page | Add fees on the payment step |
| Forgiving search | People misspell and use other words | "hedphones" returns headphones | "No results" for one wrong letter |
| Address autocomplete | Less typing means fewer mistakes | Suggest addresses and keep fields editable | Lock the fields after a suggestion |
| Smart defaults | The common path needs no work | Quantity starts at 1 | Quantity starts at 0 |
| Preserve scroll position | Losing your place means searching twice | Return to item 40 after closing it | Return to the top of the list |
| Show progress | A known end makes it easier to continue | "Step 2 of 3" | An endless series of Next buttons |
| Obvious selected states | People must be able to confirm their choice | Filled radio plus stronger border | Background one shade darker |
| Separate destructive actions | Distance prevents slips | "Delete" in its own area, styled as destructive | "Delete" right beside "Save" |
| Empty states teach | A blank screen looks broken | "No projects yet" with "Create project" | An empty white panel |
| Explain disabled buttons | People cannot fix what they cannot see | "Accept the terms to continue" beside the button | A grey button with no reason |
| Readable line length | The eye loses its place on long lines | `max-width: 65ch` | Paragraphs across a 1600px screen |

## Interaction principles

| Rule | Why | Do | Do not |
| --- | --- | --- | --- |
| Fitts's law | Large, near targets are faster to hit | Full-width button near the thumb | Tiny link in the far corner |
| Hick's law | Every option adds decision time | Five common actions, the rest under "More" | Twenty equal menu items |
| Doherty threshold / optimistic UI | Fast responses keep people in flow | Fill the heart at once, undo it if saving fails | Wait for the server before reacting |
| Stage the focus | One bright area gets the attention | Dim the page behind a dialog | Leave everything equally bright |
| Von Restorff effect | Difference only works when it is rare | Highlight one plan | Badge every plan |
| Peak-end rule | The ending shapes the memory | Clear, warm order confirmation | End checkout on a blank page |
| Skeleton screens over spinners | The coming layout is visible early | Grey card shapes while cards load | Spinner on an empty page |
| Layout stability / reserve space | Moving content causes mis-taps | Set `aspect-ratio` on images | Let images push buttons down |
| Blur-up images | A preview feels faster than a gap | Blurred thumbnail that sharpens | Empty box until fully loaded |
| Update the part, not the page | People keep their place | Refresh only the changed row | Reload the page after an edit |
| Undo over confirmation | Dialogs slow everyone down, but some actions have no way back | Undo toast after archiving, confirmation before deleting an account | "Are you sure?" on every archive |
| Labour illusion | Visible work explains a real wait | "Checking 3 of 8 airlines" | Add a fake delay to instant results |

## Motion and micro-interactions

| Rule | Why | Do | Do not |
| --- | --- | --- | --- |
| Fast UI motion | Long animations feel like lag | 180ms select | 400ms select |
| Entrances | Real things do not appear from nothing | Start at 0.95 scale and 0 opacity | Start at scale 0 |
| Button press | Instant response confirms the tap | `scale: 0.97` while pressed | React only after the request ends |
| Easing by direction (slow in, slow out) | Starting fast feels responsive | Ease-out for a menu opening | Ease-in for a menu opening |
| Custom easing curves | Built-in curves are weak and look generic | `cubic-bezier(0.645, 0.045, 0.355, 1)` for movement | `ease` everywhere |
| Transform and opacity first | These avoid redoing layout on every frame | `transform: translateY(8px)` | `top: 8px` |
| GPU hint for shaky motion | A dedicated layer can steady the animation | `will-change: transform` on the stuttering card | `* { will-change: transform }` |
| Directional steppers | Direction shows where you are in the flow | Next slides in from the right, Back from the left | Same crossfade both ways |
| Smooth accordions | Motion shows where the content came from | `interpolate-size: allow-keywords` on `:root` | Animate to a guessed `max-height: 1000px` |
| Origin awareness | Growth from the trigger links cause and effect | `transform-origin` at the button | Popover growing from the screen center |
| Tooltip delay once | After the first, the intent is clear | Show neighboring tooltips instantly | Repeat the delay on every toolbar icon |
| No animation for keyboard movement | Key repeat is faster than any animation | Move the highlight instantly | Slide the highlight between items |
| Skip hover animation on frequent controls | Repeated motion becomes a delay | Instant hover color in a toolbar | 300ms hover fade on every row |
| Hover without flicker | A moving target can slip from under the pointer | Lift the inner element, keep the outer still | Move the hovered element itself |
| Hover only where hover exists | Touch screens keep the hover state after a tap | Wrap in `@media (hover: hover) and (pointer: fine)` | Unconditional `:hover` lift |
| Theme switch without transitions | Elements fade at different speeds and look broken | Turn transitions off during the switch | Let every element crossfade |
| Blur-assisted crossfades | Blur hides the two overlapping shapes | 2px blur during the fade | Two sharp icons visible at once |
| Stagger groups | Order guides the eye through the group | 0.07s between list rows | Whole list popping in as one block |
| Instant swap layout | Waiting for the exit feels slow | `mode="popLayout"` | Empty gap until the old item leaves |
| Rolling numbers | The roll shows direction and amount of change | Digits roll from 12 to 13 | Number jumps with no cue |
| Spring handoff on release | Keeping the velocity feels physical | Pass the release velocity to the spring | Fixed 300ms transition after a flick |
| Pulse to confirm | Feedback lands where the person is looking | Drawn check and pulse on the button | Swap the label with no transition |
| Expand the same element | Continuity keeps people oriented | Card grows into its detail view | Unrelated screen replaces the card |
| Reveal with masks | A wipe feels directed | Mask wipe on a hero image | Mask wipe on every thumbnail |
| Frequency of use | Repeated animation becomes waiting | Command palette opens instantly | 300ms palette entrance |
| Interruptible motion | People change their minds | Closing reverses from the current position | Ignore input until the animation ends |
| Exits shorter than entrances | A dismissed item no longer matters | 200ms in, 150ms out | 200ms in, 400ms out |
| No bounce on everyday UI | Bounce draws attention to routine steps | Ease-out on a settings dialog | Springy settings dialog |

### Rare moments only

| Rule | Why | Do | Do not |
| --- | --- | --- | --- |
| Exaggeration | A bigger response marks a real milestone | Large pulse when onboarding is complete | Large pulse on every save |
| Squash and stretch | Deformation gives objects weight | Badge squishes as it lands | Buttons that squish on each tap |
| Anticipation | A wind-up prepares the eye for a big move | Small pull back before a reward launches | Delay a menu with a wind-up |
| Follow-through | Trailing parts make motion feel natural | Ribbon settles after the trophy stops | Dialog contents still moving after it opens |
| Secondary action | A small extra supports the main event | A few sparks around the completed check | Sparks that hide the message |
| Arced travel | Curved paths look natural | Item arcs into the cart on a first purchase | Every row reordering along an arc |

## Carousels and drag

| Rule | Why | Do | Do not |
| --- | --- | --- | --- |
| Edge fade | A fading edge signals more content | Mask the last 15% on each side | Cut cards off cleanly at the edge |
| Overscroll resistance (rubber banding) | Resistance shows the end was reached, not a freeze | Stretch with growing resistance, then spring back | Stop dead at the last card |

## Accessibility and responsive behavior

| Rule | Why | Do | Do not |
| --- | --- | --- | --- |
| Visible keyboard focus | Keyboard users need to know where they are | 2px `:focus-visible` outline with an offset | `outline: none` with no replacement |
| Contrast ratios | Low contrast text is unreadable for many people | `#595959` text on white | `#aaaaaa` text on white |
| Reduced motion | Movement can cause dizziness or nausea | Replace a slide with a short fade | Ignore the setting, or drop the feedback entirely |
