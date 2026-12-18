# Polish: feel, sound, menus, saves and look

> Part of the [feature research](README.md) for a lawn mowing sim built in Unity 6. Written without seeing the game's code, so skip anything you already have.

Unity's game-craft guidance sets the bar for "finished" at **a polished game-jam entry**: simple assets are fine, but the lighting is deliberate, the style is consistent, the UI is styled, there's sound, and there are menus. This file covers how to get there. The six-question look check is in section 6.

---

## 1. Game feel: every action gets an answer

Unity's feel rule: **every change the player causes gets a visible and audible answer within 100 ms.** For a mowing sim:

- **Cutting:** clippings spray from the discharge side, a shredding sound plays, and the controller rumbles lightly. Scale all three with how much fresh grass is being cut that frame.
- **The engine reacts to load:** the pitch dips and the mower slows slightly in tall or wet grass, then recovers when you ease off.
- **Hitting something:** a clunk, a small camera kick and a penalty popup. Camera kicks go through Cinemachine Impulse: an *Impulse Source* on the thing that fires and an *Impulse Listener* extension on the Cinemachine camera. Never move the camera transform directly.
- **Zone and job complete:** see [core-loop.md](core-loop.md).
- **Numbers never snap:** the coverage %, money and bars animate (about 0.3 s, easing out) or count up.
- **Idle life:** the mower shudders a little at idle, the character breathes, and the grass sways in the wind.
- **Keep the tuning numbers in one place:** shake strength, rumble levels and animation times on one settings component, so you can tune them while playing.

**Rumble:** with the Input System, call `Gamepad.current?.SetMotorSpeeds(low, high)` while cutting (the first value drives the low-frequency motor, the second the high-frequency one). Call `PauseHaptics()` when the game pauses, which keeps the state so `ResumeHaptics()` can continue it. Call `ResetHaptics()` when leaving a job, or `InputSystem.ResetHaptics()` to stop every device. Rumble isn't supported on every controller and platform, so never rely on it alone.

## 2. Sound

| Layer | What to do |
|---|---|
| Engine | Three loops (idle, mid, high) crossfaded by engine speed, with the pitch dipping under load. Each mower type gets its own set: a push mower should not sound like a zero-turn |
| Blade | Its own whirring loop when engaged, separate from the engine |
| Cutting | A shredding loop whose volume follows how much grass is being cut; a duller, clumpier sound in wet grass |
| Bag | A rustle as it fills and a "full" beep |
| Impacts | A ping for rocks, a clunk for toys, a shatter for gnomes, a crack for sprinkler heads |
| Ambience | Birds, distant traffic, ticking sprinklers, dogs, wind, chosen per location and time of day |
| Music | A radio on the mower with a few stations, or no music during jobs so players can listen to their own. Either way, let players turn it off |
| UI | Clicks, a cash-register sound for purchases, and the job-complete sting |

