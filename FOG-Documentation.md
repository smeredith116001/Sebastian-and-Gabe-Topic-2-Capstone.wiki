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

### Imaging a Machine

Before imaging a machine, you must configure DHCP to point the PXE booting machines to the FOG server. This is normal done by configuring your router, however we did not have a router that we were able to configure so we did this by using dnsmasq. More information on this application can be found [here](https://thekelleys.org.uk/dnsmasq/doc.html). To configure this, download dnsmasq with the command `sudo apt install dnsmasq`. Next, navigate to the dnsmasq directory `cd /etc/dnsmasq` and create and open a file named 'ltsp.conf', `vi ltsp.conf`. Next, paste the following into the file:

    #Don't function as a DNS server:
    port=0

    #Log lots of extra information about DHCP transactions.
    log-dhcp

    #Set the root directory for files available via FTP.
    tftp-root=/tftpboot

    #The boot filename, Server name, Server Ip Address
    dhcp-boot=undionly.kpxe,,<fog_server_IP>

    #Disable re-use of the DHCP servername and filename fields as extra
    #option space. That's to avoid confusing some old or broken DHCP clients.
    dhcp-no-override

    #inspect the vendor class string and match the text to set the tag
    dhcp-vendorclass=BIOS,PXEClient:Arch:00000
    dhcp-vendorclass=UEFI32,PXEClient:Arch:00006
    dhcp-vendorclass=UEFI,PXEClient:Arch:00007
    dhcp-vendorclass=UEFI64,PXEClient:Arch:00009

    #Set the boot file name based on the matching tag from the vendor class (above)
    dhcp-boot=net:UEFI32,i386-efi/ipxe.efi,,<fog_server_IP>
    dhcp-boot=net:UEFI,ipxe.efi,,<fog_server_IP>
    dhcp-boot=net:UEFI64,ipxe.efi,,<fog_server_IP>

    #PXE menu.  The first part is the text displayed to the user.  The second is the timeout, in seconds.
    pxe-prompt="Booting FOG Client", 1

    #The known types are x86PC, PC98, IA64_EFI, Alpha, Arc_x86,
    #Intel_Lean_Client, IA32_EFI, BC_EFI, Xscale_EFI and X86-64_EFI
    #This option is first and will be the default if there is no input from the user.
    pxe-service=X86PC, "Boot to FOG", undionly.kpxe
    pxe-service=X86-64_EFI, "Boot to FOG UEFI", ipxe.efi
    pxe-service=BC_EFI, "Boot to FOG UEFI PXE-BC", ipxe.efi

    dhcp-range=<fog_server_ip>,proxy`

Replace all <fog_server_ip> fields with the IP address of your fog server. Once completed, save and exit that file and run the following commands: `systemctl restart dnsmasq.service` and `systemctl enable dnsmasq.service`. To ensure that everything is running you can run the command `systemctl status dnsmasq.service`. 

We can now start imaging machines. First, set the machine you would like to image to boot over the network. To do this within VirtualBox, enter the system settings and navigate to the 'System' tab. Next, in the 'Boot Order' list, select 'Network' and move it to the top. Make sure the checkbox is ticked. It should like the screenshot that can be seen below:  

![image](https://user-images.githubusercontent.com/78443183/228589360-fc93e56e-0184-4486-91b6-b0171891ad5b.png)

After this is completed, start the machine and you should see the following menu:  

![image](https://user-images.githubusercontent.com/78443183/228590215-5919a361-bb2b-4c58-8f8c-c651f8f1c766.png)

Select 'Perform Full Host Registration and Inventory'. You will be met with a number of questions, all of which we selected the default options for. Once that has been completed, you can power off the machine until the next step. Next, navigate to the web interface and select the 'Images' menu. Select 'Create New Image' and fill out the following page as needed. It should look similar to the screenshot below when completed:   

![image](https://user-images.githubusercontent.com/78443183/228591206-d95a8956-51f4-4b5c-99d1-48c5b9c110ba.png)

Once completed, select 'Add'. Now navigate to the 'Hosts' tab and select 'List all Hosts'. You should be able to see the machine that was just registered. Click on this machine and for the 'Host Image' option, add the image that you just created as can be seen below:  

![image](https://user-images.githubusercontent.com/78443183/228591888-09648f4d-ce81-43f6-81cc-cad8628906c8.png)

Once completed, select 'Update'. Return to the hosts menu, and under the 'Task' column, select yellow 'Capture' icon as can be seen below:

![image](https://user-images.githubusercontent.com/78443183/228592434-2c9eee72-bd9c-40cf-b883-6969867ca686.png)

Once selected, you will be met with a menu asking to confirm the task, select the 'Task' option. This has now created a task to capture an image of this host the next time that it is booted. Now all you have to do is start the machine and FOG will complete the rest of the imaging process. You will know the imaging process is working if you are met with a screen that looks similar to this:


<img width="459" alt="image capture 5" src="https://user-images.githubusercontent.com/78443183/228593461-ac051f89-3b27-425c-bf78-03472a6eb2b4.PNG">


### Deploying Machines

Throughout the rest of this process, this documentation will be based off the assumption that there is already a FOG server in place with machines imaged. First, in the FOG web interface, navigate to the 'Hosts' tab. Next, select the green arrow pointing down on the machine that you would like to deploy. Next, select the 'Task' button and your deploy task will be created. You should see a screen similar to the one below if the task was created successfully:     
<img width="625" alt="deploy 2" src="https://user-images.githubusercontent.com/78443183/229369101-f4bff7bd-6b2b-43f0-808c-1a3198feae36.PNG">

Next, pxe-boot a machine and you should see the machine interacting with the fog server. Part-clone will begin to deploy the machine and you will see a screen similar to the one below:

<img width="510" alt="deploy 1" src="https://user-images.githubusercontent.com/78443183/229369212-7d0b1a9d-8f57-4d21-ab72-468f68897a91.PNG">

Once finished, the machine will reboot and you will be met with the machine you wished to deploy. 