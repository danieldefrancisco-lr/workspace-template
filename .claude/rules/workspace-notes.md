# Workspace Notes on the Liferay-Managed Skills

Findings verified in this workspace that the `liferay-managed-*` skills do not have yet. The managed skills are not edited (a pack update replaces them), so the findings live here. Read the section for a skill whenever you load that skill. When a pack update adds a finding to the managed skill, delete it here.

## `liferay-managed-manage-pages`

### Display Page Templates (adds to "Corrections to Any Live API Example")

- **DXP 2026.Q4+: bind a DPT to an object with the definition's own class name**, `{"className": "com.liferay.object.model.ObjectDefinition#XXXX"}` with no subtype (the `className` of `GET /o/object-admin/v1.0/object-definitions/{id}`). `ObjectEntry` plus the ERC was accepted with `200` on 2026.Q4.1 and bound nothing: `displayPageURL` rendered `#` and the log showed only `WARN … Optional reference generated … ObjectEntry, external reference code <ERC>`. The binding cannot be changed afterwards; delete and recreate the DPT. Verified with two CMS structures.
- **A DPT must be published before `markedAsDefault: true`** (`409 "must be published first"` on the create): create it unmarked, PUT its elements, then PUT again with `markedAsDefault: true` (2026.Q4.1).
- **A category DPT (`com.liferay.asset.kernel.model.AssetCategory`) resolves only categories of the same site.** The `/v/<vocabulary name>/<category friendly URL>` lookup (`AssetCategoryLayoutDisplayPageProvider`) requires `category.groupId` to equal the page's site, so categories of the CMS site (`L_CMS`) never get a display page on an ordinary site (read from the 2026.Q4.1 bytecode; every probe answered `404`). Link such categories to ordinary pages instead.

### Client Extension Widgets Over the Page API (adds to "Place a Client Extension Widget on a Page")

Over the page API (a PUT of the whole page) the element is a `Widget`. Verified on 2026.Q4.0 with a Custom Element CET deployed from a workspace:

```json
{
	"pageElementDefinition": {
		"type": "Widget",
		"widgetInstance": {
			"widgetConfig": {},
			"widgetInstanceId": "mvstations01",
			"widgetName": "com_liferay_client_extension_web_internal_portlet_ClientExtensionEntryPortlet_<companyId>_LXC_<yaml key, - as _>",
			"widgetPermissions": [{"actionIds": ["VIEW"], "roleName": "Guest"}, {"actionIds": ["VIEW"], "roleName": "Site Member"}, {"actionIds": ["VIEW"], "roleName": "Owner"}]
		}
	}
}
```

- **Without `widgetInstanceId` and `widgetPermissions`, the page renders the CET's `<script>` and `<link>` but not its tag**, for an administrator as well as for Guest, with no error: the element is defined and nothing appears. With both, the tag rendered. Which of the two is required was not isolated.
- The page's wrapper class names the widget (`lfr-layout-structure-item-com-liferay-client-extension-web-internal-portlet-clientextensionentryportlet-<companyId>-lxc-<key>`), which confirms the `widgetName` resolved, even when the tag is missing.

### Audiences and Element Variations (DXP 2026.Q3+)

Verified on 2026.Q4.1 (flag `LPD-85746` on), from the bundle's sources and live, with a script built for the MOEVE demo (`build_audiences.py`, not part of this template).

