# servicenow-names

Names index for checking ServiceNow names before stating them: properties, roles, tables, fields, plugin ids, store
application scopes and application menus, read from a ServiceNow test instance and ServiceNow's documentation
(release families named in `SNAPSHOT`).

- `names.tsv.gz`: one row per name (`name`, `kind`, `scope`, `on_instance`, `docs`, `info`, `description`, `doc_paths`).
- `fields.tsv.gz`: every field of the instance (`table`, `field`, `type`, `reference`, `label`).
- `menus.tsv.gz`: application menus and their modules.

`names.py` in the servicenow-dev skill clones this repository once and reads it offline. A name found here exists; a
name not found is not proof that it does not exist in another release or product. Generated, do not edit by hand.
