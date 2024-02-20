_**Due to the memory leak issues in PalServer, the best way to help mitigate the issue is to restart the application and/or reboot the server. This page goes over how to (1) terminate the PalServer-Linux application, (2) reboot the server, and (3) run the `PalServer_upate_run.sh` script**_

## Editing `crontab -e` to Terminate PalServer-Linux and Reboot the Server
1. Using the terminal enter the following command `sudo crontab -e` and press enter. Since this command requires root/sudo privileges please enter your root password and then press enter.
2. The following window will open in your terminal, using your text editor of choice, if you did not select one it will prompt you to select one (this guide will use nano)
<img width="837" alt="image" src="https://github.com/muhubi/PalWorldServer-Linux/assets/80275086/c2800bad-34ea-4a19-9776-040bf0131bc7">

3. The first line in white tells the server to run the command `pkill PalServer-Linux` at 0500 UTC. Crontab commands default to UTC, so convert as needed.
4. The second line in white tells the server to reboot 1 minute later using the `/sbin/shutdown -r +1` command
5. Lines 3-8 are repeats of lines 1-2, but with different times. Refer to the following link for [cronjob command formatting](https://www.cherryservers.com/blog/how-to-use-cron-to-automate-linux-jobs-on-ubuntu-20-04#understand-cron-job-syntax)
6. Press [ctrl+x] to exit, then press [Y] to confirm the changes to the crontab file, then press [Enter] to save the file.

## Running the `PalServer_update_run.sh` script after reboot to start PalServer-Linux
_This section refers to the [PalServer_update_run.sh](https://github.com/muhubi/PalWorldServer-Linux/blob/76e87e5829ba1beb1a40b6f2746decd3fa99f059/Shell%20Scripts/PalServer_update_run.sh) script in this repo_

1. Download the [PalServer_update_run.sh](https://github.com/muhubi/PalWorldServer-Linux/blob/76e87e5829ba1beb1a40b6f2746decd3fa99f059/Shell%20Scripts/PalServer_update_run.sh) script and place in the desires directory of the server.
2. Using the terminal enter the following command `sudo nano/etc/crontab` and press enter. Since this command requires root/sudo privileges please enter your root password and then press enter.
3. The following window will open in your terminal, using your text editor of choice, if you did not select one it will prompt you to select one (this guide will use nano)
<img width="831" alt="image" src="https://github.com/muhubi/PalWorldServer-Linux/assets/80275086/e62d21c4-95ae-4f25-be57-6cd3d8ab2324">

4. At the bottom of the file, add the following command `@reboot [username] ~/[Directory]/PalServer_update_run.sh`. Make sure to enter the username of the home user where the script lives, it does not need to be the root user (note how my example uses my username "muhubi"). Enter the path and the script name (note: my script in my server was named before I renamed it on GitHub).
5. Press [ctrl+x] to exit, then press [Y] to confirm the changes to the crontab file, then press [Enter] to save the file.