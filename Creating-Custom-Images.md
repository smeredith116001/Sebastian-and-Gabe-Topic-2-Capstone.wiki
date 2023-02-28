### Installing Dependencies 
The first step in creating a custom image 
`sudo apt install packer`   
`sudo apt install qemu-utils`   
`sudo apt install qemu-system`   
`sudo apt install ovmf`   
`sudo apt install cloud-image-utils`  

### Pull down Packer templates from MAAS repo
`git clone https://github.com/canonical/packer-maas.git`  

### Obtain ISO Image
Currently, MAAS supports custom image creation for:
* Ubuntu custom images
* CentOS6
* CentOS7
* CentOS8
* RHEL7
* RHEL8
* RHEL9
* VMWare EXSi

Unless you are creating a custom Ubuntu image, you must obtain an ISO image for the OS you wish to create an image of. Once you obtain this image, it should be put into the appropriate packer-maas directory. For example, if you are creating a RHEL9 image, you would put the iso into `~/packer-maas/rhel9`

### Creating RHEL9 & Centos Image
Once you have installed all of the dependencies and obtained an ISO, navigate to the 'rhel9' folder withing the 'packer-maas' directory. Next run the command `make ISO='PATH-TO-ISO'` in which 'PATH-TO-ISO' is the name of the RHEL9 ISO image. This will make the .tar.gz image that will be uploaded to MAAS. To make a Centos image, follow the same steps as making the RHEL9, obtain and ISO image of the Centos version you wish to make, and move that to the correct directory inside of the 'packer-maas'. Then just run the same commands as you did for the RHEL9 image and follow the section below for how to upload this image to MAAS. 

### Creating Custom Ubuntu Cloud Image
This process is much the same as creating a RHEL image but there are just a couple different steps that you must take. First, enter the 'packer-maas/ubuntu' directory. Next run the command `sudo packer init ubuntu-cloudimg.pkr.hcl` to initialize this script. Next, to create the image that will be uploaded to MAAS, run the command `make custom-cloudimg.tar.gz`. You are able to create the image with a custom script that can be built to do whatever tasks you need, more information can be found in this README.md file: https://github.com/canonical/packer-maas/blob/main/ubuntu/README.md. To upload this image to MAAS, see the section below and modify the commands to fit with the ubuntu image. 

### Uploading Image to MAAS
To do this, you must be logged into MAAS through your terminal window. If you already have your API key you can skip this step. First, to obtain your API key, run the command `sudo maas apikey --username=maasadmin > ~/api-key-file`. This will output your API key into the file 'api-key-file'. Next, run the command `maas login maasadmin http://localhost:5240/MAAS/api/2.0/ $(head -1 ~/api-key-file)`. You are now logged into maas. The last step before being able to upload your image is to obtain ownership on the .tar.gz image just created. To do this run the command `sudo chown USERNAME:USERNAME rhel9.tar.gz`. To upload your newly created image, run the following command `maas maasadmin boot-resources create name='rhel/9-custom' title='RHEL 9 CUSTOM' architecture='amd64/generic' filetype='tgz' content@=rhel9.tar.gz`. You can name this image to whatever best suits your needs by changing the 'title' field, and just a note, the 'content' field must point to the .tar.gz image just created. 




