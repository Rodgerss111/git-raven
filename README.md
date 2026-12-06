# Git Raven
<div align="center">
  <a href="https://github.com/Rodgerss111?tab=repositories">
    <picture>
      <img src="https://raw.githubusercontent.com/Rodgerss111/raven/main/output/koi.gif" alt="Git Raven Animation" width="400">
    </picture>
  </a>
</div>

Git Raven is a Rust command-line project that turns a GitHub account's public
activity into a pixel-art raven animation. It collects an account snapshot and
renders a GIF, PNG, and browser preview based on the account's activity. Unlike
static images, this raven is directly tethered to your live GitHub activity,
evolving, growing, and changing colors based on your annual contributions, daily
coding streaks, and repository language stack. The engine runs via GitHub
Actions, fetching your contribution data and rendering a fresh GIF to reflect
your latest work.

## Dynamic Features & Activity Tracking

The raven acts as a living reflection of your GitHub consistency, featuring annual
milestones, peak-streak effects, and dynamic rendering mechanics.

### Annual Milestones (Golden & Ultraviolet Vision)
Annual milestones track contributions within the current calendar year (`YYYY-01-01`
through the observation date) and reset automatically every January 1st so a new
year starts fresh:
* **Golden Raven (300+ Annual Contributions):** Reaching 300 or more contributions
  in a single calendar year transforms the raven into a metallic gold form (`[255, 215, 65]`
  base, `[218, 165, 32]` shading, `[145, 105, 20]` outline).
* **Ultraviolet Vision (100–299 Annual Contributions):** Reaching 100 or more
  contributions in a single year (below 300) activates a bold, deep indigo and
  royal violet palette (`[36, 22, 118]` outline, `[86, 42, 205]` dark plumage,
  `[132, 68, 232]` base, `[52, 112, 235]` beak) while preserving language accents
  on the wings and keeping your 3rd repository language color on the aura.
* **Annual Reset:** When the calendar rolls over to a new year, annual counts
  reset and the raven returns to standard plumage until the next milestone is
  reached.

### 5-Day Streak: Peak Performance
Maintaining a **5-day or longer active daily contribution streak** puts the
raven into peak performance:
* **Very Active Gesture:** Triggers `Dart` movement with an accelerated wingbeat
  and energetic banking/flight motion.
* **Smooth Background Aura:** Adds a breathing radial background glow behind
  the raven alongside figure-8 orbital aura particles with trailing motion.

### Dynamic Language Aura
When the raven is in flight, it emits an orbital, figure-8 particle aura.
* **Standard / Ultraviolet Form:** Aura particles map to your tertiary (3rd)
  most-used repository language color.
* **Golden Form:** The aura shifts to a warm golden glow (`[255, 242, 165]`).

### Flight Mechanics & Growth
* **Dynamic Scaling:** The bird physically scales (`scale_x` and `scale_y`) as
  total lifetime contributions grow.
* **Adaptive Behaviors:** Flight movement adapts to your activity data across
  *Cruise*, *Hover*, *Surface Feeding*, *Deep Rest*, and *Dart*[cite: 19].
* **Aerodynamic Banking:** As the raven moves across the `256x256` frame, it banks
  and leans into turns while staying clamped inside the frame bounds[cite: 19].

### Plumage & Wing Coloration
Wing and body feathers combine your base palette, daily streak texturing, and
repository language colors across both wings:
* **Base Plumage Palette:** Default dark charcoal plumage (`[35, 38, 42]` on the
  black body) when below annual milestone thresholds[cite: 19].
* **Streak-Injected Feather Texturing:** Active contribution streaks blend a
  streak tint across feather pixels based on hash density and streak strength[cite: 19].
* **Language-Derived Shading (Both Wings):** Programming language colors from your
  repository shares blend into feather markings and right/far-wing accents so your
  tech stack appears across both wings.

## How It Works

This project runs on GitHub Actions using the workflow token (`GITHUB_TOKEN`)
for public contribution data[cite: 19]:

1. **Workflow Trigger:** GitHub Actions (`.github/workflows/raven.yml`) runs on its
   configured schedule or manual dispatch[cite: 19].
2. **Data Collection:** Fetches public account snapshot data (repositories,
   languages, and daily contribution counts) using `GITHUB_TOKEN`[cite: 19].
3. **Rust Rendering:** Computes lifetime totals, annual contributions, active
   streaks, behavior, and pixel frames, then outputs `koi.gif`, `koi.png`, and
   `preview.html`[cite: 19].
4. **Auto-Commit:** Commits the rendered output files to `output/` in this
   repository[cite: 19].

## Embedding in Your Profile

To display the live, self-updating raven on your GitHub profile, add this HTML
block to your profile `README.md` (e.g., `Rodgerss111/Rodgerss111`)[cite: 19]:

```html
<div align="center">
  <a href="[https://github.com/Rodgerss111/raven](https://github.com/Rodgerss111/raven)">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="[https://raw.githubusercontent.com/Rodgerss111/raven/main/output/koi.gif](https://raw.githubusercontent.com/Rodgerss111/raven/main/output/koi.gif)">
      <source media="(prefers-color-scheme: light)" srcset="[https://raw.githubusercontent.com/Rodgerss111/raven/main/output/koi.gif](https://raw.githubusercontent.com/Rodgerss111/raven/main/output/koi.gif)">
      <img src="[https://raw.githubusercontent.com/Rodgerss111/raven/main/output/koi.gif](https://raw.githubusercontent.com/Rodgerss111/raven/main/output/koi.gif)" alt="Git Raven Animation" width="400">
    </picture>
  </a>
</div>