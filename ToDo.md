# Functionality
* Think about `@apiChangelog`[#141](https://github.com/apidoc/apidoc/issues/141)
* ADD response headers e.g. `@apiSuccessHeader (Success 201) {type} fieldname Some text.` [#139](https://github.com/apidoc/apidoc/issues/139)
* Think about adding `@apiSuccessDescription` and `@apiErrorDescription` [#138](https://github.com/apidoc/apidoc/issues/138)
* Add `apiAuthor` (local) and/or global setting in `apidoc.json`
* Ouput a warning on duplicate `@apiName`
* Revisit silent / verbose CLI parameter, default output should show only needed informations
* :ok: ~~Extend `@apiExample` with an optional type (e.g. JS, CURL, Ruby, ...) and add different views in the template~~
* Add `@apiDocument {(before|after}:group} [Nav-Title] Description`
* Add ability for file inclusion in all Description fields, e.g. `@./dir/file.md`
* Remove: package.js apidoc entries (not needed if `@apiDocument` is implemented)
* Fix: sorting "compare with prevoius" list is wrong.
* :ok: ~~Simple call of API-Methods from generated documentation (but iam not 100% sure about that)~~
* Code Review
* Check if `@apiParamTitle` should be global function or local with versioning, at the moment it is global
* :ok: ~~Multiple Structure usage~~
* Simplify define and usage of structures, only one define and usage is necessary:
  * @apiDefineStructure, @apiDefineErrorStructure, @apiDefineSuccessStructure -> @apiDefine
  * @apiStructure, @apiErrorStructure, @apiSuccessStructure -> @apiUse
* Role based parameters and return data (for admins, for endusers)
* Simplify @apiName and @apiGroup with autofill from @api

# Parser
* Check to replace parser engine with [jison](https://github.com/zaach/jison)

# Improve Template
* Better navigation for many navpoints
* Parameter enhancement:
  * :ok: ~~Markdown integration in multiline Descriptions~~
  * Include or reference of big example files (clearer reduced source code)