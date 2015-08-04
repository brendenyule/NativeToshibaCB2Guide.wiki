** 2.1 Disassemble and Remove Write-Protect Jumper

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/IMG_2929.JPG)
Turn your Chromebook 2 on it’s back. You will notice 8 screw holes, but there are actually 10.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/IMG_2951.JPG)
![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/IMG_2952.JPG)
Important! The other 2 screw hole are hidden under the rubber feet FURTHEST AWAY from the hinges, closest to the trackpad. The easiest way to remove them is with a very small flathead screwdriver. Try to push the sticky film to the side, you should be able to reuse it to stick the feet back on when you are done. 

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/IMG_2960.JPG)
![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/IMG_2957.JPG)

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/IMG_2965.JPG)
Remove all ten screws.


The bottom comes off with ease, pull it off at each hinge with even pressure.

Pull it off under the SD card.

Pull it off under the USB port. You should now be able to easily pull the whole bottom off, it should come off with relative ease, don’t force it!

Place the bottom to the side. The inside of the Chromebook will look like this.

Remove the heat shield located at the upper section. There are six screws labeled with the numbers 1-6. The write protect jumper is located under screw #5.





Under where screw #5 was located you will see what looks like a round silver sticker, this is what completes the write protect circuit. Scratch the stick off using your thumb nail, a small flathead, or an exacto knife.

It might have a little residue left on it, that is alright.

Turn the heat shield on it’s back.You will now need to cover the hole that screw #5 was going through with electrical tape, it is made out of metal and can short the write protect jumper if not covered.

It should now look something like this.

Replace the heat shield, and reinsert all of the screws EXCEPT SCREW #5!!

Place the bottom cover back on the chromebook. Make sure you insert it from the side closest to the touch pad first, making sure there is no gap between it and the touch pad. Slowly work your way back clicking the bottom into place until it is secure.

Reinsert all 10 screws.

Replace the feet.

Congradulations!! The hardest part of the whole Tutorial is now out of the way!

Turn on your Chromebook and log in.

https://www.reddit.com/r/Crouton/comments/2szn59/how_to_shorten_os_verfication_warning_screen_on/

https://www.reddit.com/r/chromeos/comments/2ljid3/how_to_disable_writeprotect_on_toshiba_chromebook/

(BEFORE YOU CONTINUE! You can switch to the login-shell with ctrl+alt+right_arrow(f2) YOU CAN SWITCH BACK WITH ctrl+alt+left_arrow(f1))

Press ctrl+alt+forward_arrow(f2)

to switch to the login prompt and enter
sudo su

You will see:
localhost login:

enter:
`chronos`

You should now see this prompt:
`chronos@localhost ~ $`

enter:
`cd ~Downloads`

You should see the prompt:
`Chronos@localhost ~/Downloads $ `

enter:
`sudo su`

You should see:
localhost Downloads #

enter:
`flashrom --wp-disable`

you should see a couple of lines of output ending with the line:
SUCESS

Make a backup of your current bios, enter:
`flashrom -r bios.bin`

localhost Downloads # flashrom -r bios.bin

In each supported ROM the coreboot part (the meat in the sandwich) has been tested at least once on the actual hardware in question. The SeaBIOS payload is the latest stable release. The full custom ROM’s contain Jeltka (Just Enough Linux To Kexec Another) embedded Linux, which allows you to load a distro/rescue wirelessly over the internet without any media. The script ensures that the downloaded ROM is correct using it’s md5sum. Therefore it is quite unlikely to completely brick your device. Testing and feedback appreciated! Run the script like so, making sure you are only in Crosh shell *not* the *root* Crosh shell:

RUN THIS IN A REGULAR CROSH WINDOW, NOT ROOT CROSH SHELL
Switch back to Chrome using `ctrl+alt+left_arrow(f1)`
Go into your downloads folder, backup the file called `bios.bin` to your google drive`
Enter:
`shell`
Then enter:
`cd; rm -f flash_chromebook_rom.sh; curl -k -L -O https://johnlewis.ie/flash_chromebook_rom.sh; sudo -E bash flash_chromebook_rom.sh`
This will start the script to install SeaBios.
Hit enter to pass the message about donations, please consider donating.

Press 2 to install the bios, get rid of scary boot screen, and remove chrome os

Repeat the requested message exactly, to confirm the bios flash

You should see:
`SUCCESS

INFO: Good, your swanky's BOOT_STUB slot was written successfully.
You can hopefully, safely reboot!`

You now have Seabios installed! You are about halfway done with everything. It should be pretty smooth sailing from here.

***BEFORE YOU CONTINUE***
When you restart your computer you will be prompted to hit `esc` and then boot into your Ubuntu Live USB. Select the `Try Ubuntu` option if you want to be able to access the internet to bring up this guide on your chromebook while you are installing.
 