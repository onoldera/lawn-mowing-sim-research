# Grass tech: cutting, stripes, regrowth and performance (Unity 6)

> Part of the [feature research](README.md) for a lawn mowing sim built in Unity 6. Written without seeing the game's code, so skip anything you already have.

How the grass works decides which features are easy. If cutting currently works by *deleting* grass (terrain detail grass or individual objects), then stripes, regrowth and a reliable coverage % are hard to add later. This file describes a setup that makes all of them straightforward.

The idea in one line: **a grid in code decides what is cut, and a texture tells the grass shader how to look.**

---

## 1. How to draw the grass

| Approach | Looks | How cutting works | Cost | Best for |
|---|---|---|---|---|
| Unity Terrain detail grass | Fine at a distance, little control up close | Lower the grass density in the terrain's detail map (`TerrainData.SetDetailLayer`), so grass disappears instead of getting shorter | Edits rewrite a density map; frequent runtime edits can cause frame spikes, so measure it | Prototypes, background areas |
| One GameObject per tuft | Fine | Turn objects off or scale them down | Heavy on the CPU past a few thousand objects | Small test scenes only |
| GPU-instanced blades | Best up close: real blades that bend, sway and shorten | The grass shader reads the cut mask (section 3) | GPU work; needs culling and fewer blades in the distance | Long grass near the camera |
| Shell texturing | Great for short, dense lawn grass | The shader reads the cut mask and draws fewer or lower layers | Very cheap | Short cut grass, big lawns |
| **Hybrid** (recommended) | Both | Both read the same cut mask | Moderate | Shells for short grass, instanced blades for long uncut grass near the camera |

**Shell texturing** draws the ground mesh several times as thin stacked layers ("shells"), each a little higher, with a noise pattern cut out so the stack reads as dense grass. It suits mowed lawns, because cut grass is short and even.

**Instanced blades** in Unity 6 usually go through `Graphics.RenderMeshIndirect`. It draws many copies of one blade mesh, taking the draw arguments from a GPU buffer, so a compute shader can decide each frame which blades are visible. It only works on platforms that support compute shaders.

**Unity 6's GPU Resident Drawer** helps when many GameObjects share meshes, such as fences, flowers, bushes and other props. In URP it needs the Forward+ rendering path, a platform with compute shaders (not OpenGL ES), and objects with a Mesh Renderer. You also set *BatchRendererGroup Variants* to *Keep All*, which makes builds slower. It reduces CPU work, not GPU work, and results vary by scene, so profile before and after. For the grass itself, a dedicated grass renderer is still the usual answer.

**If your current grass looks fine, keep it.** The coverage grid (section 2) works with any approach. The cut mask (section 3) needs grass that uses a shader you control.

## 2. The coverage grid: what counts as cut

**What:** A simple grid in C# over each lawn, for example 25 cm cells. Each cell is *not mowable*, *uncut* or *cut*. While the blade is running, the mower's deck footprint marks cells as cut.

**Why:** Gameplay needs one reliable answer to "how much is cut?". That answer drives the coverage %, zones, the missed-spot finder, auto-tidy, scoring and saving. Reading the grass texture back from the GPU every frame would be slow and awkward. A grid is fast, simple, easy to save, and behaves the same on every machine.

**How:** A complete, small version:

```csharp
using UnityEngine;

// Coverage grid for one lawn. 0 = not mowable, 1 = uncut, 2 = cut.
public class CoverageGrid
{
    readonly byte[] cells;
    readonly int width, height;
    readonly float cellSize;
    readonly Vector2 origin; // world X/Z of the grid's corner

    public int MowableCount { get; private set; }
    public int CutCount { get; private set; }
    public float Coverage => MowableCount == 0 ? 0f : (float)CutCount / MowableCount;

    public CoverageGrid(Vector2 origin, int width, int height, float cellSize)
    {
        this.origin = origin; this.width = width; this.height = height; this.cellSize = cellSize;
        cells = new byte[width * height];
    }

    public void SetMowable(int x, int z, bool mowable)
    {
        int i = z * width + x;
        if ((cells[i] != 0) == mowable) return;
        if (mowable) { cells[i] = 1; MowableCount++; }
        else { if (cells[i] == 2) CutCount--; cells[i] = 0; MowableCount--; }
    }

    // Marks every uncut cell whose centre lies inside the deck's rectangle as cut.
    // Returns how many cells were newly cut (useful for clippings, sound and bag fill).
    public int StampDeck(Vector3 centre, Vector3 forward, float deckWidth, float deckLength)
    {
        Vector2 f = new Vector2(forward.x, forward.z);
        if (f.sqrMagnitude < 1e-6f) return 0;
        f.Normalize();
        Vector2 right = new Vector2(f.y, -f.x);
        Vector2 c = new Vector2(centre.x, centre.z);
        float halfW = deckWidth * 0.5f, halfL = deckLength * 0.5f;
        float reach = Mathf.Sqrt(halfW * halfW + halfL * halfL);

        int x0 = Mathf.Max(0, Mathf.FloorToInt((c.x - reach - origin.x) / cellSize));
        int x1 = Mathf.Min(width - 1, Mathf.FloorToInt((c.x + reach - origin.x) / cellSize));
        int z0 = Mathf.Max(0, Mathf.FloorToInt((c.y - reach - origin.y) / cellSize));
        int z1 = Mathf.Min(height - 1, Mathf.FloorToInt((c.y + reach - origin.y) / cellSize));

        int newlyCut = 0;
        for (int z = z0; z <= z1; z++)
        for (int x = x0; x <= x1; x++)
        {
            int i = z * width + x;
            if (cells[i] != 1) continue; // not mowable, or already cut
            Vector2 p = origin + new Vector2((x + 0.5f) * cellSize, (z + 0.5f) * cellSize) - c;
            if (Mathf.Abs(Vector2.Dot(p, right)) <= halfW && Mathf.Abs(Vector2.Dot(p, f)) <= halfL)
            {
                cells[i] = 2;
                CutCount++;
                newlyCut++;
            }
        }
        return newlyCut;
    }
}
```

