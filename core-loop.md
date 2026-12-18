# Core loop: the mowing job

> Part of the [feature research](README.md) for a lawn mowing sim built in Unity 6. Written without seeing the game's code, so skip anything you already have.

## The loop in one line

**Pick a job → mow to the goal → get rated and paid → spend the money → next job.**

Unity's game-craft guidance says to close this loop before adding content: one verb (mow), a goal on screen from the first frame, some pressure, an ending you can reach, and a way to start again without leaving Play mode. Until the loop closes, new content can't really be judged, because nothing ever ends with a "that was fun" moment. Every feature in this file hangs off that loop.

---

## 1. A goal on screen from the first second

**Priority:** must-have · **Effort:** S

**What:** The HUD shows the job's goal the moment the job starts, for example `Front lawn: 0% of 95%`. Big lawns are split into named zones (Front, Back, Side strip, Around the pool), each with its own small progress bar.

**Why:** A goal the player has to guess at is a missing goal. Zones turn one long grind into several small wins. PowerWash Simulator works the same way: every part you finish gets a chime and a flash, so a long job keeps paying out.

**How:**
- Give each lawn a coverage grid (see [grass-tech.md](grass-tech.md)). Coverage = cut cells ÷ mowable cells.
- Mark flowerbeds, paths and patios as not mowable, so they never count against the player.
- A zone is just a named group of cells. Paint zones in the editor, or use box volumes.
- When a zone reaches 100%, play a ding, sweep a sparkle across the zone, and flash its bar. Unity's feel rule: every change the player causes gets a visible *and* audible answer within 100 ms.

## 2. Missed-spot finder and auto-tidy

**Priority:** must-have · **Effort:** S–M

**What:**
- **Finder:** a button that makes all uncut grass pulse in a bright, high-contrast color (magenta or yellow) for about 2 seconds, plus an arrow toward the nearest uncut patch.
- **Auto-tidy:** once a lawn passes about 97%, leftover specks smaller than the mower deck get cut automatically with a quick sweep effect.

**Why:** Hunting the whole lawn for one missed tuft is the classic frustration of this genre. Reviewers called out the hunt for the last uncut patches in Lawn Mowing Simulator, whose uncut-grass view only works while you're stopped. PowerWash Simulator lights up the remaining dirt at the press of a button, and its sequel marks leftovers automatically near the end of a job ([similar-games.md](similar-games.md)). Telling cut green from uncut green is also hard for colorblind players, so the highlight doubles as an accessibility feature. Offer several highlight colors; PowerWash Simulator has seven.

**How:**
- The grass shader already reads the cut mask, so the highlight can be one global shader value that tints uncut grass. No extra objects needed.
- For the arrow, search the coverage grid for the nearest cluster of uncut cells a few times per second, not every frame.
- For auto-tidy, when coverage passes the threshold, mark clusters below a size limit as cut and play the sweep.
- Expose the threshold, highlight color and duration as settings, so you can tune them while playing.

## 3. Finishing a job is a moment, not a popup

**Priority:** must-have · **Effort:** S–M

**What:** When the goal is reached, play a short sequence. These timings follow Unity's milestone template (flash, sting, banner, payoff, hold); retime them to taste.

| Time | What happens |
|---|---|
| 0 ms | Full-screen flash in your accent color (fading from 60% to 0 over 100 ms) and a rising three-note sting |
| 50 ms | "JOB COMPLETE" banner scales in with a small overshoot (about 350 ms), with a burst of clippings or confetti |
| ~400 ms | Camera swoops up over the finished lawn; stars fill in one by one and the pay counts up |
| ~1.5 s | Banner settles into a summary card: coverage, stripe quality, time, damage, tips. Buttons: **Next job**, **Retry**, **Garage** |

Optional and very satisfying: a **before/after slider**. Capture a top-down picture of the lawn when the job starts and again when it ends, and let the player drag a divider between them.

**Why:** A text popup reads as "the game stopped". A moment reads as "I did it". It's also the best screenshot and clip in the whole game.

**How:**
- The job manager (section 8) fires a "completed" event. The end screen, sound and camera react to that event.
- Render the top-down pictures with a second camera into a RenderTexture.
- Keep input working during the sequence, and run its animations on unscaled time so pausing can't freeze it halfway.

## 4. Soft pressure instead of game over

**Priority:** should-have · **Effort:** S

**What:** Ways to do a job *worse* without failing it:
- a time bonus for finishing under par
- penalties for trampled flowerbeds, broken gnomes or hit sprinkler heads
- torn turf from spinning on the spot or turning hard, especially on wet grass, where it leaves skid marks
- fuel or battery running low far from the van
- a weather window ("rain is coming at 3 pm")

Add an optional **Challenge mode** with hard limits (time, fuel) and a real fail state for players who want one.

**Why:** Unity's loop guidance points out that without pressure the goal is just a checklist. A relaxing sim can still skip losing: ratings and bonuses provide the pressure, and that's your call as the designer.

**How:** Send every bonus and penalty into one end-of-job score calculation (section 5), so you can tune it all in one place.

