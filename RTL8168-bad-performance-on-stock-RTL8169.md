need to install the proper driver
1. Update the apt repository to include nonfree [firmware](https://unix.stackexchange.com/questions/736065/how-do-i-install-non-free-firmware-in-debian-12-bookworm#:~:text=The%20Debian%20project%20has%20taken,install%20such%20firmware%20if%20needed)
1. Install kernel headers `apt install pve-headers` (this is the "generic" headers and will make sure the proper version is always installed and available for compilation
1. `apt get update`
1. `apt install r8168-dkms`

and vuala


