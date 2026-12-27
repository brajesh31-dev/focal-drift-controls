# Optical motion handbook

The interface is inspired by precision optical bench equipment: matte graphite, finely ground cyan glass, calibrated amber indices and a bright physical laboratory backdrop. Each control is itself the interaction object. A local bounded stage prevents close-up motion from shifting or occluding nearby UI.

## 01 Refraction Switch
The moving lens puck is the thumb; the actual native switch is the input. A pointer press pre-focuses the viewport, then the state transition pushes the camera in while the critically damped position spring moves the glass thumb toward its true endpoint. The local reticle and reflection move with position. Focus recedes after contact; reversing in flight preserves the current spring velocity. Reduced motion snaps to the actual endpoint with no focus movement.

## 02 Focus Check
An independent squared optical gate has a transparent etched check path. The native checkbox owns checked/required/disabled state; the visible path draws in or retracts across the actual lens plane. Pre-focus, forward depth and reverse settle follow the true state, not an unrelated animation. The gate has a different zoom cadence from the switch.

## 03 Diopter Range
One real native range routes keyboard and pointer changes. The lens index and rail fill use a continuous normalized position that travels to the exact value; local lens magnification and live enlarged number are tied to active movement, not the entire page. Return to either endpoint reverses the same rail path and refocuses. Reduced motion follows the current numeric value immediately.

## Quality gates
- No art outside the stage during motion. No layout shift caused by focus zoom.
- Actual browser state and form submission must agree; keyboard paths get the same semantics.
- Motion resets and rapid reversals must not strand the lens. Every control preserves safe interruption state.
- Original assets only, with local nonmusical contact noise optional and off initially.
