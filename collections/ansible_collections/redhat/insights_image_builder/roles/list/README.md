# Role: redhat.insights_image_builder.list

This role queries details about distributions, blueprints, and compose runs.

## Role Variables
* **`list_action`**: Action selector. Options:
  * `"distributions"`: Lists RHEL versions supported by Image Builder.
  * `"blueprints"`: Lists saved blueprints, versions, and descriptions.
  * `"composes"`: Lists recent composes, statuses, types, and build dates.
