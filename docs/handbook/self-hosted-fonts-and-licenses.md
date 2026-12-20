# Maintain self-hosted fonts and their licenses

The portfolio keeps its font files under `public/fonts` and references them from the application styles. Local assets make the typography part of the deployed build instead of relying on a visitor's installed fonts or an unrelated font service.

When replacing a file, update the corresponding font-face declaration and preserve the correct family and weight mapping. Check both body text and large headings. A missing weight can look acceptable in one screenshot while changing line wrapping across the page.

Keep the associated license files with redistributed fonts. The layout preloads a heading font, so check that path if an asset is renamed. Test a narrow viewport after typography changes because navigation, long project names and contact links can overflow before the main headings show an obvious problem.

## Implementation references

- [app/globals.css](../../app/globals.css)
- [app/layout.tsx](../../app/layout.tsx)
- [public/fonts/SPACE-GROTESK-LICENSE.txt](../../public/fonts/SPACE-GROTESK-LICENSE.txt)
