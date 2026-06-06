# Ansible Collection: redhat.insights_image_builder

This collection contains a suite of Ansible roles to interact with the Red Hat Insights Image Builder API. It enables you to automate the lifecycle of building, polling, downloading, and cleaning up customized Red Hat Enterprise Linux (RHEL) OS images.

## Collection Roles

The collection features five specialized roles:

1. **[auth](roles/auth/)**: Handles Single Sign-On (SSO) authentication with Red Hat Portal and registers the temporary access token (`insights_access_token`).
2. **[create](roles/create/)**: Handles triggering new image composes. Natively supports single configuration builds, triggering from pre-saved blueprints, and loading multi-build definitions dynamically from a file.
3. **[download](roles/download/)**: Handles polling build statuses and downloading completed image files. Features dynamic format/extension detection based on the API response.
4. **[list](roles/list/)**: Queries distribution details, recent compose history, and saved blueprints.
5. **[delete](roles/delete/)**: Handles deleting saved blueprints, removing recent compose runs, and cleaning up historical composes.

## Usage

For detailed instructions and playbooks, refer to the main repository [README.md](../../../../../../README.md).
