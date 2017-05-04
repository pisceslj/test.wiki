# **Contents**
* [1 Introduction](https://github.com/pisceslj/test/wiki/Clear-Container-with-GVTg-Setup-Guide/#1-introduction)
* [2 Host Environment Setup](https://github.com/pisceslj/test/wiki/Clear-Container-with-GVTg-Setup-Guide/#2-host-environment-setup)
* [3 Qemu-lite Setup](https://github.com/pisceslj/test/wiki/Clear-Container-with-GVTg-Setup-Guide/#3-qemu-lite-setup)
* [4 Guest kernel Setup](https://github.com/pisceslj/test/wiki/Clear-Container-with-GVTg-Setup-Guide/#4-guest-kernel-setup)
  * [4.1 Prepare guest kernel image](https://github.com/pisceslj/test/wiki/Clear-Container-with-GVTg-Setup-Guide/#41-prepare-guest-kernel-image)
  * [4.2 Download clear image](https://github.com/pisceslj/test/wiki/Clear-Container-with-GVTg-Setup-Guide/#42-download-clear-image)
* [5 Basic usage](https://github.com/pisceslj/test/wiki/Clear-Container-with-GVTg-Setup-Guide/#5-basic-usage)

# **1 Introduction**
This page contains info on setup GVT-g for clear container, so container VM can use GPU device. 
# **2 Host Environment Setup**
Make sure to use latest 4.11 RC or final kernel which have GVT-g support. 

GVT-g kernel config can reference https://github.com/01org/gvt-linux/wiki/GVTg_Setup_Guide


# **3 Qemu-lite Setup**
## **3.1 Download qemu-lite**


## **3.2 Config qemu-lite**
./configure --disable-tools --disable-libssh2 --disable-tcmalloc 
> --disable-glusterfs --disable-seccomp --disable-{bzip2,snappy,lzo} 
> --disable-usb-redir --disable-libusb --disable-libnfs 
> --disable-tcg-interpreter --disable-debug-tcg --disable-libiscsi 
> --disable-rbd --disable-spice --disable-attr --disable-cap-ng 
> --disable-linux-aio --disable-brlapi --disable-vnc-{jpeg,png,sasl} 
> --disable-rdma --disable-bluez --disable-fdt --disable-curl 
> --disable-curses --disable-sdl --disable-gtk --disable-tpm 
> --disable-vte --disable-vnc --disable-xen --disable-opengl 
> --disable-slirp --enable-trace-backend=nop 
> --target-list=x86_64-softmmu

## **3.3 compiler qemu-lite**
make clean
make -j 10
# **4 Guest Setup**
## **4.1 Prepare guest kernel image**



## **4.2 Download clear image**
You can download clear linux image from [Download Clear Linux Image](https://download.clearlinux.org/releases/
). Newer version should also work.

# **5 Basic usage**
After boot with GVT-g enabled host kernel, you can create a clear container with the script as follows:

     #!/bin/sh
     QEMU_BIN=/home/backup/qemu/x86_64-softmmu/qemu-system-x86_64
     KERNEL=/home/backup/gvt-linux/vmlinux
     KERNEL_CMD="reboot=k panic=1 rw tsc=reliable no_timer_check noreplace-smp root=PARTUUID=4aed2554-435f-4918-9f01-29022631a92c clocksource=kvm-clock consol e=ttyS0 loglevel=8 pci=lastbus=0"
 
     #create mdev
     UUID=1bdc0b0a-258a-11e7-9f96-a711621dfeb2
     echo "$UUID" > /sys/devices/pci0000:00/0000:00:02.0/mdev_supported_types/i915-GVTg_V4_2/create
     echo $UUID created
 
     set -x
     $QEMU_BIN -machine q35,accel=kvm,kernel_irqchip,smm=off,nosmbus,nopit,nofw \
            -cpu host -m 1024,maxmem=20G,slots=2 -smp 6 \
            -kernel $KERNEL -append "$KERNEL_CMD" \
            -drive format=qcow2,if=virtio,file=/root/img/clear-8800-kvm.qcow2 \
            -nodefaults \
            -nographic \
            -serial stdio -monitor pty \
            -device virtio-net-pci,netdev=net0,mac=DE:AD:BE:EF:07:94 -netdev tap,id=net0 \
            -device vfio-pci,sysfsdev=/sys/bus/pci/devices/0000:00:02.0/$UUID,addr=04.0
 
     echo "Remove $UUID"
     echo 1 > /sys/devices/pci0000:00/0000:00:02.0/$UUID/remove