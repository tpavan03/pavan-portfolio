# Preserve reduced-motion reading behavior

The scenery and interactive portrait respond to the browser's reduced-motion preference. Check that setting before assuming a static view is a rendering failure. Content must remain readable when ambient motion and pointer tilt are reduced.

Test a preference change while the page is already open, not only a fresh load. The components listen for preference changes, so cleanup and state updates matter when modifying the effects. Avoid leaving old event listeners active after navigation or remounting.

Keyboard actions should remain available even when decorative motion stops. A portrait can still expose its reverse content without requiring a mouse-driven tilt. Similarly, project and contact content must not depend on an animated reveal to become focusable. Use the existing browser checks to confirm the static reading path alongside the full coastal sequence.

## Implementation references

- [components/DayWorld.tsx](../../components/DayWorld.tsx)
- [components/HomeScenes.tsx](../../components/HomeScenes.tsx)
- [tests/portfolio.spec.ts](../../tests/portfolio.spec.ts)
