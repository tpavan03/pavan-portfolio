# Run browser checks against the intended deployment

The Playwright configuration targets a running service and allows the base URL to be overridden. Start the intended local deployment before testing, or set `TEST_BASE_URL` explicitly when checking another environment. Otherwise a passing test can belong to an older server that happens to occupy the default port.

The suite covers coastal scrolling, reduced motion, mobile navigation, portrait interaction, screenshot selection, project filters, command-menu behavior, contact actions and route availability. Run the relevant checks after a focused change, then broaden only when shared behavior was affected.

Keep synthetic data in screenshots and report the deployment that was actually tested. Browser success verifies observable interaction; it does not prove every project claim, benchmark or external destination. Review visual output as well as assertions when changing typography, chapter depth or responsive spacing.

## Implementation references

- [playwright.config.ts](../../playwright.config.ts)
- [tests/portfolio.spec.ts](../../tests/portfolio.spec.ts)
- [package.json](../../package.json)
