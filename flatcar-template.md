Create a flatcar image and make it a template
* create a vm 
```
VMID=xxx
qm create $VMID \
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
* import the flatcar image into the VM and mount as disk
```
qm disk import $VMID ~/flatcar_production_qemu_image.img local-lvm
qm set $VMID -scsihw virtio-scsi-pci --scsi0 local-lvm:vm-$VMID-disk-0
qm set $VMID --boot order=scsi0\;ide2\;net0
qm set $VMID --ide2 local-lvm:cloudinit
```