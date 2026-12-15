---
description: Create and query Content Marketing Platform (CMP) projects, tasks, project links and task links in the Liferay CMS module over the headless object APIs, including how each project gets its own space and how links point to assets in other spaces. Use when the user asks to create a CMP project or campaign, add tasks to a project, link CMS content or files to a project or task, or when CMP links render blank in the UI.
name: liferay-cmp-operations
---

# Liferay CMP Operations

CMP (the Content Marketing Platform in the CMS module) is built on four system object definitions. **Each project lives in a dedicated space of its own.** Its tasks and links are scoped to that space, while a link can point to an asset in any other space.

Adapted from the workspace's Gemini skill of the same name. The facts marked *verified* were read on solaramoto.com (2026.Q3.1) on 2026-11-18. The create payloads come from the Gemini skill and were not run again here.

## When to Invoke

- "Create a CMP project / campaign", "add tasks to the project", "assign a task"
- "Link these articles or files to the project / task"
- CMP assets or task links show as blank in the UI
- Seeding demo projects with tasks and linked content

Spaces, structures, folders and files are `liferay-cms-operations`.

## Prerequisites

- **Flags:** the same as the CMS module: `LPD-17564` on 2026.Q1 and 2026.Q2, and no flag from 2026.Q3. See `liferay-managed-feature-flags`.
- **Delivery:** projects and tasks are usually demo or seed data. Follow CLAUDE.md → "Deliver Through Client Extensions": if they belong to the deliverable, script them next to the client extension and run the script after deployment.
- **Resolve every ID, ERC and class name per portal.** The numbers below are examples.

## The Object Definitions

*Verified:* each definition has `scope: "depot"` and lives in the object folder `L_CMP_PROJECT_MANAGEMENT_DEFINITIONS`.

| ERC | Name | REST path | `className` on solaramoto.com |
| --- | --- | --- | --- |
| `L_CMP_PROJECT` | `CMPProject` | `/o/cmp/projects` | `…ObjectDefinition#I5U9` |
| `L_CMP_TASK` | `CMPTask` | `/o/cmp/tasks` | `…ObjectDefinition#C1N3` |
| `L_CMP_PROJECT_LINK` | `CMPProjectLink` | `/o/cmp/project-links` | `…ObjectDefinition#P4A1` |
| `L_CMP_TASK_LINK` | `CMPTaskLink` | `/o/cmp/task-links` | `…ObjectDefinition#T7R2` |

**The paths are `/o/cmp/…`, not `/o/c/cmp…`.** `/o/c/cmpprojects` and `/o/c/cmptasks` answer `404` (*verified*); the Gemini skill used those paths. Read the path from `restContextPath` in `GET /o/object-admin/v1.0/object-definitions/by-external-reference-code/<ERC>`.

**Every collection is scoped.** `GET /o/cmp/projects` without a scope answers `409 Conflict with getObjectEntriesPage`, so call `/o/cmp/<resource>/scopes/{scope}`. `{scope}` may be the project space's group ID (`117164`), its ERC, or its `scopeKey` (`WuHHViKx`). All three returned the same 7 tasks (*verified*).

## The Project Space

- **Every project has a space of its own:** an asset library with `type: "Project"`. The project entry itself is stored in that space, with `scopeId` set to the space's group ID and `scopeKey` set to its group key (*verified*).
  - The space takes the project's title as its name. A project created without a title gets a space named after its random key, such as `l7cEtdaI`. Several such spaces exist on solaramoto.com.
  - **Finding projects:** list the asset libraries of type `Project` (`GET /o/headless-asset-library/v1.0/asset-libraries?pageSize=100`). Then call `GET /o/cmp/projects/scopes/{siteId}` on each one.
  - **A project space can be empty.** Some project spaces on solaramoto.com hold no project entry, including the `CS Brasil 2026` example in the Gemini skill. The project was deleted and its space stayed.
- **Tasks and links go in the project's space.** Create them with `POST /o/cmp/tasks/scopes/{scopeKey}`, and likewise for `project-links` and `task-links`.
- **How a project is created (from the Gemini skill, not checked here):** a project created without a scope triggers a model listener that provisions its space. Before you script a create, check this on the target portal: it may need the CMS UI or a specific scope instead.

### Sample Records (verified, trimmed)

Project:

