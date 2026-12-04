# @qontinui/design-tokens

Shared design tokens for Qontinui applications. Provides a consistent color palette, motion timings and typography scale across qontinui-web, qontinui-runner and qontinui-studio.

## Installation

### Production (from npm)

```bash
npm install @qontinui/design-tokens
```

### Local Development

```bash
# From the design-tokens directory
cd qontinui-design-tokens
npm install
npm run build

# Link to consuming projects
npm link

# From qontinui-web/frontend
cd ../qontinui-web/frontend
npm link @qontinui/design-tokens

# From qontinui-runner
cd ../qontinui-runner
npm link @qontinui/design-tokens
```

## Usage

### CSS Custom Properties

Import the CSS file to get all tokens as CSS custom properties:

```css
/* In your CSS file */
@import "@qontinui/design-tokens/css";

/* Then use the variables */
.my-element {
  background: var(--qontinui-surface-raised);
  color: var(--qontinui-text-primary);
  border-color: var(--qontinui-border-default);
}
```

### Tailwind CSS v3 (qontinui-runner)

```js
// tailwind.config.js
import { tailwindColors } from "@qontinui/design-tokens/tailwind";

export default {
  theme: {
    extend: {
      colors: {
        ...tailwindColors,
      },
    },
  },
};
```

Then in your CSS, import the tokens:

```css
@import "@qontinui/design-tokens/css";

@tailwind base;
@tailwind components;
@tailwind utilities;
```

Or take the whole preset, which adds the `glow-*` box shadows and the
`pulse-glow` animation on top of the same colors:

```js
import { qontinuiPreset } from "@qontinui/design-tokens/tailwind-preset";

export default { presets: [qontinuiPreset] };
```

