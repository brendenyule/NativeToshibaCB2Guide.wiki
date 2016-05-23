Click this link to download the files you will need:
https://kernel.googlesource.com/pub/scm/linux/kernel/git/firmware/linux-firmware/+archive/refs/heads/master/intel.tar.gz

In your terminal, navigate to the directory you downloaded the file. By default you would enter:
`sudo tar -xvf ~/Downloads/linux-firmware-refs_heads_master-intel.tar.gz -C /lib/firmware/intel/`

Enter: `sudo alsa force-unload`

Download this asound file: https://www.dropbox.com/s/gb9mhd0z4356n81/asound.state?dl=0 (from James Fu)

Enter: `sudo mv ~/Downloads/asound.state /var/lib/alsa/asound.state`

Enter: `sudo gedit /usr/share/pulseaudio/alsa-mixer/paths/analog-output-headphones.conf`

There is a danger to running sudo gedit if gedit has not be run previously. Root may become the owner of any newly created directories under your personal account from ~/.config/ down by doing this.  The safer method is to use either 
    `sudoedit /usr/share/pulseaudio/alsa-mixer/paths/analog-output-headphones.conf`
or
    `sudo -H {some gui editor} /usr/share/pulseaudio/alsa-mixer/paths/analog-output-headphones.conf`

look for: [Element Speaker] switch = off volume = off

and change it to: [Element Speaker] switch = mute volume = zero

Now reboot your machine, audio should now be working!:)

##Hotkeys
enter `sudo apt-get install xdotool`
Open "Keyboard" settings app, go to Shortcut tab, click Custom Shortcut, then the little + button to add a shortcut.

name: Brightness Up  
command: xdotool key XF86MonBrightnessUp

name: Brightness Down  
command: xdotool key XF86MonBrightnessDown

name: Volume Up  
command: xdotool key XF86AudioRaiseVolume

name: Volume Down  
command: xdotool key XF86AudioLowerVolume

name: Volume Mute  
command: xdotool key XF86AudioMute

name: Refresh
command: xdotool key ctrl+r

name: Browser Back
command: xdotool key alt+Left

name: Browser Forward
command: xdotool key alt+Right

Click where it says "Disabled" and then hit the key you want to bind (i.e., the key with the volume up icon for volume up) for each configuration.

Source for info: http://askubuntu.com/questions/174770/is-there-a-way-to-set-a-hotkey-to-change-screen-brightness