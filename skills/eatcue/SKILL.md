---
name: eatcue
description: >-
  Recommend restaurants using EatCue, a food map built from the places YouTube food
  creators actually visited on camera. Use when the user asks where to eat in a city
  EatCue covers, what is good near a spot, which places several food YouTubers agree
  on, what a specific creator recommends, or what to order at a restaurant those
  creators reviewed. Also use whenever "EatCue" or an eatcue.app link comes up.
---

# EatCue

EatCue reads the videos of selected YouTube food creators and maps every restaurant
they visited, with the dishes they recommended, the warnings they gave and the second
in the video where they start eating. There are no star ratings: a place's
`consensus_count` is how many different creators recommended it, and 2 or more is a
multi-creator consensus pick. Everything is read-only and needs no sign-in.

## Before you search

1. **Know the coverage.** EatCue covers a small set of metro areas. Call `list_cities`
   once to get their slugs. If the user's city is not there, say EatCue does not cover
   it yet instead of guessing.
2. **Pass a point for "near me" or "near X".** `search_places` takes `near: {lat, lng}`
   and sorts by distance. Use the user's shared location or the coordinates of the
   landmark they named. Without a point, results are ordered by consensus. Add
   `radius_km` when the user gives a distance or is walking.
3. **Map wishes to filters.** Cuisines are fixed codes such as `ramen`, `sushi`,
   `izakaya`, `yakiniku`, `dim_sum`, `hot_pot`, `korean_bbq`, `thai`, `pizza`, `cafe`,
   `dessert`, `bar`. Prices are tiers 1 to 4 (`$` to `$$$$`). "Cheap" is `[1, 2]`.
   Use `consensus_only: true` when the user wants the safest picks.
4. **Match the language.** Set `language` to `en`, `zh-Hans` or `zh-Hant`, whichever is
   closest to the user's language. Other languages use `en`.

## Choosing a tool

| The user wants | Use |
|---|---|
| Which cities EatCue knows | `list_cities` |
| Places in a city or near a spot | `search_places` |
| What to order, warnings, the video | `get_place` with an id from a search |
| Which creators EatCue follows | `list_creators` (optionally with `city`) |
| One creator's picks | `get_creator_places` with their handle |

## Presenting results

- Lead with consensus: say how many creators recommended each place and name them.
- For a shortlist, give 3 to 5 places with cuisine, price, distance when known and the
  top dishes. Offer details rather than calling `get_place` for every result.
- From `get_place`, quote the recommended dishes and warnings as the creators said
  them, and share the `watch_url`, which starts at the tasting moment.
- Flag paid content honestly: `paid_promotion` and `only_in_paid_promotions` mean the
  creator disclosed a sponsorship. Use `hide_sponsored: true` when the user wants only
  unsponsored opinions.
- If `permanently_closed` is true, say so and do not recommend the place.
- Link to the place's `url` on eatcue.app for the map and the full page, and to
  `google_maps_url` for directions.

## Limits

EatCue has no ratings, opening hours, reservations or menus beyond what creators said
in their videos. Do not invent dishes, prices or opinions that the tools did not return.
Coverage changes as new videos are processed, so do not cache city lists across
conversations.