If you use the exported class-name constants (`attentionClassNames` and
friends), also scan this package — see
[Scanning this package](#scanning-this-package).

### Tailwind CSS v4 (qontinui-web)

A CSS custom property alone mints **no utility** in v4 — every token has to be
mapped under `@theme` first. That mapping ships generated, so importing it is
the whole setup:

```css
/* globals.css */
@import "tailwindcss";
@import "@qontinui/design-tokens/theme";
```

That single import pulls in `tokens.css` itself and maps everything the v3
preset mints, so the class names mean the same thing under both engines —
`bg-brand-primary`, `text-text-muted`, `border-border-ds-subtle`,
`bg-attention-bg`, `shadow-glow-primary`, `animate-pulse-glow`, and `dark:`.
The layer is generated at build time from the v3 preset object itself, and
`test/tailwind-parity.test.js` compiles both engines and compares what they
emit, so the two paths cannot drift apart.

The import also sets **class-based dark mode**, which is the preset's
`darkMode: ["class"]` in v4 form:

```css
@custom-variant dark (&:is(.dark *));
```

v4 otherwise resolves `dark:` from `prefers-color-scheme`, while `tokens.css`
re-themes on the `.dark` class — so without this, toggling the class moves the
tokens and leaves every `dark:` utility behind. Declare your own
`@custom-variant dark` after the import if you want a different strategy.

Writing the `@theme` block by hand instead is supported but discouraged: it is
50-odd mechanical lines, and mapping only some of them is invisible until a
utility silently renders nothing — or, worse, renders the wrong thing. With
only the colors mapped, `shadow-glow-primary` is still a real class in v4, but
it only sets `--tw-shadow-color` — tinting a shadow that is not there — so it
paints nothing, where v3 paints the glow. If you do write it by hand, `inline`
matters — it keeps
each utility pointing at `var(--qontinui-*)`, so `.dark` still re-themes at
runtime:

```css
@import "tailwindcss";
@import "@qontinui/design-tokens/css";

@theme inline {
  --color-brand-primary: var(--qontinui-brand-primary);
  /* ... and every other token you intend to use */

  /* colors are not the whole preset — these have no `--color-*` spelling */
  --shadow-glow-primary: 0 0 12px var(--qontinui-glow-primary);
  --animate-pulse-glow: pulse-glow 2s ease-in-out infinite;
  @keyframes pulse-glow {
    0%, 100% { box-shadow: 0 0 12px var(--qontinui-glow-primary); }
    50% { box-shadow: 0 0 20px var(--qontinui-glow-primary); }
  }
}
```

### Scanning this package

Tailwind emits a utility only when it finds that class name in a file it
scans, and `node_modules` is not scanned by default. So if you use the exported
class-name constants — `attentionClassNames[level]` and friends — the class
string lives in **this package**, not in your source, and without this step the
badge renders unstyled while every other token keeps working:

```css
/* Tailwind v4 — in the same CSS file */
@source "../node_modules/@qontinui/design-tokens/dist";
```

```js
// Tailwind v3 — tailwind.config.js
export default {
  content: [
    "./src/**/*.{ts,tsx}",
    "./node_modules/@qontinui/design-tokens/dist/**/*.js",
  ],
};
```

This is not needed if you only write the utilities out literally in your own
JSX, which Tailwind already scans.

### TypeScript/JavaScript

```ts
import { colors, brand, surface, border, text } from "@qontinui/design-tokens";

// Access individual tokens
console.log(brand.primary); // "#4A90D9"
console.log(surface.canvas); // "#111115"
```

## Color Palette

### Brand Colors

| Token             | Value     | Usage                                |
| ----------------- | --------- | ------------------------------------ |
| `brand-primary`   | `#4A90D9` | Primary actions, links, focus states |
| `brand-secondary` | `#8B6BB5` | Secondary actions, build mode        |
| `brand-success`   | `#4DB89D` | Success states, positive actions     |

### Surface Colors

| Token            | Value     | Usage                            |
| ---------------- | --------- | -------------------------------- |
| `surface-canvas` | `#111115` | Main background                  |
| `surface-raised` | `#1E1E22` | Cards, panels, elevated surfaces |
| `surface-hover`  | `#252529` | Hover state                      |
| `surface-active` | `#2C2C32` | Active/pressed state             |

### Border Colors

| Token                | Value     | Usage             |
| -------------------- | --------- | ----------------- |
| `border-subtle`      | `#2A2A30` | Subtle separation |
| `border-default`     | `#3A3A42` | Standard borders  |
| `border-strong`      | `#4A4A54` | Emphasis, focus   |
| `border-interactive` | `#5A5A66` | Hover states      |

### Text Colors

| Token            | Value     | Usage                       |
| ---------------- | --------- | --------------------------- |
| `text-primary`   | `#FFFFFF` | Headings, important content |
| `text-secondary` | `#B4B4B4` | Body content                |
| `text-muted`     | `#8A8A8A` | Labels, hints, disabled     |

### Semantic Colors

| Token     | Value     | Usage          |
| --------- | --------- | -------------- |
| `success` | `#4DB89D` | Success states |
| `warning` | `#E5A853` | Warning states |
| `error`   | `#E5534B` | Error states   |
| `info`    | `#4A90D9` | Info states    |

### Attention Colors

**The rule: colour encodes WHO MUST ACT, not how alarming the word sounds.**

Semantic colors above answer _"what kind of thing is this?"_. The attention
layer answers a different and, on an operator console, more important question:
_"does someone have to do something about this row, right now?"_

Getting this backwards is the bug the layer exists to prevent. A red badge on
"CI hasn't finished yet" trains the eye to ignore red — and then a genuinely
failed check, the one state that needs a human push, sits in calm amber right
next to it. So red is reserved for `attention`, amber for `waiting`, and every
other in-flight state gets a hue that carries no urgency at all.

| Level       | Means                                                | Hue    |
| ----------- | ---------------------------------------------------- | ------ |
| `attention` | Someone must act now                                 | red    |
| `waiting`   | Waiting on something else; it will clear itself       | amber  |
| `running`   | Work in flight, nobody is blocked                    | yellow |
| `testing`   | In motion — rebasing, re-running, verifying          | purple |
| `landing`   | In motion, on its way to done                        | blue   |
| `done`      | Finished                                             | green  |
| `inert`     | Nothing is happening and nothing is wrong            | muted  |

Each level is a `-bg` / `-fg` / `-border` triple, so one level dresses a whole
badge, chip or row. `attention` and `waiting` add an `-accent` for the
left-edge row rule (the only two levels that earn one — the accent _is_ the
"you must act" / "you are waiting" signal). `done` adds a quieter
`-subtle-*` triple for "ready, not yet finished".

| Token                    | Value                                 | Tailwind equivalent |
| ------------------------ | ------------------------------------- | ------------------- |
| `attention-bg`           | `oklch(63.7% 0.237 25.331 / 0.15)`    | `bg-red-500/15`     |
| `attention-fg`           | `oklch(88.5% 0.062 18.334)`           | `text-red-200`      |
| `attention-border`       | `oklch(63.7% 0.237 25.331 / 0.35)`    | `border-red-500/35` |
| `attention-accent`       | `oklch(63.7% 0.237 25.331 / 0.8)`     | `border-l-red-500/80` |
| `waiting-bg`             | `oklch(76.9% 0.188 70.08 / 0.15)`     | `bg-amber-500/15`   |
| `waiting-fg`             | `oklch(92.4% 0.12 95.746)`            | `text-amber-200`    |
| `waiting-border`         | `oklch(76.9% 0.188 70.08 / 0.3)`      | `border-amber-500/30` |
| `waiting-accent`         | `oklch(76.9% 0.188 70.08 / 0.8)`      | `border-l-amber-500/80` |
| `running-bg`             | `oklch(79.5% 0.184 86.047 / 0.15)`    | `bg-yellow-500/15`  |
| `running-fg`             | `oklch(94.5% 0.129 101.54)`           | `text-yellow-200`   |
| `running-border`         | `oklch(79.5% 0.184 86.047 / 0.3)`     | `border-yellow-500/30` |
| `testing-bg`             | `oklch(62.7% 0.265 303.9 / 0.15)`     | `bg-purple-500/15`  |
| `testing-fg`             | `oklch(90.2% 0.063 306.703)`          | `text-purple-200`   |
| `testing-border`         | `oklch(62.7% 0.265 303.9 / 0.3)`      | `border-purple-500/30` |
| `landing-bg`             | `oklch(62.3% 0.214 259.815 / 0.15)`   | `bg-blue-500/15`    |
| `landing-fg`             | `oklch(88.2% 0.059 254.128)`          | `text-blue-200`     |
| `landing-border`         | `oklch(62.3% 0.214 259.815 / 0.3)`    | `border-blue-500/30` |
| `done-bg`                | `oklch(72.3% 0.219 149.579 / 0.15)`   | `bg-green-500/15`   |
| `done-fg`                | `oklch(92.5% 0.084 155.995)`          | `text-green-200`    |
| `done-border`            | `oklch(72.3% 0.219 149.579 / 0.3)`    | `border-green-500/30` |
| `done-subtle-bg`         | `oklch(72.3% 0.219 149.579 / 0.05)`   | `bg-green-500/5`    |
| `done-subtle-fg`         | `oklch(87.1% 0.15 154.449)`           | `text-green-300`    |
| `done-subtle-border`     | `oklch(72.3% 0.219 149.579 / 0.25)`   | `border-green-500/25` |
| `inert-bg`               | `#2C2C32`                             | `bg-muted`          |
| `inert-fg`               | `#8A8A8A`                             | `text-muted-foreground` |
| `inert-border`           | `#2A2A30`                             | `border-border`     |

**Why oklch and not hex.** These values are carried over verbatim from the
Tailwind v4 palette the surfaces already render, so adopting the tokens is a
_provable visual no-op_. Tailwind v4 compiles `bg-red-500/15` to
`color-mix(in oklab, var(--color-red-500) 15%, transparent)`; because
`transparent` contributes nothing under premultiplied interpolation, that is
exactly `--color-red-500` at alpha `0.15`. Several of these colors are outside
the sRGB gamut, so a hex would not round-trip and the swap would no longer be a
no-op. The `inert` values are hex because they are the existing Qontinui
`surface-active` / `text-muted` / `border-subtle` values, which is what
`bg-muted` / `text-muted-foreground` / `border-border` already resolve to —
`colors.ts` references those constants rather than restating them, and the token
test asserts that `tokens.css` (which cannot import) still agrees.

Usage — CSS, Tailwind v3 (via the preset or `tailwindColors`), and TypeScript:

```css
.row-badge {
  background: var(--qontinui-waiting-bg);
  color: var(--qontinui-waiting-fg);
  border-color: var(--qontinui-waiting-border);
}
```

```jsx
<span className="bg-attention-bg text-attention-fg border-attention-border" />
<div className="border-l-2 border-l-attention-accent" />
```

Better, when the level is a variable — `attentionClassNames` is the composed
triple per level, so a consuming surface never restates the mapping (restating
it is how a surface ends up with red on a state nobody has to act on):

```tsx
import {
  attentionClassNames,
  attentionAccentClassNames,
  attentionLevels,
  type AttentionLevel,
} from "@qontinui/design-tokens";

<span className={`rounded-md border px-2 ${attentionClassNames[level]}`} />;
<div className={`border-l-2 ${attentionAccentClassNames.attention}`} />;

// `attentionLevels` is the render order for a legend or filter row:
attentionLevels.map((level: AttentionLevel) => /* ... */);
```

Raw values, for canvas/chart code that cannot use a class:

```ts
import { attentionPalette } from "@qontinui/design-tokens";

attentionPalette.attention.bg; // "oklch(63.7% 0.237 25.331 / 0.15)"
```

Under Tailwind v4 these utilities exist only once the token layer is mapped
under `@theme` — `@import "@qontinui/design-tokens/theme"` does that; see the
Tailwind CSS v4 section above.

## Motion

Durations, easings and the reduced-motion contract, for CSS transitions and for
frame-driven animation (the studio's scenes) alike.

| Token      | ms  | CSS property                     |
| ---------- | --- | -------------------------------- |
| instant    | 0   | `--qontinui-duration-instant`    |
| fast       | 150 | `--qontinui-duration-fast`       |
| base       | 300 | `--qontinui-duration-base`       |
| slow       | 600 | `--qontinui-duration-slow`       |
| deliberate | 900 | `--qontinui-duration-deliberate` |

Easings are `cubic-bezier` control points (`easings.standard` is
`[0.2, 0, 0, 1]`), with the CSS strings in `cssEasings` and as
`--qontinui-ease-{linear,standard,enter,exit}`. `standard`, `enter` and `exit`
are the Material 3 standard, emphasized-decelerate and emphasized-accelerate
curves. Frame-driven code solves the curve from the control points itself, so a
scene and a CSS transition follow the same curve.

```css
.panel {
  transition: opacity var(--qontinui-duration-base) var(--qontinui-ease-enter);
}
```

**Reduced motion.** Under `prefers-reduced-motion: reduce`, `tokens.css` sets
every duration to `0.01ms`, so transitions built on the tokens become
effectively instant without extra CSS (not `0ms`, which would stop
`transitionend` from ever firing; `reducedMotion.cssDuration`). The
`reducedMotion` export states the rest of the contract, which CSS cannot
enforce: an animated embed **never autoplays**, shows its **poster frame** (one
still frame the embed chooses) and a **play control**, and plays only when the
viewer asks.

```tsx
import { reducedMotion } from "@qontinui/design-tokens";

const reduce = window.matchMedia(reducedMotion.mediaQuery).matches;
<Player autoPlay={!reduce && wantsAutoplay} /* poster + controls when reduce */ />;
```

## Typography

| Export               | Values                                                        |
| -------------------- | ------------------------------------------------------------- |
| `fontFamilies`       | `sans` (Inter, then system UI), `mono`                        |
| `typeScale`          | caption 22, label 24, body 28, title 44, counter 56, display 64 |
| `fontWeights`        | regular 400, semibold 600, bold 700                           |
| `lineHeights`        | none 1, tight 1.1, snug 1.15, normal 1.25, relaxed 1.3, loose 1.35 |
| `letterSpacings`     | normal 0em, wide 0.04em, wider 0.08em, widest 0.12em          |

The type scale is in **reference pixels at a 1080-pixel short edge**
(`typeScaleReference`). Multiply by a unit for the surface: a scene uses
`shortEdge / typeScaleReference`. In CSS every `--qontinui-font-size-*` is
`calc(<n> * var(--qontinui-type-unit))`, and the unit defaults to `1px`, so
setting it rescales the whole ramp at once:

```css
.hero { --qontinui-type-unit: 0.5px; font-size: var(--qontinui-font-size-title); }
```

Nothing here loads a font: a consumer that wants Inter serves it itself. A
consumer that bundles its own copy under its own `@font-face` name (the studio
registers `"Studio Inter"` so text rasterises the same on every machine) keeps
that name in its own font stack.

Motion and typography are not mapped into the Tailwind preset yet. Use the
custom properties, for example `duration-[var(--qontinui-duration-base)]`.

## Development Workflow

### Making Changes to Tokens

1. Edit the source files in `src/`
2. Build: `npm run build`
3. Check: `npm run typecheck && npm run lint && npm test`
4. Test locally with linked projects
5. Publish: tag a commit on `main` (see [Publishing a New Version](#publishing-a-new-version))

Every token is stated in several places at once — a TypeScript constant in
`colors.ts`, a custom property in each of the two blocks in `tokens.css`, a
`var()` reference in `tailwind.ts`, and a generated entry in the v4 theme layer.
Nothing in the type system relates them, and a token defined in only some of
those places fails silently: the utility just renders nothing, often in one
theme on one page. `test/tokens.test.js` asserts the whole set agrees, and runs
against `dist/` so what it checks is what consumers install. Adding a token
means adding it everywhere; the test will name whatever you missed.

`test/tailwind-parity.test.js` then asks the question the file-level checks
cannot: it compiles a fixture with **both real engines** — v3 through the
preset, v4 through the generated theme layer — and compares what each one
emits. A class that exists in both but means something different in each passes
every text-level assertion there is, which is how `shadow-glow-primary` came to
paint a glow under v3 and nothing at all under v4.

Comparing the two takes some care, because a class name can be claimed twice.
`glow` is in the preset's `colors` *and* its `boxShadow`, so both engines emit
`shadow-glow-primary` through their own chain of private `--tw-*` variables,
and in v3 the colour-derived declaration comes last and wins. Reading any single
declaration therefore reports a value the cascade may discard; the test resolves
each chain and compares the result.

Anything the preset adds — at any level, not just under `theme.extend` — needs a
v4 `@theme` namespace to match. `tsup.config.ts` fails the build on a key it
does not know how to translate, and on one it expected and did not find, rather
than generating a layer that is quietly short.

### Publishing a New Version

Publishing is tag-driven, through `.github/workflows/publish.yml` (npm trusted
publishing over GitHub OIDC, with provenance; no stored token):

```bash
# 1. Bump the version, commit it, and land it on main through a PR
npm version patch --no-git-tag-version  # or minor, major

# 2. After it lands, read the landed version and tag origin/main with it
git fetch origin && git show origin/main:package.json | grep '"version"'
git tag design-tokens-v<version> origin/main && git push origin design-tokens-v<version>
```

The workflow refuses a tag whose version differs from `package.json`, a tag on
a commit that is not on `main`, and a prerelease version. It reads the
published version back from npm before it succeeds.

npm moves the `latest` dist-tag to whatever this workflow publishes, so
publishing a lower non-prerelease version (a backport to an older line) would
move `latest` backwards; backports are out of scope for this workflow.

The first publish through this workflow needs the npm trusted-publisher policy
for this repository and workflow configured on npmjs.com (package settings,
Trusted Publisher: GitHub Actions, `qontinui` / `qontinui-design-tokens`,
workflow `publish.yml`, no environment). Without it the publish step fails and
nothing is published. The licence is settled: MIT from 1.3.0
(`decision_record/design-tokens-is-mit-licensed`).

### Updating Consuming Projects

After publishing a new version:

```bash
# In qontinui-web/frontend
npm update @qontinui/design-tokens

# In qontinui-runner
npm update @qontinui/design-tokens
```

## File Structure

```
qontinui-design-tokens/
├── src/
│   ├── colors.ts         # Color primitives as TypeScript constants
│   ├── motion.ts         # Durations, easings, the reduced-motion contract
│   ├── typography.ts     # Font families, type scale, weights, line heights
│   ├── tokens.css        # CSS custom properties
│   ├── tailwind.ts       # Tailwind color configuration + attention classes
│   ├── tailwind-preset.ts # Full Tailwind preset
│   └── index.ts          # Main exports
├── test/
│   ├── tokens.test.js    # Asserts every statement of a token agrees
│   ├── motion-typography.test.js # Same, for motion and typography
│   └── tailwind-parity.test.js # Compiles v3 + v4, asserts they emit the same
├── dist/                  # Built output (published to npm)
│   └── theme.css         # Tailwind v4 @theme layer, GENERATED by tsup
├── package.json
└── README.md
```

## Exports

| Export                                    | Description                  |
| ----------------------------------------- | ---------------------------- |
| `@qontinui/design-tokens`                 | Main entry - color, motion and typography constants |
| `@qontinui/design-tokens/css`             | CSS custom properties        |
| `@qontinui/design-tokens/theme`           | Tailwind v4 `@theme` layer + class-based `dark:` (includes the CSS above) |
| `@qontinui/design-tokens/tailwind`        | Tailwind color config        |
| `@qontinui/design-tokens/tailwind-preset` | Full Tailwind preset         |

## License

Licensed under the MIT License from version 1.3.0 on. See [LICENSE](LICENSE). Contributions are made under a DCO sign-off; see [CONTRIBUTING.md](CONTRIBUTING.md).
