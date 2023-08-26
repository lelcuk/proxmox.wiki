## Get flatcar
get flatcar images from [https://stable.release.flatcar-linux.net/amd64-usr/current/](https://stable.release.flatcar-linux.net/amd64-usr/current/)
several possibilities:
* iso: flatcar_production_iso_image.iso
* packet: flatcar_production_packet_image.bin.bz2
* qemu: flatcar_production_qemu_image.img.bz2
```
curl -o ~/flatcar_production_qemu_image.img.bz2 https://stable.release.flatcar-linux.net/amd64-usr/current/flatcar_production_qemu_image.img.bz2
bzip2 -d ~/flatcar_production_qemu_image.img.bz2
```

## Create a flatcar image and make it a template
* Create a VM 
```
VMID=xxx
qm create $VMID \
      --name "flatcar-te" \
      --memory 4096 \
      --balloon 4096 \
      --cpu x86-64-v2-AES \
      --cores 4 \
      --sockets 1 \
      --agent 0 \
      --net0 virtio,bridge=vmbr100 \
      --ide2 none,media=cdrom\
      --scsihw virtio-scsi-pci \
      --ostype l26 \
      --tablet 0 
```
* Import the flatcar image into the VM and mount it as a disk
```
qm disk import $VMID ~/flatcar_production_qemu_image.img local-lvm
qm set $VMID -scsihw virtio-scsi-pci --scsi0 local-lvm:vm-$VMID-disk-0
qm set $VMID --boot order=scsi0\;ide2\;net0
qm set $VMID --ide2 local-lvm:cloudinit
```
* Make a template
```
qm template $VMID
```


## Customize cloned vm
* Set some cloudinit variable
NEWVMID=???
```
qm clone $VMID $NEWVMID
qm set $NEWVMID --ipconfig0 ip=10.10.20.21/24,gw=10.10.20.1
qm set $NEWVMID --sshkey ??
```


```
qm set $NEWVMID --cicustom "user=local:snippets/kubeadm.yml"
qm cloudinit update $NEWVMID
```