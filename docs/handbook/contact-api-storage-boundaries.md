# Understand the contact API storage boundaries

The legacy contact endpoint accepts a JSON message for a persistent Node deployment. It validates fields, checks origin and uses a honeypot and an in-memory rate limit before attempting a file append. It is a storage handler, not an email delivery service.

On Vercel, the endpoint returns an unavailable response rather than claiming to persist a message on an ephemeral filesystem. The public contact UI therefore uses direct email actions. Do not remove that distinction when changing deployment settings.

A Docker deployment stores accepted messages on its configured persistent volume. Back up that volume and restrict access because submissions contain personal contact information. The in-memory request limit resets on restart and does not establish a distributed abuse-control service. Verify the origin and proxy handling before putting a new public reverse proxy in front of the endpoint.

## Implementation references

- [app/api/contact/route.ts](../../app/api/contact/route.ts)
- [compose.yaml](../../compose.yaml)
