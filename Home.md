Skip to content 



  

Features  Business  Explore  Pricing  



 This repository   
Sign in or Sign up 







 Watch You must be signed in to watch a repository 13  
 Star You must be signed in to star a repository 18  
 Fork You must be signed in to fork a repository 3  

 01org/gvt-linux 


 Code    Issues 0    Pull requests 0    Projects 0   Wiki   Pulse   Graphs  






GVTg_Setup_Guide

Terrence Xu edited this page 24 days ago ·  20 revisions  





  Pages 3 


Home
 

GVTg_Setup_Guide
 

release_note
 


Clone this wiki locally

 Copy to clipboard  
 Clone in Desktop  


Contents
•1 Introduction
• 2 System Reruirements ◦2.1 Operating System Requirements
◦2.2 Hardware Requirements
◦2.3 Library Dependence

• 3 Host Environment Setup ◦3.1 Source Repositories
◦ 3.2 Build Kernel ◾3.2.1 Build the initrd (initial ramdisk)
◾3.2.2 Build Kernel Source

◦3.3 Build Qemu
◦3.4 Grub Update

• 4 Guest Setup ◦ 4.1 Linux Guest Setup ◾4.1.1 Linux Kernel Support
◾4.1.2 Linux Intel GFX Card Support
◾4.1.3 Linux Remote Protocol Support

◦ 4.2 Windows Guest Setup ◾4.2.1 Windows Version Support
◾4.2.2 Windows GFX Driver Support
◾4.2.3 Windows Remote Protocol Support


• 5 Basic usage ◦5.1 Check mdev Module
◦5.2 Generate the uuid for create VGPU
◦5.3 Create VGPU
◦5.4 Remove VGPU
◦5.5 Network Bridge
◦5.6 Create VM

• 6 Features Supported ◦6.1 Highlights Features
◦6.2 Validated Benchmarks


1 Introduction

Intel GVT-g for KVM (a.k.a. KVMGT) is a full GPU virtualization solution with mediated pass-through (VFIO mediated device framework based), starting from 5th generation Intel Core(TM) processors with Intel Graphics processors. A virtual GPU instance is maintained for each VM, with part of performance critical resources directly assigned. The capability of running native graphics driver inside a VM, without hypervisor intervention in performance critical paths, achieves a good balance among performance, feature, and sharing capability.

2 System Reruirements

2.1 Operating System Requirements

Ubuntu 16.04.1 has been fully validated as host, other Linux operating system like RHEL / Fedora are also OK.

2.2 Hardware Requirements

5th or 6th Generation Intel® Core Processor Graphics is required.

2.3 Library Dependence

Use Ubuntu as example, there are some software package needed by host environment setup, as below:


apt-get install git libfdt-dev libpixman-1-dev libssl-dev vim socat libsdl1.2-dev libspice-server-dev autoconf libtool xtightvncviewer tightvncserver x11vnc libsdl1.2-dev uuid-runtime uuid uml-utilities bridge-utils

3 Host Environment Setup

3.1 Source Repositories
GVT-g kernel tip: https://github.com/01org/gvt-linux.git (branch: "gvt-stable-4.10")
QEMU: git://git.qemu.org/qemu.git (tag: "v2.8.0")


3.2 Build Kernel

3.2.1 Build the initrd (initial ramdisk)

Use Ubuntu as example, modify /etc/initramfs-tools/modules, like below:


kvmgt


vfio-iommu-type1


vfio-mdev

For Fedora or RHEL you should make the similar changes in "dracut".

3.2.2 Build Kernel Source


git clone https://github.com/01org/gvt-linux.git


cd gvt-linux


git checkout gvt-stable-4.10


echo ""|make oldconfig

Then make sure to enable CONFIG_DRM_I915_GVT and CONFIG_DRM_I915_GVT_KVMGT in ".config", which depends on CONFIG_VFIO_MDEV and CONFIG_VFIO_MDEV_DEVICE.


make -j8 && make modules_install && make install

3.3 Build Qemu

Then build QEMU as follow:


git clone git://git.qemu.org/qemu.git


cd qemu


git checkout v2.8.0


git submodule update --init roms/seabios


./configure --prefix=/usr \


    --enable-kvm \


    --disable-xen \


    --enable-debug-info \


    --enable-debug \


    --enable-sdl \


    --enable-vhost-net \


    --enable-spice \


    --disable-debug-tcg \


    --target-list=x86_64-softmmu


