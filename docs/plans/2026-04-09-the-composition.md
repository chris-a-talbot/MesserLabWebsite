# "The Composition" — Messer Lab Website Redesign

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Transform the Messer Lab website from a conventional site with Mondrian decoration into one where the De Stijl grid IS the structural layout system — every page is a living composition where thick black lines organize the viewport, colored cells encode semantic meaning, content lives in white space, and a chromosome-bar animation connects the design to SLiM's actual purpose.

**Architecture:** The site shell (`Base.astro`) renders a persistent viewport-spanning grid frame — thick black lines that divide the screen into asymmetric cells. Content pages inject their content into white cells within this frame. A `ChromosomeBar` component provides an ambient, slowly-evolving mutation-frequency visualization. Each page declares its own grid composition via props, and page transitions recompose the grid via CSS transitions. Navigation lives inside a colored cell, not a conventional bar. The grid is responsive — narrow viewports get a vertical Mondrian (like his later NYC paintings), wide viewports get a horizontal one.

**Tech Stack:** Astro 6 + TypeScript (strict), CSS custom properties + CSS Grid for the composition system, vanilla TypeScript for the chromosome bar canvas animation, View Transitions API (native in Astro) for page-change grid recomposition. No additional dependencies.

---

## Design Principles

1. **The grid lines are the primary visual element.** They run edge-to-edge of the viewport. They are not borders on containers — they are the structural frame. Content exists between them.
2. **Color encodes meaning.** Red = lab identity (about, PI, Cornell). Blue = tools/software (SLiM, resources). Yellow = community/growth (workshops, teaching, jobs). White = content space. Black = structure.
3. **Negative space is compositional.** Some grid cells are intentionally empty. The site breathes where academic websites usually cram.
4. **The chromosome bar is ambient.** It evokes SLiM's chromosome view — vertical bars of varying height in mutation colors (yellow=neutral, red=deleterious, blue=beneficial) that drift imperceptibly. Not interactive. Not distracting. A living texture.
5. **Grid recomposition on navigation.** Each page has its own composition (grid-template values). Astro View Transitions animate between them. The grid finds a new equilibrium.

## Composition Specs (grid-template definitions per page)

Each page defines a viewport-level grid. The grid has persistent black lines (the gap) and cells that are either colored (accent) or white (content). Content is placed into specific named grid areas.

- **Home:** Large red cell upper-left (lab name lives here), content center-right, blue cell bottom-left (SLiM callout), yellow cell bottom-right (join CTA)
- **People:** Narrow red strip left (header), wide white content right, small yellow cell bottom-left
- **Publications:** Thin red column left (year markers), wide white content right
- **SLiM:** Blue cell upper-right (logo), white content left and below, yellow cell bottom (community)
- **Other pages:** Variations on these — each unique but following the same structural language

---

### Task 1: Enable View Transitions and restructure Base layout

**Files:**
- Modify: `src/layouts/Base.astro`
- Modify: `astro.config.mjs`
- Modify: `src/styles/global.css`

**Step 1: Enable View Transitions in Astro config**

In `astro.config.mjs`, no change needed — View Transitions are built into Astro 6 via the `<ClientRouter />` component.

**Step 2: Add `ClientRouter` to Base layout and add composition grid props**

Modify `src/layouts/Base.astro` to:
- Import `ClientRouter` from `astro:transitions`
- Add a `composition` prop (string identifier for which grid layout to use)
- Wrap the page in a `.composition` div that receives a `data-page` attribute
- Add `transition:animate` directives for the grid recomposition

