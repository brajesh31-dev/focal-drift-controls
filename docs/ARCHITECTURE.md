# Architecture

Each self-contained JS file defines one native custom element. HTML, styles, artwork and animations are encapsulated in its shadow root. Native input state is authoritative; form-associated components use ElementInternals for submission, validity, disabled state and reset. Local spring or time-based optical movement follows the input, without global styling, external assets, or dependency imports. The gallery catalog loads only matching rendered controls, and the full demo exposes actual FormData.

```mermaid
flowchart LR
  I[Native input or public property] --> V[Validated state]
  V --> F[ElementInternals / form]
  V --> M[Local bounded optical motion]
  M --> P[Independent physical control surface]
  V --> E[Input / change events]
```
