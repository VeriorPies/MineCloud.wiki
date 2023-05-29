### How do I configure MineCloud to host other multiplayer games?

Please refer to the [Terraria server example](https://github.com/VeriorPies/MineCloud/tree/Terraria) for more information.  


### How do I change the Minecraft server version?
_(Note: this is only for vanilla Minecraft)_  
The easiest way to change the Minecraft server version is by changing the `MINECRAFT_SERVER_DOWNLOAD_URL` in `minecloud_configs\advanced_configs\minecraft-server-download-url.ts` before deploying.     
There are some websites that collect the download links of older versions of Minecraft (ex: [MCVersion.net](https://mcversions.net/))   


### How do I interact with the game server terminal?

The Game server is running in a [Screen](https://www.gnu.org/software/screen/) session. To interact with the server terminal:  
- Connect to the EC2 instance (either via EC2 AWS console or ssh) 
- Type `sudo screen -ls` to list out the screen session, and type `sudo screen -r` to enter the session 
- When done, use `Ctrl-a Ctrl-d` to exit the session.

### How to deploy Minecraft server with Mods? / How to deploy my old Minecraft worlds?
To spin up MineCloud with a custom server (no matter with MODs or the old Minecraft worlds):
  - Pack the server folder as `server.zip` (**make sure the files are at the top level of the zip file**)  and replace `minecloud_configs/server/server.zip`
  - In `minecloud_configs/MineCloud-Configs.ts`, set `DEPLOY_LOCAL_SERVER_EXECUTABLE = true`
  - If needed, edit the server start-up commands in `minecloud_configs/server/start_server.sh`
  - Run `npx cdk deploy` to deploy (**don't forget to clean up the dangling spot request if this's not your first time deploying!**)


### How do I change the Java version?  
MineCloud [install Java using yum](https://github.com/VeriorPies/MineCloud/blob/9b4d7edee351a5d3b8fcb191d34ae4f6f00a586b/minecloud_configs/advanced_configs/custom-instance-init.ts#L16). 
 
Here is some useful info for changing the installed Java version:  
- [Amazon Corretto 8 Installation Instructions](https://docs.aws.amazon.com/corretto/latest/corretto-8-ug/amazon-linux-install.html)
- [Amazon Corretto 11 Installation Instructions](https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/amazon-linux-install.html)
- [Amazon Corretto 17 Installation Instructions](https://docs.aws.amazon.com/corretto/latest/corretto-17-ug/amazon-linux-install.html)
- [Basic Yum Commands and how to use them](http://yum.baseurl.org/wiki/YumCommands.html)


### How do I make changes to my server after I've deployed it?

To make changes to the server files, connect to your EC2 instance with an SFTP client (ex: [WinSCP](https://winscp.net/eng/index.php)).   
The server folder is `/opt/minecloud/server`.  
#### Step-by-Step Guide:  
- Download and install [WinSCP](https://winscp.net/eng/index.php)
- Install [PuTTY](https://www.putty.org/) (which should come with `PuTTY Key Generator`)
- Setup key pair:  
    - Open `PuTTY Key Generator` and click "Generate". When done, you should see your public key in the "Public key for pasting into OpenSSH authorized_keys" field
    - Turn on your EC2 instance, connect to the instance terminal via the AWS web console
    - Type `sudo nano .ssh/authorized_keys` to edit. Copy and paste in the public key from the "Public key for pasting into OpenSSH authorized_keys" field as a new line and `ctrl+x` to save the file.  
    - In `PuTTY Key Generator`, click "Save private key" to save your private key.
    - Your keypair is ready now!
- Connect to your machine with WinSCP to edit the server files
    - Before connecting, you will want to change the files owner first. To do so:  
        - In the EC2 terminal launched in previous steps. Run `sudo su` to become root user, and run `chown -R ec2-user:ec2-user /opt/minecloud/server` to change the owner of the server files to our WinSCP login user.
        - This is a workaround for our current user permission setup. We will further address this in the future releases.  
    - In the EC2 terminal, run `sudo systemctl stop minecloud.service` to pause the service
    - Open WinSCP, paste in the server IP, click "Advanced" => "SSH/Authentication" and select the private key.  
    - Save and click "Login" to connect. Input "ec2-user" for the user name when prompted.   
    - You are all set now! Navigate to `/opt/minecloud/server` and start editing the server and world files.  
    - When done, run `sudo systemctl start minecloud.service` to start the service again

### My game server can't start (the game server keeps restarting and spamming messages in the Discord channel).  How can I troubleshoot it?  
If you see repeated messages in the Discord channel saying the server is on and off, this means MineCloud system service isn't able to start your game service by running `start_server.sh` and is trying to restart the game server.   
To troubleshoot it: 
  - Connect to the EC2 instance
  - Run `sudo systemctl stop minecloud.service` to pause the service
  - Go to `/opt/minecloud/server` directory, run `sudo ./start_server.sh`, and observe what happen  
  - As long as you can start the server by running the `start_server.sh` script, the game server should spin up successfully on the machine start
  - When done, start the service again by running `sudo systemctl start minecloud.service` 

### How can I setup a budget alarm? 
You may want to checkout this [official tutorial](https://aws.amazon.com/blogs/aws-cloud-financial-management/getting-started-with-aws-budgets/) :)  

### Useful Linux Commands
  - `sudo chmod +x <ScriptName>.sh`: Add execution permission to a bash script. 
  - `sudo ./<ScriptName>.sh`: Execute a bash script. 
  - Run `sudo su` to become a root user first and run `chown -R ec2-user:ec2-user <Folder path>` to change the owner of the files in this folder.  Once done, type `exit` to exit the root user mode.

