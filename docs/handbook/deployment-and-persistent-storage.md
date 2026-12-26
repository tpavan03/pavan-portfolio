# Separate Vercel deployment from persistent Docker storage

The linked Vercel project deploys the default branch automatically. A source push is therefore different from creating a release tag, and even a documentation commit may trigger the existing build integration. Use the deployment status and canonical domain to verify which version is live.

Docker is the alternative when the legacy file-backed contact handler needs persistent storage. Its contact volume has a different lifecycle from the container image. Rebuilding an image should not be confused with deliberately deleting the stored messages.

Keep deployment-specific assumptions explicit. Vercel's direct-email UI does not need the Docker message volume, while a persistent container host needs backup and access controls for that data. Do not copy local environment files or private operational paths into the public repository merely to make a deployment resemble the development machine.

## Implementation references

- [vercel.json](../../vercel.json)
- [compose.yaml](../../compose.yaml)
- [app/api/contact/route.ts](../../app/api/contact/route.ts)
- [README.md](../../README.md)
