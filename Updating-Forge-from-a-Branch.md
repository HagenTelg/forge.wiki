Step 1: Prep the Branches

Before touching the servers, make sure your code is staged correctly in Git.

    Merge your new changes into the main branch.

    Rebase the public branch to match: git checkout noaa-public followed by git rebase main.

    Push the updated noaa-public branch to the remote repository.

Step 2: Update the Web & Archive Servers (The UI)

This step will update aeroweb and aerodb-e, which is what allows you to see the stations.

    Log into the web/archive server.

    Run the update command:
    sudo systemctl start forge-update.service

    Verify: Check the live website. You should now be able to navigate to the stations and see the plots, but they will be completely empty.

Step 3: Update Forge Core (aeroproc)

Once the UI looks good, you can update the backend processing engine.

    Log into the aeroproc server as the user aerosol.

    Run the core update command:
    systemctl --user start update-forge-core.service

    Wait: This is the step that takes 30+ minutes due to aerodb-e's slow filesystem running its startup/recovery scan.

Step 4: Update the Scripts

While still on aeroproc and logged in as aerosol, you need to manually update the scripts and unit files.
In order to have permission to pull you may need to ssh this way:
    ssh -A aerosol@aeroproc 

    Navigate to the scripts directory:
    cd /aer/prg/forge/scripts

    Pull the latest code:
    git pull (Note: if it complains about unsafe directory permissions, follow the on-screen git instructions to add the exception, then try pulling again).

    Install the updated unit files:
    cd systemd
    ./install.py