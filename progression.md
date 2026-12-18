# Progression: mowers, upgrades, money and places

> Part of the [feature research](README.md) for a lawn mowing sim built in Unity 6. Written without seeing the game's code, so skip anything you already have.

## The meta loop

**Jobs pay → upgrades and new mowers make jobs faster or better → better clients and bigger lawns → more pay.**

Each step should change *how the game plays*, not just make a number bigger. A wider deck changes your route; a zero-turn mower changes how you corner; a trimmer adds a new task to every job.

**Pacing target** (a starting point): something new to buy every 1–2 jobs early on, then every 3–5 jobs later. If players replay the same job just to afford the next item, prices are too high.

---

## 1. The mower ladder

| Mower | Deck width (rough) | How it feels | Role |
|---|---|---|---|
| Push mower | ~45–55 cm | Walk behind it; slow, precise, good in tight spots | Starter |
| Self-propelled | ~50–55 cm | Drives itself forward; less effort, a bit faster | First upgrade |
| Riding mower / lawn tractor | ~1.0–1.2 m | Sit on it, steering wheel, wide turning circle, some momentum | Big gardens |
| Zero-turn | ~1.1–1.5 m | Two levers, spins on the spot, fast; a skill to master | Pro jobs, estates |
| Robot mower | small | Mows by itself inside a boundary you place; slow but hands-off | Late-game automation |
| Cylinder (reel) mower | ~0.5–0.9 m | Very low, very clean cut; the best stripes | Show lawns, golf greens |
| Tractor with gang mowers | several metres | Huge, clumsy, covers ground fast | Parks, sports fields |

The widths are ballpark figures to tune for fun, not specifications.

## 2. Make every mower handle differently

- **Push and self-propelled:** the character walks behind the mower, and the mower pivots around the handle. At the end of a row you slow down and swing round. Pressing down on the handle to lift the front wheels and turn on the spot is a real technique and could be a nice touch.
- **Riding mower:** car-style steering with front wheels, a wide turning circle, and momentum. On steep slopes there's a tipping risk, so show a tilt meter and warn before it's too late.
- **Zero-turn:** each lever drives one rear wheel. Forward speed = the average of the two levers, and turning = their difference. On a gamepad that's the two sticks' vertical axes. Offer a **Simple** control scheme too, which maps WASD or one stick onto the two levers automatically.
- **Robot mower:** no driving. The player places boundary points and it bounces around randomly at first. An upgrade switches it to neat straight passes, which means stripes.
- **Shared rules:** tall or wet grass bogs the engine (slower, lower pitch). Engaging the blade is its own input. The cut height setting is always reachable.
- **Cruise control or a speed limiter:** holding a steady speed on a keyboard is hard, and Lawn Mowing Simulator players asked for exactly this ([similar-games.md](similar-games.md)).

**How:** for slow vehicles like mowers, a simple custom controller (raycasts to follow the ground, plus hand-tuned acceleration and turning) is usually easier to make feel good than a full wheel-physics setup. Keep the tuning numbers on the mower's data asset (section 8), so each mower is just a different set of numbers.

## 3. Upgrades that change play

| Upgrade | Effect |
|---|---|
| Wider deck | Fewer passes; the biggest time saver |
| Engine | More speed and less bogging in tall grass |
| Blades (sharpened, high-lift, mulching) | Cleaner cut; mulching blades skip the bag but need to stay sharp |
| Bigger bag | Fewer trips to empty it |
| Striping roller | Stronger stripes, so better scores on pattern jobs |
| Tyres | Better grip on slopes and wet grass |
| Lights | Unlocks early-morning and evening jobs |
| Cup holder | Does nothing. Players will love it anyway |

**Cosmetics** (paint colors, decals, seat covers, outfits, hats) are cheap to make and a good way for players to spend spare money.

## 4. Tools add new things to do

Add these as content once the core loop works. Each one is a small loop of its own, with its own progress %. Lawn Mowing Simulator players asked for trimmers and push mowers, so both are worth having ([similar-games.md](similar-games.md)).

