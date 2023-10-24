see https://forum.proxmox.com/threads/q-win10pro-vm-guest-install-bios-activation-key.47873/

```
Get Info needed PART ONE:

root@proxmox:/data/images/100# dmidecode | grep -A8 'System Information'
System Information
        Manufacturer: LENOVO
        Product Name: 11DA001UUS
        Version: ThinkCentre M70t
        Serial Number: AB0EGVXE
        UUID: 1ab23c4f-8842-11eb-b3a5-c45526114300
        Wake-up Type: Power Switch
        SKU Number: LENOVO_MT_11DA_BU_Think_FM_ThinkCentre M70t
        Family: ThinkCentre M70t
       
        (NOTE VALUES ABOVE ARE SLIGHTLY TWEAKED FOR -privacy-)
root@proxmox:/data/images/100#


GET INFO NEEDED PART TWO:

THIS IS WHAT IT LOOKS LIKE IF YOU JUST CAT THE THING:
root@proxmox:/data/images/100# cat /sys/firmware/acpi/tables/MSDM
MSDMU▒LENOVOTC-M2T ABCD NHJ7Y-ABCD4-A2B4C-ABCD4-AB3CProot@proxmox:/data/images/100#

NOTE IN ABOVE I HAVE CHANGED ALPHA LETTERS TO HIDE MY ACTUAL VALUE. JUST TO ILLUSTRATE
THE STRING YOU EXPECT TO SEE HERE.

THEN HARVEST THE INFO INTO A FILE YOU WILL NEED TO REFER TO IN YOUR VM CONFIG:
root@proxmox:/data/images/100#
root@proxmox:/data/images/100# cat /sys/firmware/acpi/tables/MSDM > slic_table


FINALLY: WITH THIS ALL IN PLACE MANUALLY EDIT THE VM CONFIG FILE, APPROX THUS IS ENDGAME:

HINTS:

SLIC_TABLE FILE NOW EXIST:
root@proxmox:/data/images/100# ls -la /data/images/100/slic_table
-rw-r--r-- 1 root root 85 May 26 05:37 /data/images/100/slic_table

EDIT MY CONFIG FILE
root@proxmox:/data/images/100# vi /etc/pve/qemu-server/100.conf

GENERAL GOAL:

$ dmidecode | grep -A8 'System Information'

and put it in the vm.conf

Code:
args: -acpitable file=/path/to/slic_table
smbios1: uuid=<UUID>,manufacturer=<manufacturer>,product=<prodcut>,serial=<serial>


CONTENT THERE FOR REF HINT:
root@proxmox:/data/images/100# cat /etc/pve/qemu-server/100.conf

agent: 1
args: -acpitable file=/data/images/100/slic_table
boot: order=virtio0
cores: 12
ide2: data:iso/virtio-win-0.1.190.iso,media=cdrom,size=489986K
machine: pc-i440fx-5.2
memory: 6144
name: win10
net0: virtio=B2:B4:97:EE:B7:46,bridge=vmbr0,firewall=1
numa: 0
ostype: win10
scsihw: virtio-scsi-pci
smbios1: uuid=1ab23c4f-8842-11eb-b3a5-c45526114300,manufacturer=LENOVO,product=11DA001UUS,serial=AB0EGVXE
sockets: 1
virtio0: data:100/vm-100-disk-0.qcow2,size=500G
vmgenid: f5ce9f25-8ae1-443c-9652-4c2beccbecbc




root@proxmox:/data/images/100#
```