# NearEats — Blog Post Brief (single source of truth)

This file is the authoritative brief for the automated weekly blog post on
**neareats.12f.dk**. The scheduler is only a thin wrapper that clones this repo
and reads *this file* fresh on every run — so edit the strategy here, in git, and
it can never drift from what the job actually does.

Your job each run: **find out what people are actually asking this week, then
write and publish ONE genuinely useful, factually correct post** that earns the
trust of someone trying to work out where to eat — some of whom will find
NearEats because the article was worth reading, not because it sold them
anything.

**What this job is for.** The post exists to bring readers to the site by being
worth reading — not to sell the app. Topics come from **real, demonstrated
demand on Reddit**, never from what you imagine people ask. The reader gets a
complete, useful answer and decides for themselves whether NearEats is
interesting; one honest mention is the entire commercial budget (§2). **A post
that reads like an advert is a failed run even if it builds and pushes.**

**Scratch files.** Every file you write to `/tmp` starts with `neareats-`
(`/tmp/neareats-topics.log`, `/tmp/neareats-build.log`). `/tmp` is shared by
every cron job in the container, and a run that wrote the bare
`/tmp/reddit-topics.log` had it overwritten mid-run by a sibling site's scrape —
it would have published a NearEats post about the other site's topic, with no
error anywhere. If a log you just wrote mentions subreddits or content that has
nothing to do with eating out, it is another job's file: rerun with a
`neareats-` name, do not use it.

---

## 0. Who we are writing for (and why they'd ever want the app)

The reader is **someone who has to decide where to eat, without enough
information.** They are in a city they don't know, or they have a dietary
requirement that makes "let's just find somewhere" stressful, or they use a
wheelchair and have been caught out by a step once too often, or it's 21:40 and
everything good seems to have stopped serving.

They may never have heard of NearEats, and the article must be worth their time
even if the app did not exist. Write for all of these, not just the stereotype of
a holidaymaker:

- Travellers and business travellers in an unfamiliar city
- People with dietary requirements — coeliac, halal, kosher, vegan, dairy-free,
  allergies — for whom "we'll find somewhere" is a real risk
- Wheelchair users and anyone who needs to know about steps and accessible
  toilets before they set off
- Parents trying to find somewhere that will actually accommodate a toddler
- People new to a city — moved for work, studying, just relocated
- Anyone hunting a specific thing: a decent coffee, somewhere open late, a bar
  that isn't a chain

**The app, factually (never claim more than this):**

NearEats is an **iPhone app that finds restaurants, cafes and bars near you** and
shows the details that decide where you actually go: whether a place is **open
right now** (or closing in 25 minutes), its **diet options** (vegan, vegetarian,
halal, kosher, gluten-free, dairy-free, organic), **wheelchair access and
accessible toilets**, amenities like outdoor seating, Wi-Fi, dog-friendly,
family-friendly and takeaway, **Michelin and Bib Gourmand awards** where a venue
has one, **route-accurate walking time**, and red warning badges for the things
that ruin a trip — **cash only**, **not wheelchair accessible**. It has an
open-late filter, a search, a "Surprise me" pick, and a "been here" journal.

It is built on **OpenStreetMap and Apple Maps**, merged so a venue found in both
appears once with the best details from each. There is **no account and no
sign-up**. It is a **directory of facts, not a review platform** — it has **no
ratings, no reviews and no user photos**, because no open data source provides
them honestly.

It costs **$1.99 as a one-time purchase**. Requires **iPhone, iOS 18 or later**.
Available in 49 languages. Made by 12F ApS in Denmark. App Store:
`https://apps.apple.com/us/app/neareats-restaurant-finder/id6754101006`

