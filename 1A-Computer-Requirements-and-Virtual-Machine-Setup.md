**May, 2024**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  

---

## Introduction

While the software and analyses used in this workshop can be installed and performed on nearly any modern operating system (PC, Mac, Linux), in practice the differences between computer architectures, operating system versions, and the computing environment including other pre-installed software and settings can make installing and running even the limited software we are using here difficult in a workshop setting. 

To try to minimize an otherwise frustrating and time-consuming process for everyone, we will instead be making use of a [virtual machine (VM)](https://www.vmware.com/topics/glossary/content/virtual-machine.html). Basically this is a "computer within a computer" with its own operating system, software, and functions completely independent of whatever the "host" operating system is of your laptop or desktop computer.   

The **pros** of using a virutal machine here is that for many computers, the excercises should essentially run the same for everyone without software conflicts or many errors that would reqiuire a lot of time to troubleshoot. It's like everyone will be using the same computer.

The **cons** are that for this workshop we will be limiting the memory and storage of the virtual machine (4 Gb RAM, max of 30 Gb of hard disk storage). This limits the usefulness of the virtual machine we create here beyond the workshop exercises.  

**Another con** is that virtual machines tend to run somewhere between a bit to a lot less efficiently than an operating system installed directly onto your computer. But for the short excericses in this workshop, this shouldn't make too much of a difference. 

**Long story short:** If you want to start applying the lessons of this workshop to your own data, you'll probably want to take the time to install the software we use directly onto your own computer or a workstation. We'll provide some instructions during the workshop that should help you get started. 

## Hardware requirements

**Operating System**: Windows 10 or 11, Mac, or Linux

**Processor**:  
At least 3 CPUs required in order to use Epi2Me.  

* Preferred: 64-bt Intel or AMD x86 processor, at least 2 GHz recommended
* Alternative: ARM M1, M3, or M3 "Silicon" processor (i.e. 2020 or newer Macs)

**Memory**: Minimum of 4 Gb (8 Gb or more preferred)

**Hard disk space**: Minimum of 40 Gb of free space

**Connectivity**: Ethernet or fast WiFi will be required throughout the workshop for software installation, data download, and to access online materials.  

## Virtualization software

You will need a software application to create and run the VM image. 

RECOMMENDED: <a href="https://www.virtualbox.org/"><img src="images/vb.png" width="60"/>**VirtualBox**</a>  

OTHER OPTIONS (PAID): 
<a href="https://www.vmware.com/products/workstation-player.html"><img src="images/vmware_wp.png" width="40"/>**VMWare Workstation Player**</a> (PC or Linux) OR <a href="https://www.vmware.com/products/fusion/fusion-evaluation.html"><img src="images/vmware_f.png" width="40"/>**VMWare Fusion**</a> (Macs)

> <img src="images/warn.png" width="25"/> **ATTENTION:** If you have a newer Mac with a Silicon chip (M1/M2/M3) then Virtual Box will not work on your system. Instead use [UTM](https://mac.getutm.app/) following the [instructions below](#utm-instructions-mac-silicon-).  
> Install UTM from Github using the following link: <a href="https://github.com/utmapp/UTM/releases/latest/download/UTM.dmg"><img src="images/utm.png" width="60"/>**UTM**</a>

### Enabling Virtualization on Windows

Windows 10 or 11 usually have virtualization turned on by default, however if you have an older system and/or try to follow the instructions below and receive an error message from VirtualBox that says "VT-x is disabled in the BIOS for all CPU modes" or a similar message, you may have to change some BIOS settings to enable virtualization. This is a little different for each processor or computer manufacturer, but some general instructions for enabling this setting can be found [here](https://support.microsoft.com/en-us/windows/enable-virtualization-on-windows-11-pcs-c5578302-6e43-4b4b-a449-8ced115f58e1) for Windows 11 or [here](https://www.simplilearn.com/enable-virtualization-windows-10-article#how_to_enable_virtualization_in_windows_1011) or [here](https://www.minitool.com/news/enable-virtualization-windows-10.html) for Windows 10. 

---

# Create the workshop VM

## VirtualBox Instructions <img src="images/vb.png" width="70">

1. Download the [Lubuntu 22.04 disk image](https://cdimage.ubuntu.com/lubuntu/releases/22.04.4/release/lubuntu-22.04.4-desktop-amd64.iso). 

    We are using [Lubuntu](https://lubuntu.me/) for this workshop as it is relatively lightweight and runs more smoothly in a VM than a more fully-featured Linux distribution like Ubuntu, for example. 

    <img src="images/warn.png" width="25"/>WARNING: The file size is 3.1 Gb. There is a [BitTorrent link](https://cdimage.ubuntu.com/lubuntu/releases/22.04.4/release/lubuntu-22.04.4-desktop-amd64.iso.torrent) to the software that may be safer and faster to download if you have a slow or unstable internet connection. [Transmission](https://transmissionbt.com/) is a good free BitTorrent client.
     
2. In VirtualBox, click the "New" button to create a new VM. In the "Name" field enter "AKUPathGen-2024" and in "ISO Image" navigate to the "lubuntu-22.04.4-desktop-amd64.iso" file you just downloaded in step 1.

    <img src="images/vbox_new_1.png"> 

3. On the next screen set the Base Memory to "4096" and set the Processors to at least "3".

    <img src="images/vbox_new_2.png">

4. Leave the "Create a Virtual Hard Disk Now" option selected and set the Disk Size to **40** Gb. Leave "Pre-allocate Full Size" **UN**checked. 

    <img src="images/vbox_new_3.png">

5. On the next screen click "Finish". A new window will appear in which the VM will boot up. 

    **If the window is tiny:** In the Virtual VM menu bar, select "View" --> "Virtual Screen 1" --> "Scale to 200% (autoscaled output)". Then you can drag the window to any size. 

6. When the bootup completes, you will see the Lubuntu desktop. Double-click the "Install Lubuntu 22.04 LTS" icon on the desktop.

    <img src="images/01-Lubuntu_pre_install.png">   
    
7. Click "Next" on the next few screens to select the location and keyboard layout defaults (or change them if you choose). 

8. Select "Erase disk" and click the "Next" button. This will only erase the virtual hard drive in your VM, not your actual hard drive. 

    <img src="images/02-Lubuntu_erase_disk.png">
    
9. Enter your name as "Pathogen", your login name as "pathogen" and your password as "workshop". Or, you can used whatever you want for a username and password. Check the "Log in automatically without asking for the password box"

    <img src="images/03_Lubuntu_un_pw.png" width="600">
    
10. On the next screen, click the "Install" button. Installation can take several minutes, or longer.

11. When the installation is completed, click "Done" and the VM will reboot into Lubuntu.

    <img src="images/04-Lubuntu_install_done.png">
    
12. You will be prompted to install updates, which you should do. The password is "workshop" or whatever you entered as your password iin step 9 above. To safely shut down the VM upon completion of updates, click the bird icon in the bottom left of the screen to bring up the menu, then click "Leave", then "Shutdown". The window will close automatically after shutdown.  
    

## UTM Instructions (Mac Silicon) <img src="images/utm.png" width="60">

As mentioned above, there is currently no VirtualBox available for newer Macs running ARM M1, M2, or M3 (Silicon) processors. Instead you will have to use [UTM](https://mac.getutm.app/). 

For another small wrinkle, there is currently not an ARM processor disk image available for Lubuntu. Instead you'll have to 1) install the ARM version of Ubuntu server, then 2) install the Lubuntu desktop. Just follow the steps below.

1. Download the ARM version of Ubuntu server v 22.04.4 [Link](https://cdimage.ubuntu.com/releases/22.04.4/release/ubuntu-22.04.4-live-server-arm64.iso). File size ~ 2.1 Gb.  

    Alternatively, here is the BitTorrent link for distributed downloading: [ubuntu-22.04.4-live-server-arm64.iso.torrent](https://cdimage.ubuntu.com/releases/22.04.4/release/ubuntu-22.04.4-live-server-arm64.iso.torrent) 
    
2. In UTM, select "Create a New Virtual Machine" and on the next screen select the "Virtualize" option. 

    <img src="images/utm_1.png" width="400">
    
3. Click the "Linux" option (next to the penguin) and on the next screen click "Browse..." to find the "ubuntu-22.04.4-live-server-arm64.iso" file you downloaded in step 1 above. Leave "Use Apple Virtualization" and "Boot from kernal image" **UN**checked. Click "Continue".

    <img src="images/utm_2.png" width="400">

4. Set Memory to 4096 MB and leave "CPU Cores" on "Default".

    <img src="images/utm_3.png" width="400">
    
5. Set the storage drive size to 40 GB. 
6. Click "Continue" on the "Shared Directory" screen (i.e. don't set up a shared directory)
7. Click "Save" on the "Summary" screen. 
8. In the UTM screen that follows, push the big play button to start the VM.

    <img src="images/utm_4.png" width="600">

9. In the first screen select your language as "English". You can use arrows to navigate this and all the following setup screens. 

    <img src="images/ubuntu_server_1.png">

10. On the next screen you'll be asked if you want to update the installer. Select "Continue without updating". 
11. Either select "Done" on the keyboard layout screen if it looks correct or select "Identify keyboard".
12. Select "Done" on the next screen to select the standard "Ubuntu Server" installation.
13. Select "Done" on the "Network connections" screen and "Configure proxy" screens.
14. When the "Configure Ubuntu archive mirror" screen has finished loading, then select "Done".

    <img src="images/ubuntu_server_2.png">

15. Select "Done" on the "Guided storage configuration" and the "Storage configuration" screens. You'll have to select "Continue" on the popup. 

    <img src="images/ubuntu_server_3.png">

16. On the "Profile setup" screen, enter "pathogen" for the first 3 fields and set the password as "workshop". 

    <img src="images/ubuntu_server_4.png">

17. Skip the "Upgrade to Ubuntu Pro" screen. 
18. Select "Continue" on the "SSH Setup" and "Featured Server Snaps" screens. 
19. You will see an "Install complete!" screen, but it's not complete yet. Wait several minutes for updates to install. When the "Reboot Now" option appears, select it.

    <img src="images/ubuntu_server_5.png">

20. While the VM is rebooting, you will need to "eject" the media by clicking the circular icon at the top-right of your window and selecting "Eject" for the .iso file. 

    <img src="images/utm_5.png" width="300">


21. When the VM reboots you'll be prompted first for your login ("pathogen") and your password ("workshop"). There will be a lot of other text appearing on the screen, but just ignore it and type "pathogen", then Enter, then "workshop", then Enter. 
22. Upon login you'll see the command prompt on the screen followed by a flashing underscore: 

    ```
    pathogen@pathogen~$ 
    ```
    At the prompt, type `sudo apt install lubuntu-desktop` and hit enter. You'll be prompted for your password ("workshop"). This will start the download (~ 2.5 Gb) and installation process, which will take several minutes.
    
23. When the installation has completed and the command prompt has returned, type `sudo reboot` and hit enter. 
24. You will boot into the Lubuntu desktop. Enter your password to log in. Then follow step 12 in the VirtualBox instructions above to install updates and shut down the VM.  

    <img src="images/lubuntu_login.png">



**[Back to table of contents](Home)**

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
