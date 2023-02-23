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

### Creating RHEL9 image
Once you have installed all of the dependencies and obtained an ISO, navigate to the 'rhel9' folder withing the 'packer-maas' directory. 