see https://forums.whonix.org/t/proxmox-a-dedicated-kvm-platform-for-whonix/3733/37?page=2
```
So, after an year, full of events, I’m here again :slight_smile:
And even with solution for PVClock, if someone will need it:

Edit or create /etc/pve/virtual-guest/cpu-models.conf, add there a new CPU type. This simple one will work:

cpu-model: pvclockoff
        flags -kvmclock;-tsc

Then use this CPU in the VM CPU options.
ACPI you can turn off in plain VM options.
I also set to no the option Use local time for RTC.
```