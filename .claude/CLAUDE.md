---

alwaysApply: true
description: Workspace additions on top of the liferay-managed rules: workspace notes, workspace skills, and the demo skills

---

# Workspace Additions

The rules for this workspace are in `rules/liferay-managed-rules.md`, which loads automatically: context, project paths, tooling, server restarts, the Preflight Rule, "Deliver Through Client Extensions", the Skill Router for the `liferay-managed-*` skills, and the reference cards. Follow it first. This file adds only what this workspace has on top of it.

Never edit a `liferay-managed-*` skill or rules card: a pack update replaces them. Put workspace findings in `rules/workspace-notes.md`, and new skills under a name without that prefix.

## Workspace Notes

`rules/workspace-notes.md` holds findings verified in this workspace that the managed skills lack (display page templates, CET widgets over the page API, audiences and element variations, page publishing and collections on 2026.Q4, validation rules behind Form Containers, React CET wildcards on Windows). Read its section whenever you load `liferay-managed-manage-pages`, `liferay-managed-manage-form-containers` or `liferay-managed-react-custom-elements`.

## Workspace Skills

| User Intent | Skill |
| --- | --- |
| Create CMS Spaces, content structures, folders, files, vocabularies and categories, or seed multilingual content entries into a Space | `liferay-cms-operations` |
| Create or query CMP (Content Marketing Platform) projects or campaigns, their tasks, and project or task links to CMS assets | `liferay-cmp-operations` |

## Demo Skills (from `liferay-ai-demo-build-md-files`)

These skills come from the SE demo pack. Several are condensed versions of the managed skills. **When both cover a topic, the managed skill takes precedence**, because it is newer and verified. Use the demo skill for its demo-specific extras.

| User Intent | Skill | Overlaps with |
| --- | --- | --- |
| Convert a Figma design, frame, or screenshot into fragments | `figma-to-liferay-fragment` | `liferay-managed-scaffold-fragment` |
| Generate AI images (hero, thumbnails, avatars) with Gemini (`GEMINI_API_KEY`) | `generate-images` | — |
| Capture the rendered DOM of a site heavy in JS, to analyze for fragments | `playwright-scraper` | — |
| Build fragments and style them with CSS tokens (demo recipes) | `liferay-ui-fragments` | `liferay-managed-scaffold-fragment`, `liferay-managed-theme-and-design`, `liferay-managed-manage-form-containers` |
| Frontend CETs (React, JS, CSS) and frontend OAuth (demo recipes) | `liferay-cx-frontend` | `liferay-managed-scaffold-client-extension`, `liferay-managed-react-custom-elements`, `liferay-managed-setup-oauth` |
| Objects, Headless APIs, Commerce data, CMS and CMP (demo recipes) | `liferay-data-apis` | `liferay-managed-manage-objects`, `liferay-managed-commerce-catalogs`, `liferay-managed-manage-roles-permissions`, `liferay-cms-operations`, `liferay-cmp-operations` |
| Microservice CETs, object actions, proxy objects on Liferay Cloud PaaS | `liferay-server-cx` | `liferay-managed-manage-object-logic`, `liferay-managed-integrate-external-data` |
| Invoke APIs through the `liferay-mcp` MCP server (`mcp__liferay-mcp__*`) | `liferay-mcp` | `liferay-managed-mcp-server` |
| Setup, deploys, LCP, feature flags, Glowroot, Lighthouse, LDP, AI Hub config | `liferay-admin` | `liferay-managed-workspace-init`, `liferay-managed-deploy-and-verify`, `liferay-managed-feature-flags`, `liferay-managed-manage-cloud-project`, `liferay-managed-manage-analytics` |
| AI Hub, AI Assistants, chatbot client extensions | `liferay-ai-hub` | — |
| React Native / Expo mobile app connected to Liferay | `liferay-mobile-app` | — |
| Reporting dashboards over an external PostgreSQL on PaaS (OSGi proxy object) | `manage-paas-database-osgi-proxy-object-with-reporting` | `liferay-managed-integrate-external-data` |
| Package a full repeatable demo as a site initializer (opt in only) | `liferay-demo-site-initializer` | `liferay-managed-build-site` |

- The demo skills cite `.claude/skills/liferay-shared/references/LIFERAY_BEST_PRACTICES.md`; read it before you use them.
- **Names in the demo skills and their references predate the `liferay-managed-` prefix.** Read `skills/<name>/SKILL.md` or a bare skill name such as `manage-objects` as `liferay-managed-<name>`, and `rules/<card>.md` as `.claude/rules/liferay-managed-<card>.md`, unless a skill of that exact name exists here (the demo skills above, `liferay-cms-operations`, `liferay-cmp-operations`). A `liferay-rules.md` or `rules.md` they cite is `rules/liferay-managed-rules.md`.
- `.claude/ef-header/` is a prebuilt header fragment (Everflow) to copy and rebrand. Its `fragment.json` uses `"type": "section"`. Change it to `"component"` before you put it in a site initializer.
