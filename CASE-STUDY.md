<img src="assets/icon.png" alt="RideSyd logo" width="96">

# RideSyd: a case study

A live public transport app for Sydney: trains, metro, light rail, buses and ferries.

| Platform | Backend | Data | Build time |
|---|---|---|---|
| Android and web (Flutter) | Supabase Edge Functions | Transport for NSW Open Data | About 6 weeks, 15 days with commits |

[Website version](https://ficcc.github.io/ridesyd-case-study/) · [Slides (PDF)](RideSyd-case-study-slides.pdf) · [Web app](https://ridesyd.web.app)

## The problem

Sydney transport apps make you go and look. My brief was the opposite: answer the question a rider has, which is *when does mine leave, where is it now, and what do I do next?*

Two riders matter equally: the one on the platform with one hand free, and the one at a desk comparing ways to get somewhere.

## Goals and anti-goals

- **Glanceable answers.** The next departure or step is readable before anything else.
- **A lively live map.** Vehicles move smoothly instead of jumping.
- **Rider in control.** Choose times, swap a leg, pick change stations, plan to a dropped pin.

Failure, even if the app works: notification spam, wrong alerts, lag and battery drain, and feeling watched.

## What was built

- **Stops:** search, saved trips with countdowns that allow for the walk, folders and "Near you".
- **Stop page:** live departures, service notices, crowding where the feed gives it, and a small map.
- **Live map:** vehicles as small models that glide along their route and turn grey when reports stop.
- **Trip planner:** plan to a stop, place or dropped pin, with walking steps and a step-by-step guide.
- **Reminders:** "nearly here" and "get off" notifications.
- **Web:** a desktop layout with a panel beside the map.

| Live map | Stop page |
|---|---|
| <img src="assets/live-map.jpg" alt="Live map with buses and light rail" width="300"> | <img src="assets/stop-page.jpg" alt="Circular Quay departures" width="300"> |

![Desktop layout](assets/desktop.jpg)

*Phone screens from the Android app on my Pixel; desktop screen from the web version. Map data © OpenStreetMap contributors, via OpenFreeMap.*

## Design: the split-flap concourse

The app reads like a station departure board: times in flap cells, rows boxed by one solid rule, and colour held back so a delay stands out. My first redesign had a surf-club look; I later replaced it with the board.

- Light, dark and high contrast themes, plus an Easy view with larger text.
- Atkinson Hyperlegible Next, with no text a rider reads smaller than 16.
- Status is written in words as well as shown in colour.
- Official Transport for NSW mode colours, because riders already know them.

## How it works

```mermaid
flowchart LR
  A[RideSyd app, Flutter] --> B[Supabase Edge Functions, Deno] --> C[Transport for NSW Open Data]
```

The app never holds the Transport for NSW key. Maps are drawn with MapLibre, and the server picks the map so it can change without an app update.

## How I ran the work

I made the product decisions and directed AI coding assistants that built from my designs and plans.

1. **Design first:** 18 designs and 27 implementation plans.
2. **Test, then build:** failing test, change, pass, full check, one commit per task.
3. **Reports:** each batch said what went wrong as well as right.
4. **Review:** work was reviewed before I accepted it.

Review caught bugs that passing tests had missed: countdowns that froze after switching trip chips, departures refreshing every two minutes instead of one, and a wrong re-plan after swapping a leg on a trip to a dropped pin.

## By the numbers

| Weeks | Days with commits | Commits | Lines of app code | App tests | Server tests |
|---|---|---|---|---|---|
| ~6 | 15 | 356 | ~26k | 1,247 | 262 |

Commits are counted across all branches. Test counts come from the latest report, on the desktop web branch.

## Honest limits

- No user research, reviews or usage numbers exist yet.
- I have tried the Android app only on my own Pixel.
- Not on Google Play yet.
- Not built: iPhone release, accounts and sync, habit learning, step-free trips, Opal fares, time-to-leave, home-screen widgets.
- Not affiliated with Transport for NSW.

## Next

1. Test on more phones.
2. Watch real riders use it.
3. Ship the Google Play closed test, then iPhone.
4. Build time-to-leave and step-free trips.