```json
{
	"completionRate": 28,
	"dueDate": "2026-10-11T00:00:00.000Z",
	"externalReferenceCode": "d4b43f78-a35d-71b5-ffd9-48f9afc7518c",
	"id": 117166,
	"r_userToCMPProjectManager_userERC": "f3b2defe-…",
	"r_userToCMPProjectSponsor_userERC": "a30d8084-…",
	"scopeId": 117164,
	"scopeKey": "WuHHViKx",
	"state": {"key": "inProgress", "name": "In Progress"},
	"title": "Sport and touring riders that need reliable, weatherproof storage"
}
```

Task:

```json
{
	"assignTo": {"externalReferenceCode": "fd38f753-…", "name": "Luis Diaz", "type": "User"},
	"cmpProjectToCMPTasksERC": "d4b43f78-a35d-71b5-ffd9-48f9afc7518c",
	"r_cmpProjectToCMPTasks_c_cmpProjectERC": "d4b43f78-a35d-71b5-ffd9-48f9afc7518c",
	"r_cmpProjectToCMPTasks_c_cmpProjectId": 117166,
	"scopeKey": "WuHHViKx",
	"state": {"key": "done", "name": "Done"},
	"title": "Map B2C Audience Journeys & Segment Positioning"
}
```

`state.key` values seen: `notStarted`, `inProgress`, `done`.

## Links: Pointers to Assets Anywhere

A project link or task link is stored in the project's space. It points to its target with three fields:

| Field | Holds |
| --- | --- |
| `className` | The target's type, for example `com.liferay.object.model.ObjectDefinition#Z7P5` for a CMS file |
| `classExternalReferenceCode` | The target asset's ERC |
| `groupExternalReferenceCode` | The ERC of the space or site **where the target lives**: the project's own space for a local asset, another Space's ERC for a shared one |

*Verified:* a project link on solaramoto.com points to a structured article (`#H4T4`) in another Space. A task link there points to a CMS file (`#Z7P5`) in that same Space.

### Use the Short Code as the `className`

- A `className` must use the definition's **short code that the system generates** (`#Z7P5`), not its ERC or name. Neither `…ObjectDefinition#L_CMS_BASIC_DOCUMENT` nor `com.liferay.document.library.kernel.model.DLFileEntry` works.
- **A wrong `className` gives no error.** The create returns `200`, but the CMP UI cannot match the class and renders the asset blank.
- **Read the short code from the definition:** `GET /o/object-admin/v1.0/object-definitions/by-external-reference-code/L_CMS_BASIC_DOCUMENT` → `className`. For a structure, use the structure's ERC. The code differs between databases, so look it up on each portal.

### Seed Relationships With Flat Pointers

The schema describes each relationship (`cmpProjectToCMPTasks`, `cmpTaskToCMPTaskLinks`, …) as a nested object, and may mark it required. **Do not send the nested object.**

- Sending `"cmpTaskToCMPTaskLinks": {"id": 69031}` makes the deserializer try to create or update the related entry in the same request.
- If required fields are missing, the call answers `400 No value was provided for required object field 'title'`.
- If they are all present, the write collides with the existing entry and the call answers `500`.

Send only the flat pointer fields instead:

- `r_<relationship>_c_<target>Id`: the numeric ID;
- `r_<relationship>_c_<target>ERC`: the target's ERC;
- `<relationship>ERC`: the same ERC again, as the records above show.

Task link example:

```json
{
	"classExternalReferenceCode": "60694cd3-b980-a531-eb0a-9c4b9c694188",
	"className": "com.liferay.object.model.ObjectDefinition#Z7P5",
	"cmpTaskToCMPTaskLinksERC": "aed9a909-245e-9e4d-67ab-7ae0d57cea2f",
	"groupExternalReferenceCode": "50521773-1852-0cfd-cc5f-7b504cff88e4",
	"r_cmpTaskToCMPTaskLinks_c_cmpTaskERC": "aed9a909-245e-9e4d-67ab-7ae0d57cea2f",
	"r_cmpTaskToCMPTaskLinks_c_cmpTaskId": 69031
}
```

Post it to `/o/cmp/task-links/scopes/{scopeKey}`. A task follows the same pattern, using `r_cmpProjectToCMPTasks_c_cmpProject{Id,ERC}` and `cmpProjectToCMPTasksERC`, and is posted to `/o/cmp/tasks/scopes/{scopeKey}`. A project link uses `r_cmpProjectToCMPProjectLinks_c_cmpProject{Id,ERC}` and `cmpProjectToCMPProjectLinksERC`.

## Verified Create Flow (2026.Q4.1, through the MCP server)

