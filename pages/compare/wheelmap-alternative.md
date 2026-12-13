---
title: "Wheelmap app on iPhone: what still works, and an alternative"
metaTitle: "Wheelmap App Alternative for iPhone: Step-Free Restaurants | NearEats"
description: "The Wheelmap iOS app hasn't been updated since 2021. NearEats reads the same OpenStreetMap wheelchair data for restaurants, cafes and bars near you."
lede: "Wheelmap's iPhone app last shipped an update in April 2021. Its wheelchair data lives on in OpenStreetMap — and NearEats reads those same tags to show step-free restaurants, cafes and bars near you."
excerpt: "The Wheelmap iOS app was last updated in 2021. NearEats reads the same OpenStreetMap wheelchair tags for places to eat — what carries over, what doesn't, and why you should keep mapping on Wheelmap."
card: "Wheelmap alternative"
date: 2026-12-13
keywords: "wheelmap app, wheelmap alternative iphone, wheelchair accessible restaurant app, step-free restaurants near me, accessible restaurants app"
screenshot: 06-Amenities.webp
screenshotAlt: "A venue's features list in NearEats with wheelchair access shown alongside diet badges, outdoor seating and family-friendly"
summary: >
  Compares the Wheelmap iPhone app (last iOS release v5.1.0, April 2021; active
  development moved to the wheelmap.org web app) with NearEats for finding
  wheelchair-accessible places to eat. Both read OpenStreetMap's wheelchair
  tags, so Wheelmap contributions appear in NearEats. Explains how NearEats maps
  wheelchair=yes, limited and no to badges and warnings, where Wheelmap remains
  the better tool, and AccessNow as a review-based alternative.
related: [find/wheelchair-accessible-restaurant-finder-app, blog/wheelchair-access-in-restaurants-the-questions-that-settle-the-visit, find/restaurants-open-now-app, compare/google-maps-vs-neareats]
faq:
  - question: "Is the Wheelmap app still maintained on iPhone?"
    answer: "The iOS app is still on the App Store, but its last release was version 5.1.0 on 20 April 2021, as listed on the US App Store in December 2026. Sozialhelden, the non-profit behind Wheelmap, now develops the web app at wheelmap.org, which works in Safari on an iPhone."
  - question: "Does NearEats use Wheelmap's data?"
    answer: "Indirectly, yes. Wheelmap does not keep its own private ratings: when you mark a place on Wheelmap, it is saved as a wheelchair tag in OpenStreetMap. NearEats reads OpenStreetMap, so a place someone rated on Wheelmap shows the same access information in NearEats."
  - question: "What does the wheelchair badge in NearEats mean?"
    answer: "A place tagged wheelchair yes, designated or limited counts as accessible and passes the Wheelchair filter. A place tagged wheelchair no gets a red Not wheelchair accessible warning on its card. Places with no tag show neither, because nobody has recorded it yet. Accessible toilets and any written access notes from the map appear on the venue's detail screen."
  - question: "Can I rate or edit a place's accessibility in NearEats?"
    answer: "No. NearEats only reads map data; it has no accounts and no editing. To add or fix a place, use wheelmap.org or any OpenStreetMap editor. Your change reaches NearEats the next time the area's data is refreshed."
  - question: "Does NearEats cover shops, toilets and transit like Wheelmap?"
    answer: "No. NearEats covers restaurants, cafes and bars only. For a public toilet, a station lift or a shop entrance, Wheelmap is the right tool."
---

**Short answer:** Wheelmap's iPhone app hasn't had an update since **version
5.1.0 in April 2021** (US App Store, December 2026). Development moved to the web
app at wheelmap.org. Wheelmap's ratings are stored as **OpenStreetMap wheelchair
tags**, and NearEats reads those same tags. That makes NearEats a current iPhone
app for the food-and-drink part of the job: one tap on **Wheelchair** shows
step-free restaurants, cafes and bars near you, with whether they're **open now**
and the **walking time**. It costs $1.99 once, with no account and no ads.

## What happened to the Wheelmap app

