# RaspberryPi

## 1. kernel pagesize
you should use the Kernel with 4K pagesize.

please modify cmdline.txt.
```
cmdline.txt PATH
   RPI5: /boot/firmware/config.txt
   RPI3/4: /boot/config.txt
```
Add in your config.txt `kernel=kernel8.img` and reboot.

https://github.com/jiangcuo/Proxmox-Arm64/issues/65

https://github.com/jiangcuo/Proxmox-Port/issues/65

## 2. CT notes

In the container summary memory usage and swap usage always shows 0?

please modify cmdline.txt.
```
cmdline.txt PATH
   RPI5: /boot/firmware/cmdline.txt
   RPI3/4: /boot/cmdline.txt
```
put the following parameters to the end of the line

`cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1`

https://github.com/jiangcuo/Proxmox-Arm64/issues/51

https://github.com/jiangcuo/Proxmox-Port/issues/9

https://github.com/jiangcuo/Proxmox-Port/issues/65


