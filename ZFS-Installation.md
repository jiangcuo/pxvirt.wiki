## 1. Soc device

Pls install your kernel-header first.

https://github.com/jiangcuo/Proxmox-Arm64/issues/45

do 
```bash
sudo apt install dpkg-dev 
sudo apt install zfs-dkms zfsutils-linux
sudo modprobe zfs
```

## 2. Common pc or server

add kernel repo.
```
deb https://global.mirrors.apqa.cn/proxmox/debian/kernel sid port
```
do
```
apt update && apt search pve-kernel-6.1*
apt install pve-kernel-6.1-generic 
```
