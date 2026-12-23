# Keep page metadata and public icons consistent

The root layout defines the default title, title template, description and Open Graph metadata. Individual routes can provide their own title information. Update these fields deliberately when changing the public introduction; visible page headings do not automatically establish consistent share metadata.

Check the home page and a nested route after editing the title template. Avoid appending the same name twice. The description uses shared profile content, so review that content when changing the site's positioning rather than leaving an older summary in previews.

Public icon assets belong to the same identity. Verify their paths and browser rendering after replacing them. Social previews may be cached by external services, which is separate from the current application's response. A successful deployment alone does not prove that every cached external preview has refreshed.

## Implementation references

- [app/layout.tsx](../../app/layout.tsx)
- [app/projects/page.tsx](../../app/projects/page.tsx)
- [app/icon.svg](../../app/icon.svg)
