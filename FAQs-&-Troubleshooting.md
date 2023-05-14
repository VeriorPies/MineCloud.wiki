### How do I change the Minecraft server version?
The easiest way to change the Minecraft server version is by changing the `MINECRAFT_SERVER_DOWNLOAD_URL` in `minecloud_configs\advanced_configs\minecraft-server-download-url.ts`. There are some websites that collect the download links of older versions of Minecraft (ex: [MCVersion.net](https://mcversions.net/))  

### How do I add MODs to the server? / How do I use my old Minecraft world?
To customize your server (no matter is adding new MODs or your old Minecraft world):
  - Pack your server folder as `server.zip` (**make sure the files are at the top level of the zip file**)  and replace `minecloud_configs/server/server.zip`
  - In `minecloud_configs/MineCloud-Configs.ts`, set `DEPLOY_LOCAL_SERVER_EXECUTABLE = true`
  - If needed, edit the server start up commands in `minecloud_configs/server/start_server.sh`
  - Run `npx cdk deploy` to deploy (**don't forget to clean up the dangling spot request if this's not your first time deploying!**)


### How do I interact with my server terminal?

The Game server is running in a [Screen](https://www.gnu.org/software/screen/) session. To interact with the server terminal:  
- connect to the EC2 instance (either via EC2 AWS console or ssh) 
- type `sudo screen -ls` to list out the screen session, and type `sudo screen -r` to enter the session. 
- When done, use `Ctrl-a Ctrl-d` to exit the session.


### How do I configure MineCloud to host other multiplayer games?

Please refer to the [Terraria server example](https://github.com/VeriorPies/MineCloud/tree/Terraria) for more information.  

### How do I make changes to my server after I've deployed it?

To make changes to the server files, connect to your EC2 instance with an SFTP client (ex: [WinSCP](https://winscp.net/eng/index.php)).   
The server folder is `/opt/minecloud/server`.


### How do I remove/uninstall MineCloud from my AWS account?
To remove MineCloud, delete the `MineCloud` stack in AWS CloudFormation and go to the AWS S3 console to delete the backup bucket. We also highly recommend checking the *EC2 Spot requests page* to make sure there isn't any dangling spot request. 

### My game server can't start (The game server keeps restarting and spamming messages in the Discord channel).  How can I debug it?  
When you are seeing repeated messages in Discord saying the server is on and off, this means MineCloud system service isn't able to start your game service by running `start_server.sh` and MineCloud service is trying to restart the game server.  
To debug the issue, you can connect to the EC2 instance, go to `/opt/minecloud/server` directory and run `sudo ./start_server.sh`. 
As long as you can start the server by running the `start_server.sh` script, the game server should spin up successfully on the machine start.  