```astro
---
import { ClientRouter } from "astro:transitions";
import Nav from "../components/Nav.astro";
import Footer from "../components/Footer.astro";
import ChromosomeBar from "../components/ChromosomeBar.astro";
import "../styles/global.css";

interface Props {
  title: string;
  description?: string;
  current?: string;
  composition?: string;
}

const {
  title,
  description = "Messer Lab at Cornell University. Evolutionary biology, population genetics, CRISPR gene drives, and the SLiM simulation framework.",
  current = "",
  composition = "default",
} = Astro.props;
---

<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{title}</title>
    <meta name="description" content={description} />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Libre+Baskerville:ital,wght@0,400;0,700;1,400&family=Inter:wght@300;400;500;600&display=swap"
      rel="stylesheet"
    />
    <ClientRouter />
  </head>
  <body>
    <div class="viewport-grid" data-composition={composition} transition:animate="none">
      <!-- Structural grid lines are rendered by CSS on this element -->
      <!-- Colored accent cells -->
      <div class="grid-cell cell-accent-1" aria-hidden="true"></div>
      <div class="grid-cell cell-accent-2" aria-hidden="true"></div>
      <div class="grid-cell cell-accent-3" aria-hidden="true"></div>

      <!-- Navigation cell -->
      <nav class="grid-cell cell-nav">
        <Nav current={current} />
      </nav>

      <!-- Main content cell -->
      <main class="grid-cell cell-content">
        <slot />
      </main>

      <!-- Chromosome bar -->
      <div class="grid-cell cell-chromosome">
        <ChromosomeBar />
      </div>

      <!-- Footer cell -->
      <footer class="grid-cell cell-footer">
        <Footer />
      </footer>
    </div>
  </body>
</html>
```

**Step 3: Rewrite `global.css` with the composition grid system**

Replace `src/styles/global.css` with the new composition-based layout. The `.viewport-grid` element spans the full viewport and uses CSS Grid with named areas. The `data-composition` attribute selects which grid-template to use. Transitions on `grid-template-columns` and `grid-template-rows` animate the recomposition.

Key CSS structure:
```css
.viewport-grid {
  display: grid;
  min-height: 100vh;
  gap: var(--grid-weight);
  background: var(--grid-line); /* The gap color IS the grid lines */
  transition: grid-template-columns 0.4s ease, grid-template-rows 0.4s ease;
}

/* Each composition defines its own grid-template */
[data-composition="home"] {
  grid-template-columns: 2fr var(--grid-weight) 5fr var(--grid-weight) 1.5fr;
  grid-template-rows: auto 1fr auto auto;
  grid-template-areas:
    "accent1 . nav     . accent3"
    "accent1 . content . content"
    "chromo  chromo chromo chromo chromo"
    "footer  footer footer footer footer";
}

[data-composition="default"] {
  grid-template-columns: 0.5fr var(--grid-weight) 1fr;
  grid-template-rows: auto 1fr auto auto;
  grid-template-areas:
    "accent1 . nav"
    "accent1 . content"
    "chromo  chromo chromo"
    "footer  footer footer";
}
```

The colored accent cells get their color from the composition:
```css
[data-composition="home"] .cell-accent-1 { background: var(--red); }
[data-composition="home"] .cell-accent-3 { background: var(--yellow); }
[data-composition="slim"] .cell-accent-1 { background: var(--blue); }
/* etc. */
```

**Step 4: Verify build compiles**

Run: `npx astro build`
Expected: 12 pages built successfully.

**Step 5: Commit**

```bash
git add -A && git commit -m "feat: viewport-grid composition system with view transitions"
```

---

### Task 2: Build the ChromosomeBar component

**Files:**
- Create: `src/components/ChromosomeBar.astro`

**Step 1: Create the ChromosomeBar component**

This is a `<canvas>` element that renders an ambient SLiM chromosome-view visualization. It draws vertical bars of varying heights in mutation colors (yellow, red, blue) that slowly drift.

The component:
- Renders a `<canvas>` element, ~40px tall, full-width
- On mount, a TypeScript animation loop draws ~200 vertical bars
- Each bar has: position (x), height (0-1), color (weighted random: 70% yellow, 20% red, 10% blue), drift velocity
- Every frame, bars drift slightly in height (Brownian motion) and occasionally a new "mutation" appears
- Animation uses `requestAnimationFrame` at a throttled ~10fps to stay imperceptible and cheap
- `prefers-reduced-motion` disables animation, shows a static snapshot

```astro
---
---
<div class="chromosome-bar">
  <canvas id="chromosome-canvas" aria-hidden="true"></canvas>
</div>

<script>
  // TypeScript chromosome bar animation
  // ... (full implementation in the task)
</script>

<style>
  .chromosome-bar {
    width: 100%;
    height: 40px;
    background: var(--black);
    overflow: hidden;
  }
  .chromosome-bar canvas {
    width: 100%;
    height: 100%;
    display: block;
  }
</style>
```

