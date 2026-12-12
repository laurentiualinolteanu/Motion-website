# Install in Claude Code

Claude Code loads a skill from a folder with a `SKILL.md` inside it. Two ways to install this one.

## Option A: symlink, keeps the briefs next to the skill (recommended)

```bash
git clone https://github.com/laurentiualinolteanu/Motion-website.git ~/Motion-website
mkdir -p ~/.claude/skills
ln -s ~/Motion-website/skills/motion-site-builder ~/.claude/skills/motion-site-builder
```

The symlink keeps the skill's path inside the repo, so `NN. Brief <Brand>.pdf` resolves two folders up.

## Option B: copy, no clone kept

```bash
git clone --depth 1 https://github.com/laurentiualinolteanu/Motion-website.git /tmp/mw
mkdir -p ~/.claude/skills/motion-site-builder
cp -r /tmp/mw/skills/motion-site-builder/. ~/.claude/skills/motion-site-builder/
```

With a copy, the briefs are not on disk. The skill then reads the two or three briefs it needs from `raw.githubusercontent.com` (see the library section of `SKILL.md`), or you point it at the clone path.

## Check it loaded

Start `claude` in any project and type:

```
/motion-site-builder
```

The name comes from the `name` field in the frontmatter. Claude also picks the skill up on its own when a request matches the description ("animated one-page site", "site like the reels", "product that assembles on scroll").

## Use it

> Build a one-page site for [brand], [what it sells]. Use the motion-site-builder skill.

The skill picks two or three reference entries from `index.md`, reads only those briefs, and builds section by section. Ask for the entry numbers if you want to steer the choice.

## Project-level install

To keep the skill inside one project instead of your whole machine, put the same folder at `.claude/skills/motion-site-builder/` in that project.
