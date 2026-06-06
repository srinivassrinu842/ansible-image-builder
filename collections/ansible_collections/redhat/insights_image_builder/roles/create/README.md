# Role: redhat.insights_image_builder.create

This role handles triggering new image builds on Red Hat Insights Image Builder. It supports raw composes from parameters, triggering builds from pre-saved blueprints, and loading multi-build configurations dynamically from a file.

## Action: `compose`
Triggers one or more compose runs.

### Role Variables
* **`create_action`**: Must be set to `"compose"`.
* **`definitions_file`** *(optional)*: Path to a YAML file containing multiple image definitions. If provided, the role loads the file and builds all defined images.
* **`image_distribution`** *(required if definitions_file is omitted)*: The RHEL distribution (e.g., `"rhel-94"`).
* **`image_architecture`** *(optional)*: CPU architecture (default: `"x86_64"`).
* **`image_name_suffix`** *(required if definitions_file is omitted)*: String appended to the image name.
* **`image_formats`** *(required if definitions_file is omitted)*: List of formats to build. Example:
  ```yaml
  image_formats:
    - name: "QCOW2 Guest Image"
      type: "guest-image"
      upload_type: "aws.s3"
      upload_options: {}
  ```
* **`image_customizations`** *(optional)*: Dict of customizations (packages, users, timezone, firewall, etc.).

---

## Action: `compose_from_blueprint`
Triggers one or more composes using a pre-saved Blueprint UUID.

### Role Variables
* **`create_action`**: Must be set to `"compose_from_blueprint"`.
* **`target_blueprint_uuid`**: The UUID of the saved blueprint.
* **`target_image_type`** *(optional)*: Comma-separated list of formats to trigger. If omitted or empty, triggers all image formats configured in the blueprint.

---

## Action: `create_blueprint`
Creates and saves a new blueprint configuration specification on the Console.redhat.com platform for future usage.

### Role Variables
* **`create_action`**: Must be set to `"create_blueprint"`.
* **`target_blueprint_name`**: The name of the blueprint to save.
* **`target_blueprint_description`** *(optional)*: The description of the blueprint.
* **`image_distribution`**: RHEL distribution.
* **`image_architecture`** *(optional)*: CPU architecture (default: `"x86_64"`).
* **`image_formats`**: List containing the blueprint's output target format (e.g. guest-image, vsphere, etc.).
* **`image_customizations`** *(optional)*: Dict of customizations.

## Outputs
* **`active_composes`**: A list of triggered compose runs, which can be passed directly to the `download` role. Each item has:
  * `id`: The compose UUID.
  * `name`: The compose name.
  * `format`: The image type format.
