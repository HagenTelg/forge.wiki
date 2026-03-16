# Testing State Changes with a Local Archive Server

When adding new stations or extending existing state (such as merging new data with existing edits), it is highly recommended to test your changes against a temporary, local archive server before deploying to production. This prevents accidental overwrites or deletions on the live `aerodb-e` archive.

> [!WARNING]
> **Prerequisite:** Ensure you are working on your local, checked-out copy of the Forge repository. **Do not** perform these steps on the live `main` branch.

## Step 1: Configure the Local Archive
Create a temporary configuration file to dictate where your local server will store its data and establish its socket connection. 

Create a file (e.g., `local_archive.conf`) in any convenient directory and add the following configuration to route storage to the `/tmp` directory:

```ini
[archive]
storage_directory = "/tmp/forge-storage"
socket = "/tmp/forge-archive.sock"