make -j8


cd roms/seabios


make -j8


cd -


make install


cp roms/seabios/out/bios.bin /usr/bin/bios.bin

3.4 Grub Update

Make sure the "i915.enable_gvt=1" exist in host grub.cfg, use Ubuntu as example, as below:
menuentry 'GVT-g Upstream' --class kvmgt --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-simple-106518cd-fb74-4048-81de-3ecee7ad74d4' {
    recordfail
    load_video
    gfxmode $linux_gfx_mode
    insmod gzio
    insmod part_msdos
    insmod ext2
    set root='hd0,msdos1'
    if [ x$feature_platform_search_hint = xy ]; then
        search --no-floppy --fs-uuid --set=root --hint-bios=hd0,msdos1 --hint-efi=hd0,msdos1 --hint-baremetal=ahci0,msdos1  106518cd-fb74-4048-81de-3ecee7ad74d4
    else
        search --no-floppy --fs-uuid --set=root 106518cd-fb74-4048-81de-3ecee7ad74d4
    fi
        linux   /boot/vgt/host-gvt root=UUID=106518cd-fb74-4048-81de-3ecee7ad74d4 ro ignore_loglevel log_buf_len=128M console=ttyS0,115200,8n1 i915.enable_gvt=1 kvm.ignore_msrs=1
        initrd  /boot/vgt/initrd-gvt.img
}


NOTICE: Since some windows guest 3rd patry application / tools (like GPU-Z / Passmark9.0) will trigger MSR read / write directly, if it access the unhandled msr register, guest will trigger BSOD soon. So we added the "kvm.ignore_msrs=1" into grub for workaround.

4 Guest Setup

4.1 Linux Guest Setup

4.1.1 Linux Kernel Support

