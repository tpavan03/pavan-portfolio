# Keep the shared navigation palette in step with page chapters

The shared atmosphere component watches elements marked with `data-palette-zone` and selects the last one whose top has passed 32% of the viewport height. At the very bottom of the page it chooses the final zone. It then copies that palette and the zone's theme onto every element marked `data-follow-atmosphere`, which is how the floating navigation and command dialog change colour with the page.

The coastal day scene uses the same 32% threshold for its own phase. Change both together; otherwise the navigation can show one chapter's palette while the sky shows another. Nested product chapters inside the home scenes are intentional and also carry palette zones.

The component also rewrites the `theme-color` meta tag for named palettes such as cobalt, moss and lavender, and for dark themes. When adding a palette, add its CSS rules and decide whether it needs its own browser colour. Updates are batched with `requestAnimationFrame` and re-run on route change; keep the passive scroll listener and the cleanup when editing it.

## Implementation references

- [components/ScrollAtmosphere.tsx](../../components/ScrollAtmosphere.tsx)
- [components/DayWorld.tsx](../../components/DayWorld.tsx)
- [components/Navbar.tsx](../../components/Navbar.tsx)
- [app/globals.css](../../app/globals.css)
- [DESIGN.md](../../DESIGN.md)