Notes:
- Call `StampDeck` every frame while the blade is engaged. If the mower could ever move farther than the deck's length in one frame, stamp a few in-between positions too, so no gaps are left.
- Zones are lists of cell indices, or a second byte array holding a zone number per cell.
- Mark flowerbeds, paths and patios as not mowable when the lawn loads, from painted masks or trigger volumes.

## 3. The cut mask: how cut grass looks

**What:** A texture laid over the lawn from above, which the grass shader reads. About 5 cm per pixel is plenty: a 50 × 50 m lawn needs a 1024 × 1024 texture.

| Channel | Stores |
|---|---|
| R | How cut the grass is (0 = untouched, 1 = cut to deck height) |
| G, B | Mowing direction (X and Z, packed into 0–1) |
| A | Quality: scalped, torn by a dull blade, or time since cut |

**How:**
- **Writing:** each frame, stamp the deck's rectangle into the mask with the mower's forward direction. A small compute shader writing into a `RenderTexture` with random write enabled is the simplest route, and it doesn't depend on the render pipeline.
- **Reading:** in the grass shader (Shader Graph or HLSL), turn the world X/Z position into mask coordinates and sample it. Then:
  - blade height = blend from full height to cut height by R
  - lean the blades along the stored direction (section 4)
  - shift the color: fresh-cut grass is a little lighter, with paler tips
- **Keep it in step with the grid:** stamp the grid and the mask from the same position and direction, in the same frame.
- **Reading the mask back** (for debugging or screenshots) is possible without stalling the game using `AsyncGPUReadback.Request`, but gameplay should use the grid.

## 4. Stripes

**What:** Light and dark bands that come from the direction you mowed, like a real striped lawn.

**Why:** It's the look people picture when they think of a mowed lawn, and it rewards driving straight lines. Players will start making patterns on their own.

