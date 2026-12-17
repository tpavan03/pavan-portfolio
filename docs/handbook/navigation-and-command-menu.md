# Check navigation and the keyboard command menu

The navigation includes a command dialog with searchable destinations. Test opening it, entering a query, moving to a result with the keyboard and closing it with Escape. A visually open dialog is not sufficient if focus remains behind it.

On a phone, check the responsive navigation separately. Follow a section link and confirm that the menu closes without obscuring the destination. Shared navigation also follows the current chapter's atmosphere, so a palette change must preserve readable labels and focus indicators.

When adding destinations, update the command results and the visible navigation together. Keep links to real sections or page routes, and verify a direct page load as well as in-page scrolling. Do not use a decorative icon as the only accessible name for an important action.

## Implementation references

- [components/Navbar.tsx](../../components/Navbar.tsx)
- [tests/portfolio.spec.ts](../../tests/portfolio.spec.ts)
