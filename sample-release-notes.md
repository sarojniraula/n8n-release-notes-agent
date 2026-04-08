Release Notes: n8n@2.3.0

This release includes a total of 75 commits, with various improvements and bug fixes.

**Features**

* feat(Form Node): Dynamic attributes in form editor (#23433)
* feat(editor): Add/remove files in editing ChatHub chat message (#23541)
* feat(Data Table Node): Add data table crud operations to data table node (#22951)
* feat(core): Introduce WorkflowHistory compaction service (#23238)
* feat(core): Use draft sub-workflow version for manual execution, published for production (#23166)
* feat(ai-builder): Improve generation across data_transformation category (#23609)
* feat: Use hardended docker images (#23480)
* feat(API): Add patch method for credentials public API (#23431)
* feat(Weaviate Node): Hybrid Search Support (#23252)

**Bug Fixes**

* fix(core): Use Redis prefix everywhere (no-changelog) (#23366)
* fix(core): Validate missing `code` param in Code node (#23405)
* fix(Stripe Trigger Node): Add Stripe signature verification (#22764)
* fix(editor): Remove arbitrary maxlength restriction from data table nodes (#23242)
* fix(editor): Fix chat message action icons visibility in dark mode (#23444)
* fix(editor): Add `defaultLocale` to public settings (#23134)
* fix(Github Node): Handle binary data in all modes by converting to base64 (#23497)
* fix: Return null if no last successful execution exists instead of 404 (#23720)

**Refactors**

* refactor(core): Tighten typing for Python runner (#23537)
* refactor(core): Remove 'beginTransaction' parameter from withTransaction (#23449)
* refactor(core): Rework how credential access is checked on Chat hub (#23519)
* refactor(core): Remove flat format for binary data (#23580)

**Breaking Changes**

* No breaking changes were detected in this release.

**Documentation/CI**

* ci: Codecov bundle analysis (#23500)
* ci: Manual workflow for releases (#23757)
* ci: Use App token for release (#23761)
* ci: Adjusts playwright test shards and command (#23768)

**Other Changes**

* chore(editor): Add chatgpt/llm as a reported source option on the survey (#23484)
* chore(core): Add linting rule to prevent null DI issues (#23478)
* chore(core): Streamline runner debugging (#23854)
* fix(editor): Fix VersionUpdateCTA disabled state (#23722)

This release includes various improvements and bug fixes, with a focus on features, refactors, and documentation.
