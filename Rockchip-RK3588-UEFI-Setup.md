## New ISO support rk3588 uefi boot

### ISO Version

https://mirrors.apqa.cn/proxmox/isos/

iso version >= [proxmox-ve_8.1-7_arm64.iso](https://mirrors.apqa.cn/proxmox/isos/proxmox-ve_8.1-7_arm64.iso)

`note: by now 2024.4.1. only orangepi 5 support.`

### Bios setting

`configuration menu` -> `ACPI / Device Tree` and setting` Config Table Mode` to `Device Tree`.

`configuration menu` -> `ACPI / Device Tree` and set `Support DTB override & overlays` to Enabled.

### dd iso to usb

`dd if=proxmox-ve_8.1-3-1_arm64.iso of=/dev/sdb bs=1M status=progress && sync`

### boot to pve-installer

We need use rockchip kernel( pve-kernel-x.x.x-rockchip &&  vmlinuz-x.x.x-rockchip) to install pve.

<img width="770" alt="image" src="https://github.com/jiangcuo/Proxmox-Port/assets/49061187/cbccc3cc-8a0d-4369-8be9-81663f75999a">

<img width="890" alt="image" src="https://github.com/jiangcuo/Proxmox-Port/assets/49061187/1d723bef-bb83-4ab6-9464-9d2c96705e69">

### boot to pve-os

Only rockchip kernel can boot on rockchip soc

<img width="848" alt="image" src="https://github.com/jiangcuo/Proxmox-Port/assets/49061187/daf19ea4-67d9-4d20-9616-96bf329cefdb">

<img width="632" alt="image" src="https://github.com/jiangcuo/Proxmox-Port/assets/49061187/93a10c4e-caea-4185-9226-5a513d90ea79">

Pinned rockchip kernel and we can boot automatic.

`proxmox-boot-tool kernel pin 6.1.43-rockchip`

### kernel update

```
# find kernel lists
apt search pve-kernel|grep rockchip
# install kernel
apt install pve-kernel-xxxx-rockchip -y
# copy dtbs
cp -r /boot/dtbs/{new_kernel}/rockchip/* /boot/efi/dtb/base/
# pin kernel
proxmox-boot-tool kernel pin {new_kernel}
```