**Mixer setup** (from Unity's audio guidance):
- One Audio Mixer: Master → Music, SFX, Ambient. Route every sound into a group, never straight into Master.
- Expose the Music and SFX volumes as parameters named `MusicVol` and `SFXVol`, and bind the settings sliders to them.
- To lower the music during big moments, use a Duck Volume effect on the Music group fed by a send from SFX. Don't use snapshots that move the same `MusicVol` the sliders control: once the player touches a slider, those snapshots stop working.
- Sounds placed in the world (sprinklers, dogs) are 3D; UI sounds are 2D.

**Placeholders:** until you have recordings, simple sounds can be generated in code (short blips, three-note stings, filtered noise for ambience). If you use free sound libraries later, check each sound's license.

## 3. Menus

Unity's guidance: a game that starts straight in gameplay reads as a demo. The minimum is four screens, driven by the same job manager as the gameplay ([core-loop.md](core-loop.md)), with a Paused state added:

- **Title:** the game's name, and a "press any key" prompt that slowly pulses. Behind it, show the live lawn scene with a slow camera orbit (about 4–6° per second). It looks great for free.
- **Pause:** `Time.timeScale = 0`, a dimmed overlay, and Resume / Restart job / Settings / Quit. Lower the audio a little. Run UI animations on unscaled time so they still move while the game is paused.
- **Settings:**
  - audio: Music, SFX and Ambient volume
  - graphics: quality preset, **grass density**, draw distance, resolution
  - controls: key rebinding through the Input System
  - camera: field of view, camera shake on/off, invert
  - units: metric or imperial cut heights
- **End of job:** the summary card from [core-loop.md](core-loop.md).
- **Transitions:** a 0.3 s fade between screens. Hard cuts read as broken.
- **No default UI look:** style every panel and button with your palette and chosen font. Either Unity UI (uGUI) or UI Toolkit is fine; stick with whichever the project already uses.

## 4. Saving

- **What to save:** money, reputation, owned mowers, tools and upgrades, unlocked locations, the in-game day, and each lawn's coverage grid with the day it was cut (see [grass-tech.md](grass-tech.md)). Save settings separately.
- **How:**
  - Put everything in one `SaveData` class and write it as JSON to `Application.persistentDataPath`.
  - Add a `version` number, so that older saves can be upgraded when the format changes.
  - Write to a temporary file first, then replace the old save. A crash halfway through saving then can't corrupt it.
- **When:** after every job, when quitting, and during long jobs. The coverage grid makes saving mid-job easy, and Lawn Mowing Simulator was criticized for not allowing it ([similar-games.md](similar-games.md)).

## 5. Cameras

Use Cinemachine (version 3 on Unity 6) rather than a hand-made camera:

- **Third-person follow:** behind and above the mower, with 0.5–1 s of position damping and a field of view of 50–60.
- **Careful with spinning:** Cinemachine's follow cameras copy the target's rotation, so a zero-turn mower spinning on the spot will whip the camera around. Raise the rotation damping, or follow a separate target that turns more slowly than the mower.
- **First person** on riding mowers: immersive, and great for lining up stripes.
- **Top-down view:** a toggle to plan your route and check stripes and missed spots.
- Camera shake goes through Impulse (section 1) and has an off switch in settings.

## 6. The look

**Write a three-line art bible first.** Polishing without one means fixing each object against nothing.

1. **Style:** for example, "Sunny, slightly stylized suburbia: soft shapes, rich greens, warm late-afternoon light."
2. **Palette:** 5–6 named colors and one accent. Every material, particle, UI element and light tint takes its color from this list. An example to start from:

   | Role | Example |
   |---|---|
   | Uncut grass | `#4F7F35` |
   | Cut grass | `#7CB24E` |
   | Scalped soil | `#8B6B47` |
   | Paving and stone | `#CFC6B6` |
   | House trim | `#F2EEE4` |
   | Shadow tint (cool) | `#4B5D73` |
   | Accent (UI, highlights) | `#FFB52E` |
   | Missed-spot highlight | `#FF3FA4` |

3. **Mood:** for example, "Late sun from the west, cool blue shadows, long shadows across the stripes."

**A lighting baseline** (URP starting values from Unity's guidance; tune by eye):
- **Sun:** one directional light, warm rather than pure white (toward `#FFF2DC`), intensity about 1.1–1.3, 35–50° above the horizon, angled across the lawn rather than straight down.
- **Ambient:** environment lighting set to *Gradient*: a cool sky, a neutral horizon and a dark, warm ground. This keeps the shadowed sides of things alive instead of dead grey.
- **Post-processing:** one global Volume with ACES tonemapping, a little bloom (intensity 0.25–0.4, threshold about 1.1 with HDR on), vignette about 0.2, saturation +8 and contrast +5. Make sure post-processing is turned on for the camera.
- **Shadows:** set the shadow distance to fit the lawn, not the default.
- **Low sun in the morning and evening** gives long shadows, which makes tall uncut grass stand out from the cut lawn.

**The six-question look check** (Unity's visual scorecard; it scores each question from 1 to 5, and 3 is the minimum worth shipping). Take one screenshot mid-mow and ask:

1. **Palette:** does every color come from your palette? No default grey material, default sky or default UI anywhere.
2. **Style:** do the mower, house, grass, sky and UI look like they belong to the same game?
3. **Lighting:** warm light and cool shadows, rather than one flat white light?
4. **Silhouette:** would the mower and the player character still be recognizable as solid black shapes?
5. **UI:** is the HUD styled and aligned, with no default Unity look?
6. **Feedback:** does the screenshot show the game reacting, with clippings flying, the % rising and stripes forming?

## 7. Atmosphere

- **Time of day:** jobs scheduled from the early-morning dew to the golden hour.
- **Weather:** rain makes grass wet, so it clumps, mowers slip and the cut is worse. Players postpone or accept a lower score. Wind sways the grass; an overcast sky flattens the light. Make sure rain matters: a common complaint about Lawn Mowing Simulator is that rain doesn't change how grass cuts. Sharp turns on wet grass can leave skid marks.
- **Seasons** (later): a spring growth spurt, summer drought (don't cut short!), autumn leaves for the leaf blower, a winter break.
- **Life:**
  - Birds land behind the mower to pick at the fresh-cut lawn. Some real birds, such as cattle egrets, follow mowers to catch the insects they stir up. It's cheap to fake with a few birds hopping onto recently cut cells.
  - Butterflies over long grass, neighbors waving, a dog chasing the mower.
- **Dew:** on morning jobs, footprints and wheel tracks show up dark in the dew. A lovely small detail.

## 8. Accessibility

- A **"show uncut grass" overlay** in a high-contrast color, because cut and uncut green can be hard to tell apart. Let players choose the color; PowerWash Simulator offers seven.
- **Camera shake** and motion toggles, and a field-of-view slider.
- **Remappable controls**, a hold-or-toggle option for the blade, and the Simple zero-turn controls (see [progression.md](progression.md)).
- **Text size and UI scale** options, and subtitles for any voice lines.
- **Check the palette with a colorblindness simulator.**

## 9. Built-in moments worth sharing

- **Photo mode:** a free camera, a hidden HUD, a time-of-day slider and a few filters.
- **Before/after slider** at the end of each job (see [core-loop.md](core-loop.md)).
- **Time-lapse replay:** record the mower's position every 0.25 s. At the end, replay the job from above at 20–50× speed while the lawn turns from shaggy to striped. Satisfying clips are how games like this spread, so this is free marketing.
- **Lawn art and pattern challenges:** see [grass-tech.md](grass-tech.md).

---

## Starter prompts

1. "Set up an Audio Mixer with Music, SFX and Ambient groups, expose MusicVol and SFXVol, and add settings sliders for them. For the engine, crossfade idle, mid and high loops by engine speed and lower the pitch a little when cutting tall grass."
2. "Add a title screen with the live lawn behind it and a slow camera orbit, plus a pause menu (Resume, Restart job, Settings, Quit) that sets timeScale to 0 while its UI animates on unscaled time. Use 0.3 s fades between screens."
3. "Add saving: a SaveData class with money, reputation, owned items, unlocked locations and each lawn's coverage grid, written as JSON to Application.persistentDataPath with a version number. Write to a temp file and then replace the old save. Autosave after every job."

## Sources

- Unity Input System: [Gamepad haptics](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/Gamepad.html) and the [`Gamepad` API](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.14/api/UnityEngine.InputSystem.Gamepad.html)
- Cinemachine 3: [Impulse](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineImpulse.html) and the [Impulse Listener](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineImpulseListener.html)
- Unity's game-craft guidance (game feel, audio, game shell, art direction, scene lighting, camera rigs, visual scorecard), from Unity's agent skills library
