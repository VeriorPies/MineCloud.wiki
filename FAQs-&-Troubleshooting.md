### How do I change the Minecraft server version?
The easiest way to change the Minecraft server version is to change the `MINECRAFT_SERVER_DOWNLOAD_URL` in `minecloud_configs/advanced_configs/custom-instance-init.ts`. There are some websites that collect the download links of older versions of Minecraft (ex: [MCVersion.net](https://mcversions.net/))  

### How do I add MODs to the server? / How do I use my old Minecraft world?
To customize your server (no matter is adding new MODs or your old Minecraft world):
  - Pack your server folder as `server.zip` (**make sure `server.jar` is at the top level of the zip file**)  and replace `minecloud_configs/server/server.zip`
  - In `minecloud_configs/MineCloud-Configs.ts`, set `DEPLOY_LOCAL_SERVER_EXECUTABLE = true`


### How do I interact with my server terminal?

The Game server is running in a [Screen](https://www.gnu.org/software/screen/) session. To interact with the server terminal, connect to the EC2 instance (either via EC2 AWS console or ssh), type `sudo screen -ls` to list out the screen session, and type `sudo screen -r` to enter the session. When done, use `Ctrl-a Ctrl-d` to exit the session.


### How do I modify MineCloud to host other Multiplayer games?

We place all of the common settings needed to host a multiplayer server under the `minecloud_configs` folder, these settings include "opening ports", "script to check current online user", "EC2 init settings" and "server's start/stop script".

### How do I make changes to my server after I've deployed it?

To make changes to the server files, connect to your EC2 instance with an SFTP client (ex: [WinSCP](https://winscp.net/eng/index.php)).   
The server folder is `/opt/minecloud/server`.


### How do I remove/uninstall MineCloud from my AWS account?
To remove MineCloud, delete the `MineCloud` stack in AWS CloudFormation and go to the AWS S3 console to delete the backup bucket. We also highly recommend checking the *EC2 Spot requests page* to make sure there isn't any dangling spot request. 