You can prepare any version Ubuntu guest OS image manually, and change the guest kernel to 4.8 or 4.9 (you can download the stable version from https://www.kernel.org/). Sugguest to use Ubuntu16.10 or Fedora25 as guest OS since they default with the 4.8 kernel.

4.1.2 Linux Intel GFX Card Support

We needs the special X11 configuration change for linux guest to use the Intel GFX card as display card (use the secondary GPU, VM default use the emulated “QXL” or "Cirrus" as default gfx card, which is not support OpenCL / OpenGL hardware acceleration, so we must make this change), use Ubuntu as example, as below (We saved it at /etc/X11/xorg.conf):
Section "Device"
    Identifier  "intel"
    Driver      "intel"
    BusID       "PCI:0:4:0"  # Sample: "PCI:0:2:0"
EndSection

Section "Screen"
    Identifier "intel"
    Device "intel"
EndSection


BTW: The PCI ID was chose by the "lspci".


root@gvtg-host:~# lspci


00:00.0 Host bridge: Intel Corporation 440FX - 82441FX PMC [Natoma] (rev 02)


00:01.0 ISA bridge: Intel Corporation 82371SB PIIX3 ISA [Natoma/Triton II]


00:01.1 IDE interface: Intel Corporation 82371SB PIIX3 IDE [Natoma/Triton II]


00:01.2 USB controller: Intel Corporation 82371SB PIIX3 USB [Natoma/Triton II] (rev 01)


00:01.3 Bridge: Intel Corporation 82371AB/EB/MB PIIX4 ACPI (rev 03)


00:02.0 VGA compatible controller: Cirrus Logic GD 5446


00:03.0 Ethernet controller: Intel Corporation 82540EM Gigabit Ethernet Controller (rev 03)


00:04.0 VGA compatible controller: Intel Corporation Broadwell-U Integrated Graphics (rev 0a)

NOTICE: After you changed the display card to Intel GFX card, Qemu will comes to black screen, you only can see guest desktop by remote protocal.

4.1.3 Linux Remote Protocol Support

We suggest to use the X11VNC as the remote protocol to validation.

Use Ubuntu as example, to support X11VNC, you must install the xhost in guest first, the xhost program is used to add and delete host names or user names to the list allowed to make connections to the X server, you must make some configuration for lightdm, the example as below:
root@gvtg-host:~# cat /etc/profile.d/lightdm_display.sh
#!/bin/bash
    export DISPLAY=:0

    if [ ! -z "$DISPLAY" ]; then
        xhost +local:
    fi

root@gvtg-host:~# chmod +x /etc/profile.d/lightdm_display.sh

root@gvtg-host:~# cat /etc/lightdm/lightdm.conf
    [SeatDefaults]
    greeter-session=unity-greeter
    user-session=ubuntu
    greeter-setup-script=/etc/profile.d/lightdm_display.sh
    session-setup-script=/etc/profile.d/lightdm_display.sh


After you completed the lightdm configuration, you can run the X11VNC service in guest as below:


x11vnc -storepasswd


x11vnc -rfbauth ~/.vnc/passwd -display :0 -forever -bg -repeat -nowf -o ~/.vnc/x11vnc.log -rfbport 5900

Then connect guest by host with guest X support by:


vncviewer $guestIP

NOTICE: After you changed the display card to Intel GFX card, Qemu will comes to black screen, you only can see guest desktop by remote protocol.

4.2 Windows Guest Setup

4.2.1 Windows Version Support

Win7-32 / Win7-64 / Win8.1-64 /Win10-RS1-64 are validated.

4.2.2 Windows GFX Driver Support

After you boot up Windows guest, you can see 2 GFX card in "Device manager" (One is the virtual GFX card "QXL" or "Cirrus", the other is Intel GFX card), then you must install the Intel GFX driver for the Intel GFX card to support OpenCL / OpenGL / DirectX9 / DirectX10/ DirectX11 / DirectX12 hardware acceleration . You can get the Windows driver from Intel website: https://downloadcenter.intel.com/product/80939/Graphics-Drivers
Skylake: 15.45.16.4627
Broadwell: 15.40.34.4624


NOTICE: After you installed Windows GFX driver, you can see guest desktop by both QEMU and remote protocol. QEMU display the emulated driver and the remote protocol display the Intel GFX driver. BTW, There is a known issue that some 3D workload cannot run with hardware acceleration while both GFX card is available, so suggest to disable the emulated GFX card in "Device Manager" after you make sure the Intel GFX card is working.

4.2.3 Windows Remote Protocol Support

All Windows Remote protocol are supported, such as TightVNC, HP RGS, RDP. "Tightvnc" is validated, so you can install the "Tightvnc" in Windows guest, and you can connect guest by host with guest X support by:


vncviewer $guestIP

5 Basic usage

5.1 Check mdev Module

After you boot up you host to GVT-g menuentry, you make sure the "mdev_supported_types" node with differenct vgpu type existed(The "V#ID" represent the corresponding platform, "V4" means it is "Broadwell" platform, "V5" means it is "Skylake" platform), the example as below


root@gvtg-host:~# ll /sys/bus/pci/devices/0000:00:02.0/mdev_supported_types/


total 0


drwxr-xr-x 5 root root 0 Apr 10 21:24 ./


drwxr-xr-x 12 root root 0 Apr 10 20:04 ../


drwxr-xr-x 3 root root 0 Apr 10 21:24 i915-GVTg_V4_1/ $ This node with low_gm_size=512MB, high_gm_size=2048MB, fense=4, resolution=1920x1200


drwxr-xr-x 3 root root 0 Apr 10 21:24 i915-GVTg_V4_2/ # This node with low_gm_size=256MB, high_gm_size=1024MB, fense=4, resolution=1920x1200


drwxr-xr-x 3 root root 0 Apr 10 21:24 i915-GVTg_V4_4/ # This node with low_gm_size=128MB, high_gm_size=512MB, fense=4, resolution=1920x1200


drwxr-xr-x 3 root root 0 Apr 10 21:24 i915-GVTg_V4_8/ # This node with low_gm_size=64MB, high_gm_size=512MB, fense=4, resolution=1024x768

And you can check the detail description for each vgpu type,


root@gvtg-host:/sys/bus/pci/devices/0000:00:02.0/mdev_supported_types/i915-GVTg_V4_1# cat description


low_gm_size: 256MB


high_gm_size: 2048MB


fence: 4


resolution: 1920x1200

5.2 Generate the uuid for create VGPU

Use Ubuntu as example, you can use the third-party tool to generate uuid like "uuid", "uuidgen", if we need to create 3 VM, we must create 3 uuid for 3 VGPU, like below:


root@gvtg-host:~# uuid -n 3


a297db4a-f4c2-11e6-90f6-d3b88d6c9525


a297de6a-f4c2-11e6-90f7-cb6a86ce449f


a297deec-f4c2-11e6-90f8-c39f1ae774e5

5.3 Create VGPU

Use the uuid you generated to create VGPU, notes: if you want to boot up multi guests, you can use echo "uuid" > "/sys/bus/pci/devices/0000:00:02.0/mdev_supported_types/i915-GVTg_V#ID_#Type/create", like below:


echo "a297db4a-f4c2-11e6-90f6-d3b88d6c9525" > "/sys/bus/pci/devices/0000:00:02.0/ mdev_supported_types/i915-GVTg_V4_4/create"


echo "a297de6a-f4c2-11e6-90f7-cb6a86ce449f" > "/sys/bus/pci/devices/0000:00:02.0/ mdev_supported_types/i915-GVTg_V4_4/create"


echo "a297deec-f4c2-11e6-90f8-c39f1ae774e5" > "/sys/bus/pci/devices/0000:00:02.0/ mdev_supported_types/i915-GVTg_V4_4/create"

Then all the vgpu directory you created can be found at "/sys/bus/pci/devices/0000:00:02.0/"

5.4 Remove VGPU

If you want to remove one vgpu you create, you need to "echo 1 > remove" at the vgpu directory and created, the example as below:


echo 1 > /sys/bus/pci/devices/0000:00:02.0/a297db4a-f4c2-11e6-90f6-d3b88d6c9525/remove

If you want remove all vgpu you created, you can run below command.


for i in /sys/bus/pci/devices/0000:00:02.0/*/remove; do echo 1 > $i; done

5.5 Network Bridge

In order to let guest using the same network segment as host, you must create the network bridge. Besides, in order to let Qemu using the network bridge you created, you also need create a scripte as below (We saved it at /etc/qemu-ifup):

Detail you can reference the the "Configuring Guest Networking" wiki page http://www.linux-kvm.org/page/Networking

5.6 Create VM

We sugguest to use the secondary gfx card mode (virtual "qxl" or "cirrus" gfx card as 1st guest gfx card, intel gfx card as 2nd guest gfx card)to create VM, the example of create VM script as below :
#! /bin/bash -x
    /usr/bin/qemu-system-x86_64 \
    -m 2048 -smp 2 -M pc \
    -name gvt-g-guest \
    -hda /home/img/ubuntu-1.qcow2  \
    -bios /usr/bin/bios.bin -enable-kvm \
    -net nic,macaddr=00:A1:00:00:00:1A -net tap,script=/etc/qemu-ifup \
    -vga qxl \
    -k en-us \
    -serial stdio \
    -vnc :1 \
    -machine kernel_irqchip=on \
    -global PIIX4_PM.disable_s3=1 -global PIIX4_PM.disable_s4=1 \
    -cpu host -usb -usbdevice tablet \
    -device vfio-pci,sysfsdev=/sys/bus/pci/devices/0000:00:02.0/a297db4a-f4c2-11e6-90f6-d3b88d6c9525,rombar=0


6 Features Supported

6.1 Highlights Features
•General: ◦Supported Linux distributions (64bit): Ubuntu, Fedora, RHEL, SUSE, etc
◦Supported Windows guest: Windows7 (32bit, 64bit), Windows8.1 (64bit), Windows10 RedStore (64bit)
◦Supported total vGPU number <= 7
◦Single display with resolution up to 1920x1080p

•3D/2D: ◦OpenGL4.5 for Linux guest
◦OpenGL4.4 for Windows guest
◦DirectX9, 10, 11, 12 for Windows guest

•Compute: ◦OpenCL2.0 for Windows/Linux guest

•Media: ◦Intel Media Service Studio (2015R5)

•Remote display protocol: ◦X11VNC for Linux guest
◦TightVNC, HP RGS, RDP for Windows guest


6.2 Validated Benchmarks
•3D / 2D: ◦3Dmark06, 3Dmark11, WebGL, Passmark, Unigine-tropics, Unigine-heaven, Phoronix 3D, Cairo 2D, etc

•Media: ◦Multiple thread decode/transcode for JPEG, MPEG2, H264, HEVC, VC1, VP8, etc

•OpenCL: ◦LuxMark, Beignet




