# Enterprise Ansible Collection for RHEL Image Builder

This directory contains a complete, production-grade Ansible Collection named **`redhat.insights_image_builder`** designed to orchestrate and manage your customized OS image builds on the Red Hat Insights Image Builder platform.

It is structured strictly in accordance with Red Hat's Ansible Collection conventions and uses **certified core modules** to interact with the API endpoints.

## Features & Parallel Orchestration

*   **Concurrency by Default**: Status polling and image downloading tasks run **in parallel** using Ansible's native host orchestration engine. When building multiple images, they will poll concurrently and download immediately upon individual completion (no sequential waiting).
*   **Zero Warning Execution**: Structured to run cleanly with zero inventory parsing warnings or reserved variable collisions.

## Directory Structure

*   `ansible.cfg` — Local configuration defining collection resolution paths and default YAML output callbacks.
*   `hosts` — Minimal local inventory file mapping `localhost` to suppress Ansible parser warnings.
*   `group_vars/all/` — **(Production Standard)** Global variables and credentials. Ansible loads these automatically for all hosts:
    *   `vars.yml` — Decoupled build profile templates (Minimal S3, AWS AMI, Azure VHD, GCP Google Compute).
    *   `vault.yml` — Encrypted credentials (user offline token or service account keys).
*   `collections/ansible_collections/redhat/insights_image_builder/` — The Core Collection:
    *   `galaxy.yml` — Collection build metadata.
    *   `roles/auth/` — Role: Handles SSO authorization and exports `insights_access_token`.
    *   `roles/list/` — Role: Handles listing `distributions`, `blueprints`, and `composes` (including raw and friendly image formats).
    *   `roles/create/` — Role: Handles scheduling builds (`compose` or `compose_from_blueprint`) dynamically routing upload requests based on format config.
    *   `roles/download/` — Role: Handles status check `poll` loops and `download` steps.
    *   `roles/delete/` — Role: Handles deleting a `blueprint`, a `compose`, or executing history `cleanup`.
*   `build_image.yml` — Playbook: Trigger, poll, and download in a single execution.
*   `create_blueprint_lifecycle.yml` — Playbook: Create/Save blueprint, trigger build, wait/poll, and download in a single execution.
*   `build_from_blueprint.yml` — Playbook: Trigger build from blueprint and download output.
*   `trigger_build.yml` — Playbook: Trigger build only and exit immediately.
*   `download_image.yml` — Playbook: Download an existing completed compose run.
*   `manage_blueprints.yml` — Playbook: List or delete saved blueprints.
*   `manage_composes.yml` — Playbook: List, delete, or clean up composes.
*   `info.yml` — Playbook: Fetch supported RHEL distributions.
*   `backup/` — Holds the old legacy playbook files.

---

## Variable Profiles & Target Destinations

The collection configuration in `group_vars/all/vars.yml` supports multiple advanced targets. Open the file to choose and customize your deployment:

### 1. Standard Local Download (`aws.s3`)
*   **Purpose**: Builds standard virtualization formats (`guest-image` (QCOW2), `image-installer` (ISO), `vsphere` (VMDK)) and uploads them to a temporary Red Hat S3 bucket.
*   **Usecase**: Perfect for downloading the built OS images directly to your local environments or hypervisors using the `download` action.

### 2. AWS Shared AMI Target (`aws`)
*   **Purpose**: Builds Amazon Machine Images (`ami`) and automatically uploads them to your AWS account.
*   **Parameters**: You must provide a list of 12-digit AWS account IDs under `share_with_accounts` in `upload_options`.

### 3. Microsoft Azure VHD Target (`azure`)
*   **Purpose**: Builds Azure virtual hard disks (`vhd`) and automatically registers them within your Azure Resource Group.
*   **Parameters**: Requires Azure subscription and tenant details (`tenant_id`, `subscription_id`, `resource_group`, and `hyper_v_generation`).

### 4. Google Cloud Platform Image Target (`gcp`)
*   **Purpose**: Builds Google Compute Images (`gcp`) and shares them with Google accounts, groups, or service accounts.
*   **Parameters**: Pass Google account identities (e.g. `user:my-gcp-user@gmail.com`) under `share_with_accounts` in `upload_options`.

---

## Getting Started

### 1. Configure Credentials (Ansible Vault)
Add your credentials (offline SSO token or service account client ID/secret) to `group_vars/all/vault.yml`. Then, encrypt the secrets:
```bash
ansible-vault encrypt group_vars/all/vault.yml
```