**How it works in reality:** mowing bends the grass blades in the direction the mower travels. Blades leaning *away* from you look lighter, and blades leaning *toward* you look darker, because of how much of each leaf catches the light. Taller grass and a roller behind the deck make the effect stronger ([source](similar-games.md#real-lawns)).

**How in the shader:**
- Lean each blade along the stored mowing direction.
- Brightness = blend between a dark and a light shade by how closely the mowing direction lines up with the camera's view direction (a dot product on the ground plane). Because this depends on the camera, stripes swap light and dark when you look from the other end of the lawn, just like real stripes.
- With shells (no real blades), fake the lean by shifting each shell layer's pattern slightly along the mowing direction, and use the same brightness trick.
- **Stripe strength** grows with the striping roller upgrade and longer grass, and shrinks in wet conditions.

## 5. Cut height, scalping and blade quality

- **Cut height setting:** a few levels per mower. Clients ask for specific heights in their briefs.
- **Too much at once:** lawn-care guidance says not to remove more than about a third of the blade's height in one cut. Game version: cutting more than a third in one pass makes the engine bog down, leaves clumps and lowers quality. Overgrown lawns then need two passes, with the deck raised for the first one. It adds a little technique without being punishing.
- **Scalping:** when the ground rises under the deck (bumps, hilltops, edges) and the deck is set low, it shaves the grass down to the soil and leaves a brown patch. Check the ground height under the deck's corners against the deck height; where the deck would dig in, mark those cells as scalped (channel A) so the shader tints them soil-colored, and count them against quality.
- **Dull blades** tear the grass instead of cutting it cleanly: give cut grass pale or brownish tips and lower the quality score until the blade is sharpened.
- **Wet grass** clumps: drop small clumps of clippings on the lawn and make the mower slip a little.

## 6. Regrowth

**What:** Lawns grow back between visits.

**Why:** Repeat clients come for free: the lawn you striped last week is shaggy again. Neglected lawns become "overgrown" jobs with tall grass, hidden objects and two-pass mowing.

**How:**
- Save the in-game day each lawn was last cut, along with its coverage grid.
- When the lawn loads again: height = the smaller of (full height) and (cut height + growth per day × days passed). Season and rain can change the growth rate.
- Nothing needs to grow while the player isn't there: compute it once on load and rebuild the mask from the result.

## 7. Clippings and the bag

- **Particles** come out of the discharge chute (side or back) only while fresh grass is being cut. Tie the emission rate to the number of cells `StampDeck` newly cut that frame. Reuse pooled particle systems; colors come from your palette; lifetimes 0.3–0.8 s. Use VFX Graph if you want thousands of particles.
- **The bag** fills with every cell cut. When it's full, clippings drop onto the lawn as clumps (a penalty, and they need picking up), and a warning beeps. Empty it at the trailer or compost bin.
- **Mulching blades** (an upgrade) skip the bag, but need sharp blades to look clean.
- **Clippings on paths:** mowing toward a path throws clippings onto it, which gives the leaf blower a job at the end (see [progression.md](progression.md)).

## 8. Patterns and lawn art

Because the mowing direction is stored for every pixel, patterns simply emerge from how players drive: straight stripes, checkerboards (two passes at right angles), diagonals, diamonds, circles.

**Pattern challenges:** show a target pattern, then score it per cell: compare the player's direction with the target direction (a dot product) and count the cells that match within a tolerance. Score = matching cells ÷ mowable cells. That's an endgame mode for sports fields and stadiums, built entirely on data you already have.

**Lawn art (stretch):** turn a simple picture or logo into light and dark stripes for the player to mow, then show it from above. Lawn art makes great screenshots.

## 9. Performance

- **Grass is usually the most expensive thing on screen**, so budget it first.
- **Draw only what can be seen:** split the lawn into tiles, skip tiles outside the camera's view, and use fewer blades farther away.
- **Shadows:** let grass receive shadows but usually not cast them, because shadows from huge numbers of blades are expensive.
- **Wind:** move the blades in the vertex shader with a scrolling noise texture, not from C#.
- **Settings:** add a grass density slider and a draw distance option (see [polish.md](polish.md)).
- **Upscaling:** URP in Unity 6 includes STP (Spatial-Temporal Post-Processing), which renders at a lower resolution and upscales. It needs compute shaders (Shader Model 5.0, not OpenGL ES) and turns on temporal anti-aliasing. It's enabled in the URP Asset under *Quality → Upscaling Filter*. Check that swaying grass doesn't smear before you rely on it.
- **Custom rendering code:** URP in Unity 6 is built on the render graph system, so older renderer-feature tutorials may not work as written. Look for render-graph versions.
- **Measure, don't guess:** use the Unity Profiler and Frame Debugger, and test on the weakest machine you want to support.

---

## Starter prompts

1. "Add a CoverageGrid per lawn with 25 cm cells (not mowable / uncut / cut). While the blade is engaged, stamp the mower deck's rectangle into it each frame, and show total and per-zone coverage on the HUD."
2. "Create a cut-mask RenderTexture over the lawn that a compute shader writes from the mower deck's position and forward direction (R = cut amount, G and B = mowing direction). Make the grass shader read it: cut grass is shorter and slightly lighter, and blades lean along the mowing direction with view-dependent light and dark stripes."
3. "Add regrowth: save each lawn's coverage grid and the in-game day it was cut. When the lawn loads later, grow the grass back based on the days that have passed."

## Sources

- Unity: [`Graphics.RenderMeshIndirect`](https://docs.unity3d.com/ScriptReference/Graphics.RenderMeshIndirect.html)
- Unity: [GPU Resident Drawer in URP](https://docs.unity3d.com/6000.3/Documentation/Manual/urp/gpu-resident-drawer.html)
- Unity: [STP upscaler in URP](https://docs.unity3d.com/Manual/urp/stp/stp-upscaler.html)
- Unity: [`TerrainData.SetDetailLayer`](https://docs.unity3d.com/ScriptReference/TerrainData.SetDetailLayer.html) and [terrain grass](https://docs.unity.com/en-us/engine/6000.3/manual/creating-environments/script-terrain/terrain-grass)
- Lawn care facts (stripes, the one-third guideline, scalping): see [similar-games.md](similar-games.md#real-lawns)
