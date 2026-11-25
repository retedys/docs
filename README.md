# DocsOrb Help Center

Customer-facing help for [DocsOrb](https://app.docsorb.com) (DocsOrb Eigen and DocsOrb Zentral), published at [help.docsorb.com](https://help.docsorb.com). Built with [Mintlify](https://mintlify.com).

## Structure

The site is available in English (default, repository root) and German (`de/`). Every page exists in both languages under the same path, for example `control/guardrails.mdx` and `de/control/guardrails.mdx`.

- **Guides tab**: grouped like the app sidebar.
  - `start/`: navigation, Eigen and Zentral, Orientation, Dashboard (plus `index.mdx` and `quickstart.mdx`)
  - `adopt/`: Processes, Opportunities, Training, Employee portal
  - `control/`: Discovery, Tools, Guardrails, Connect guardrails, Browser Shield, Policies, Approvals and versions, Campaigns, Evaluations
  - `prove/`: Compliance, Reports
  - `admin/`: Users, Roles and groups, Integrations, Developers, Settings, Whitelabel (Zentral)
  - `account/`: Sign in, Profile and security
  - `employees/`: Employee guide
- **API tab**: reference for the external DocsOrb API (`https://api.docsorb.com/api/v1`).

Navigation, languages and redirects for old URLs live in `docs.json`.

## Local development

```bash
npm i -g mint
mint dev
```

Then open `http://localhost:3000`. Before publishing, run:

```bash
mint validate
mint broken-links
```

## Writing rules

- Simple words, short sentences, no marketing language.
- Name menus, tabs and buttons exactly as the app shows them, in bold, and give the path. Example: go to **Guardrails** and select **Create guardrail**.
- German pages use the app's German labels (see `i18n/locales/de` in the app repository) and the formal "Sie".
- Only document shipped features. Features in development are described in one plain sentence or left out.
- When you add or change a page, change the English and the German version together and add both to `docs.json`.
- API pages must match the implemented `/api/v1` routes. Do not document endpoints that do not exist.