The animation logic:
- Initialize array of ~200 mutations: `{ x: number, height: number, color: string, velocity: number }`
- Each frame: update heights via `height += velocity; velocity += (Math.random() - 0.5) * 0.002`
- Clamp heights to [0.05, 1.0]
- Occasionally (1% chance per frame) replace a mutation (fixation/loss)
- Draw each mutation as a vertical bar: `ctx.fillRect(x, canvasHeight - barHeight, barWidth, barHeight)`
- Colors: `#F2C230` (neutral/yellow), `#B31B1B` (deleterious/red), `#3350A0` (beneficial/blue)

**Step 2: Verify it renders**

Run: `npm run dev`, navigate to any page, confirm the chromosome bar appears as a thin ambient strip.

**Step 3: Commit**

```bash
git add src/components/ChromosomeBar.astro
git commit -m "feat: ambient chromosome bar canvas animation"
```

---

### Task 3: Redesign Nav component to live inside the grid

**Files:**
- Rewrite: `src/components/Nav.astro`

**Step 1: Rewrite Nav as an in-grid component**

The nav is no longer `position: fixed` with a border-bottom. It lives inside `cell-nav` in the viewport grid. It becomes a horizontal list of links with the Mondrian icon, sitting in a white grid cell. The thick black grid lines around it (from the parent grid gap) provide the visual frame — no border needed.

Key changes:
- Remove `position: fixed`, `border-bottom`, `height: var(--nav-h)` — the grid cell controls all of this
- The nav becomes flex-row content inside its grid cell
- On mobile, the nav cell spans the full width and the links collapse behind a toggle
- The Mondrian icon stays but is slightly larger (40px) since it's no longer crammed into a thin bar

**Step 2: Verify navigation works on desktop and mobile widths**

**Step 3: Commit**

```bash
git add src/components/Nav.astro
git commit -m "feat: nav lives inside viewport grid cell"
```

---

### Task 4: Redesign Footer to live inside the grid

**Files:**
- Modify: `src/components/Footer.astro`

**Step 1: Rewrite Footer as in-grid component**

The footer lives in `cell-footer`. Remove its own `background` and `border-top` — those come from the grid system. The footer cell's background is `var(--black)`, set by the composition CSS. Content is the same (brand, links, copyright) but styled to work within the grid cell.

**Step 2: Commit**

```bash
git add src/components/Footer.astro
git commit -m "feat: footer as grid cell"
```

---

### Task 5: Redesign the Home page composition

**Files:**
- Rewrite: `src/pages/index.astro`

**Step 1: Rewrite the home page**

The home page uses `composition="home"`. The hero is no longer a separate section — the lab name, subtitle, and affiliation live directly in the red accent cell (white text on red). The Mondrian grid IS the hero.

Structure:
- **Red accent cell (left):** "Messer Lab" title, subtitle, Cornell affiliation — white text, large serif
- **White content cell (center-right):** Research description, area cards, recent highlights, contact
- **Yellow accent cell (right edge):** "Join the Lab" CTA
- **Chromosome bar:** Full-width strip between content and footer
- **Footer:** Full-width dark cell

The content cell scrolls independently. The accent cells are fixed-height (viewport-proportional). On mobile, the composition stacks: red cell becomes a full-width header, content below, yellow cell becomes a banner.

Remove the old hero-grid (the Mondrian-behind-frosted-glass approach). The composition grid itself IS the Mondrian.

**Step 2: Verify the home page renders with the new composition**

**Step 3: Commit**

```bash
git add src/pages/index.astro
git commit -m "feat: home page as Mondrian composition"
```

---

### Task 6: Redesign PageHeader component as composition-aware

**Files:**
- Rewrite: `src/components/PageHeader.astro`

**Step 1: Rewrite PageHeader**

The page header is no longer a dark bar with a faint grid background. On interior pages, the page title lives in the accent cell (colored per-page semantic meaning). The subtitle appears in a smaller type below it. The accent cell's color is set by the composition CSS on the parent grid.

For interior pages, the header is just the content at the top of `cell-content` — a large serif title with a colored left-border (matching the accent cell color) instead of a full background block.

**Step 2: Commit**

```bash
git add src/components/PageHeader.astro
git commit -m "feat: composition-aware page headers"
```

---

### Task 7: Update all interior pages to use compositions

