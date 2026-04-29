```markdown
# Troubleshooting & Execution Guide: `forge-vis-access`

This document serves as a reference guide for running the `forge-vis-access` tool on the `aeroweb` (or `aero`) servers and troubleshooting common execution errors. 

## 1. System Context & Setup
The `forge-vis-access` tool manages user access to visualization data for various stations (including shared radiation stations). 

**Key Locations:**
* **Virtual Environment:** `/opt/forge/venv/`
* **Executable Path:** `/opt/forge/venv/bin/forge-vis-access`
* **Configuration Directory:** `/opt/forge/forge/vis/`
* **Settings File:** `/opt/forge/forge/vis/settings.toml` (where alert emails are configured)

## 2. Standard Execution Instructions

To successfully run the tool, you must navigate to the correct directory and use `sudo` combined with the absolute path to the virtual environment's executable.

**Step-by-Step:**
1. Log in to `aeroweb`.
2. Navigate to the configuration directory (required for `dynaconf` to read the settings):
   ```bash
   cd /opt/forge/forge/vis/
   ```
3. Run your desired command using `sudo` and the absolute path:
   ```bash
   sudo /opt/forge/venv/bin/forge-vis-access list
   ```

### Common Commands:
* **List Users:** `sudo /opt/forge/venv/bin/forge-vis-access list`
* **Grant Access (Standard Station):** `sudo /opt/forge/venv/bin/forge-vis-access grant --user=$ID $STATION`
* **Grant Access (Shared Station - Radiation Only):**
    `sudo /opt/forge/venv/bin/forge-vis-access grant --user=$ID $STATION radiation-*`

*Note: For shared stations, failing to append `radiation-*` will grant the user full read/write access to all station data, rather than just radiation data.*

---

## 3. Common Errors & Solutions

### Error 1: Missing Authentication Settings
**Error Log:** `AttributeError: 'Settings' object has no attribute 'AUTHENTICATION'`
* **Cause:** You are running the command from the wrong folder. The tool uses `dynaconf`, which looks for configuration files (like `settings.toml` or `.secrets`) in your *current working directory*.
* **Solution:** Change your directory to where the settings live before running the tool:
    ```bash
    cd /opt/forge/forge/vis/
    ```

### Error 2: Typo in Configuration File
**Error Log:** `dynaconf.vendor.toml.decoder.TomlDecodeError: Unbalanced quotes (line X column Y)`
* **Cause:** A syntax error in `settings.toml`. This frequently happens when a team member manually edits the file to add their email to the notification list but forgets to close a quotation mark (e.g., `"soldo@example.com` instead of `"soldo@example.com"`).
* **Solution:** Open the file using a text editor like `nano`, navigate to the specified line, fix the missing quote, and save:
    ```bash
    nano settings.toml
    ```

### Error 3: Database Permission Denied
**Error Log:** `psycopg2.OperationalError: could not connect to server: Permission denied ... Is the server running locally and accepting connections on Unix domain socket "/var/run/postgresql/.s.PGSQL.5432"?`
* **Cause:** The tool is attempting to communicate with the local PostgreSQL database, but your standard user account does not have the operating system permissions to access the PostgreSQL Unix domain socket.
* **Solution:** You must execute the tool with elevated administrator privileges using `sudo`.

### Error 4: Sudo Cannot Find the Command
**Error Log:** `sudo: forge-vis-access: command not found`
* **Cause:** Even if your Python virtual environment `(venv)` is active, using `sudo` temporarily switches you to the root user profile, which strips your `$PATH` variables. The root user does not know where the virtual environment is.
* **Solution:** Pass the absolute path of the executable to `sudo` so it doesn't have to search for it:
    ```bash
    sudo /opt/forge/venv/bin/forge-vis-access <command>
    ```
```