### 2. Choose Your Build Profile
Open `group_vars/all/vars.yml` and swap between the templates by simply **uncommenting** the profile you want to build and **commenting out** the others.

---

## Playbook Execution Commands

### Trigger, Wait, and Download Image (Single Execution)
```bash
ansible-playbook build_image.yml --ask-vault-pass
```

### Save Blueprint, Build, and Download (Complete Lifecycle)
```bash
ansible-playbook create_blueprint_lifecycle.yml -e "blueprint_name=rhel9-prod-web-server" --ask-vault-pass
```

### Trigger Build from Blueprint and Download Image
*   **Automatic format resolution:**
    ```bash
    ansible-playbook build_from_blueprint.yml -e "blueprint_uuid=<BLUEPRINT_UUID>" --ask-vault-pass
    ```
*   **Explicit image type:**
    ```bash
    ansible-playbook build_from_blueprint.yml -e "blueprint_uuid=<BLUEPRINT_UUID> image_type=guest-image" --ask-vault-pass
    ```

### Trigger Build Only
```bash
ansible-playbook trigger_build.yml --ask-vault-pass
```

### Download Existing Completed Image Build
Downloads the completed image build(s) directly. The image formats/extensions (e.g. QCOW2, VMDK, ISO) are automatically resolved by querying the API for each compose ID:
```bash
ansible-playbook download_image.yml -e "compose_uuid=uuid1,uuid2" --ask-vault-pass
```

### List Saved Blueprints
```bash
ansible-playbook manage_blueprints.yml -e "manage_action=list_blueprints" --ask-vault-pass
```

### Delete Saved Blueprint(s)
Supports a single UUID or a comma-separated list of UUIDs:
```bash
ansible-playbook manage_blueprints.yml -e "manage_action=delete_blueprint blueprint_uuid=uuid1,uuid2" --ask-vault-pass
```

### Clean Up Blueprints
```bash
ansible-playbook manage_blueprints.yml -e "manage_action=cleanup_blueprints" --ask-vault-pass
```

### Download Saved Blueprint Configuration JSON
Fetches the full declarative JSON config file for any blueprint from the server:
```bash
ansible-playbook download_blueprint.yml -e "blueprint_uuid=<BLUEPRINT_UUID>" --ask-vault-pass
```

### List Recent Build Composes
```bash
ansible-playbook manage_composes.yml -e "manage_action=list_composes" --ask-vault-pass
```

### Delete Compose Run(s)
Supports a single UUID or a comma-separated list of UUIDs:
```bash
ansible-playbook manage_composes.yml -e "manage_action=delete_compose compose_uuid=uuid1,uuid2" --ask-vault-pass
```

### Clean Up Composes History
```bash
ansible-playbook manage_composes.yml -e "manage_action=cleanup_composes" --ask-vault-pass
```

---

## Declarative Image Definitions & Examples

Under the `examples/` directory, you will find ready-to-use template examples that illustrate how to configure and structure image builds declaratively:

1.  **[standard.yml](file:///Users/sreenichenna/.gemini/antigravity/scratch/ansible-image-builder/examples/definitions/standard.yml)**: Demonstrates typical VM and virtualization host builds (QCOW2/VMDK) with custom filesystem sizes and package lists (diagnostic tools, web stacks).
2.  **[openscap.yml](file:///Users/sreenichenna/.gemini/antigravity/scratch/ansible-image-builder/examples/definitions/openscap.yml)**: Highlights security-hardened server configurations conforming to the OpenSCAP CIS level-2 profile.
3.  **[public-cloud.yml](file:///Users/sreenichenna/.gemini/antigravity/scratch/ansible-image-builder/examples/definitions/public-cloud.yml)**: Provides upload options and sharing details for direct deliveries to AWS (AMI), Microsoft Azure (VHD), and Google Cloud Platform (GCP).

### Run Multiple Image Builds from Definitions
Natively trigger and orchestrate multiple declarative image definitions using the main `build_image.yml` (build, poll, download) or `trigger_build.yml` (trigger only) playbooks:
```bash
# Trigger, poll status, and download all defined images
ansible-playbook build_image.yml -e "definitions_file=examples/definitions/standard.yml" --ask-vault-pass

# Trigger builds only for all defined images and exit immediately
ansible-playbook trigger_build.yml -e "definitions_file=examples/definitions/standard.yml" --ask-vault-pass
```
