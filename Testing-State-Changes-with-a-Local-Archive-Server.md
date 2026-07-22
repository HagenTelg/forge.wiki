## **Testing Forge Locally**

This guide outlines the exact sequence to format, ingest, edit, and visualize station data in the Forge ecosystem.

## Phase 0: Pre-Process the Raw Data

Before touching the Forge tools, your raw data files must perfectly match the system's strict expectations.

**Format the Timestamps:** 

Open your raw data file (e.g., in Excel, Python, or a text editor) and convert any custom datetime strings (like 4/6/26 0:01) into the standard 24-hour SQL format:

   *Expected Format: YYYY-MM-DD HH:MM:SS (e.g., 2026-04-06 00:01:00).*

   **Name the File Correctly:**
   The filename must match the ingest regex.

   *Expected Format: radsys.[station].[YYYY][MM][DD].csv (e.g., radsys.clamps3.20260406.csv).*

   **Stage the File One Level Deep:** 
   The ingest script only searches exactly one subfolder deep, and that folder must be a valid year.

   *Expected Path: /Users/soldo/Documents/tmp/2026/radsys.clamps3.20260406.csv*

## Phase 1: Stand Up the Core Infrastructure

The order of operations is critical. The master server must create the socket before any other program tries to connect.

   **Start the Master Archive Server (Terminal 1):**
   
	forge-archive-server --socket /var/lib/forge/archive/forge-archive.sock --debug

**Start the Updater Daemon (Terminal 2):**
    This daemon sits in the background waiting for raw data and edit rules.

    forge-archive-edited-updater --server-socket /var/lib/forge/archive/forge-archive.sock --control-socket /Users/soldo/Documents/tmp/update-control.sock --state-path /Users/soldo/Documents/tmp/forge-state --debug

## Phase 2: Ingest the Raw Data

Now we feed the formatted ingredients into the system.

**Run the Ingest Script (Terminal 3):**
Point the script to the parent directory containing your year folder (do not point it directly at the year folder or the file).
NOTE: All scripts must be run in the same directory as settings.toml.By default this is located in "forge/forge-vis"

    /Users/soldo/Documents/forge-scripts/ingest/radiation_scaled brw /Users/soldo/Documents/tmp/brw

## Phase 3: Compile the Edit Rules


   Add your edit instructions for clamps3 to your configuration file (e.g., surfmod.dat).

   Run the Compiler (Terminal 3):
    Always use the ignore flag so it doesn't skip the file based on the last-modified timestamp.
    Bash

    ./grad_mod --ignore-modified

   *(Behind the scenes: The moment this finishes, the Updater Daemon in Terminal 2 will wake up, see the new raw data, see the new edit rules, and build the edited/2026/ folder).*

## Phase 4: Apply the edits
This is optional, but if you would like to apply edits from grad_mod you must run this script...

forge-archive-put /var/lib/forge/archive/data/brw/raw/2026/*.nc

## Phase 4: Launch the Visualizer

The dashboard relies on a settings.toml. You must launch the visualizer from the exact directory where that file lives so it can find it.

   **Navigate to the Config Directory (Terminal 4):**

    cd /Users/soldo/Documents/forge/forge/vis

   **Start the Visualizer:**
    Explicitly pass the configuration file.
    
    forge-vis --archive-socket /var/lib/forge/archive/forge-archive.sock --config settings.toml --debug

   **View the Dashboard:**

   Open your web browser and go to http://127.0.0.1:8000.

   Ensure settings.toml actually grants your local IP access to clamps3.

   Toggle between the "Raw" and "Clean" data profiles to verify your edits were applied.
