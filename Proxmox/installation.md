Since Proxmox is a Type 1 hypervisor that means that we need to either dedicate hardware for it, or use a type 2 hypervisor to run it.
In my case, I plan on using a Type 2 hypervisor for Proxmox, VMWare.

Proxmox Virtual Environment download page: https://www.proxmox.com/en/downloads
We are using Proxmox VE 9.3

In VMWare, create a new Virtual Machine, this opens the 'New Virtual Machine Wizard'
1.) Choose custom (advanced) configuration, then next

2.) On the Virtual Machine Hardware Capability window, just hit next

3.) We won't be selecting the ISO file just yet, so we will choose the 'I will install the operating system later' option.

4.) Choose the latest Debian option the drop down offers on the Guest Operating System page.

5.) Rename VM name and choose where you want it to be installed.

6.) I will be allocating 2 processors and 1 core per processor.

7.) For RAM, I will be allocating 4GBs to start with.

8.) For our network type, just to start and for the sake of installing this, we will choose NAT.

9.) Our I/O controller type will be Paravirtualized SCSI.

10.) Our Disk Type will be SCSI

11.) We will be creating new virtual disk. We will allocate 60GBs and be splitting the disk into multiple files. Kept the name as the same as the VM name

12.) Finally we can set the ISO once the VM is listed in VMware by going to the VMs settings , choosing CD/DVD (SATA) and then selecting our ISO.

PS: In the VMs settings -> Processor Settings -> Make sure that 'Virtualize Intel VT-x/EPT or AMD-V/RVI' is turned on. If left off then Proxmox will not be able to host any VMs/Containers.

----------------------------------------------------------------------------------------------------------------

In the Proxmox Boot Screen:

1.) We will do the graphical install. 

2.) Agree to EULA

3.) Hit next, chose USA as country and America/New_York as the Time zone.

4.) Configured Root Password and email. 

5.) Keeping the Network Configuration page untouched and starting install.

6.) Once the install finished we can connect to the Web GUI for configuration.
