# GitHub sign-in inside foundry, not through the estate identity provider

foundry signs people in with its own GitHub OAuth App, and does not use the estate identity provider. Whether someone may claim in a Project depends on their relation to a GitHub repository: organisation membership, collaborator status or a merged commit. The estate identity provider has no GitHub login and no notion of per-repository roles. Adding GitHub federation to it would still leave foundry checking repository membership itself, so the federation would buy nothing for this service.

## Consequences

- foundry holds the GitHub OAuth App secret and its own session key.
- Its Project Intent exposes the service as `anonymous`; foundry enforces access itself.
- Each machine gets a Contributor Token minted after sign-in, so agents never perform a browser login.
