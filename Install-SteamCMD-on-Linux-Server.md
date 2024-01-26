**_Official [Valve SteamCMD Wiki Guide](https://developer.valvesoftware.com/wiki/SteamCMD#Linux) for Reference_**

## Installing SteamCDM on your Linux Server
_This process is actually pretty easy, if all this server is doing is being a dedicated PalServer then there is no need to create a separate Steam user. If this server will have different functions then please follow the official SteamCMD guide linked above._

1. Login to your server and update its packages using root privileges
`sudo apt update && sudo apt upgrade -y`

2. Add the Multiverse Repository and x86 packages to your server by using the following commands back to back
`sudo add apt-repository multiverse` `sudo dpkg --add-architecture i386` `sudo apt update && sudo apt upgrade -y`

3. Install SteamCMD using the following command `sudo apt install steamcmd`

4. To run test if the install succeeded, enter into your shell `steamcmd` and you should enter the Steam application
![image](https://github.com/muhubi/PalWorldServer-Linux/assets/80275086/c7515e77-59c8-4519-b518-fce632cde8ef)

**_After Installing SteamCMD, follow this guide to [install PalServer](https://github.com/muhubi/PalWorldServer-Linux/wiki/Installing-PalServer-using-SteamCMD)_**