# Testing Guide: Local Forge Archive Server & State Modifications

This guide outlines the process for testing modifications to existing state (such as adding or merging stations) using a local instance of the `forge-archive-server`. 

> **⚠️ IMPORTANT:** All steps below should be performed on your **local checked-out copy** of Forge. Do not modify the "live" main copy when adjusting state paths for this test.

## Prerequisites
* A local branch/checkout of the Forge repository.
* Terminal access.

---

## Step 1: Configure the Local Archive Server
First, you need to create a temporary configuration file to run a separate archive server.

1. Create a configuration file in any directory (e.g., `archive-config.ini`).
2. Add the following configuration block:
   ```ini
   [archive]
   storage_directory = "/tmp/forge-storage"
   socket = "/tmp/forge-archive.sock"
   ```

## Step 2: Start the Archive Server
Open your first terminal and start the server manually using the configuration file you just created:

```bash
forge-archive-server --debug 
```
*(Leave this terminal running in the background).*

## Step 3: Set Up Your Test Environment
Open a **second terminal** to execute your test commands.

1. Export the archive socket path to match your configuration:
   ```bash
   export FORGE_ARCHIVE=unix:/tmp/forge-archive.sock
   ```

2. Modify the state paths in your local code. Since you are extending *existing* state (rather than creating entirely new state, which could just be deleted before deployment), point the state file to a temporary location. 
   *For example, update your code to reflect:*
   ```python
   STATE_FILE = "/tmp/grad_basemod"
   ```

## Step 4: Prepare Existing Edits (Merge Scenarios Only)
If you are testing stations that will merge with ones that already have existing edits, you must pull in the current data *before* running the merge script.

1. Copy the existing edits from `aerodb-e` to your temporary storage:
   ```bash
   cp /data/archive/edits/STN/*.nc /tmp/forge-storage/
   ```

## Step 5: Execute the Scripts
With your environment variables set and data in place, run your scaling and modification scripts:

```bash
./radiation_scaled sfx
./grad_basemod
```

## Step 6: Verify and Inspect
Once the scripts complete, verify that the state modifications and merges were successful. You can do this in two ways:

* **Manual File Inspection:** Check the raw edit files and data generated in your temporary storage directory (`/tmp/forge-storage`). 
  * *Note for Merges:* Explicitly verify that the `grad_basemod` script did not overwrite or delete any of the existing edits you copied over in Step 4.
* **Visual Inspection:** Start your local web instance using the same archive config to confirm things look correct in the UI:
  ```bash
  forge-vis
  ```