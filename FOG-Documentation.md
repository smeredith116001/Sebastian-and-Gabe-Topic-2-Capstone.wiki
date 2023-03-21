### Installation and Setup
------
Just for context, we are running FOG in a VirtualBox environment on Debian 10 with the following settings:
![image](https://user-images.githubusercontent.com/78443183/226691403-e9d6c615-f60a-4fc3-8f4a-e8781b9e3de6.png)

After getting this machine running, we connected to it via ssh from one of our personal machines. This is just so we are able to copy and paste command easier.  

To begin the installation process, cd into the root directory and run the command `git clone https://github.com/FOGProject/fogproject.git`. Just a note you must have 'git' installed to do this. Once the clone is finished, cd into `/fogproject/bin` and run the installer with the command `./installfog.sh` as can be seen in the screenshot below:

<img width="434" alt="install fog1" src="https://user-images.githubusercontent.com/78443183/226692729-a0f96827-a9bf-4d48-97de-3e9d58ce499a.png">

From here, you will be met with different installation options as can be seen below:

<img width="407" alt="fogoptions" src="https://user-images.githubusercontent.com/78443183/226695608-013eab4c-a940-45e0-9416-1cd724ee99b4.PNG">
<img width="366" alt="fogoptions2" src="https://user-images.githubusercontent.com/78443183/226695821-fe624886-b25f-40d2-845d-5c1fc0809b73.PNG">

Every FOG installation is different so we will not give recommendations on which options to choose, but we used the default for most of the options. From here, you will be met with text on the command line asking you to navigate to the web interface and press the enter key when the database is updated. To do this you must navigate to the FOG web interface and update the database by clicking 'Install/Update Now'. Once completed, you must return to the command line and press 'enter'. You are now ready to login to your web interface. The default username/password is 'fog/password'. 
