# Maintain direct email and copy-address actions

The current contact interface composes an email through the visitor's mail client. Its selected topic becomes part of the subject. Copying the address is a separate clipboard action; neither interaction proves that a message was sent or received.

Change the address in the shared site configuration and check the visible address, composed link and clipboard result. Keep URL encoding intact when altering subject text. Spaces and punctuation in a topic should not break the mail link.

Test both a successful clipboard interaction and an environment where clipboard access is unavailable. The visible address remains a useful fallback. This direct-email interface is deliberately different from the legacy file-backed contact endpoint, so do not show a submission-success message unless an actual supported delivery path has completed.

## Implementation references

- [components/Contact.tsx](../../components/Contact.tsx)
- [data/portfolio.ts](../../data/portfolio.ts)