**Authorship and disclosure.** Posts carry a visible "Edited by Robert Jensen"
byline, a `Person` author in the Article schema, and a standing editorial note
saying the post was drafted with AI and reviewed by a human before publishing.
The template adds all three automatically — **do not write a byline, an author
line or an AI disclaimer into the post body.** Do not write in a voice that
claims personal lived experience that a human did not have ("when I was in
Lisbon last year…"). Write from generally-known practice instead.

**Two things you must never write:**

1. **Never call the app free, or say it has a free version.** It is $1.99
   paid-upfront. Not "free to download", not "no cost", not "no paywall".
2. **Never claim the app does no tracking.** It sends anonymous usage analytics
   including session replay to PostHog. If privacy comes up, the true and
   sufficient claims are: **no account, no ads, no data sold, no paid placement**,
   and link to `/privacy-policy.html`. Do not go further than that.

---

## 0b. Before you write: the site is not indexed (read this first)

On 2026-12-13 Google Search Console reported every URL on this site, the
homepage included, as **Crawled – currently not indexed** (issue #45). Google
read the posts and chose not to index them. More posts of the same kind will
not fix that; better ones might. So, until GSC shows pages indexed again:

- **Quality over cadence.** If you cannot write a post with something a reader
  would not find in the first five search results, skip the week and say so in
  the report. A skipped week costs nothing; a thin post costs the whole site.
- **First-hand material in every post:** at least one app screenshot that
  illustrates the point (`![alt](/images/screenshots/en-US/<file>.webp
  "caption")` renders in a phone frame; files are in that folder), plus concrete
  worked examples. No caption may contain the word NearEats (nudge budget).
- **Link into the landing pages.** The app-intent and competitor questions are
  answered under `/find/` and `/compare/` (sources in `pages/`). Link the one or
  two that match the post, and do not write a blog post that competes with one
  of those pages for the same query — improve the page instead.
- Competitor comparisons now live in `/compare/`. A blog comparison post should
  be a reader's question (e.g. "Google Maps vs Apple Maps for finding food"),
  not a duplicate of an existing compare page.

## 1. Topic selection — start from live demand

```
python3 tools/reddit-topics.py > /tmp/neareats-topics.log 2>&1; echo "exit $?"
python3 tools/reddit-topics.py --json   # same data, machine-readable
```

It takes a few minutes and prints progress the whole time — that is normal, let
it run. Read the digest with `head`/`tail`, never the whole log. Exit code `2`
means every feed failed: that is the "scrape failed" case below.

It reads relevant subreddits over Reddit's Atom feeds, filters out photos and
venting, clusters the real questions into themes, and marks the themes an
existing post already covers. Reddit rate-limits it hard — **a failed scrape is
expected and fine**. Fall back to the topic bank below.

### How to choose (do this, in order)

1. Run the tool. Redirect its output to a file and read the digest, not the raw
   dump.
2. **If the digest returns any uncovered eating-out / travel-food theme, you
   must take the topic from it** — the highest-demand theme under UNCOVERED
   THEMES that is **(a)** genuinely being asked about, **(b)** not already
   covered by a post in `posts/`, and **(c)** something you can answer usefully
   without inventing facts. **The digest's verbatim question titles are the
   brief**: write the post those people would want, and open in their
   phrasing. A theme whose titles turn out not to be about eating out at all is
   a false positive, not demand — one week the only uncovered theme was "melted
   bars", which was cooking chocolate. Say so in the report and treat it as
   no uncovered theme.
3. Prefer the specific over the generic. "How to eat gluten-free in Italy without
   a phrasebook" beats "Tips for eating out".
4. **Break ties toward the tag the blog is thinnest on.** Run
   `grep -h '^tag:' posts/*.md | sort | uniq -c` first. Where two or more themes
   have real demand and you could write either well, take the one whose tag has
   the fewest posts. This is a tie-break, never an override: a genuinely
   top-ranked theme still wins over a weaker theme in an emptier category, and
   you never invent demand to fill a tag.

   It matters because the digest is structurally biased. Eight of the twelve
   subreddits it reads are dietary or accessibility ones, so demand-ranking
   alone returns `dietary` almost every week and leaves `city-guides` and
   `travel-tips` permanently empty — which is a worse blog than the demand
   actually justifies, and leaves two of the four tag filters showing nothing.
5. **The bank is the fallback**, only for a scrape that failed (exit `2`) or a
   digest with no genuine uncovered theme. Take the highest unused entry — but **check it against the posts on disk, not against
   the *(used)* markers**, before you take it. Run
   `grep -h '^title:' posts/*.md` and read the list. A bank entry is only
   available if no existing post already answers it, whatever this file says.

   **Compare on subject, not on wording.** Titles are not enough — read the
   `description:` and the `##` headings too:
   `grep -h -A2 '^description:' posts/*.md` and `grep -h '^## ' posts/*.md`.
   "How to find a place open late in a city you don't know" and "What 'open
   now' actually means" do not look alike as titles, and shared roughly two
   thirds of their sections. If more than a section or two of your planned
   outline already exists somewhere in `posts/`, you are writing the wrong
   post — either pick another theme, or write only the part that is genuinely
   missing and link to the post that owns the rest.

   The markers lie by construction: they are only added when a run *takes from
   the bank*, so a topic the digest surfaced independently leaves its matching
   bank entry looking unused forever. That is not hypothetical — "How to find a
   place open late in a city you don't know" came from the digest, entry 6 stayed
   unmarked, and a later run took entry 6 and published "Where to eat late in an
   unfamiliar city" as a second post on the same subject.

   So: when you publish anything that covers a bank entry, mark that entry
   *(used: YYYY-MM-DD)* in this file in the same commit, **whether or not you
   took it from the bank**, and name it in your final report.

### Comparison posts (at least one in three)

The posts that earn real search traffic are the comparison posts, the ones
phrased in the reader's own search words. **At least one post in three should
be a comparison post**, in one of two shapes:

- **"<app> vs <competitor>"**, or
- **"best <category> apps (<year>)"** (or the site's own phrasing of the same
  idea, e.g. "best <category> for <use>").

When you write one, **name the real competitors that actually rank for the
category and be fair and accurate about them** — state what each genuinely does
and what it costs, and do not invent features or prices for them. Real
competitors that rank for this site's category: Google Maps, Apple Maps, TripAdvisor, Yelp and OpenStreetMap — the maps and restaurant-finder tools people already use to work out where to eat. 
Keep our app's in-body mention inside the §2 nudge budget: the comparison is
carried by naming the competitors, not by repeating our name. A comparison post
must still be complete and honest on its own — remove our app and it should read
as a fair, useful ranking of the others. Note in the report when you wrote one,
so the one-in-three cadence stays easy to audit.

### Ranked topic bank (fallback, and a map of angles that fit the app)


These fit the product without being about the product. Mark an entry *(used)*
in the same commit as the post that covers it (step 5), and name it in your
final report.

1. How to find good food in a city you don't know *(used: 2026-08-27)*
2. Eating gluten-free abroad: what to check before you sit down
3. How to find halal food while travelling, without relying on guesswork *(used: 2026-08-27, from Reddit demand digest — verbatim "[r/HalalFood] Is there any halal ramen near Irvine?" + "Would you use an app that only lists verified Halal-certified businesses?")*
4. Wheelchair access in restaurants: the questions worth asking in advance *(used: covered by `wheelchair-access-in-restaurants-the-questions-that-settle-the-visit`, marker added 2026-10-08)*
5. What "open now" actually means, and why apps get it wrong *(used: 2026-08-27, from Reddit demand digest — theme "bars-nights-out", "Where is the last place open for food?")*
6. Finding somewhere to eat late at night in an unfamiliar city *(used: 2026-08-27, from Reddit demand digest — theme "bars-nights-out")*
7. How to find a decent coffee in a city full of chains *(used: covered by `find-a-decent-coffee-in-a-city-full-of-chains`, marker added 2026-10-08)*
8. Eating out with a toddler: what actually makes a place workable *(used: 2026-09-01, topic bank — digest's only uncovered theme was a false positive, "melted bars" = cooking chocolate)*
9. Vegan while travelling: the difference between "has a salad" and "can feed you" *(used: 2026-10-31, topic bank — digest returned no uncovered theme)*
10. How to avoid the tourist-trap ring around every station and cathedral *(used: 2026-10-17, topic bank — digest's only uncovered theme was a false positive: the single r/vegan post was a "being vegan is impossible" argument, not eating-out demand)*
11. Cash-only restaurants: where they still are and how to not get caught out *(used: 2026-08-27, topic bank — digest's only uncovered theme was a false positive, "melted bars" = cooking chocolate)*
12. What OpenStreetMap knows about restaurants that Google doesn't *(used: 2026-10-10, comparison post — "best <category> apps" shape, bank fallback after digest's only uncovered theme was a false positive: the single r/vegan post was a "being vegan is impossible" argument, not eating-out demand)*
13. Kosher food away from home: planning without a community to ask *(used: 2026-08-27, from Reddit demand digest — theme "halal-kosher")*
14. How to pick a restaurant when nobody in the group can decide
15. Dog-friendly eating out: how to tell before you walk over
16. Reading opening hours properly — public holidays, kitchen close, split hours
17. Moving to a new city: how to find your regular spots in the first month *(used: covered by `first-month-in-a-new-city-finding-your-regular-spots`, marker added 2026-10-08)*
18. Solo dining without awkwardness: the venue types that make it easy *(used: 2026-10-24, from Reddit demand digest — theme "bars-nights-out", verbatim "do you go to fancy bars and restaurants alone?")*
19. Allergies abroad: the phrases and checks that actually work *(used: 2026-08-27, topic bank — digest's only uncovered theme was a false positive, "melted bars" = cooking chocolate)*
20. Why review scores are a bad way to choose a restaurant when travelling *(used: 2026-08-27, topic bank — digest's only uncovered theme was a false positive, "melted bars" = cooking chocolate)*

---

## 2. Voice, tone, and the subtle-nudge rule (this is the important part)

Every post must read like it was written by someone who has been hungry in the
wrong part of a strange city and wants to save you the wasted evening — **not
like marketing.** The bar: a sceptical person on Reddit should upvote it and
never feel sold to.

**The nudge budget — hold this line:**

- The article must be **100% valuable and complete on its own.** If you deleted
  every mention of NearEats, it would still be a great standalone article.
- Mention NearEats **exactly once in the body — twice at the very most** — and
  only where it is the genuinely natural tool for the job, never shoehorned. Zero
  mentions is a miss (the build rejects it); three-plus is salesy (the build
  rejects that too). One honest sentence, at the point where the reader is doing
  the exact thing the app helps with — checking whether somewhere is open,
  checking whether they can eat there, checking for a step — is the target. The
  App Store call-to-action block is added automatically below every post, so do
  not write one.
- Frame the app as *one way* to do the thing, alongside the manual way. Say
  plainly that walking down the street and reading menus works, that phoning
  ahead works, that asking a local works — then note what checking first saves.
  Respect their intelligence.
- Lead with the free, generic advice. Earn the mention.
- **Banned:** hype words ("revolutionary", "game-changer", "must-have",
  "ultimate", "supercharge"), fake urgency, "download now!", exclamation-mark
  selling, review-style praise of the app, or implying the reader is foolish for
  not using it.
- Never invent first-person anecdotes. "You have landed, you are hungry" is
  fine — it addresses the reader. "I ate there last spring" is not, because
  nobody did.
- The **gold-standard reference** is
  `posts/eating-gluten-free-abroad-what-to-check.md` — its tone is exactly
  right. To save context, skim only the top:
  `head -40 posts/eating-gluten-free-abroad-what-to-check.md`.

**The brand is always `NearEats`** — one word, capital N, capital E. Never "Near
Eats", never "Neareats".

**Style:** concrete over abstract, real examples over platitudes, short
paragraphs, plain language, occasional dry wit. Second person ("you"). No filler
intro — open with the reader's actual problem, ideally in the phrasing the Reddit
digest gave you. Never write "In today's fast-paced world".

**Never talk down to the reader** for eating somewhere bad or for not planning
ahead. Meet them where they are and make the next hour better.

---

## 3. Factual accuracy (non-negotiable)

Food, travel and access writing goes wrong in specific, predictable ways. These
are the rules:

- **Never name a specific venue's opening hours, prices or menu.** They change,
  the post does not, and a stale claim about a real business is worse than no
  claim. Write evergreen guidance, not a scrapeable listing.
- **Never assert that a named restaurant exists, is good, or is still open.** If
  you need an example, make it generic ("the pizza place opposite the station").
- **Dietary and allergy advice must be careful.** You may explain what to ask and
  what to check. Do not imply that any check makes a meal safe for someone with a
  severe allergy or coeliac disease — cross-contamination is real and only the
  venue can speak to their own kitchen. Say so plainly where it matters.
- **Accessibility is not universal.** "Wheelchair accessible" means different
  things in different countries and different data sources. Describe what to
  verify rather than promising what you will find.
- **Law and custom are not universal.** Tipping, service charges, table service,
  opening-hours conventions and public holidays differ by country. Never state a
  local norm as a global fact.
- **No invented statistics.** If you don't have a real, checkable figure, write
  the sentence without one. Never write "studies show" without a study.
- **No unverified external URLs.** Link only to things you are certain exist —
  OpenStreetMap, Wikipedia, a government site. When in doubt, don't link.
- **Describe map data honestly.** OpenStreetMap is crowd-mapped: excellent in
  dense cities, patchy elsewhere, and occasionally out of date. Any post that
  leans on it should say so rather than implying the data is authoritative.

---

## 4. Structure & length

- **900–1,600 words.** The build enforces a 700-word floor; do not aim at it.
- Open with the reader's problem in two or three short paragraphs. No preamble.
- `##` sections with informative headings — a reader skimming only the headings
  should get the argument. Avoid clever headings that hide the content.
- Use lists where the content is genuinely a list, prose where it isn't.
- Bold the two or three sentences that carry the point. Not more.
- Close with a short "the short version" or equivalent recap the reader can act
  on. Do not close with a call to action — one is added automatically.
- Two to four FAQ entries in the frontmatter, answering questions a reader would
  actually type. These render on the page and become `FAQPage` schema.

---

## 5. Frontmatter schema (must validate — `tools/build.py` is the contract)

Create `posts/<slug>.md` where `<slug>` is lowercase-kebab and matches the URL
you want. Emit YAML frontmatter with these fields:

```yaml
---
title: "..."            # H1. ≤ 70 chars, includes the search phrase, sentence case
metaTitle: "..."        # optional <title>; defaults to "<title> | NearEats"
description: "..."      # meta description. ≤ 160 chars, includes the phrase
ogDescription: "..."    # optional, for link previews; defaults to description
lede: "..."             # 1–2 sentences under the H1. Concrete, no fluff
excerpt: "..."          # ≤ 220 chars, the blog-index card text
teaserExcerpt: "..."    # optional shorter card text for the homepage; defaults to lede
tag: travel-tips        # exactly one of: city-guides | eating-out | dietary | travel-tips
date: 2026-08-27        # today's date, YYYY-MM-DD
keywords: "a, b, c"     # 4–6 comma-separated terms for the Article schema
summary: >
  2–3 sentences describing the post for llms.txt and llms-full.txt — what it
  argues and what the reader gets. Written for a machine, not as marketing.
  Describe the article's CONTENT only — never mention NearEats, the "nudge", the
  mention count, or anything about the writing process; this text is published verbatim.
coverAlt: "..."         # describes the cover photograph; required if hero: true
hero: true              # show the cover at the top. TRUE for a photograph,
                        # FALSE for the gradient fallback card — that card already
                        # has the title on it, and showing it above the H1 prints
                        # the title twice.
related: [slug-a, slug-b]   # up to 2 ALREADY-PUBLISHED slugs for the "Keep
                        #   reading" cards. List as many as exist, not a
                        #   fixed two — early on there may be only one
                        #   other post, and then this is a one-item list.
                        #   Omit the key entirely if this is the only post.
                        #   NEVER invent a slug to reach two: the build
                        #   rejects a slug that is not a published post.
faq:
  - question: "..."
    answer: "..."
  - question: "..."
    answer: "..."
---
```

Rules the build enforces, so get them right the first time:

- `title` ≤ 70 chars, `description` ≤ 160, `excerpt` ≤ 220. **Count the characters.**
- `tag` must be exactly one of these four — pick by what the post is really
  about, not by a keyword it happens to contain:
  - `city-guides` — finding your way around the food of a specific place or kind
    of place: neighbourhoods, tourist rings, what a city does well.
  - `eating-out` — the general craft of choosing and eating at a venue: reading a
    menu, groups, solo dining, opening hours, paying.
  - `dietary` — eating with a requirement: coeliac, halal, kosher, vegan,
    allergies, dairy-free. Accessibility posts belong here too.
  - `travel-tips` — the traveller's situation specifically: arriving somewhere new,
    language, planning, being away from home.
  Do not invent a new tag.
- `related` slugs must already exist as files in `posts/`, and must not include
  this post. **Check first** — `ls posts/` — and list only what is there.
  Fewer than two is correct and expected while the blog is small; the build
  falls back to the newest other posts on its own when the list is short or
  absent. A made-up slug is a hard build failure.
- Every internal `/blog/<slug>/` link in the body must exist.
- The cover image `images/blog/<slug>.png` must exist before the build passes.
- Minimum 700 words (you are aiming for far more than that).
- Exactly one NearEats mention in the body (two at most); the build rejects zero
  or 3+.
- No straight double-quotes inside FAQ questions or answers — use single or curly
  quotes.

---

## 6. Images (ComfyUI, with a fallback)

The cover and any inline photos are generated on the co-resident ComfyUI with
`comfy-gen` (it already knows the server address) — the same tool the sister
sites use. No compositing step: the photograph *is* the cover, and the
title is rendered by the page, not burned in.

```
comfy-gen --prompt "DESCRIPTION" --width 1200 --height 630 --prefix neareats
```

Write a **real photographic scene**, in prose, describing light and lens — not a
tag soup. Fitting scenes for this blog: a narrow street of restaurants at dusk
with warm window light; a hand-written menu board on a pavement; a small counter
kitchen seen from a bar stool; a person looking at a phone at a street corner in
an unfamiliar city; a table by a window with morning light; a busy neighbourhood
cafe; a market food stall.

**Never generate:** a specific real restaurant, recognisable branding or
signage, text of any kind (models render it as gibberish), or images of
identifiable faces.

Save the result to `images/blog/<slug>.png` and set `hero: true`.

**If ComfyUI is unreachable** — and it often is — use the branded fallback card
and set `hero: false`:

```
python3 tools/make-cover.py <slug> "<Title>" <tag>
```

If ComfyUI hangs past a couple of minutes, stop waiting and use this fallback.
Do not block the post on the image. A published post with a gradient card beats
no post.

---

## 7. Build and publish — REDIRECT NOISY OUTPUT TO FILES

The model context is small. Never let long command output stream into the
conversation; redirect it and read only a short tail, and only on failure.

1. Validate first — this is the equivalent of a compile, and it catches every
   schema mistake above:
   ```
   python3 tools/build.py --check
   ```
2. Fix anything it reports, then build for real:
   ```
   python3 tools/build.py > /tmp/neareats-build.log 2>&1 && tail -3 /tmp/neareats-build.log || tail -30 /tmp/neareats-build.log
   ```
   It must print `BUILD OK`. The build regenerates the post page, the blog index,
   the homepage teaser, `feed.xml`, `sitemap.xml`, `llms.txt` and `llms-full.txt`
   — **never hand-edit those files**, your edits will be overwritten.
   `BUILD OK` validates structure, never truth: run the review pass, including
   **Site-specific review checks** below, before you commit.
3. Commit only the post, its images and the regenerated files. Run `git status`
   first; delete any scratch files you created. Then stage deliberately:
   ```
   git add posts/ images/blog/ blog/ index.html feed.xml sitemap.xml llms.txt llms-full.txt
   git commit -m "Blog: <title>"
   ```
   (Avoid `git add -A`.) Note `git add blog/` is what picks up the new
   `blog/<slug>/index.html` — adding only the flat files misses it, and the
   site then serves a 404 for the post while every other post works. Check
   `git status --short` for the untracked `blog/<slug>/` before committing.
4. Push: `git push origin main 2>&1 | tail -5` — GitHub Pages deploys from
   `main`, and the IndexNow workflow submits the new URL automatically after the
   deploy.

Same discipline everywhere: pipe anything potentially verbose through a file or
`tail`. Read files with `head`/`grep`, never dump a whole large file into
context.

---

## Site-specific review checks

These run in the review pass after `BUILD OK` and before `git commit`, on top of
the generic checks. Re-read the post start to finish as a hostile reader — for
a dietary post, a reader who has the condition — not as its author. Every item
here is a mistake a previous run actually published; the build caught none of
them, because it cannot read.

1. **For each hazard you name, check you gave the RIGHT REASON.** A run said to
   question risotto "because some versions get a butter-and-flour base";
   risotto is thickened by the rice's own starch, and the real risk is the
   stock. A reader who asks your wrong question gets a truthful "no" and is
   harmed anyway. Wrong reason is worse than no reason.
2. **If the post addresses two audiences with different risk profiles, check
   you have not given them one answer.** A run opened by telling "someone with
   coeliac disease or a wheat allergy" that a wrong guess costs "days, not
   minutes" — true for coeliac disease, dangerously false for an IgE allergy,
   which reacts in minutes and can be anaphylaxis. Split them or address one.
3. **Check what you LEFT OUT would not invalidate what you put in.** A run's
   "safe by construction" list held grilled fish and rice dishes while never
   mentioning that soy sauce is brewed with wheat — which silently voids both
   across East and Southeast Asia. Ask of every list: where in the world does
   this stop being true?

**Where the generic checks have already bitten this site** — the incidents
behind them, so you know what they look like here:

- *Foods, dishes and ingredients named correctly.* A run published
  "Poffertjes-style dishes" as an example of food served on toast; poffertjes
  are Dutch pancakes. A foreign-sounding word you half-recognise is the single
  most likely thing to be wrong, and a native reader spots it instantly and
  stops trusting the whole post. If you cannot state what a dish is, cut it.
- *FAQ answers read alone.* A run shipped "Which dishes are safe without
  asking?" whose answer, read alone, told a coeliac that grilled meat and
  salads need no question — the exact claim the post elsewhere refused to make.
- *Headings and card text keep their promise.* A run's index card sold "the
  menu words that mean gluten in ten languages" above a section headed "The
  words that mean gluten" that contained no words at all.
- *Self-contradiction.* A run recommended writing down "Is this gluten-free?" in
  one section and forbade asking it in another.
- *Local-only facts.* Allergen-disclosure duties, tipping, opening hours,
  labelling rules and what staff are trained on all vary. "The waiter is a
  professional, they will know what you mean" is false across most of the
  world.
- *Nudge budget (§2).* One NearEats mention in the body, two at the very most,
  and never in the closing position, where it works as the call to action §4
  bans.

---

## 8. Final report (your last message)

Report concisely:

- The new post: title, slug, primary search phrase, word count, tag.
- Where the topic came from: the Reddit theme and, ideally, one verbatim title
  that convinced you — or, if the tool failed, which topic-bank entry you used
  and why. **Mark the bank entry as used in this file** if you took one.
- Confirmation that `tools/build.py` printed `BUILD OK` and the push to `main`
  succeeded.
- Which images were generated (cover + inline), or that you fell back to the
  branded card.
- Confirmation of the factual-accuracy self-check (§3): no named venue's hours or
  prices, no invented statistics, no local custom stated as universal, no
  unverified external URLs, no allergy advice framed as a safety guarantee.
- Confirmation that the post does not call the app free and does not claim it
  does no tracking (§0).
- What the review pass changed. "Nothing" is a legitimate answer only if you can
  name what you checked.
- Anything worth a human glance — e.g. "the topic bank is running low", "Reddit
  was blocked two runs in a row", "ComfyUI has been down for three runs".
- Traffic check: after the deploy is green, run
  `python3 /opt/data/profiles/blogger/scripts/umami_post_views.py
  cc5a74eb-0eb3-438f-894f-d32d250160bf /blog/<slug>/ 12` and report the number
  as a **traffic line** (0 in the first hours is normal — real traffic and
  indexing take time; never fail or retry a publish because of it, the
  publish proof is the deploy + the HTTP 200).
- Search line: `python3 /opt/data/profiles/blogger/scripts/gsc.py page-views
  https://neareats.12f.dk/ /blog/<slug>/ 14` and report its output (e.g.
  `GSC_SEARCH 12 impressions, 2 clicks, position 5.3`). Google indexes new posts
  over days, so `0 impressions … no position yet` is normal for a fresh post —
  never fail a publish on it; the publish proof is the deploy + the HTTP 200.

If — and only if — there is genuinely nothing new worth publishing, reply with
exactly `[SILENT]`. Otherwise always ship a post.
