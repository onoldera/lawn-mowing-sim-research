# Lawn mowing sim: feature research

Research notes on what to add to a lawn mowing simulator being built in **Unity 6**, ranked by how much each feature adds for the effort.

> These notes were written without seeing the game's code or builds. Treat them as a menu, not a spec: skip what the game already has, and drop anything that clashes with its design.

**New:** [deeper-improvements.md](deeper-improvements.md) is a second, deeper research round. It covers player feedback on 2025–2026 games such as Lawn Mowing Simulator 2 and PowerWash Simulator 2, research on game feel and retention, Unity 6 tools for grass, mowers and engine audio, and real turf-care practice, and it ends in a ranked 15-step build order. Where it differs from the files below (for example a finer 10 cm lawn grid, par times as personal bests rather than pay, and camera bob off by default), it's the newer advice.

## Start here: features ranked by impact

| # | Feature | Why it matters | Effort | Details |
|---|---|---|---|---|
| 1 | Goal on screen, coverage %, zones | A goal the player has to guess at is a missing goal | S | [core-loop](core-loop.md) |
| 2 | Missed-spot finder and auto-tidy | Hunting for the last few % is the genre's classic frustration | S–M | [core-loop](core-loop.md) |
| 3 | Job-complete moment and summary | Turns "the game stopped" into "I did it" | S–M | [core-loop](core-loop.md) |
| 4 | Coverage grid and cut mask | The base for a reliable %, stripes, regrowth and saving | M | [grass-tech](grass-tech.md) |
| 5 | Clippings, engine sound under load, rumble | Makes every second of mowing feel good | S | [polish](polish.md) |
| 6 | Mowing-direction stripes | The look everyone pictures; rewards straight lines | M | [grass-tech](grass-tech.md) |
| 7 | Title, pause, settings and end screens | A game that starts straight in gameplay reads as a demo | M | [polish](polish.md) |
| 8 | Saving | Progress has to last for upgrades to mean anything | S–M | [polish](polish.md) |
| 9 | Shop with 3 mowers and 3 upgrades | The reason to take the next job | M | [progression](progression.md) |
| 10 | Client briefs and star ratings | The same verb, a different small puzzle each job | M | [core-loop](core-loop.md) |
| 11 | Obstacles and penalties | Variety and gentle pressure | S each | [core-loop](core-loop.md) |
| 12 | Trimmer, edger, leaf blower | A second thing to do on every job | M each | [progression](progression.md) |
| 13 | Regrowth and repeat clients | Lawns stay alive, and old lawns become new jobs | M | [grass-tech](grass-tech.md) |
| 14 | Locations up to sports fields and golf courses | Long-term goals, each place adding a new idea | L | [progression](progression.md) |
| 15 | Time of day, weather, birds | Mood and charm | M | [polish](polish.md) |
| 16 | Pattern challenges, photo mode, time-lapse | Endgame goals and moments worth sharing | M–L | [grass-tech](grass-tech.md), [polish](polish.md) |

**Effort** is a rough guess for one developer: **S** = an evening or two, **M** = a few days, **L** = a week or more.

**Why these come first:** the most common complaints about similar games are hunting for the last uncut patches, awkward speed control, no saving mid-job, and weather that changes nothing. See [similar-games.md](similar-games.md).

## Suggested order

1. **Close the job loop** with what's already there (1–3).
2. **Make mowing feel good** (5), then the grass foundations and stripes (4, 6).
3. **Wrap it as a game:** menus and saving (7, 8).
4. **Give a reason to keep going:** the shop and client briefs (9, 10).
5. **Add variety** (11–13), then **expand** (14–16).

## Files

| File | Covers |
|---|---|
| [core-loop.md](core-loop.md) | The mowing job: goals, coverage, missed spots, the finish moment, soft pressure, clients, obstacles, the first job |
| [grass-tech.md](grass-tech.md) | Drawing grass in Unity 6, the coverage grid, the cut mask, stripes, cut height and scalping, regrowth, clippings, performance |
| [progression.md](progression.md) | Mower types and handling, upgrades, tools, upkeep, money and pacing, locations, data setup |
| [polish.md](polish.md) | Game feel, sound, menus, saving, cameras, the look (with a six-question check), atmosphere, accessibility |
| [similar-games.md](similar-games.md) | What PowerWash Simulator, Lawn Mowing Simulator and others do well, what to avoid, and real lawn-care facts |
| [deeper-improvements.md](deeper-improvements.md) | The second research round: why feel beats grass tech, how to design endings and returns, turf science as skill, a Unity 6 grass and mower architecture, and a ranked build order |

Each file ends with **starter prompts**: short task descriptions you can hand to an AI coding assistant or use as to-do items.

## Bigger ideas for later

- Co-op mowing with friends
- Seasons, with spring growth, summer drought and autumn leaves
- A business layer: hiring workers and running several crews
- A lawn editor or mod support for player-made jobs
- Steam Deck and controller-first support (a relaxed mowing game suits handhelds)
- Achievements, such as "Perfect stripes" or "1,000 lawns"

## How this was put together

- **Unity's game-craft guidance** from Unity's agent skills library: the playable loop, game feel, VFX, audio, game shell, art direction, scene lighting, camera rigs and the visual scorecard.
- **Unity 6 documentation**, linked in each file where it's used.
- **Comparable games and lawn-care sources**, listed in [similar-games.md](similar-games.md).
