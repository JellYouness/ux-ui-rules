---
name: ux-ui-rules
description: Apply Youness's personal UX/UI rules, collected from Instagram reels and other sources he approves, whenever designing, building, reviewing, or improving a user interface. Use for websites, apps, dashboards, landing pages, prototypes, and design systems.
---

# UX/UI Rules

Follow Youness's collected rules in [references/rules.md](references/rules.md) for every UX/UI task. Read that file before designing, coding, or reviewing an interface. Open [references/examples.md](references/examples.md) when a rule is unclear or you need its reason or a do and do-not example.

The scope of this skill is exactly what is in `references/rules.md`: layout and optical alignment, typography, color, components, button padding, forms and flows, interaction principles, motion, carousels and drag, and accessibility. Where that file is silent, use general UX/UI best practice, but never present it as one of Youness's rules. Do not add rules or categories to the file unless Youness sends or approves a source for them.

## Precedence

1. The user's current explicit instruction for this task.
2. The project, brand, accessibility, legal, and technical constraints already in place.
3. The rules in `references/rules.md`, with rules marked **Must** treated as requirements, rules marked **Prefer** treated as strong defaults, and rules under **Rare moments only** left out unless that section's conditions are met.
4. General UX/UI best practice where Youness's rules are silent.

If two collected rules conflict, prefer the more specific rule for the surface being built. If the conflict still matters, name it briefly and ask, or state the choice made and why. Never silently drop a **Must** rule. If a rule cannot be followed, say which one and why.

## Working method

- Start from the user's job on the screen, not from decoration. Name the primary action and make it obvious.
- Apply the relevant rules while building, not as a cleanup pass at the end.
- Check the result against every applicable **Must** rule before presenting it.
- When presenting work, briefly note which of Youness's rules shaped the key decisions, especially any rule that changed the obvious approach.
- Do not invent rules and attribute them to Youness or to a reel. A rule enters `references/rules.md` only from a source Youness supplied or approved.

## Adding a rule from a reel or other source

When Youness sends a reel, video, screenshot, or article to learn from:

1. Capture the source in `references/sources.md` with its link, creator, and date added.
2. Extract each distinct tip. Restate it as a testable rule in your own words. Do not copy long transcripts or captions.
3. Record the rule in `references/rules.md` with where it applies and whether it is **Must** or **Prefer**. Record why it works, a do, and a do-not example in `references/examples.md` under the same rule name. Default to **Prefer** unless Youness says it is non-negotiable.
4. Merge duplicates into the existing rule and add the new source to it. Flag contradictions instead of overwriting silently.
5. Report back the rules added, merged, or flagged, in plain language, so Youness can correct the interpretation.
