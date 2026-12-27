# Component API

All controls are ES modules with no runtime imports. The named class and custom element are independently usable.

| Element | Properties | Events |
|---|---|---|
| `focal-refraction-switch` | `value` boolean, `visualPosition`, `opticalDepth`, `soundEnabled` | input, change |
| `focal-focus-check` | `value` boolean, `visualPhase`, `opticalDepth`, `soundEnabled` | input, change |
| `focal-diopter-range` | `value` 0–100, `visualPosition`, `opticalDepth`, `soundEnabled` | input, change |
| `focal-safe-remove` | `value` boolean, `progress`, soundEnabled | change |
| `focal-ticket-select` | `value` quantity/total or null, `quantity` 1–8, soundEnabled | input, change |
| `focal-lens-progress` | `value` 0–100, `visualProgress`, `opticalDepth`, soundEnabled | input, change |
| `focal-reveal-field` | `value` text, `visible`, `visualPhase`, soundEnabled | input, change |
| `focal-focus-state` | `value` ready/listening/thinking/working/asking/done/stuck, soundEnabled | change |
| `focal-message-reveal` | `value` boolean, `message`, `visualPhase`, soundEnabled | change |
| `focal-hold-pulse` | `value` {active,elapsedMs}, soundEnabled | change |
| `focal-signal-send` | `value` message array, `draft`, soundEnabled | change, signal |
| `focal-focus-ring` | `value` 0–100, `visualAngle`, `opticalDepth`, soundEnabled | input, change |
| `focal-segment-prism` | `value` near/mid/far, `visualPosition`, soundEnabled | change |
| `focal-dual-focus-range` | `value` [minimum,maximum], soundEnabled | input, change |
| `focal-counter-stepper` | `value` 1–60, soundEnabled | change |
| `focal-star-rating` | `value` 0–5, soundEnabled | change |
| `focal-optical-select` | `value` clear/amber/smoke, `open`, soundEnabled | change |
| `focal-lens-search` | `value` query, `items`, `matches`, soundEnabled | input |
| `focal-lid-accordion` | `value` glass/frame/coating or empty, soundEnabled | change |
| `focal-carrier-tabs` | `value` lens/mount/proof, soundEnabled | change |
| `focal-date-index` | `value` ISO civil date, soundEnabled | change |
| `focal-hourglass-timer` | `value` {seconds,running,complete}, `duration`, soundEnabled | change |
| `focal-copy-press` | `value` copied text, `text`, soundEnabled | change |
| `focal-file-intake` | `value` local metadata array, soundEnabled | change |
| `focal-slide-sort` | `value` ordered IDs, `mode` original/low/high, soundEnabled | change |
| `focal-capacity-rack` | `value` selected ID array max four, soundEnabled | change |
| `focal-density-gauge` | `value` compact/comfortable/spacious, `rowHeight`, soundEnabled | change |
| `focal-color-filter` | `value` {h,s,l,hex,contrast}, `rgb`, `hex`, `contrast`, soundEnabled | input, change |
| `focal-row-indicator` | `value` selected ID array, soundEnabled | change |
| `focal-proof-compare` | `value` {position,swapped}, soundEnabled | input, change |
| `focal-email-validator` | `value` email, `valid`, soundEnabled | input, change |
| `focal-query-prism` | `value` encoded query, `parameters` {term,mode,saved}, soundEnabled | input, change |
| `focal-command-board` | `value` transformed text, soundEnabled | change |
| `focal-local-chord` | `value` captured chord, `recording`, soundEnabled | change |
| `focal-data-export` | `value` downloaded filename, `records`, `format`, `content`, soundEnabled | change |
| `focal-final-proof` | `value` confirmed proof or null, `reviewed`, soundEnabled | change |

Each uses a named form value and responds to form reset. Set soundEnabled only after clear user intention. A component emits no external network calls.