Run end to end on a local 2026.Q4.1 bundle on 2026-12-14 (MOEVE demo), every write through `liferay-mcp`:

- **`postCMPProject` (`POST /o/cmp/projects/`, no scope) provisions the project space.** The response carries the new space in `scopeId`, `scopeKey` and `systemProperties.scope.externalReferenceCode` (an asset library of type `Project`, named after the title). Send `state: {"key": "inProgress"}` and the people as flat pointers: `r_userToCMPProjectManager_userERC`, `r_userToCMPProjectSponsor_userERC`.
- **`description` is rich text.** Plain newlines are collapsed into one paragraph; send `<p>` paragraphs.
- **Tasks:** `cmp-tasks` → `putScopeScopeKeyByExternalReferenceCode` in the project space (an upsert by ERC), with the three flat project pointers, `state.key` (`notStarted`, `inProgress`, `done`), `dueDate` (`YYYY-MM-DD`), and `assignTo: {"type": "User", "externalReferenceCode": "<user ERC>"}`. The MCP schema marks the nested `cmpProjectToCMPTasks` object required; leave it out, as above. Assignees were also added to the project space (`headless-asset-library` → `putAssetLibraryUserAccount`) first; whether assignment needs it was not tested.
- **Task links:** `cmp-task-links` → `putScopeScopeKeyByExternalReferenceCode`, same pattern. A custom CMS structure's short code works (`MoevePromotion` `#L2Y5`, `MoeveFAQ` `#G4S5`), as do `#H4T4` (Basic Web Content) and `#Z7P5` (Basic Document, by the document entry's ERC). A link to an asset in another Space takes that Space's ERC in `groupExternalReferenceCode`.
- **`completionRate`** is computed: 3 of 8 tasks `done` gave `37`.

### Personas and Funnel Stages

- **Two system vocabularies in the CMS site (`L_CMS`) drive them:** `L_CMP_PERSONAS` (generic B2B categories `L_CMP_PERSONAS_DECISION_MAKER`, `…_CHAMPION`, `…_TECHNICAL_EVALUATOR`, `…_END_USER`) and `L_CMP_FUNNEL_STAGE` (`…_AWARENESS`, `…_CONSIDERATION`, `…_DECISION`, `…_RETENTION`). Add business personas with `putTaxonomyVocabularyTaxonomyCategoryByExternalReferenceCode` on the Personas vocabulary (`name_i18n`, `description_i18n` keyed `en-US`, `es-ES`).
- **Assign them to the project** with `patchCMPProject` and `taxonomyCategoryIds` (personas and stages in one list; it replaces the list).
- **Content coverage** (`headless-cmp-v1.0` → `getProjectContentCoverage`, `GET /o/headless-cmp/v1.0/projects/{id}/content-coverage`) lists the project's personas and stages and counts the **linked assets** (unique, across tasks) per persona × stage, from the categories **on the assets**. Untagged assets fall in one bucket with `personaId` and `funnelStageId` `-1`. So tag every linked asset too (`patchScopeScopeKeyByExternalReferenceCode` with `taxonomyCategoryIds`, which replaces the list), and leave gaps deliberately when the demo should show missing coverage.
- **Seed the content of unfinished tasks as drafts.** On a CMS structure (custom or `L_CMS_BASIC_WEB_CONTENT`), `"status": {"code": 2}` in the create body stores the entry as a draft (read back as `Borrador`/`draft`), so a collection on a live page does not show it yet; an approved entry in a Space a page lists appears there at once. A draft linked to a task still counts in the content coverage.
- `getProjectTaskStatistics` answers `totalCount`, `inProgressCount`, `overdueCount`, `blockedCount`.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `404` on `/o/c/cmpprojects` | Wrong path | Use `/o/cmp/projects` (read `restContextPath`) |
| `409 Conflict with getObjectEntriesPage` | Collection called without a scope | Add `/scopes/{scopeKey or groupId or ERC}` |
| A project's tasks list is empty | Tasks queried in the wrong space | Use the project's own `scopeKey` |
| Linked asset renders blank in CMP | `className` uses an ERC or a DL class | Use the definition's `className` with its generated short code |
| `400` on a missing required field, or `500` on create | A nested relationship object was sent | Send only the flat pointer fields |

## References

- `liferay-cms-operations`: Spaces, files (`CMSBasicDocument`) and CMS vocabularies, the usual link targets.
- `rules/liferay-managed-headless-apis.md`: CMS scoping, pagination by `totalCount`, and encoding an ERC in a path.
