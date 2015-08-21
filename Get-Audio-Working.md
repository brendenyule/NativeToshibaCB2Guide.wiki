https://kernel.googlesource.com/pub/scm/linux/kernel/git/firmware/linux-firmware/+/refs/heads/master/intel click the [tgz] link to download the files you need. If you can't find it press Ctrl+f and type tgz to search for it.

enter: sudo tar -xvf Downloads/linux-firmware-refs-heads-master-intel.tar.gz -C /lib/firmware/intel/

sudo alsa force-unload

Download this asound file (https://www.dropbox.com/s/gb9mhd0z4356n81/asound.state?dl=0) (from James Fu)

sudo mv Downloads/asound.state /var/lib/alsa/asound.state

sudo gedit /usr/share/pulseaudio/alsa-mixer/paths/analog-output-headphones.conf

look for [Element Speaker] switch = off volume = off

and change it to: [Element Speaker] switch = mute volume = zero

reboot

https://plus.google.com/+JamesFuBEEFCAKE/posts/Tf4Pc5Z8reH https://johnlewis.ie/procedure-to-get-sound-working-in-fedora-22-on-asus-c300-chromebook/