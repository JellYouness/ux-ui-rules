# ux-ui-rules

A personal UX/UI rulebook as a portable agent skill, built from design tips collected from Instagram reels and restated as testable rules. The same skill works in Claude Code, Codex, and other agents that support the SKILL.md format.

The rules cover layout and optical alignment, typography, color, components, button padding, forms and flows, interaction principles, motion, carousels and drag, and accessibility. See [references/rules.md](references/rules.md) for the rulebook, [references/examples.md](references/examples.md) for the reason and examples behind each rule, and [references/sources.md](references/sources.md) for where each rule came from.

## Install once, update everywhere

Clone the repo once, then link that single clone into each agent's skills folder. Every agent then reads the same files, so one `git pull` updates all of them.

```sh
git clone https://github.com/JellYouness/ux-ui-rules.git ~/skills/ux-ui-rules

# Claude Code
mkdir -p ~/.claude/skills
ln -s ~/skills/ux-ui-rules ~/.claude/skills/ux-ui-rules

# Codex
mkdir -p ~/.codex/skills
ln -s ~/skills/ux-ui-rules ~/.codex/skills/ux-ui-rules
```

On Windows, use directory junctions in PowerShell instead of symlinks. Junctions do not need administrator rights.

```powershell
git clone https://github.com/JellYouness/ux-ui-rules.git $HOME\skills\ux-ui-rules
New-Item -ItemType Directory -Force $HOME\.claude\skills, $HOME\.codex\skills
cmd /c mklink /J $HOME\.claude\skills\ux-ui-rules $HOME\skills\ux-ui-rules
cmd /c mklink /J $HOME\.codex\skills\ux-ui-rules $HOME\skills\ux-ui-rules
```

For a single project instead of all projects, link or clone into `.claude/skills/ux-ui-rules` or `.codex/skills/ux-ui-rules` inside that project.

## Update

```sh
cd ~/skills/ux-ui-rules && git pull
```

That is the whole update. Because each agent's skills folder links to this one clone, Claude Code and Codex both see the new rules on their next run. Do not copy the folder into each agent, because copies go stale and each one then needs updating by hand.

New rules are added by committing changes to `references/rules.md`, `references/examples.md`, and `references/sources.md`, then pushing. Anyone who installed with the clone-and-link method gets them with one `git pull`. See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.
