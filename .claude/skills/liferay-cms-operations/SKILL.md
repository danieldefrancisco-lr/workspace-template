---
description: Create CMS Spaces, content structures (object definitions in the CMS structures folder), content and file folders, CMS files (CMSBasicDocument entries), CMS vocabularies and categories, and multilingual content entries in the Liferay CMS module over the headless APIs. Use when the user asks to create a CMS Space, a content structure, CMS folders, upload CMS files or images, tag CMS content with categories, or seed content entries into a Space.
name: liferay-cms-operations
---

# Liferay CMS Operations

The CMS module models everything as Objects: a **Space** is an asset library of type `Space`, a **content structure** is an object definition in the system folder `L_CMS_CONTENT_STRUCTURES`, **folders** are object entry folders, and a **file** is a `CMSBasicDocument` entry that wraps a Documents and Media file. Vocabularies that the CMS UI shows live in the internal **CMS site** (`L_CMS`).

Adapted from the workspace's Gemini skill of the same name. The read-only facts marked *verified* were checked on solaramoto.com (2026.Q3.1) on 2026-11-18; the write payloads come from the Gemini skill and were not run again there. Facts marked *verified on 2026.Q4* were checked by writing a Space, five structures (two with repeatable groups), files and entries on a local 2026.Q4.0 bundle on 2026-11-18.

## When to Invoke

- "Create a CMS Space", "add a content structure for news / FAQ / procedures"
- "Upload images to the CMS", "create a Files folder", "attach an image to a CMS article"
- "Create categories for the CMS", or categories that are visible on a site but missing in the CMS
- Seeding multilingual content entries into a Space
- Repeating blocks inside a content item ("a publication has several formats"), or rebuilding a Web Content structure with repeatable fieldsets as a CMS structure

CMP projects and tasks, which are built on the same model, are `liferay-cmp-operations`. Object definitions outside the CMS are `liferay-managed-manage-objects`.

## Prerequisites

- **Flags:** the CMS APIs need `LPD-17564` on 2026.Q1 and 2026.Q2, and no flag from 2026.Q3 (`rules/liferay-managed-headless-apis.md` → "headless-asset-library and headless-object (CMS)"). See `liferay-managed-feature-flags`.
- **Delivery:** Spaces, structures and seed entries are part of what you hand over. Follow CLAUDE.md → "Deliver Through Client Extensions": put object definitions in the site initializer or a `batch` CET where they fit. When a live REST script is unavoidable, keep it next to the client extension and tell the user it is a step that runs after deployment.
- **Resolve every ID per portal.** None of the numeric IDs, short codes or ERCs in the examples carry across instances.

## Core Model

### Spaces Are Asset Libraries of Type `Space`

- `POST /o/headless-asset-library/v1.0/asset-libraries` with `"type": "Space"`. The default `AssetLibrary` type is not a CMS Space.
- The response has two numbers. `id` is the asset library (depot) ID, and `siteId` is its group ID.
  - Content entries, folders and `CMSBasicDocument` entries are scoped by `siteId`.
  - Raw Documents and Media uploads go to `/asset-libraries/{id}/documents`.
- *Verified:* the `type` values on this instance are `Space`, `AssetLibrary`, `Project` (CMP) and `DesignLibrary`.

### Content Structures Are Object Definitions in `L_CMS_CONTENT_STRUCTURES`

- `POST /o/object-admin/v1.0/object-definitions` with:
  - `"objectFolderExternalReferenceCode": "L_CMS_CONTENT_STRUCTURES"`;
  - `"scope": "depot"`;
  - `"objectDefinitionSettings": [{"name": "acceptAllGroups", "value": "true"}]`, so that entries can be created in any Space.
- *Verified:* the folder exists, alongside `L_CMS_CONTENT_SETTINGS`, `L_CMS_FILE_TYPES`, `L_CMS_STRUCTURE_REPEATABLE_GROUPS` and `L_CMP_PROJECT_MANAGEMENT_DEFINITIONS`.
- **Every structure needs one localized `title` field, and the API does not create it.** The CMS uses it as the asset name in listings, cards and search. The system structures carry one (`CMSBasicWebContent` has a localized `Text` field named `title`; whether the CMS UI adds it to new structures was not checked). A structure created through `object-admin` does **not** get it, even with `titleObjectFieldName: "title"`: the definition then names a field that does not exist, and every entry reads back without a title (*verified on 2026.Q4*).
  - Put it in the create call's `objectFields`: `{"name": "title", "businessType": "Text", "DBType": "String", "type": "String", "localized": true, "indexed": true, "required": true, "label": {...}}`, and set `titleObjectFieldName: "title"`.
  - Never add a second field for the same purpose, such as `name` or `titol` from a migrated structure. Map it to `title`.
  - On every entry, send `title` in the default locale **and** `title_i18n` with each translation. Without them the asset shows as blank or `None` in the CMS.
