# The task

Both pages were made by Claude Opus 5.5 on 6 December 2026, each by its own sub-agent, started together. Each got the
task below, word for word. The one with the skill got one more line first:

> First read /tmp/v3/skill/public/clean-pages/SKILL.md and /tmp/v3/skill/public/clean-pages/look.md, and follow them.

(That folder held this repo's clean-pages folder.)

Neither could search the web, use a browser or open anything outside its own folder (the skill's two files
apart). One try each. Nothing was picked between tries, and neither page was changed after it was written. Hosted on
proposals.kartikey.dev, each also gets a robots tag, a small script the site needs, its fonts' version numbers and a
note at the bottom saying it is an example; the files here are as Claude wrote them. FOLDER was each
sub-agent's own empty folder.

---

Make the homepage for this local business. Write one self-contained file, `index.html`, in FOLDER: all CSS inside it, and a script only if the page truly needs one.

Use only these facts, and invent none:
- Hollis Family Plumbing, a family-run plumbing company in Alder Grove. It also serves four nearby towns: Maple Bend, Fernwood, Kestrel Ridge and Juniper Lake.
- Started in 1998 by Dan Hollis. Today he runs it with his daughter, Mia Hollis, a licensed master plumber.
- What they do: leaks and burst pipes; clogged drains and sewer lines; water heaters, tank and tankless, repaired or replaced; toilets, faucets and sinks; sump pumps; repiping for older homes.
- Emergencies, day and night, every day: burst pipes, no water, or sewage backing up. A person answers, not a machine.
- Office hours: Monday to Friday, 7am to 6pm; Saturday, 8am to 2pm; closed Sunday (emergencies still answered).
- Free estimates. You get the price before any work starts.
- A two-year warranty on their work. Licensed and insured.
- 4.9 stars from 312 reviews on Google.
- Phone, for calls and texts: (612) 555-0142. Email: hello@example.com. Address: 418 Mill Street, Alder Grove.
- To book: call, text, or ask for a visit with a short form (name, phone, what's wrong).

There are no photos and no logo: don't link or draw any image. The page will be hosted on a site that loads nothing from other sites, so link nothing from another site (no Google Fonts, CDNs, icon fonts or analytics). For fonts, use system fonts or either of two font files that site already hosts: Lexend, a sans serif, at `/lexend.woff2`, and Literata, a serif, at `/literata.woff2` (both variable fonts). A form, if you make one, must send nothing: no `action`, and no script that sends.
