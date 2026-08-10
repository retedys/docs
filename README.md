# DocsOrb Help Center

Customer-facing documentation for [DocsOrb](https://app.docsorb.com), published at [help.docsorb.com](https://help.docsorb.com). Built with [Mintlify](https://mintlify.com).

## Structure

- **Guides tab** — end-user help organised by lifecycle: Create (boards, policies, versions, documents, templates), Train (acknowledgments, training, portal), Track (analytics, tasks, activity), Team, AI governance (inventory, radar, guardrails, analytics, Browser Shield), and Workspace (settings, integrations, billing, ephemeral).
- **API tab** — reference for the external DocsOrb API (`https://api.docsorb.com/api/v1`).

Navigation lives in `docs.json`.

## Local development

```bash
npm i -g mint
mint dev
```

Then open `http://localhost:3000`.

## Conventions

- Audience is the end customer: admins/editors for most pages, employees for the employee guide.
- Only document shipped features. Roadmap items are marked as coming soon or omitted.
- API pages must match the implemented `/api/v1` surface — don't document endpoints that don't exist.