- **Keep the whole `objectDefinitionSettings` list on every PATCH.** `PATCH /o/object-admin/v1.0/object-definitions/{id}` **replaces** the list, so a PATCH of anything else that sends a partial list (or, as seen, a PATCH carrying only `titleObjectFieldName`) can drop `acceptAllGroups`. From then on every entry write in a Space answers a bare `404` (`liferay-managed-manage-objects` → "Objects Scoped at the Depot Level Reject Writes Outside Their Accepted Depots"). Read the current settings, merge, and send the full list. `visible` and `sitemapable`, which the system structures carry, are refused on a custom definition (`ObjectDefinitionSettingNameException.NotAllowedNames`); `domain: space` is accepted (*verified on 2026.Q4*).

### Folders Are Object Entry Folders

`POST /o/headless-object/v1.0/scopes/{spaceSiteId}/object-entry-folders`. Every Space has two root folders: `L_CONTENTS` for content and `L_FILES` for files (*verified*). Name the root folder as the parent:

```json
{
	"externalReferenceCode": "FAQ_FOLDER",
	"parentObjectEntryFolderExternalReferenceCode": "L_CONTENTS",
	"title": "FAQ"
}
```

Use `"L_FILES"` as the parent for a folder that holds files.

### Files Are `CMSBasicDocument` Entries

An attachment field of a structure takes the ID of a file that a CMS file entry wraps. It does not take a bare Documents and Media upload. Create one in two steps:

1. Upload the raw file to the Space's repository with `POST /o/headless-delivery/v1.0/asset-libraries/{assetLibraryId}/documents` (`multipart/form-data`). Keep the returned document ID.
2. Wrap it in a `CMSBasicDocument` entry in a folder under `L_FILES`, with `POST /o/cms/basic-documents/scopes/{spaceSiteId}`:

   ```json
   {
   	"file": 44508,
   	"folderId": 43827,
   	"title": "banner_image.png"
   }
   ```

   Then read **`file.id`** from the response. That is the ID an attachment field expects. Neither the raw document ID nor the entry's own `id` works (see Troubleshooting).

**The attachment field itself must use a CMS file source.** In a structure, set the `Attachment` field's `fileSource` setting to `CMSBasicDocument` (or `userComputerToCMSBasicDocument`). With `documentsAndMedia`, every write answers `400 "The value is invalid for object field"` **even when the value is the right `file.id`**, because `ObjectEntryLocalServiceImpl._validateGroup` rejects Documents and Media sources on a depot group (*verified on 2026.Q4*; the full matrix is in `liferay-managed-manage-objects` → "Attachment `fileSource` — Verified Matrix"). A published field's `fileSource` can be fixed with `PUT /o/object-admin/v1.0/object-fields/{id}` and the full field body.

*Verified:* `L_CMS_BASIC_DOCUMENT` has `restContextPath` `/o/cms/basic-documents` and scope `depot`, and `GET /o/cms/basic-documents/scopes/{spaceSiteId}` lists a Space's files.

### Vocabularies Live in the CMS Site

Vocabularies that the CMS can use must be created in the internal **CMS site**. A Space or an ordinary site will not do.

- **Resolve the site by ERC:** `GET /o/headless-admin-site/v1.0/sites/L_CMS`, then take its `id`. *Verified:* `name` `CMS`, friendly URL `/cms`, and `id` **34445 on solaramoto.com** but **20121 on a fresh local 2026.Q4.0 bundle** (the value the Gemini skill assumed). It differs per instance, so never hardcode the ID.
- `POST /o/headless-admin-taxonomy/v1.0/sites/{cmsSiteId}/taxonomy-vocabularies` with:
  - `"assetLibraries": [{"id": -1}]`, which makes it available in all Spaces;
  - `"projects": [{"id": -1}]`, which makes it available in all CMP projects;
  - `"visibilityType": "PUBLIC"`;
  - `"assetTypes": [{"required": false, "subtype": "AllAssetSubtypes", "type": "AllAssetTypes", "typeId": 0}]`.
- Category quirks (sibling names must be unique, the `PUT` by ERC needs `multiValued`) are in `rules/liferay-managed-headless-apis.md` → "headless-admin-taxonomy".

### Repeatable Groups Are Child Definitions on an Edge Relationship

A block of fields that repeats inside one content item (formats of a publication, related links, the repeatable fieldsets of a migrated Web Content structure) is a **repeatable group**. *Verified on 2026.Q4:*

