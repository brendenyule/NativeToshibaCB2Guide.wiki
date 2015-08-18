Welcome to the Toshiba Chromebook 2 Guide to getting Linux to run natively!

Before you continue, you will need:

* A very small flat head or Philips screwdriver
* Electrical tape
* A USB drive that is at least 5GB

The one software prerequisite is that you have your Chromebook in Developer Mode. 
You can find an easy guide to do that [here](http://www.howtogeek.com/210817/how-to-enable-developer-mode-on-your-chromebook/).

Now that we have that out of the way, you should know the good and the bad.

The good:
* Native Linux!
* Mostly Fully functional
* Same performance as Chrome OS!
* Can boot from eMMC (internal SSD flash), SD card or USB.

The bad:
* Initial boot select is similar to the OS Verification screen on Chrome OS, can press `~` to skip it.
* Slightly slower boot time, still very fast(Chrome OS had ridiculous boot times)
* Audio isn't working out of the box. You can transfer your asound.state file from Chrome OS (before Linux installation) to your Linux to get audio working. See here for more info: https://plus.google.com/+JamesFuBEEFCAKE/posts/Tf4Pc5Z8reH

***
### DISCLAIMERS: 
**Everything described here is risky, I am not responsible for whatever happens!!**

**If you flash SeaBIOS you will not be able to run ChromeOS until flashing it back.**
**Read all of the warnings [here](https://johnlewis.ie/custom-chromebook-firmware/rom-download/)**  
**Some USB Drives might not work for booting, have a backup plan!!**
***
This tutorial is long, but it is very easy. I would say you could probably finish the whole process in an hour or two. Faster if you are quick, and even faster if you already have some of these steps completed.

If this tutorial helps you, think about following me or starring this project. A popular Github would look good on my resume:)

[Proceed to step 1](https://github.com/brendenyule/NativeToshibaCB2Guide/wiki/Install-Crouton-and-Write-Ubuntu-Live-USB)