## 5. Clients, briefs and ratings

**Priority:** should-have · **Effort:** M

**What:** Each job comes from a client with a short brief, for example:
- "Cut to 5 cm, diagonal stripes, don't touch the wildflower patch, bag the clippings."
- "Trim the edges along the fence."

Meeting the brief earns stars. Stars raise your reputation, and reputation unlocks better clients and better pay.

**Example score** (the numbers are starting points):

```text
pay   = basePay
        × coverageFactor    (95% → 1.0, 100% → 1.1)
        × qualityFactor     (straight stripes, no scalping, sharp blades)
        + timeBonus
        − damagePenalties
stars = 1 per brief requirement met (max 5)
```

Give clients personality through short notes ("Please mind Mr. Whiskers' sunbathing spot"). Repeat clients can comment on how much their lawn has grown back.

**Why:** Briefs turn the same verb into a different small puzzle each time, and clients give the world a voice without cutscenes.

**How:** Store each job as data (lawn, zones, brief requirements, base pay, par time). See [progression.md](progression.md) for the data setup.

## 6. Obstacles and hazards

**Priority:** should-have · **Effort:** S each

| Obstacle | What happens | What it teaches |
|---|---|---|
| Toys, sticks, hoses | Pick them up and drop them in a bin before mowing; mowing over them gives a clunk and a penalty | Check the lawn first |
| Garden gnomes | Shatter with a comedic sound and a deduction. A hidden golden gnome per location could be a collectible | Care around objects |
| Sprinkler heads | Blade damage and a penalty; mark them with flags first | Plan the route |
| Rocks | Chip or dull the blade, which gives a ragged cut | Clear the lawn or raise the deck |
| Flowerbeds, vegetable patches | No-mow zones; trampling them costs stars | Precision |
| Trees, posts, fences | The mower can't reach right up to them, so a trimmer finishes the job | The second tool |
| Slopes and bumps | Scalping if the deck is too low; riding mowers can tip on steep slopes | Cut height, mower choice |
| Dog poop | Splat, a penalty, and the dog watches you | Comedy |
| A sleeping cat | Wakes and wanders off when you get close | Patience |

Also hide **finds in long grass**: golf balls, coins, a lost ring that earns a thank-you note and a bonus. It gives players a reason to mow thoroughly, and a small surprise.

## 7. The first job teaches everything

**Priority:** should-have · **Effort:** S

**What:** A tiny backyard that takes a few minutes. Prompts appear only when they're needed: steer, start the blade, watch the goal, use the missed-spot finder, empty the bag, finish.

**Why:** Players learn by doing, and the first job is the first impression of the whole game. Avoid walls of text.

## 8. One owner for the job's state

**Priority:** must-have (under the hood) · **Effort:** S

**What:** A single job manager owns the job's state and announces every change with an event. The HUD, sounds, camera and saving all listen to it, instead of reaching into the mower's code.

**Why:** If two systems each track "is the job over?", they drift apart. For example, a menu shows a job as still running after it has already ended. Unity's guidance uses exactly this pattern.

**How:** A minimal version:

```csharp
using UnityEngine;

public enum JobState { Briefing, Mowing, Paused, Complete, Failed }

public class JobManager : MonoBehaviour
{
    public JobState State { get; private set; } = JobState.Briefing;
    public event System.Action<JobState> StateChanged;

    [Header("Tunables")]
    public float goalCoverage = 0.95f;   // 95%
    public float parTimeSeconds = 600f;

    public void StartJob() { if (State == JobState.Briefing) Set(JobState.Mowing); }
    public void Pause()    { if (State == JobState.Mowing) Set(JobState.Paused); }
    public void Resume()   { if (State == JobState.Paused) Set(JobState.Mowing); }
    public void Complete() { if (State == JobState.Mowing) Set(JobState.Complete); }
    public void Fail()     { if (State == JobState.Mowing) Set(JobState.Failed); }   // Challenge mode only

    void Set(JobState next) { State = next; StateChanged?.Invoke(next); }
}
```

To retry a job, reload the scene. Watch out for static fields and `DontDestroyOnLoad` objects: they survive a reload, so any coverage, timers or spawned objects they hold must be reset by hand. Otherwise the second attempt inherits the first one's state.

---

## Starter prompts

Short task descriptions to hand to an AI coding assistant, or to use as to-do items:

1. "Add a JobManager with states Briefing, Mowing, Paused, Complete and Failed, and a StateChanged event. Show the goal coverage % and a progress bar per zone on the HUD from the moment the job starts."
2. "Add a missed-spot finder: pressing H makes uncut grass pulse bright magenta for 2 seconds and shows an arrow to the nearest uncut patch. When coverage passes 97%, automatically cut leftover patches smaller than the mower deck, with a sweep effect."
3. "When a job completes, play a finish sequence: a flash in the accent color, a rising three-note sting, a banner that scales in with overshoot, a camera swoop over the lawn, stars filling in and pay counting up. End on a summary card with Next job, Retry and Garage buttons."