- **Define the group** as its own object definition in the folder `L_CMS_STRUCTURE_REPEATABLE_GROUPS`, with `"scope": "depot"`, `acceptAllGroups` and its own localized `title` field, the same as a structure.
- **Attach it from the structure** with a relationship on the parent: `"type": "oneToMany"`, **`"edge": true`**, `"deletionType": "cascade"`, created while both are drafts, then publish both. Liferay then adds `rootObjectDefinitionExternalReferenceCodes` (the structure's ERC) and, on the group, `allowStandaloneObjectEntry: true` to the settings, and the definitions read back with `rootObjectDefinitionExternalReferenceCode`.
- **Create the item and its groups in one call.** `POST /o/c/<structurePlural>/scopes/{spaceSiteId}` with the relationship name as an array creates the children, linked:

  ```json
  {
  	"title": "Metropolitan mobility guide",
  	"formats": [
  		{"title": "Full guide (PDF)", "formatType": {"key": "pdf"}, "file": 39584},
  		{"title": "Web version", "formatType": {"key": "web"}, "externalUrl": "https://…"}
  	]
  }
  ```

  Read them back with `nestedFields=formats&nestedFieldsDepth=1` on the parent. This works only for edge relationships; for the limits of children reached by ID, see `liferay-managed-manage-objects` → "Edge Relationships Make Children Unreachable by ID".
- **Do not give new children an `externalReferenceCode` in that body.** With an ERC on each new child, the whole create answered a bare `404`; without, the same body worked. The likely reading, not confirmed in source, is that a nested ERC is looked up as an existing child to link.
- **A `PUT` of the item with a nested array answered `404`** after its children had been created without ERCs. A `PUT` or `PATCH` of the item without the nested arrays works. For seed data, delete the item (the `cascade` removes its children) and create it again. How to edit one child in place was not tested.
- **Each published structure and group gets its own MCP tool set**, `c-<plural>` (for example `c-r17publicacios`), with `postScopeScopeKey`, `getScopeScopeKeyByExternalReferenceCode`, `putScopeScopeKeyByExternalReferenceCode` and `deleteScopeScopeKeyByExternalReferenceCode`. Only the multipart upload of a raw file needs plain REST.

## Workflow

Examples use `BASE` for the portal URL (`http://localhost:${PORT}` locally) and Basic auth as in `rules/liferay-managed-headless-apis.md`.

### 1. Create the Space

```python
r = requests.post(f"{BASE}/o/headless-asset-library/v1.0/asset-libraries", auth=auth, json={
	"description": "Cross-cutting CMS content",
	"externalReferenceCode": "SPACE_CORP",
	"name": "Corporate",
	"type": "Space",
})
space_id, space_site_id = r.json()["id"], r.json()["siteId"]
```

Set the Space's friendly URL with care, because file URLs depend on it. `rules/liferay-managed-headless-apis.md` covers it and warns never to `PUT /headless-admin-site/.../sites/{libraryERC}`.

### 2. Create CMS Vocabularies and Categories

```python
cms_site_id = requests.get(f"{BASE}/o/headless-admin-site/v1.0/sites/L_CMS", auth=auth).json()["id"]

r = requests.post(f"{BASE}/o/headless-admin-taxonomy/v1.0/sites/{cms_site_id}/taxonomy-vocabularies", auth=auth, json={
	"assetLibraries": [{"id": -1}],
	"assetTypes": [{"required": False, "subtype": "AllAssetSubtypes", "type": "AllAssetTypes", "typeId": 0}],
	"externalReferenceCode": "CORP_VERTICALS",
	"name": "Knowledge Verticals",
	"projects": [{"id": -1}],
	"visibilityType": "PUBLIC",
})
vocabulary_id = r.json()["id"]
```

### 3. Register the Content Structure

Load `liferay-managed-manage-objects` first: it holds the rules on field types, picklists and publishing. Then:

```python
r = requests.post(f"{BASE}/o/object-admin/v1.0/object-definitions", auth=auth, json={
	"enableCategorization": True,
	"enableComments": True,
	"enableObjectEntryDraft": True,
	"enableObjectEntryHistory": True,
	"enableObjectEntrySchedule": True,
	"enableObjectEntryVersioning": True,
	"label": {"en_US": "Knowledge Procedure", "es_ES": "Procedimiento de Conocimiento"},
	"name": "KnowledgeProcedure",
	"objectDefinitionSettings": [{"name": "acceptAllGroups", "value": "true"}],
	"objectFields": [
		# The API does not add "title"; the CMS needs it as the asset name.
		{
			"DBType": "String",
			"businessType": "Text",
			"indexed": True,
			"label": {"en_US": "Title", "es_ES": "Título"},
			"localized": True,
			"name": "title",
			"required": True,
			"type": "String",
		},
		{
			"DBType": "String",
			"businessType": "Text",
			"indexed": True,
			"label": {"en_US": "Summary", "es_ES": "Resumen"},
			"localized": True,
			"name": "summary",
			"required": False,
			"type": "String",
		},
	],
	"objectFolderExternalReferenceCode": "L_CMS_CONTENT_STRUCTURES",
	"pluralLabel": {"en_US": "Knowledge Procedures", "es_ES": "Procedimientos de Conocimiento"},
	"scope": "depot",
	"titleObjectFieldName": "title",
})
structure_id = r.json()["id"]

# An Attachment field in a structure needs {"name": "fileSource", "value": "CMSBasicDocument"} in objectFieldSettings.
# Create repeatable-group relationships here, before publishing (see "Repeatable Groups").

requests.post(f"{BASE}/o/object-admin/v1.0/object-definitions/{structure_id}/publish", auth=auth)
```

Once published, read `restContextPath` from the definition rather than guessing the entry URL. A custom structure is served under `/o/c/<plural>`, but a system definition can have its own path, as `/o/cms/basic-documents` shows.

### 4. Create Folders, Files and Entries

```python
folder = requests.post(f"{BASE}/o/headless-object/v1.0/scopes/{space_site_id}/object-entry-folders", auth=auth, json={
	"externalReferenceCode": "PROCEDURES_FOLDER",
	"parentObjectEntryFolderExternalReferenceCode": "L_CONTENTS",
	"title": "Procedures",
}).json()

requests.post(f"{BASE}/o/c/knowledgeprocedures/scopes/{space_site_id}", auth=auth, json={
	"objectEntryFolderId": folder["id"],
	"summary": "Official procedure for issuing the first health card…",
	"taxonomyCategoryIds": [category_id_1, category_id_2],
	"title": "Application for the first health card",
	"title_i18n": {
		"en_US": "Application for the first health card",
		"es_ES": "Tramitación de la primera tarjeta sanitaria",
	},
})
```

Entries are scoped by Space: the collection without `/scopes/{…}` answers `409` (`rules/liferay-managed-headless-apis.md`). *Verified* on the CMP collections, which are scoped the same way: the `{…}` segment accepts the space's group ID, its ERC, or its group key.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Asset name blank or `None` in CMS listings | `title` was replaced or left empty | Map the name to the localized `title` field, and send `title` and `title_i18n` on every entry |
| Entries read back with no `title` at all, although you sent it | The structure was created through the API without a `title` field | Add a localized `title` Text field and set `titleObjectFieldName: "title"` |
| Vocabulary visible on a site but missing in the CMS | Created in a Space or an ordinary site | Create it in the `L_CMS` site with `assetLibraries` and `projects` set to `[{"id": -1}]` |
| `400 Asset category X does not belong to the object entry's scope` | A category from a site was put on an entry scoped to a depot | Use a category from the CMS site's vocabulary as above |
| `400 The value is invalid for object field "<attachment>"` | The raw document ID or the `CMSBasicDocument` entry ID was passed | Pass `file.id` from the `CMSBasicDocument` response |
| Same `400`, with the right `file.id` | The field's `fileSource` is `documentsAndMedia`, which a depot rejects | Set `fileSource` to `CMSBasicDocument` (`PUT /object-fields/{id}` with the full field) |
| Every entry write in the Space answers a bare `404`, reads still work | `acceptAllGroups` was dropped, typically by a PATCH that replaced `objectDefinitionSettings` | PATCH the full merged settings list back, with `acceptAllGroups: true` |
| `404` on a create that has nested repeatable-group items | A new child carries an `externalReferenceCode` (read as "link existing") | Leave ERCs off new nested children |
| `404` on a `PUT` with nested repeatable-group items | The stored children do not match the body | Update without the nested arrays, or delete and recreate seed items |
| `409 A document already exists with title X` | The file name is already in the Space's repository | List `GET /o/headless-delivery/v1.0/asset-libraries/{id}/documents`, paging by `totalCount`, and reuse the existing ID |
| `409` on `GET /o/<path>` with no scope | The collection is scoped by Space | Add `/scopes/{spaceSiteId}` |

## References

- `rules/liferay-managed-headless-apis.md`: CMS endpoints, library friendly URLs, taxonomy quirks, and searching the text inside an entry's file.
- `liferay-managed-manage-objects`: field and picklist rules for structures, the attachment `fileSource` matrix, accepted depots, and edge relationships.
- `liferay-cmp-operations`: projects, tasks and links built on the same model.
