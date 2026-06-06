# Role: redhat.insights_image_builder.delete

This role handles removing resources and cleaning up histories.

## Role Variables
* **`delete_action`**: Action selector. Options:
  * `"blueprint"`: Deletes a saved blueprint. (requires `target_blueprint_uuid`).
  * `"compose"`: Deletes a compose run history item. (requires `target_compose_uuid`).
  * `"cleanup"`: Automatically deletes historical composes in bulk. Uses `cleanup_filter` (options: `failed` or `all`).
