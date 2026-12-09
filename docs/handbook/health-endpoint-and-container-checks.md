# Use the health endpoint for basic availability checks

`GET /api/health` returns a small JSON response identifying the portfolio service. The Docker health check uses that route to determine whether the running server can respond. It is useful for basic availability, not a complete test of project links, screenshots, contact delivery or every page.

When diagnosing a container, compare its health status with logs and an actual route response. A healthy process can still serve outdated content if the image was not rebuilt. Conversely, a browser display issue does not automatically mean the server is unavailable.

Keep the health response small and free of environment values, filesystem details and secrets. If new backend dependencies are introduced, decide explicitly whether their status belongs in this check. Avoid silently turning a lightweight public route into an expensive or privileged diagnostics endpoint.

## Implementation references

- [app/api/health/route.ts](../../app/api/health/route.ts)
- [Dockerfile](../../Dockerfile)