- **No REST API exists for either.** Audiences are saved by the Audiences portlet's action `/audiences/update_audiences_entry` (`audiencesEntryId` `0` to create, `externalReferenceCode`, `name`, `json` = the criteria `{"conjunction": "AND"|"OR", "rules": [...]}`, `groupERCs` = site ERCs for the scope). Variations are saved by the page editor portlet's `/layout_content_page_editor/save_layout_page_template_structure_rel_element_variation` (`elementVariation` JSON, `plid` of the **draft**), an upsert by ERC. Both need a signed-in session; take each action URL from the screen that renders it (it carries `p_auth` and `p_p_auth`; a URL built by hand answers `403`). The page editor's `editElementVariationsURL` screen lists every other URL (`addElementVariationURL`, `updateAudiencesPriorityURL`, `deleteElementVariationURL`) and the draft experience's ERC (`<page ERC>-draft-default`).
- **Audience IDs:** the list data set (`/o/frontend-data-set-taglib/app/data-set/<portlet>-audiencesEntries/...`) answers Basic auth but has no ERC; each edit screen shows `"audiencesEntryId":"<id>","externalReferenceCode":"<erc>"`.
- **Variations reach visitors only after the page is published** (the editor's `publishURL`): publishing copies them from the draft to the live layout (`LayoutLocalServiceWrapper$CopyLayoutCallable._copyLayoutPageTemplateStructureRelElementVariations`). A later `PUT` of the whole page through `headless-admin-site` kept them. The live page then carries `<meta content="<plid>:<experienceId>:<hash>" name="audiences-variations">` (attributes in that order).
- **`targetElement` is a CSS selector**, `.lfr-layout-structure-item-<element ERC> [data-lfr-editable-id="<id>"]`, so give page elements stable ERCs. Elements of the master page cannot be targeted.
- **`htmlMap` replaces the element's `innerHTML`; `jsMap` is the body of `function (element) {…}`**; both are maps by language ID, falling back to the default language. A link's `href` can only change through `jsMap`.
- **A custom attribute's rule key contains its JS URL**, `custom:/o/<cet>/<file>#<symbol>`. With `hashify` in the `audiencesCustomAttributes` CET (as Liferay's sample does), every rebuild changes the URL and orphans every rule that uses it, silently. Serve the file under a fixed name. Custom attributes accept only `eq`, `not_eq`, `includes` and `not_includes`; a `set` attribute must return a JS `Set`; the function may be async and is called once per rule.
- **Test without waiting for the right conditions:** `const {audiences} = await import('/o/frontend-js-audiences-web/__liferay__/index.js'); audiences.get()` lists the matched ERCs.

### Publishing and Collections (adds to "Page Specification Workflow (Draft and Publish)")

- **DXP 2026.Q4+: a page created over REST is not published until a PUT sends BOTH specifications with `status: "Approved"`.** After the create, the main spec reads `Draft` and the page answers `404` (signed in or not, nothing logged; the delivery API still returns it by friendly URL). Main `Approved` + `-draft` `Draft` left both `Draft`; the main spec alone answered `400`; both `Approved` published it (`200`), and reads back that way. Verified on 2026.Q4.1.
- **A Collection over a CMS structure cannot filter by category.** The object collection provider's configuration (`collectionSettings.collectionConfig`, `{"<vocabularyId>": ["<categoryId>"]}`) is stored, but applied only on its search index path; a definition with `enableObjectEntryVersioning` (every CMS structure, and it cannot be switched off: `PATCH` answers `500`) takes the path that turns each config key naming an object field into `<field> eq '<value>'`, ignoring categories. A MultiselectPicklist key there fails (`"Collection not allowed."`). Filter on a single Picklist or Boolean field, or map the values into the item and filter in the browser (2026.Q4.1, from bytecode and live).

## `liferay-managed-manage-form-containers`

### Object Validation Rules Behind a Form

- **A Form Container shows a failing object validation rule's own `errorLabel`**, not the generic "An error occurred while sending the form information.": the page reloads with the label in a red alert above the form, the values the visitor typed are kept, and nothing is stored. Verified on 2026.Q4.0 with `ddm` expression rules (`isEmailAddress(email)`, `match(documentNumber, "[0-9]{8}[A-Z]")`, `mobilePhone == "" OR match(...)`, `acceptTerms == true`, and a picklist compared by key, `documentType == "nie"`), both signed in and as Guest. `match` tests the whole value; a literal `+` is written `[+]`.
- **The alert is in the instance's default language, not the page's.** A rule with `errorLabel` in `en_US` and `es_ES` showed the English text on the `/es/` page, to Guest and to an administrator whose language is English. A REST write with `Accept-Language: es-ES` answered in Spanish. So on a site with more than one language, repeat each rule in the field fragments' browser checks, worded in the visitor's language, and keep the server rule as the guarantee for writes that skip the form (REST, imports, a replayed request). Keep the two in step: a browser check looser than the rule (lowercase letters, separators) lets the visitor through to the default-language alert. Normalize the value in the fragment before it posts.

## `liferay-managed-react-custom-elements`

### Wildcards in `urls` on Windows (adds to "`client-extension.yaml` — Assemble Block")

- **On Windows, a wildcard in `urls` or `cssURLs` is written with a backslash.** With `js/main.*.js`, the zip's `*.client-extension-config.json` said `urls=js\\main.<hash>.js`, and the page loaded `/o/<cx>/js\main.<hash>.js`. Browsers happen to read `\` as `/`, so it worked, but by accident. Copy the hashed files to fixed names after the build (a `postbuild` npm script; CRA runs it after `build`, and the workspace build runs both) and list `js/main.js` and `css/main.css`. Verified on 2026.Q4.0 with create-react-app; the cache is still busted by the `?t=<build timestamp>` Liferay appends. A CRA build also extracts the CSS imported by the entry into its own `css/main.<hash>.css`, which loads only when `cssURLs` lists it.
