# Role: redhat.insights_image_builder.download

This role manages the build lifecycle completion. It supports polling build status until success, and downloading the completed image artifacts with automatic format detection.

## Action: `poll`
Blocks and polls the build status of a compose run until it succeeds, fails, or times out.

### Role Variables
* **`download_action`**: Must be set to `"poll"`.
* **`target_compose_uuid`**: The UUID of the compose to poll.
* **`poll_retries`** *(optional)*: Maximum poll retry iterations (default: `60`).
* **`poll_delay`** *(optional)*: Seconds to wait between polls (default: `30`).

---

## Action: `download`
Downloads the built image file from the temporary S3 storage.

### Role Variables
* **`download_action`**: Must be set to `"download"`.
* **`target_compose_uuid`**: The UUID of the compose to download.
* **`target_image_type`** *(optional)*: Override the image format (e.g., `guest-image`, `vsphere`). If omitted or empty, the role automatically queries the API to detect the correct format/extension dynamically.
* **`download_destination`**: Directory where the downloaded image will be saved (e.g., `"downloads/"`).

## Outputs
* Saves the downloaded image to `{{ download_destination }}/{{ compose_name }}-{{ target_compose_uuid }}.{{ extension }}`.
