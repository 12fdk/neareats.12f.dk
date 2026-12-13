---
title: "Restaurants open now near me: an app that says when they close"
metaTitle: "Restaurants Open Now Near Me: iPhone App with Closing Times | NearEats"
description: "See which restaurants, cafes and bars near you are open right now, and which close in the next hour. One tap on Open now. $1.99 once, no ads, no account."
lede: "Tap Open now and the map keeps only the places serving at this moment. The ones about to shut say so: 'Closes in 25 min', in amber, before you start walking."
excerpt: "The Open now filter, the 'Closes in 25 min' warning and the next opening time for closed places: how NearEats works out what is open, and where opening hours data still goes wrong."
card: "Restaurants open now"
date: 2026-12-13
keywords: "restaurants open now near me, open now app, food open now near me, what restaurants are open right now, restaurant closing time app"
screenshot: 02-MainList.webp
screenshotAlt: "The NearEats list of restaurants nearby, each card showing open-now status, cuisine, diet badges and walking time"
summary: >
  How the NearEats iPhone app answers 'what is open near me right now': an Open
  now filter computed live from each venue's OpenStreetMap opening_hours, a
  'Closes in N min' warning in the last hour before closing, the next opening
  time for closed venues, and public-holiday rules. Also covers the limits of
  opening-hours data: kitchen close versus door close, stale hours, the
  device-timezone caveat, and venues with no hours recorded.
related: [blog/what-open-now-actually-means, find/late-night-food-app, find/random-restaurant-picker-app, compare/google-maps-vs-neareats]
faq:
  - question: "How does NearEats know a restaurant is open right now?"
    answer: "It reads the venue's opening hours from OpenStreetMap and works out the status the moment you look, not when the data was downloaded. A cached result from last week still shows the correct status for right now, because the status is recalculated every time it is shown."
  - question: "What does 'Closes in 25 min' mean?"
    answer: "The place is open, but its listed hours say it closes within the next hour. The card turns amber and counts down the minutes, so you can tell a place you can sit down in from one that is about to lock the door. A long walk to a place closing in 15 minutes is the trip this warning saves you."
  - question: "Does it handle public holidays?"
    answer: "Yes, where the venue has recorded holiday hours. OpenStreetMap opening hours can include a public-holiday rule, such as closed on holidays or shorter hours. On a public holiday in your country, NearEats applies that rule instead of the normal weekday hours. If a place has no holiday rule, its normal hours are used, so call ahead on big holidays."
  - question: "Why do some places say Hours unknown?"
    answer: "Nobody has added opening hours for that venue to the map yet. NearEats does not guess. Those places stay in the list without the Open now filter, and the Open now chip only keeps places with known hours that say they are open."
  - question: "Is the open-now status always right?"
    answer: "It is as right as the recorded hours. Most errors come from hours that changed without anyone updating the map, and from kitchens that stop cooking before the doors close. Where the map records when the hours were last checked, the venue page shows it as 'Info verified' with a month and year, so you can judge how fresh it is."
---

**Short answer:** NearEats is a $1.99 iPhone app that shows the restaurants, cafes
and bars near you, each with its status for **right now**. Tap **Open now** and the
map and list keep only the places serving at this moment. Places within an hour of
closing say **"Closes in 25 min"** in amber. Closed places say when they next open,
such as **"Opens at 17:00"**. No account, no ads, no subscription.

## The question you actually have at 14:50

Most of the time "where should I eat" really means "where can I eat **now**". Lunch
service ends, a kitchen breaks between 15:00 and 18:00, a cafe shuts at 16:00 on
Sundays. A list of good restaurants is no use if half of them are dark when you
arrive.

So NearEats puts the status first. Every card in the list, and every venue on the
map, carries one of these lines:

| Status line | What it means |
|---|---|
| Open now | Open, and not closing within the hour |
| Closes in 25 min | Open, but closing within 60 minutes. The card turns amber |
| Opens at 17:00 | Closed now, opens again later today |
| Opens Mon 09:00 | Closed now, next opening on another day |
| Closed | Closed, with no known next opening |
| Hours unknown | No opening hours recorded, so no guess |

The **Open now** chip above the list filters to the first two rows. Before you tap
it, it shows how many places it would leave, so you know straight away whether
the street has three options or thirty.

## Worked out when you look, not when it downloaded

NearEats keeps what it finds in an on-device cache for up to 30 days, so the next
search in the same area is quick and works on a weak signal. The open-now status
is **not** part of that cache. It is calculated from the venue's hours every time
it is shown. A result fetched yesterday afternoon still shows the right status this
morning.

The same goes for the search box: type *open now* and it matches only the places
open at that moment.

![A venue detail screen with opening hours, walking time and a get-directions button](/images/screenshots/en-US/05-VenueDetail.webp "Tap a venue for the full week's hours, the walking time and one-tap directions.")

Tap a venue to see the hours for the whole week, the route-accurate walking time
and a directions button. "Closes in 40 min" with a 12-minute walk is fine.
"Closes in 15 min" with a 20-minute walk is not, and you can see that before you
leave.

## Public holidays: the day most apps get wrong

On a public holiday a normal Tuesday schedule means nothing. Opening hours on
OpenStreetMap can carry a holiday rule: closed on holidays, or special hours. On a
public holiday in your country, NearEats applies that rule instead of the weekday
hours. If a venue has no holiday rule, NearEats falls back to its normal hours.
That is the one case where you should still phone ahead.

## Where opening hours still go wrong

The hours come from OpenStreetMap, edited by volunteers and business owners, merged
with Apple Maps so that each venue appears once. That gives broad coverage, but
the data has limits, and you should know them:

- **Kitchen close is not door close.** A bar-restaurant listed until midnight may
  stop serving food at 21:30. The listed hours usually describe the doors. Our guide
  to [what "open now" actually means](/blog/what-open-now-actually-means/) goes
  into this.
- **Hours change.** A place that moved to winter hours keeps the old hours until
  someone updates them. Where the map records when the hours were last checked,
  the venue page shows **Info verified** with the month and year.
- **Your clock, not theirs.** The status uses your phone's time zone. Browsing a
  city in another time zone from home shows the status for your time, not theirs.
  On the street, where you need it, the two are the same.
- **No hours, no badge.** A venue with no recorded hours says *Hours unknown* and
  is left out of the Open now filter. NearEats does not invent an answer.

## Open now, plus whatever else decides it

The filters stack, so "open" can be combined with the rest of your question:

- **Open now + Vegan**: a plant-based meal you can get this minute. More on the
  [vegan finder page](/find/vegan-restaurant-finder-app/).
- **Open now + Wheelchair accessible**: step-free and serving.
- **Open now + Outdoor seating**: somewhere to sit outside while it's still light.
- **Open late**: for later in the evening, places that stay open past 22:00. See
  [late-night food](/find/late-night-food-app/).

And if the list is still too long, **Surprise me** picks one for you, with a strong
preference for places that are open now.

## How it compares

Google Maps also has an Open now filter, and it is the default for most people. The
difference is what comes with it: reviews, photos, and an account if you want to
save places. NearEats keeps only the facts: status, walking time, diet,
access, payment. You buy it once for $1.99, and there is no ad layer and nothing to
sign in to. The longer side-by-side comparison is on [NearEats vs Google
Maps](/compare/google-maps-vs-neareats/).

## Who it's for

- **The traveller off a late train** who needs to know what is still serving
  before walking out of the station.
- **The parent at 15:30** with a hungry child, in the gap between lunch and dinner
  service.
- **Anyone who has walked ten minutes to a closed door** and would rather not do it
  again.
