# servicenow-names

Names index for checking ServiceNow names before stating them: properties, roles, tables, fields, plugin ids, store
application scopes, application menus and script API names, read from a ServiceNow test instance, ServiceNow's
documentation (release families named in `SNAPSHOT`) and ServiceNow's type declarations.

- `names.tsv.gz`: one row per name (`name`, `kind`, `scope`, `on_instance`, `docs`, `info`, `description`, `doc_paths`).
- `names-local.tsv.gz`: names read by hand on the test instance that the export does not carry (records, fields of
  tables outside the field export), same columns, each with the date read. A `names.tsv` row wins, unless only this
  file has the name on the instance.
- `fields.tsv.gz`: every field of the instance (`table`, `field`, `type`, `reference`, `label`).
- `menus.tsv.gz`: application menus and their modules.
- `apis.tsv.gz`: script API names (`name`, `kind`, `status`, `source`, `scope`): classes, client objects and their
  methods, `declared` in the type declarations of @servicenow/glide or `documented` on the docs page in `source`. A
  declared row names no page: read its api-reference page before recommending the method. `scope` is `global` on a
  class or method the documentation gives for global scripts only, not for a scoped application; an empty `scope`
  says nothing about the row.
- `facts/<area>.tsv.gz`: what the instance holds per area (role contents, property values, shipped flows, tables,
  choices, names the docs state that the instance does not have), each file's first line naming the release and date.

`names.py` and `facts.py` in the servicenow-dev skill clone this repository once and read it offline. A name found here exists; a
name not found is not proof that it does not exist in another release or product. Generated, do not edit by hand.

## Sources and licences

Names, labels and settings come from a ServiceNow test instance (instance metadata). Names, page paths and short
excerpts come from ServiceNow's documentation (github.com/ServiceNow/ServiceNowDocs, Apache License 2.0); the declared
API names come from the npm package @servicenow/glide (MIT License). `NOTICE.md` holds both licence notices and says
what was taken from each source; `LICENSE-Apache-2.0.txt` is the full text of the Apache License 2.0. Names that users
of the test instance made there, and identifiers of the instance itself, are left out.
