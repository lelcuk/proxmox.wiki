## Get flatcar
get flatcar images from [https://stable.release.flatcar-linux.net/amd64-usr/current/](https://stable.release.flatcar-linux.net/amd64-usr/current/)
several possibilities:
* iso: flatcar_production_iso_image.iso
* packet: flatcar_production_packet_image.bin.bz2
* qemu: flatcar_production_qemu_image.img.bz2

Get the latest image version 
```
VER=$(curl https://stable.release.flatcar-linux.net/amd64-usr/current/version.txt | grep -m 1 FLATCAR_VERSION_ID= | cut -d = -f 2)
echo $VER
 
curl -o ~/flatcar-stable-${VER}_qemu_image.img.bz2 https://stable.release.flatcar-linux.net/amd64-usr/current/flatcar_production_qemu_image.img.bz2
bzip2 -d ~/flatcar-stable-${VER}_qemu_image.img.bz2
```

## Create a flatcar image and make it a template
* Create a VM 
```
VMID=xxx
qm create $VMID \
      --name "flatcar-base" \
      --memory 4096 \
      --balloon 4096 \
      --cpu x86-64-v2-AES \
      --cores 4 \
      --sockets 1 \
      --agent 1 \
      --net0 virtio,bridge=vmbr100 \
      --ide2 none,media=cdrom\
      --scsihw virtio-scsi-pci \
      --ostype l26 \
      --tablet 0 
```
* Import the flatcar image into the VM and mount it as a disk
```
qm disk import $VMID ~/flatcar-stable-${VER}_qemu_image.img local-lvm
qm set $VMID -scsihw virtio-scsi-pci --scsi0 local-lvm:vm-$VMID-disk-0
qm set $VMID --boot order=scsi0\;ide2\;net0
qm set $VMID --ide2 local-lvm:cloudinit

# we now set a basic ignition file with cure user password and ssh_key
qm set $VMID --args "-fw_cfg name=opt/org.flatcar-linux/config,file=/var/lib/vz/snippets/base.json"
```
* Make a template
```
qm template $VMID
```

## Generate ignition file to load kubeadm
**SET the target VM ID**
NEWVMID=???

* Then generate the ignition file
```
IGN_FILE_LOCATION=/var/lib/vz/snippets
```
## Customize cloned vm
* Set some cloudinit variable
```bash
qm clone $VMID $NEWVMID
qm set $NEWVMID --args "-fw_cfg name=opt/org.flatcar-linux/config,file=${IGN_FILE_LOCATION}/${NEWVMID}.json"
```

with curl
```bash
curl -s -D/dev/stderr -k \o-H "$(<header)" -b "$(<cookie)" \
      -XPOST \
      -d name="flatcar-base" \
      -d memory=4096 \
      -d balloon=4096 \
      -d cpu=x86-64-v2-AES \
      -d cores=4 \
      -d sockets=1 \
      -d agent=1 \
      -d net0="virtio,bridge=vmbr100" \
      -d ide2="none,media=cdrom" \
      -d scsihw=virtio-scsi-pci \
      -d ostype=l26 \
      -d tablet=0 \
    "https://127.0.0.1:8006/api2/json/nodes/olga/lxc"
```


#On hold
#qm set $NEWVMID --ipconfig0 ip=10.10.20.21/24,gw=10.10.20.1
#qm set $NEWVMID --sshkey ??
#qm cloudinit update $NEWVMID