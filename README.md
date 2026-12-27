# Focal Drift Controls

**Small controls. Deep focus.** An independent optical interaction library, with real form values and authored close-up choreography. Each control is distributed as one native JavaScript module. No runtime dependencies, remote assets or external scripts.

[Live gallery](https://brajesh31-dev.github.io/focal-drift-controls/) · [Install](docs/INSTALL.md) · [Optical motion handbook](docs/MOTION.md) · [API](docs/API.md) · [Accessibility](docs/ACCESSIBILITY.md)

![Original optical puck artwork](assets/refraction-puck.webp)

## Controls

The complete gallery contains 36 original controls and 39 original WebP artwork parts.

| Specimen | Actual behavior | Individual package |
|---|---|---|
| Refraction Switch | Native on/off, in-control camera focus and physical thumb moves both ways. | `@brajesh31-dev/focal-refraction-switch` |
| Focus Check | Real native checked state, drawn etched mark and reversible glass focus. | `@brajesh31-dev/focal-focus-check` |
| Diopter Range | Real native 0–100, moving glass lens and accurate index. | `@brajesh31-dev/focal-diopter-range` |
| Safe Remove | Local sample removal through deliberate hold or explicit two-step confirmation and Undo. | `@brajesh31-dev/focal-safe-remove` |
| Ticket Select | A bounded ticket quantity and cost with explicit local selection and reversible confirmation; no payment. | `@brajesh31-dev/focal-ticket-select` |
| Lens Progress | Externally set real native progress with an illuminated glass guide and explicit demo controls. | `@brajesh31-dev/focal-lens-progress` |
| Reveal Field | Real native masked field with optional visibility; the optical shutter opens and retracts without changing the value. | `@brajesh31-dev/focal-reveal-field` |
| Focus State | Seven caller-supplied local statuses with independent depth, optical ring and color states; no agent execution. | `@brajesh31-dev/focal-focus-state` |
| Message Reveal | Reveal and hide caller-provided local text through a real prism projection, with actual reversible disclosure. | `@brajesh31-dev/focal-message-reveal` |
| Hold Pulse | Manual hold/release or explicit start/end, real monotonic elapsed time; no microphone or recording. | `@brajesh31-dev/focal-hold-pulse` |
| Signal Send | Actual local draft submission, capped local message history and exact Undo; no external send. | `@brajesh31-dev/focal-signal-send` |
| Focus Ring | Real bounded 270° rotary dial, drag angle and native keyboard range, focus state in actual form data. | `@brajesh31-dev/focal-focus-ring` |
| Segment Prism | Three native radio choices under a translating original glass optical selector. | `@brajesh31-dev/focal-segment-prism` |
| Dual Focus Range | Two constrained native range inputs plus direct marker dragging and real five-unit minimum gap. | `@brajesh31-dev/focal-dual-focus-range` |
| Counter Stepper | Bounded native quantity 1–60 in a real mechanical optical drum window. | `@brajesh31-dev/focal-counter-stepper` |
| Star Lens Rating | Five native rating choices with cumulative cut-glass star illumination and actual Clear. | `@brajesh31-dev/focal-star-rating` |
| Optical Select | Three genuine local coating choices with an accessible listbox and reversible hinged glass flap. | `@brajesh31-dev/focal-optical-select` |
| Lens Search | Actual local substring filtering of caller-provided records, safe highlights, matching counts and clear. | `@brajesh31-dev/focal-lens-search` |
| Lid Accordion | Genuine exclusive material disclosure with independent original lid and base artwork. | `@brajesh31-dev/focal-lid-accordion` |
| Carrier Tabs | Native keyboard-accessible three-tab content selector with a moving optical carrier light. | `@brajesh31-dev/focal-carrier-tabs` |
| Date Index | Actual bounded civil date selection, native date field, leap-day safe previous and next day. | `@brajesh31-dev/focal-date-index` |
| Hourglass Timer | Actual monotonic countdown with configurable duration, pause, reset and completion. | `@brajesh31-dev/focal-hourglass-timer` |
| Copy Press | Explicit actual clipboard copy with truthful success stamp or manual text-selection fallback. | `@brajesh31-dev/focal-copy-press` |
| File Intake | Native local file input or drop, capped metadata validation, remove and clear; no file upload. | `@brajesh31-dev/focal-file-intake` |
| Slide Sort | Actual stable local sorting of four optical specimens, preserving tied record order. | `@brajesh31-dev/focal-slide-sort` |
| Capacity Rack | Six native checkbox choices occupy four actual optical rack slots; capacity respected. | `@brajesh31-dev/focal-capacity-rack` |
| Density Gauge | Three native density options alter real CSS row heights; independent physical caliper jaw moves. | `@brajesh31-dev/focal-density-gauge` |
| Color Filter | Actual HSL controls calculate RGB hex and contrast against white, recoloring a glass filter and real swatch. | `@brajesh31-dev/focal-color-filter` |
| Row Indicator | Real local row selection, native mixed-state select-all, independently lit optical cells. | `@brajesh31-dev/focal-row-indicator` |
| Proof Compare | Actual original photographic proof and filtered exposure image with draggable split and reversible swap. | `@brajesh31-dev/focal-proof-compare` |
| Email Validator | Native local address format validation, honest validity result without sending or verifying an account. | `@brajesh31-dev/focal-email-validator` |
| Query Prism | Local URLSearchParams percent encoding, actual query value and reset; no navigation. | `@brajesh31-dev/focal-query-prism` |
| Command Board | Three actual local text transforms with bounded history and Undo, no system command access. | `@brajesh31-dev/focal-command-board` |
| Local Chord | Explicitly focused local shortcut recording, escape/cancel and clear; no global key capture or commands. | `@brajesh31-dev/focal-local-chord` |
| Data Export | Actual explicit local JSON/CSV file download with exact serialization and safe text-cell escaping. | `@brajesh31-dev/focal-data-export` |
| Final Proof | Validated real local proof draft, review snapshot, explicit confirmation and exact reversible Undo. | `@brajesh31-dev/focal-final-proof` |

## Use as one module

```html
<script type="module" src="./focal-refraction-switch.js"></script>
<form><focal-refraction-switch name="optical-preference"></focal-refraction-switch></form>
```

Every component encapsulates its visual design in a shadow root, with true browser control semantics and actual form data. The visible optical effect is driven by the real interaction. Rest state remains compact and legible. All imagery is embedded into the single-file component and separately available as WebP for the gallery. Optional local contact noises are off by default.

## Development

```sh
npm install --ignore-scripts
npx playwright install --with-deps --only-shell chromium
npm run check
npm test
npm run pack:local
npm run verify:install
```

The browser matrix exercises 930, 390 and 320 px with normal and reduced motion. Actual controls are tested for forward and reverse behavior, keyboard/pointer input, real native form state, and page layout. Archives are installed offline and source bytes checked. Public GitHub Pages uses Actions. Versioned release assets and GitHub Packages are published only after the complete verification workflow succeeds. No npmjs.com staging or publication.

See [architecture](docs/ARCHITECTURE.md), [motion](docs/MOTION.md), [accessibility](docs/ACCESSIBILITY.md), [security](SECURITY.md), [contributing](CONTRIBUTING.md) and [notice](NOTICE.md).

MIT · Brajesh Kumar.