**Files:**
- Modify: `src/pages/people.astro` — `composition="people"`
- Modify: `src/pages/publications.astro` — `composition="publications"`
- Modify: `src/pages/slim/index.astro` — `composition="slim"`
- Modify: `src/pages/slim/workshops.astro` — `composition="slim"`
- Modify: `src/pages/slim/videos.astro` — `composition="slim"`
- Modify: `src/pages/slim/news.astro` — `composition="slim"`
- Modify: `src/pages/slim/branding.astro` — `composition="slim"`
- Modify: `src/pages/resources.astro` — `composition="tools"`
- Modify: `src/pages/teaching.astro` — `composition="community"`
- Modify: `src/pages/press.astro` — `composition="default"`
- Modify: `src/pages/jobs.astro` — `composition="community"`

**Step 1: Add composition prop to each page's Base tag**

Each page already passes `current` to Base. Add the `composition` prop. Example:
```astro
<Base title="People — Messer Lab" current="People" composition="people">
```

**Step 2: Remove `margin-top: var(--nav-h)` from all page styles**

Since the nav is now in the grid, pages no longer need top margin to clear a fixed nav.

**Step 3: Define all composition grid-templates in global.css**

Add CSS rules for each composition value:
- `[data-composition="people"]` — narrow red strip left, wide content right
- `[data-composition="publications"]` — thin red column left (becomes the year-marker gutter), content right
- `[data-composition="slim"]` — blue accent cell upper-right (SLiM brand color), content left
- `[data-composition="tools"]` — blue accent cell left (tools = blue)
- `[data-composition="community"]` — yellow accent cell left (community = yellow)

**Step 4: Build and verify all 12 pages render**

Run: `npx astro build`
Expected: 12 pages, no errors.

**Step 5: Commit**

```bash
git add -A && git commit -m "feat: all pages use composition system"
```

---

### Task 8: Responsive compositions (mobile grid reflow)

**Files:**
- Modify: `src/styles/global.css`

**Step 1: Add mobile composition overrides**

At `max-width: 900px`, all compositions collapse to a single-column layout:
```css
@media (max-width: 900px) {
  .viewport-grid {
    grid-template-columns: 1fr !important;
    grid-template-rows: auto auto 1fr auto auto !important;
    grid-template-areas:
      "accent1"
      "nav"
      "content"
      "chromo"
      "footer" !important;
  }
  .cell-accent-2, .cell-accent-3 { display: none; }
  .cell-accent-1 {
    height: auto;
    padding: 1.5rem 2rem 1rem;
  }
}
```

The accent cell becomes a full-width colored header strip. The grid lines (gaps) still provide the visual frame — even in single-column, you see the thick black lines between sections.

**Step 2: Test at 375px, 768px, 1024px, 1440px widths**

**Step 3: Commit**

```bash
git add src/styles/global.css
git commit -m "feat: responsive composition collapse"
```

---

### Task 9: Polish and intentional negative space

**Files:**
- Modify: `src/styles/global.css`
- Modify: `src/pages/index.astro`

**Step 1: Add breathing room**

Increase padding inside content cells. Add empty rows in the home page grid to create intentional white space between sections. Ensure the accent cells have generous padding.

Content inside `cell-content` gets `padding: 3rem clamp(2rem, 4vw, 4rem)`.

**Step 2: Fine-tune the grid-weight**

Test `--grid-weight` at 4px, 5px, and 6px to find the thickness that reads as "structural frame" rather than "border." Likely 5px on desktop, 4px on mobile.

**Step 3: Commit**

```bash
git add -A && git commit -m "feat: negative space and grid-weight polish"
```

---

### Task 10: Final build verification and cleanup

**Files:**
- Remove: Any dead CSS/components from the old design
- Verify: `npx astro build` produces 12 clean pages

**Step 1: Remove old PageHeader styles and unused CSS**

Clean up any remnants of the old design that are no longer used (old `.page-header-bg` styles, old `.hero-grid` if not repurposed, etc.)

**Step 2: Full build**

Run: `npx astro build`
Expected: 12 pages, 0 errors, clean output.

**Step 3: Visual review**

Run: `npm run dev` and check every page at desktop and mobile widths. Verify:
- Grid lines are visible and structural
- Accent cells have correct semantic colors
- Content is readable and well-spaced
- Chromosome bar animates subtly
- Navigation works on mobile
- View Transitions animate between pages (grid recomposition)

**Step 4: Commit**

```bash
git add -A && git commit -m "feat: the composition — complete redesign"
```
