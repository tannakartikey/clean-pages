# Clean Pages

A Claude skill that makes web pages simple, calm and made for a phone first.

![The same plumber's homepage on a phone: made by Claude without the skill, and with it](examples/images/before-after.jpg)

**See both pages live:** [proposals.kartikey.dev/skills/clean-pages](https://proposals.kartikey.dev/skills/clean-pages/)

## What it does

Most pages try to say everything at once. With Clean Pages, Claude says one thing at a time, in plain words, on the
phone in your reader's hand:

- simple words, one idea to a section, and a lot of white space;
- every screen designed at 360 x 651 first, then for computers;
- one easy-to-read font (Lexend), white and one soft tint taking turns, and one accent colour for actions;
- on phones, every row of buttons stacked, one way to act on screen at a time, and tap targets of 44 px or more;
- no small labels over headings, no dashes, no "Why us" section, and every fact from the brief, none invented;
- privacy and terms pages that open with a plain "In short", then the full text, word for word.

It also gives Claude the look in numbers, a CSS starter, and a loop to write, build, check and look.

## Before and after

Claude Opus 5.5 made a homepage for a made-up plumber twice, from the same task and the same facts
([the task](examples/task.md)). One try each, nothing picked and nothing touched up. The second time, it read the
skill first.

| | Without the skill | With the skill |
|---|---|---|
| Words | 482 | 225 |
| Text sizes | 24 | 14 |
| Smallest text | 11 px | 16 px |
| Colours | 16 | 8 |
| Labels above headings | 5 | 0 |
| Length on a phone | 11 screens | 7 screens |

Counted from each page's code, and the length from full-page pictures at 360 x 651.

The pages as Claude wrote them: [without the skill](examples/without-skill/index.html) and
[with it](examples/with-skill/index.html). To see them with their fonts, open them live:
[without](https://proposals.kartikey.dev/skills/clean-pages/before/) and [with](https://proposals.kartikey.dev/skills/clean-pages/after/).

## Install

**Claude Code:** put the `clean-pages` folder in `~/.claude/skills/` (for every project) or in a project's
`.claude/skills/`.

```sh
git clone https://github.com/tannakartikey/clean-pages
cp -r clean-pages/clean-pages ~/.claude/skills/
```

**Claude apps that take skills:** zip the `clean-pages` folder and upload it as a skill.

## Use it

Ask Claude to make or redo a page: "Make the homepage for my bakery", "Redo our privacy policy". Claude picks the skill
up when the task fits, or say "use the clean-pages skill".

## What it needs

Nothing: no tool, account or API key. A browser helps Claude look at the page at phone size. Lexend is free (SIL Open
Font License): host the file yourself, or load it from Google Fonts, which sends each visitor's request to Google.

## Who made it

Kartikey Tanna, partner and CTO in two US-based, AI-native companies, one of them [Hero Group LLC](https://herogroup.ai),
and the founder of [eKard](https://ekard.app). He and his wife Sweta, a designer for more than ten years, make websites
for businesses: [see what we do](https://proposals.kartikey.dev/).

## License

MIT
