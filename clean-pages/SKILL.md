---
name: clean-pages
description: Make or redo a web page so it is simple, calm and made for a phone first. Plain words, one idea to a section, a lot of white space, one easy-to-read font, white and one soft colour taking turns, one accent colour for actions, big tap targets, and one way to act on screen at a time. Use it for a homepage, landing page, service or location page, about or contact page, or a privacy policy or terms page (a plain "In short" first, the full text after). It holds the rules, the look in numbers with a CSS starter, and a loop to write, build, check and look.
---

# Clean pages

Most pages try to say everything at once. A clean page says one thing at a time, in words anyone understands, on the
phone in their hand. People glance; they don't read. Give them less, and make each part easy.

Follow these rules as written. Where a brand already has its colours or font, keep the rules and swap the values
(`look.md` says how).

## The rules

**1. Simple words.** Short sentences, everyday words, active voice. Say what it is and what it does for the reader. A
button says what happens: "Call now", "Book a visit", "Send us your website"; never "Submit", "Learn more" or "Get
started".

**2. One idea to a section.** One heading, one or two short lines, at most one list or one number. If a section needs
explaining, it's the wrong section. Cut a section before you shrink its text.

**3. A lot of empty space.** Big gaps between sections (about 84 px on a phone, 128 px on a computer) and around
headings. Nothing boxed, shadowed or decorated to fill space.

**4. Phone first.** Design every screen at 360 x 651 CSS pixels (a common Android phone, with its browser's bars), then
for computers at 1440 x 900. On a phone:
- the first screen shows the whole offer: the headline, one line, the main button and a second one, a call line ("Or
  call or text …"), and a photo, if there is one, shrunk to the room that's left;
- every row of buttons is stacked, all one width (`min(100%, 330px)`);
- one way to act on screen at a time: a sticky bar's button hides while the page's own buttons or a form are on screen;
- every tap target is at least 44 px tall; small links get padding to reach it;
- no heading leaves one word alone on its last line (`text-wrap: balance`);
- nothing is wider than the screen, so the page never slides sideways;
- a link to a form puts the form's heading just under the bar, and the whole form fits one screen.

**5. Each part ties back to what you do.** A problem the reader has, then what you do about it: "So every page we build
is fast, even on one bar of signal." No "Why us" section and no list of claims about yourself: show the reader's loss,
and your answer to it.

**6. Numbers, simply.** At most one number to a section, said the way people count: "Over half", "6 in 10", "3
seconds". Round down, never up, and only from a source you can name. A number that needs a clause to explain it is the
wrong number.

**7. One font, one tint, one accent.** One readable sans serif for everything (Lexend by default), 18 px on phones.
White and one soft tint taking turns, section by section. Dark ink for text, a softer ink for second lines, one accent
colour for buttons and links. Light only. No gradients, no cards with shadows, no rows of icons, no stock photos.

**8. No filler type.** No small labels or ALL CAPS words above headings. No dashes as punctuation: use a full stop, a
comma or a colon. No emoji as icons. No strings of items joined by dots.

**9. Never invent a fact.** Every name, number, price, date, review and promise comes from the brief or a source you
can name. If something is missing, leave it out and say so in your notes.

**10. Legal pages: plain first, then the full text.** A privacy policy or terms page opens with "In short": 6 to 12
points of one sentence each, every one a sentence of the full text made simpler, with the same meaning, no more and no
less. Then "The full policy" (or terms), word for word, with every heading, link and id it had.

## The shape of a page

1. **The bar:** the name, with a small round photo or logo, linking home. On a page with an action, a small button that
   shows only when no other way to act is on screen. A page with nothing to do, like a policy, has a plain bar.
2. **The first part,** on the tint: the headline (what you do, for whom, in a few words), one line under it, the
   buttons, the call line, then one photo if there is one.
3. **The sections,** white and tint in turn, one idea each. Pick only what this page needs, in the order the reader
   needs it: how it works (numbered steps, only if it really is a sequence); one number and what you do about it; what
   they get (a short list); who you are (real names, real words); questions people ask (folded, in `details`); the
   action again.
4. **The footer,** on the tint: the name, how to reach you, the address, and the two or three links people look for.

## How to work

1. **Gather the facts first,** from the brief, the live page or the client. List them, and use only these.
2. **Plan the sections,** one line each: the idea, and why the reader needs it there.
3. **Write all the words before any styling.** Read them aloud and cut every sentence that doesn't help. Keep headings
   under about eight words.
4. **Build** with the CSS starter in `look.md`: one HTML file or the site's own templates, no framework, one font
   file, and a script only for what can't be done without one.
5. **Check without a browser:** one `h1`; headings in order; a title and a description; alt text on every image; no
   dash as punctuation; no small label over a heading; every fact on your list and none that isn't; the HTML balanced;
   and, when redoing a page, every old id and anchor kept.
6. **Look at it** in a browser at 360 x 651 (the first screen, then the whole page) and at 1440 x 900. Fix what you
   see: a word alone on a line, a button twice on one screen, a cramped gap, text under 16 px, a tap target under 44
   px, sideways scrolling. Then look again.
7. **When redoing a page,** keep notes: every word you changed (old, new, why).

## What it needs

Nothing: no tool, account or API key. A browser helps with step 6. Lexend is free (SIL Open Font License): host the
file yourself, or load it from Google Fonts, which sends each visitor's request to Google.