- **String trimmer:** for edges, fence lines and around trees and posts, where mowers can't reach. Gives briefs an "edges trimmed" requirement.
- **Edger:** a crisp line along driveways and paths. One of the most satisfying straight lines in the game.
- **Leaf blower:** clears clippings off paths and driveways at the end of a job, and leaves in autumn.
- **Hedge trimmer** (later): shaping hedges, which could grow into topiary challenges.
- **Line marker** (later): painting lines on sports fields.

## 5. Upkeep (optional realism)

- **Fuel or battery:** refill at the van; electric mowers recharge between jobs.
- **Blade sharpness:** drops over mowing time and when you hit rocks. Dull blades tear the grass (pale tips, lower quality). Sharpen at the workbench.
- **Bag:** fills with clippings; empty it into the trailer or compost bin.
- **Avoid random breakdowns:** frustration with no lesson.

Add a **Relaxed** setting that turns upkeep off. Players who just want a calm mow shouldn't have to manage fuel.

## 6. Money and pacing

- **Income:** job pay, bonuses, tips from happy clients, items found in long grass.
- **Spending:** mowers, upgrades, tools, small running costs (fuel, sharpening), cosmetics. Later, maybe a van, a trailer, or a garage to decorate.

**Example first hour** (illustrative numbers):

| Job | Lawn | Typical pay | Something to buy |
|---|---|---|---|
| 1 | Tiny backyard (tutorial) | 50 | — |
| 2 | Front and back garden | 80 | Blade sharpening service (40) |
| 3 | Corner house with obstacles | 110 | Self-propelled mower (180) |
| 4–5 | A street of three small lawns | 2 × 120 | Bigger bag, then the string trimmer |
| 6 | Big garden with a slope | 250 | Save up for a riding mower (600) around job 7–8 |

**Rule of thumb:** price each new item at roughly 1.5–3 jobs' pay at the player's current level.

## 7. Places to unlock

| Location | The new idea it brings |
|---|---|
| Backyards | Basics and obstacles |
| A suburban street | Several clients in one trip |
| Park or school field | Big open areas, riding mowers, people around |
| Country estate | Huge lawns, slopes, formal stripes, flowerbeds |
| Sports field | Dead-straight stripes, line marking, a deadline before kick-off |
| Golf course | Several cut heights (green, fairway, rough) and cylinder mowers |
| Stadium or show event | Pattern challenges such as checkerboards and logos: the endgame showcase |

Unusual locations (castle grounds, a cemetery at dusk, a theme park) make good later content or updates.

**Reputation:** stars from jobs add up to reputation levels. Each level unlocks new clients and locations and raises pay. Repeat clients remember you.

## 8. Make content data, not code

Use ScriptableObjects (Unity's data assets) for everything the player can buy or play:

| Asset | Holds |
|---|---|
| `MowerData` | Deck width, top speed, turn rate, handling type, bag size, price, model |
| `UpgradeData` | Which stat it changes and by how much, price, required reputation |
| `ToolData` | Tool type, reach, speed, price |
| `JobData` | Lawn scene or prefab, zones, brief requirements, base pay, par time, reputation needed |
| `ClientData` | Name, portrait, notes, which jobs they offer |
| `LocationData` | Scene, jobs available, unlock rule |

The save file stores IDs and levels, not references to objects. Adding a mower or a job then means making an asset, not writing code.

---

## Starter prompts

1. "Create ScriptableObjects for MowerData, UpgradeData and JobData, and a simple shop screen that lists mowers and upgrades with prices, buys them with the player's money, and saves what's owned."
2. "Add a zero-turn mower controller: the left and right sticks each drive one rear wheel; forward speed is their average and turning is their difference. Add a Simple control option that maps WASD onto the two levers."
3. "Add blade sharpness: it drops with mowing time and when hitting rocks. Dull blades make cut grass tips paler and lower the job's quality score. The player can sharpen blades at the workbench in the garage."