Wheelmap is run by Sozialhelden, a Berlin non-profit, and it is one of the best
things to happen to accessibility data. Volunteers have rated around a million
places by whether a wheelchair user can get in. All of it is open: it is saved in
OpenStreetMap, not in a private database, and you don't need to register to use
it.

The native iPhone app is a different story. The App Store still lists it, but the
last release was v5.1.0 on 20 April 2021. The Android app was last updated in
December 2024. The active work is on the web app, which runs in Safari. It's
usable on a phone, but it's a general map of everything: shops, toilets, stations,
doctors. It isn't built around the question *where can I eat right now*.

## Same data, different question

Because Wheelmap saves to OpenStreetMap, every rating a volunteer makes there
reaches every app that reads the map. NearEats is one of them. Here's how the tags
show up:

| OpenStreetMap tag | What NearEats shows |
|---|---|
| `wheelchair=yes` or `designated` | Wheelchair accessible; passes the Wheelchair filter |
| `wheelchair=limited` | Counted as accessible — check the details before you go |
| `wheelchair=no` | A red **Not wheelchair accessible** warning on the card |
| No tag | Nothing: unknown, not inaccessible |
| `toilets:wheelchair=yes` | **Accessible toilets** on the detail screen |
| `wheelchair:description` | The written access notes, shown on the detail screen |

One honest caveat. Wheelmap's yellow "partially accessible" rating is stored as
`limited`, and NearEats lets *limited* places through the Wheelchair filter so you
don't miss a workable option. That can mean one small step, or an accessible
entrance with an inaccessible toilet. When it matters, open the venue and read the
notes, or ask the questions in our guide to [what settles a step-free
visit](/blog/wheelchair-access-in-restaurants-the-questions-that-settle-the-visit/).

![The NearEats restaurant list with a red Cash only warning badge shown ahead of the diet badges on a venue](/images/screenshots/en-US/07-Warnings.webp "Warnings like Cash only and Not wheelchair accessible come first on the card, not buried in the details.")

## What NearEats adds for eating out

Wheelmap answers *can I get in*. On the street you have three more questions,
and NearEats answers them in the same list:

- **Is it open right now?** Cards show *Open*, *Closes in 25 min* or *Closed*,
  worked out from the opening hours. Add the **Open now** or **Open late** filter
  on top of Wheelchair.
- **How far is it, really?** Each card shows the walking time; open a venue and it
  is worked out along the actual street route.
- **Can I eat there?** Vegan, vegetarian, halal, kosher and gluten-free badges
  appear on the same card, and *cash only* shows as a warning.

NearEats also merges Apple Maps with OpenStreetMap, so places only Apple knows
about still appear. Their access information, though, comes from the map tags.

## Wheelmap, AccessNow and NearEats side by side

| | Wheelmap | AccessNow | NearEats |
|---|---|---|---|
| iPhone app | Last updated April 2021; web app active | Yes, iPhone only | Yes, current |
| Price | No charge | No charge | $1.99 once |
| Where the access data comes from | OpenStreetMap, rated by volunteers | Its own crowdsourced reviews | OpenStreetMap tags, plus Apple Maps places |
| Place types | Everything: shops, toilets, transit, food | Many place types | Restaurants, cafes and bars |
| You can add or edit places | Yes | Yes | No — read-only |
| Open now and walking time | Not the focus | Not the focus | On every card |

*Wheelmap and AccessNow details from their US/Canadian App Store listings, December 2026.*

**Where the others are better:** if you want to *contribute*, Wheelmap is the
tool. NearEats can't edit anything. AccessNow's developer says its coverage is
uneven ("some cities are fully mapped while others grow"), but where it's strong,
its written reviews say more than a single tag can. For a public toilet or a
station lift, use Wheelmap.

**Where NearEats is better:** it's a maintained iPhone app built for one job. It
finds somewhere step-free to eat near you, shows it's open, and tells you how long
the walk is. All from one filter, with no account.

## Keep mapping

The data only gets better because people add it. If you use NearEats and find a
restaurant whose access is wrong or missing, fix it on wheelmap.org. It takes a
minute, and the next person looking reaches the right door, whichever app they use. The full guide to the filter is on the
[wheelchair accessible restaurant finder](/find/wheelchair-accessible-restaurant-finder-app/)
page.
