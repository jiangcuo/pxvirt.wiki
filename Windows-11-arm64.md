# Windows 11 arm64
Here's a recommended virtual machine configuration
```
agent: 1
bios: ovmf
boot: order=scsi0;scsi1
cores: 4
cpu: max
efidisk0: ssd:117/vm-117-disk-0.qcow2,efitype=4m,pre-enrolled-keys=1,size=64M
memory: 4096
meta: creation-qemu=7.0.0,ctime=1662825802
name: Windows11
net0: virtio=D6:BA:58:C8:B6:60,bridge=e1000,firewall=1
numa: 0
ostype: l26
sata0: Nas:iso/virtio-win-0.1.217.iso,media=cdrom,size=519172K
scsi0: ssd:117/vm-117-disk-1.qcow2,size=32G
scsi1: Nas:iso/tiny11a64r1.iso,media=cdrom,size=4375488K
scsihw: virtio-scsi-pci
smbios1: uuid=b0935fcd-6aa8-4f0f-a023-72661c340d18
sockets: 1
tpmstate0: ssd:117/vm-117-disk-2.raw,size=4M,version=v2.0
vga: ramfb
```

Note ! We must set ostype=l26 and vga=ramfb
1. Add 1 scsi-cdrom to boot from win11 iso.
2. Add 1 sata-cdrom to add virtio-win-drivers,It will help us install scsi driver`(iso/vioscsi/win11/ARM64)` before install win to disk
3. To bypass check. Use Shift + F10 to call a cmd window, and start regedit. Create an item named LabConfig under HKLM\SYSTEM\Setup. Add two DWORD values named BypassTPMCheck and BypassSecureBootCheck, and set them to 1. // TPM-device on pve will get error on win11-arm

# Windows 10

I successfully ran Windows 10 with gicverison=2. In the case of the latest 8.3.2+port3, we can specify the version using qm set {vmid} --gicversion=2. If less than this version add "args:
-M virt,gicversion=2"