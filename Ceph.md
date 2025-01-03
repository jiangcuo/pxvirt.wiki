## The support status of ceph on Proxmox-PORT

- Loongarch64
  - ceph-reff
     - `Integrated into the main repository`

- Arm64
  - ceph-reff
     - `deb https://mirrors.apqa.cn/proxmox/debian/pve/ bookworm ceph-reef`
  - ceph-squid
     - `deb https://mirrors.apqa.cn/proxmox/debian/pve/ bookworm ceph-squid`
  - ceph-quincy
     - `Integrated into the main repository`
## How to install

***!Do not install Ceph from the UI***

1. Add ceph repository to /etc/apt/sources.list.d/ceph.conf
2. Install in command-line mode. `apt update && apt install ceph`
3. Init ceph from ui or shell.



